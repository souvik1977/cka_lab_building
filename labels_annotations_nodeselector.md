### Labels

- Labels are key:value pairs which can be assigned to Pods, Nodes, Services, Deployments
- Labels can be used to querying, organizing workloads
- Labels are indexed into ETCD Database
- Can be used with 'nodeSelector' to ensure a specific Pod must get scheduled to a specific node
- Creation: kubectl label <pods>/<nodes> <pod_name>/<node_name> <label-key>=<label-value>,<label-key>=<label-value>
- Deletion: add '-' [minus] at the end of the command. Example: kc label pods <pod-name> <label-key>-


### Annotations
- Annotations are key:value pairs which can be assigned to Pods, Nodes, Services, Deployments for attaching description, opertaional metadata
- Annotations can't be used to query, organize workloads
- Creation: kubectl annotate <pods>/<nodes> <pod-name>/<node-name> <key>=<value>
- Delete: kubectl annotate <pods>/<nodes> <pod-name>/<node-name> <key>-  #Add '-' [minus] at the end

### Exercise:

##### [a] Creating Pods and Labeling them

kc run pod1 --image nginx
kc run pod2 --image=nginx


##### [b] Delete default Labels

kc get pods --show-labels
kc label pods pod1 run-
kc label pods pod2 run-

kc label pods pod1 app=frontend
kc label pods pod2 app=frontend

kc run db-pod1 --image=redis --labels=app=backend

##### [c] Querying with Labels

kc get pods -l app=frontend

##### [d] Delete pods using labels

kc delete pods -l app=backend


##### Node Selector Example:

- We can use Labeling to ensure that specific pods are scheduled on a specific Node, but using a simple matching mechanism called node selector
- A Node must have a matching label (taint)
- Pods contain 'nodeSelector' under 'spec:' contains the <label-key>: "<label-value>"
- If Node does not have a matching label (taint); then pods will in 'pending' state
- Node Selectors allow Pods to take the decision for scheduling where as 'Taints & Tollerations' driving the scheduling decision based on the Node [Tainted] where Pods containes the 'Tolerations' to the Taint


[a] Pod Manifest:

apiVersion: v1
kind: Pod
metadata:
  labels:
    run: gpu-pod1
  name: gpu-pod1
spec:
  containers:
  - image: nginx
    name: gpu-pod1
    resources: {}
  nodeSelector:
    gpu_workload: "true"

[b] Creating the Pod: kc apply -f CKA/pod-with-nodeselector.yaml

[c] State will be pending as not nodes has the 'gpu_workload' label

[d] Create label 'gpu_workload': kc label nodes worker01.lab.example.com gpu_workload=true

[e] State will now change to creatingContainer

##### Filterring based on labels

There are two different types of label filtering mechainsm

- [a] Equality (=) and non-Equality (!=) 
   
  Equality based example: env = production

  non-Equality example: env != dev

- [b] Set-based label requirements: allow filterring keys according to the set of keys

  Operators:
   - in operator: Env in (prod, qa)
   - notin operator: tier not in (db, backend)
   - exists: 


Practical Examples of Label based filtering

vim label-selector-equality-based-demo.yaml

---
apiVersion: v1
kind: Pod
metadata:
  name: pod-web-prod
  labels:
    app: web
    env: prod
    tier: frontend
spec:
  containers:
    - name: pod-web-prod-cont
      image: nginx:alpine

---
apiVersion: v1
kind: Pod
metadata:
  name: pod-web-stage
  labels:
    app: web
    env: stage
    tier: frontend
spec:
  containers:
    - name: pod-web-stage-cont
      image: nginx:alpine

---
apiVersion: v1
kind: Pod
metadata:
  name: pod-api-prod
  labels:
    app: api
    env: prod
    tier: backend
spec:
  containers:
    - name: pod-api-prod-cont
      image: nginx:alpine

---

apiVersion: v1
kind: Pod
metadata:
  name: pod-db-dev
  labels:
    app: db
    env: dev
    tier: backend
spec:
  containers:
    - name: pod-db-dev-cont
      image: redis


Creating pods: kc apply -f label-selector-equality-based-demo.yaml


Querying:

[a] Equality Based:

Show Pods of app=web: kc get pods --show-labels -l app=web

Show Pods of tier not backend: kc get pods --show-labels -l tier!=backend

Show Pods using AND operator: kc get pods --show-labels -l tier=backend,app=api


[b] Set-Based:

Show Pods based on api and frontend: kc get pods --show-labels -l 'app in (api,frontend)'

Show Pods based on api and frontend: kc get pods --show-labels -l 'app notin (api,frontend)'

[c] Combining Equality based and Set-Based: kc get pods --show-labels -l 'app in (api,frontend), tier=backend'



