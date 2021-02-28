# VPC NAT 网关 CRD
```
// +genclient
// +k8s:deepcopy-gen:interfaces=k8s.io/apimachinery/pkg/runtime.Object
// +genclient:nonNamespaced

type VpcNatGateway struct {
	metav1.TypeMeta   `json:",inline"`
	metav1.ObjectMeta `json:"metadata,omitempty"`

	Spec VpcNatSpec `json:"spec"`
}

type VpcNatSpec struct {
	Vpc          string            `json:"vpc"`
	Subnet       string            `json:"subnet"`
	LanIp        string            `json:"lanIp"`
	NodeSelector map[string]string `json:"nodeSelector,omitempty"`
	Eips         []string          `json:"eips,omitempty"`
	FloatIpRules []*FloutIpRule    `json:"floatIpRules,omitempty"`
	DnatRules    []*DnatRule       `json:"dnatRules,omitempty"`
	SnatRules    []*SnatRule       `json:"snatRules,omitempty"`
}

type FloutIpRule struct {
	Eip        string `json:"eip"`
	InternalIp string `json:"internalIp"`
}

type SnatRule struct {
	Eip        string `json:"eip"`
	SourceCIDR string `json:"sourceCIDR"`
}

type DnatRule struct {
	Eip          string `json:"eip"`
	ExternalPort string `json:"externalPort"`
	Protocol     string `json:"protocol"`
	InternalIp   string `json:"internalIp"`
	InternalPort string `json:"internalPort"`
}

```

# 初始化

前提条件：部署 multus-cni & macvlan cni 

configmap vpc-nat-gw-config 配置指定出网网卡？
```
apiVersion: v1
kind: ConfigMap
metadata:
  name: ovn-vpc-nat-gw-config
  namespace: kube-system
data:
  enable-vpc-nat-gw: "true"
  nic: "eth1"               # The nic that will be will be used to carry external traffic
  vlan: "0"
```
## NAT 网关 deployment 初始化脚本
```
# 添加静态规则
iptables -t nat -N DNAT_FILTER
iptables -t nat -N SNAT_FILTER
iptables -t nat -N FLOAT_FULL_DNAT # 浮动ip dnat全端口独享映射
iptables -t nat -N FLOAT_FULL_SNAT # 浮动ip snat 映射
iptables -t nat -N USER_DNAT      # 用户 DNAT 规则链
iptables -t nat -N USER_SNAT       # 用户 DNAT 规则链

iptables -t nat -A PREROUTING -j DNAT_FILTER
iptables -t nat -A DNAT_FILTER -j FLOAT_FULL_DNAT  # 规则1，弹性ip全端口映射
iptables -t nat -A DNAT_FILTER -j USER_DNAT        # 规则2，其他流量重定向到 DNAT 链

iptables -t nat -A POSTROUTING -j SNAT_FILTER
iptables -t nat -A SNAT_FILTER -j FLOAT_FULL_SNAT # 浮动 ip 出网优先，配置在 POSTROUTING 第一条
iptables -t nat -A SNAT_FILTER -j USER_SNAT       # 用户 SNAT 条目规则链配置在 POSTROUTING 第二条
```

# Controller 逻辑
## watch vpc_nat_gateway crd
addOrUpdateNatGateway: Check or create vpc nat gateway deployment.

## watch gateway pod 
addOrUpdateEvent: Compare POD annotations with the CR definitions of nat rule, then update iptables rule in pod.

# VPC external NAT gateway
## What is VPC external NAT gateway
Previously, the custom VPC could not communicate with the external network, the 'VPC external NAT gateway solves this problem.
The Controller creates the NAT Gateway Deployment based on the definition, and then you can configure Floating IP or port forwarding for the container via the NAT gateway.
## How to use
First, you need to confirm that Multus-CNI and macvlan CNI have been installed. Then we start to config the VPC NAT gateway.
### 1. Config and enable the feature
```
kind: ConfigMap
apiVersion: v1
metadata:
  name: ovn-vpc-nat-gw-config
  namespace: kube-system
data:
  enable-vpc-nat-gw: 'true'
  nic: eth1
```
Controller will check this configmap and  create network attachment definition.
### 2. Create VPC NAT gateway
```
kind: VpcNatGateway
apiVersion: kubeovn.io/v1
  name: ngw
spec:
  eips:
    - eipCIDR: 192.168.0.111/24
       gateway: 192.168.0.254
    - eipCIDR: 192.168.0.112/24
       gateway: 192.168.0.254
  # internal ip for nat gateway pod
  lanIp: 10.17.0.254
  floatingIpRules:
    - eip: 192.168.0.111
      internalIp: 10.18.0.5
  dnatRules:
    - eip: 192.168.0.112
      externalPort: 8888
      protocol: tcp
      internalIp: 10.17.0.10
      internalPort: 80
  snatRules:
    - eip: 192.168.0.112
       internalCIDR: 10.17.0.0/24
  # subnet in vpc
  subnet: sn
  vpc: test
```
### 3. Add static route to VPC
```
kind: Vpc
apiVersion: kubeovn.io/v1
metadata:
  name: test
spec:
  staticRoutes:
    - cidr: 0.0.0.0/0
      nextHopIP: 10.17.0.254
      policy: policyDst
```

