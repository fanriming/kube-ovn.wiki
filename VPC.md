从 1.6 版本开始，用户可以创建自定义 VPC，不同 VPC 之间网络独立，可以自由配置VPC内的IP地址段、子网，支持为自定义 VPC 配置路由。

默认情况下，所有子网归属于同一个默认 VPC，使用上和之前没有差别，默认 VPC 暂不支持路由配置功能。

# 使用步骤
## 1. 创建自定义 VPC
```
kind: Vpc
metadata:
  name: test-vpc-1
spec:
  namespaces:
  - ns1
---
kind: Vpc
metadata:
  name: test-vpc-2
spec: {}
```
其中 `namespaces` 列表可以限定 VPC 内子网能够绑定的 Namespace，不设置则无限制

## 2. 创建子网
```
---
kind: Subnet
apiVersion: kubeovn.io/v1
metadata:
  name: net1
spec:
  vpc: test-vpc-1
  namespaces:
    - ns1
  cidrBlock: 10.0.1.0/24
  default: true
  gatewayType: distributed
  natOutgoing: false
  private: false
  protocol: IPv4
  provider: ovn
  underlayGateway: false
 
---
kind: Subnet
apiVersion: kubeovn.io/v1
metadata:
  name: net2
spec:
  vpc: test-vpc-2
  cidrBlock: 10.0.1.0/24
  default: false
  gatewayType: distributed
  natOutgoing: false
  private: false
  protocol: IPv4
  provider: ovn
  underlayGateway: false
```
以上示例中两个子网分别属于不同的VPC，所以可以使用相同的IP网段
## 3. 创建Pod
参考 [Pod 绑定 Subnet](https://github.com/alauda/kube-ovn/wiki/Pod-%E7%BB%91%E5%AE%9A-Subnet)
```
apiVersion: v1
kind: Pod
metadata:
  annotations:
    ovn.kubernetes.io/logical_switch: ne1
  namespace: default
  name: vpc1-pod
---
apiVersion: v1
kind: Pod
metadata:
  annotations:
    ovn.kubernetes.io/logical_switch: ne2
  namespace: default
  name: vpc2-pod
```
## 自定义路由
同时支持基于目标地址`policyDst`的静态路由和基于源地址`policySrc`的策略路由，用户根据需要对流量进行引导编排
```
kind: Vpc
metadata:
  name: test-vpc-1
spec:
  staticRoutes:
    - cidr: 0.0.0.0/0
      nextHopIP: 10.0.1.254
      policy: policyDst
    - cidr: 172.31.0.0/24
      nextHopIP: 10.0.1.253
      policy: policySrc
```

# 自定义 VPC 使用限制
- 自定义 VPC 内的网络和主机网络不能互通
- 暂不提供 DNS/Service/Loadbalance 等 k8s 的组网功能
- 暂不能使用 Eip/Snat 能力
# 能力扩展建议
结合 VPC 自定义路由以及 Multus 实现自定义网关，打通 VPC 和外部网络，社区相关工作也在进行中，敬请期待。
