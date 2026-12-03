## Workloads - Pod

#### Creating a pod manifest file:

kubectl run mybackend-app --image nginx --dry-run=client -o yaml > mypod.yaml


#### Creating a pod from a running pod:

kubectl get pod mypod -o yaml > mypod.yaml

#### [a] [Single Container ]

apiVersion: v1
kind: Pod 
metadata:
  name: web-pod 
spec:
  containers:
  - name: web-container  #Must be in lower case
    image: nginx:1.30.5
	ports:
	- containerPort: 80

##### Creating the pod 

kubectl apply -f <pod>.yaml


##### Get the POD IP:

kubectl get pod web-pod -o jsonpath='{.status.podIP}'

##### Get the Container name from Pod:

kubectl get pod web-pod -o jsonpath='{.spec.containers[*].name}'


#### [c] [Pod with init container and web-container]

apiVersion: v1
kind: Pod 
metadata:
	name: init-container-demo 
spec:
  initContainers:
  - name: install-asset-cont 
    image: alpine:3.18
	command: ["sh", "-c", "echo '<h1> Hello from Init Container and Souvik</h1>' >s /usr/share/nginx/html/index.html ] 
	volumeMounts:
	- name: web-content
	  mountPath: /usr/share/nginx/html
	
  containers:
  - name: web-cont 
    image: nginx:1.30.5
	volumeMounts:
	 - name: web-content
	   mountPath: /usr/share/nginx/html
	

  volumes:
    - name: web-content
      emptyDir: {} #shared storage available only during life-cycle of the containers 	
	    sizelimit: 500Mi


#### [d] [Pod with sidecar container and web-container]

apiVersion: v1
kind: Pod
metadata:
  name: web-proxy-pod
spec:
  containers:
  - name: nginx-server
    image: nginx:1.30-alpine
	ports:
	- containerPort: 80
	volumeMounts:
	- name: shared-logs
	  mountPath: /var/log/nginx 
		
  - name: logging-container
    image: fluent/fluent-bit:3.0
	restartPolicy: Always
	volumeMounts:
	- name: shared-logs
	  mountPath: /var/log/app-logs
    command: ["/fluent-bit/bin/fluent-bit"]
	args:
	 - "-i"
	 - "tail"
 	 - "-p"
     - "path=/var/log/app-logs/access.log"
	 - "-o"
 	 - "stdout"
	
  
  volumes:
    - name: shared-logs
	  emptyDir: {}


#### [e] [Pod with resource limits]

apiVersion: v1
kind: Pod 
metadata:
 name: resource-limit-demo 
spec:
 containers:
 - name: web-container 
   image: nginx 
   ports:
   - containerPort: 80
   resources:
     requests:
	   memory: "256Mi"
	   cpu: "300m"
	 limits:
	   memory: "300Mi"
	   cpu: "500m"


#### Creating a manifest from an existing Pod:

kubectl get pod/<pod_name> -o yaml > <file_name>.yaml

#### Creating a manifest using dry-run:

kubectl run --image=<image-name> --dry-run=client -o yaml > <file_name>.yaml


