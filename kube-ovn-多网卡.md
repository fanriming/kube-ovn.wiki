# Create a Kube-OVN subnet
和常规subnet无差异
```
apiVersion: kubeovn.io/v1
kind: Subnet
metadata:
  name: my-subnet
spec:
  protocol: IPv4
  cidrBlock: 172.17.0.0/16
  gateway: 172.17.0.1
  excludeIps:
  - 172.17.0.0..172.17.0.10
```
# Create network attachment definition
```
apiVersion: "k8s.cni.cncf.io/v1"
kind: NetworkAttachmentDefinition
metadata:
  name: attachnet
  namespace: default
spec:
  config: '{
      "cniVersion": "0.3.0",
      "type": "kube-ovn",
      "server_socket": "/run/openvswitch/kube-ovn-daemon.sock",
      "provider": "attachnet.default.ovn"
    }'
```
type: Should be kube-ovn to invoke Kube-OVN plugin to fetch the subnet

# Create Pod with multi network
For random allocation from ovn-default:
```
...
  annotations:
    k8s.v1.cni.cncf.io/networks: attachnet
...
```
For allocation from the specified subnet:
```
...
  annotations:
    k8s.v1.cni.cncf.io/networks: attachnet
    attachnet.default.ovn.kubernetes.io/logical_switch: my-subnet
...
```
For allocation from the static ip:
```
...
  annotations:
    k8s.v1.cni.cncf.io/networks: attachnet
    attachnet.default.ovn.kubernetes.io/logical_switch: my-subnet
    attachnet.default.ovn.kubernetes.io/ip_address: 172.17.0.20
...
```

# 开发子任务
1. pod annotation 分配网络
2. cni 插件