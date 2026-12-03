#### Affinity & Anti-Affinity:

- Advanced 'scheduling' rules

- 'Node Affinity' constrain a node that can receive Pods by matching labels

- 'Inter Pod Affinity' constrain nodes to receive pods by matching labels of the running pods on that node

- 'Anti-Affinity' is only applicable for Pods, that constrain pods not to running on same node based on the defined rule


##### NodeAffinity:

Types -

[a] preferredDuringSchedulingIgnoredDuringExecution

   - soft affinity rule, during pod scheduling, scheduler will try to match up the selectors; but if not matches, pods will be scheduled on any node

[b] requiredDuringSchdulingIgnoredDuringExecution

   - hard affinity rule, Pods will not get scheduled on the nodes, if affinity rules are not matching


###### requiredDuringSchedulingIgnoredDuringExecution Lab:

alias 'kc=kubectl'

[i] Add a label to the node: kc label nodes worker02.lab.example.com disk_type=ssd

[ii] Create Pod manifest to match the nodeAffinity

# Defining a configMap for custom apache index.html

apiVersion: v1
kind: ConfigMap
metadata:
  name: apache-config
data:
  index.html: |
    <!DOCTYPE html>
    <html>
    <head>
     <title> Custom Nginx </title>
    </head>
    <body>
     <h1>Welcome to NodeAffinity WebPage ! </h1>
    </body>
    </html>


---
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod-with-nodeAffinity
spec:
  containers:
    - name: nginx-pod-with-nodeAffinity-cont
      image: nginx:alpine
      ports:
        - containerPort: 80
      volumeMounts:
        - name: apache-index-vol
          mountPath: /usr/share/nginx/html
  volumes:
    - name: apache-index-vol
      configMap:
        name: apache-config
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
            - key: disk_type
              operator: In
              values:
                - ssd


[iii] Cordon the worker2 node: kc cordon worker02.lab.example.com

[iv] Create the pod: kc apply -f nodeAffinity-requirred.yaml [this will put the Pod in pending state as the affinity rule does not match or available]

[v] Check the status: kc get pods

[vi] Uncordon the node: kc uncordon worker02.lab.example.com


##### preferredDuringSchedulingIgnoredDuringExecution Lab:

- We will continue with same configMap [already exists] 

- We will only create the Pod definition file

- preferredDuringScheduling option might have various 'weight' defined

[i] Define the manifests: vim nodeAffinity-preferred.yaml

apiVersion: v1
kind: Pod
metadata:
  name: node-affinity-pref
spec:
  containers:
    - name: node-affinity-pref
      image: nginx:alpine
      ports:
        - containerPort: 80
      volumeMounts:
        - name: apache-index-vol
          mountPath: /usr/share/nginx/html
  volumes:
    - name: apache-index-vol
      configMap:
        name: apache-config
  affinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 1
        preference:
          matchExpressions:
          - key: disk_type
            operator: In
            values:
            - ssd

[ii] Cordon the worker02: kc cordon worker02.lab.example.com

[iii] Apply the pod manifests: kc apply -f nodeAffinity-preferred.yaml

[iv] Check the pod status: kc get pods #[node-affinity-pref pod is on worker01]

##### IgnoredDuringExecution:

Already scheduled pods on a certain node, by following the NodeAffinity rules, will continue to run and will not evict even if the affinity rule, here node label got change in future.

##### Pod Affinity/AntiAffinity:

Defines the rules for how Pods should be placed based on the their likeliness. One Pod can be put in place with other one for better comunication, where you may like not to put some other pod together.

- 'labelSelector' is used instead of 'nodeSelectorTerms' 

- 'labelSelector' is a list


[a] Creating a redis pod using nodeAffinity:

vim pod-affinity-redis.yaml

# Defining the Redis Pod with nodeAffinity
apiVersion: v1
kind: Pod
metadata:
  name: redis-pod
  labels:
    app: redis-cache
spec:
  containers:
    - name: redis-cache-cont
      image: redis:alpine
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
            - key: disk_type
              operator: In
              values:
                - ssd

kc apply -f pod-affinity-redis.yaml

[b] Creating a nginx pod which will follow the PodAffinity rule:

vim pod-affinity-nginx.yaml

# Defining a web-pod which will be following the PodAffinity rule
---
apiVersion: v1
kind: Pod
metadata:
  name: web-app-pod
  labels:
    app: web-app-pod
spec:
  containers:
    - name: web-app-pod-cont
      image: nginx:alpine
  affinity:
    podAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchExpressions:
            - key: app
              operator: In
              values:
                - redis-cache
          topologyKey: kubernetes.io/hostname


kc apply -f pod-affinity-nginx.yaml