```
#!/usr/bin/env bash

function exec_cmd() {
    cmd=${@:1:${#}}
    $cmd
    ret=$?
    if [ $ret -ne 0 ]; then
        echo "failed to exec \"$cmd\""
        exit $1
    fi
}

function init() {
    ip link set net1 up

    # add static chain
    iptables -t nat -N DNAT_FILTER
    iptables -t nat -N SNAT_FILTER
    iptables -t nat -N EXCLUSIVE_DNAT # floatingIp DNAT
    iptables -t nat -N EXCLUSIVE_SNAT # floatingIp SNAT
    iptables -t nat -N SHARED_DNAT
    iptables -t nat -N SHARED_SNAT

    iptables -t nat -A PREROUTING -j DNAT_FILTER
    iptables -t nat -A DNAT_FILTER -j EXCLUSIVE_DNAT
    iptables -t nat -A DNAT_FILTER -j SHARED_DNAT

    iptables -t nat -A POSTROUTING -j SNAT_FILTER
    iptables -t nat -A SNAT_FILTER -j EXCLUSIVE_SNAT
    iptables -t nat -A SNAT_FILTER -j SHARED_SNAT
}

function add_vpc_internal_route() {
    eipNum=`ip addr show net1 | grep inet | grep -v inet6 | awk '{print $2}' | cut -f1 -d'/' | wc -l`
    if [ $eipNum -eq 0 ];then
        return
    fi

    tableMax=`expr 99 + $eipNum`
    for rule in $@
    do
        arr=(${rule//,/ })
        cidr=${arr[0]}
        nextHop=${arr[1]}

        for i in $(seq 100 $tableMax)
        do
            exec_cmd "ip ro replace $cidr via $nextHop dev eth0 table $i"
        done
    done
}

function del_vpc_internal_route() {
    eipNum=`ip addr show net1 | grep inet | grep -v inet6 | awk '{print $2}' | cut -f1 -d'/' | wc -l`
    if [ $eipNum -eq 0 ];then
        return
    fi

    tableMax=`expr 99 + $eipNum`
    for rule in $@
    do
        arr=(${rule//,/ })
        cidr=${arr[0]}

        for i in $(seq 100 $tableMax)
        do
            exec_cmd "ip ro del $cidr table $i"
        done
    done
}

function add_eip() {
    for rule in $@
    do
        arr=(${rule//,/ })
        eip=${arr[0]}
        gateway=${arr[1]}
        ruleTable=${arr[2]}

        exec_cmd "ip addr replace $eip dev net1"
        lines=`ip rule list table $ruleTable`
        if [ -n "$lines" ]; then
            exec_cmd "ip rule flush table $ruleTable"
        fi

        exec_cmd "ip ro replace default via $gateway dev net1 table $ruleTable"
        exec_cmd "ip rule add from $eip table $ruleTable"
        exec_cmd "ip rule add iif eth0 table $ruleTable"
    done
}

function del_eip() {
    for rule in $@
    do
        arr=(${rule//,/ })
        eip=${arr[0]}
        lines=`ip addr show net1 | grep $eip`
        if [ -n "$lines" ]; then
            exec_cmd "ip addr del $eip dev net1"
        fi

        rTable=`ip rule | grep $eip|awk '{print $5}'`
        if [ -n "$rTable" ]; then
            exec_cmd "ip rule flush table $rTable"
        fi
    done
}

function sync_floating_ips() {
    iptables -t nat -F EXCLUSIVE_DNAT
    iptables -t nat -F EXCLUSIVE_SNAT
    for rule in $@
    do
        arr=(${rule//,/ })
        eip=(${arr[0]//\// })
        internalIp=${arr[1]}

        exec_cmd "iptables -t nat -A EXCLUSIVE_DNAT -d $eip -j DNAT --to-destination $internalIp"
        exec_cmd "iptables -t nat -A EXCLUSIVE_SNAT -s $internalIp -j SNAT --to-source $eip"
    done
}

function sync_snat() {
    iptables -t nat -F SHARED_SNAT
    for rule in $@
    do
        arr=(${rule//,/ })
        eip=(${arr[0]//\// })
        internalCIDR=${arr[1]}

        exec_cmd "iptables -t nat -A SHARED_SNAT -s $internalCIDR -j SNAT --to-source $eip"
    done
}

function sync_dnat() {
    iptables -t nat -F SHARED_DNAT
    for rule in $@
    do
        arr=(${rule//,/ })
        eip=(${arr[0]//\// })
        dport=${arr[1]}
        protocol=${arr[2]}
        internalIp=${arr[3]}
        internalPort=${arr[4]}

        exec_cmd "iptables -t nat -A SHARED_DNAT -p $protocol -d $eip --dport $dport -j DNAT --to-destination $internalIp:$internalPort"
    done
}

rules=${@:2:${#}}
opt=$1
case $opt in
 init)
        echo "init"
        init
        ;;
 subnet-route-add)
        echo "subnet-route-add $rules"
        add_vpc_internal_route $rules
        ;;
 subnet-route-del)
        echo "subnet-route-del $rules"
        del_vpc_internal_route $rules
        ;;
 eip-add)
        echo "eip-add $rules"
        add_eip $rules
        ;;
 eip-del)
        echo "eip-del $rules"
        del_eip $rules
        ;;
 dnat-sync)
        echo "dnat-sync $rules"
        sync_dnat $rules
        ;;
 snat-sync)
        echo "snat-sync $rules"
        sync_snat $rules
        ;;
 floating-ip-sync)
        echo "floating-ip-sync $rules"
        sync_floating_ips $rules
        ;;
 *)
        echo "Usage: $0 [init|subnet-route-add|subnet-route-del|eip-add|eip-del|dnat-sync|snat-sync|floating-ip-sync] ..."
        exit 1
        ;;
esac

```