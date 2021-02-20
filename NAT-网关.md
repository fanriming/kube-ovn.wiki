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