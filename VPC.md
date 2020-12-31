subnet 归属于一 vpc，vpc 内的子网默认
默认情况下，所有 subnet 属于同一个 vpc
```
kind: Vpc
metadata:
  name: test
spec:
  namespaces:
  - evm-1006
  - eci-1006
 
---
kind: Subnet
apiVersion: kubeovn.io/v1
metadata:
  name: net1
spec:
  vpc: test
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
  vpc: test
  cidrBlock: 10.0.2.0/24
  default: false
  gatewayType: distributed
  natOutgoing: false
  private: false
  protocol: IPv4
  provider: ovn
  underlayGateway: false
```