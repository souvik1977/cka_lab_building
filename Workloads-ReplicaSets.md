## ReplicaSet - 

Ensures that there are stable number of Pod replicas running on the kubernetes cluster. That ensures 
high availability of the application however ReplicaSet can't address application update properly.
Example if you are running with an nginx application running on v-1.30 and updating the configuration,
that change will be used to new Pods and nothing will change to existing pods.

## ReplicaSet configuration Structure -
|----------------------
|  apiVersion: apps/v1
|  kind: ReplicaSet
|  metadata:
|     name: nginx-replicaset # must have a name
      lables:
	    app: web-frontend
|  spec:
|-----------------------
   |
   |
   | 
   |  ------------------------------
    - replicas: 3	 
	  selector:
	    matchLabels:
	      tier: frontend   #as defined into the Pod template
	   template:
	  -------------------------------
	     |
		 |
		 |       Pod Template
		 |  --------------------------------------
		 -- metadata:
		      labels:
			    tier: frontend
			  spec:
		        containers:
				  - name: web-app
				    image: nginx:1.30
		            ports:
					- containerPort: 80
		 
		    ------------------------------------------


## ReplicaSet YAML Template:

apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-replicaset
  labels:
    app: web-frontend
spec:
  replicas: 3
  selector:
    matchLabels:
	  tier: frontend
  template:
    metadata:
	  labels:
	    tier: frontend
    spec:
	  containers:
	  - name: web-app
	    image: nginx:1.30
		ports:
		- containerPort: 80


#### ReplicaSet with SideCar Container - 

[a] Create a ConfigMap for the index.html named httpd-rs-configmap:

vim httpd-rs-configMap.yaml

apiVersion: v1
kind: ConfigMap
metadata:
  name: httpd-rs-configmap
data:
  generate-page.sh: |
    #!/bin/sh
	echo "<h1>Welcome to Souvik's Website " > /mnt/index.html
    echo "<p> Generated on: $(date)</p>" >> /mnt/index.html


kubectl apply -f httpd-rs-configMap.yaml


[b] Creating the replicaset:

apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: myapp-replicas
  labels:
    app: myapp-frontend
spec:
  replicas: 3
  selector:
    matchLabels:
      tier: frontend
  template:
    metadata:
	  labels:
	    tier: frontend
    spec:
	  initContainers:
	    - name: page-generator
		  image: alpine:latest
		  command: ["/bin/sh"]
		  args: ["/opt/script/generate-page.sh"]
		  volumeMounts:
			- name: shared-web-data
			  mountPath: /mnt
			- name: script-volume
			  mountPath: /opt/script
	  containers:
	   - name: myapp
	     image: httpd:latest
		 ports:
		 - containerPort: 80
		 volumeMounts:
		   - name: shared-web-data
		     mountPath: /usr/local/apache2/htdocs/
	  
	  volumes:
	    - name: shared-web-data
		  emptyDir: {}
		    sizelimit: 500Mi
	    - name: script-volume
		  configMap:
		    name: httpd-rs-configmap
			defaultMode: 0755
	  
