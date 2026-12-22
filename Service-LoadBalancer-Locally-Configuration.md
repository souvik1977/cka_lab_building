## We will use kube-vip to replicate the Cloud Load balancing
## Install IP Allocator
kubectl apply -f https://raw.githubusercontent.com/kube-vip/kube-vip-cloud-provider/main/manifest/kube-vip-cloud-controller.yaml

## Create a configMap for kube-vip

vim kubevip.yaml

apiVersion: v1
kind: ConfigMap
metadata:
  name: kubevip
  namespace: kube-system
data:
  range-global: 192.168.122.240-192.168.122.250


kubectl apply -f kubevip.yaml


## Create the kubvip-rbac.yaml

apiVersion: v1
kind: ServiceAccount
metadata:
  name: kube-vip
  namespace: kube-system
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  annotations:
    rbac.authorization.kubernetes.io/autoupdate: "true"
  name: system:kube-vip-role
rules:
  - apiGroups: [""]
    resources: ["services/status"]
    verbs: ["update"]
  - apiGroups: [""]
    resources: ["services", "endpoints"]
    verbs: ["list","get","watch", "update"]
  - apiGroups: [""]
    resources: ["nodes"]
    verbs: ["list","get","watch", "update", "patch"]
  - apiGroups: ["coordination.k8s.io"]
    resources: ["leases"]
    verbs: ["list", "get", "watch", "update", "create"]
  - apiGroups: ["discovery.k8s.io"]
    resources: ["endpointslices"]
    verbs: ["list","get","watch", "update"]
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["list"]

---
kind: ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: system:kube-vip-binding
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: system:kube-vip-role
subjects:
- kind: ServiceAccount
  name: kube-vip
  namespace: kube-system


kubectl apply -f kubvip-rbac.yaml

## Download kube-vip

### Identify the network card you want to use

ip -br a 

sudo ctr image pull ghcr.io/kube-vip/kube-vip:v1.3.3

sudo ctr run --rm --net-host ghcr.io/kube-vip/kube-vip:v1.3.3 vip \
  /kube-vip manifest daemonset \
  --interface ens3 \
  --services \
  --inCluster \
  --arp \
  --leaderElection | kubectl apply -f -


### --services tells kube-vip to watch LoadBalancer Services rather than managing a control-plane API VIP

### --arp and --leaderElection elect one node to answer ARP requests for each Service IP.


## Quick test

kubectl create deployment demo-web --image=nginx:alpine --replicas=2

kubectl expose deployment demo-web --port=80 --target-port=80 --type=LoadBalancer
