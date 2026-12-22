## livenessProbe - 

Liveness Probe helps Kubernetes to understand if a Pod is healthy or not. If no liveness probe is defined, then Kubernetes would not be able to understand if Pod is healthy or not. The checks are being done by 'kubelet' at node level and no apiServer intervention is required.

defines as container's property 'livenessProbe'.

If liveness probe is failed, kubelet will try 'restarting' the Pod to fix the issue.

## startupProbe -

startupProbe helps Kubernetes to understand if Pod is ready to serve contents. Few Pod's need additional time to become ready to serve due to various reasos. startupProbe uses same probe types and parameters to give the signal to Kubelet

## redinessProbe -

readinessProbe helps Kubernetes to determine if the Pod is ready to provide service. If not, kubernetes does not redirect user traffic to the Pod using services.

## Probe Types:

There are three different probes:

- httpGet:

  - http return code 2XX and 3XX considered to be healthy

  - separate target path without authentication should be defined, separate than enduser endpoint

  - contains 'path', 'port'

- tcpSocket:
  
  - tries to open a TCP Socket connection. If success then consider that Pod to be healthy

  - contains 'port' property

- exec: Performs customized command execution on the Pod

  - contains 'command' argument to performs checks

- initialDelaySeconds: Parameter defines the number of seconds Kubernetes will wait before initiate the liveness probe. Default is 0, which might cause failure if Pod is not ready.

- periodSeconds: Parameter that defines number of seconds, kubelet will performs the checks

- failureThreshold: Parameter that defines the number of fails that should be considered to take the decision for restart the Pod. Default is 1.

## ReplicationController -

Replication Controller ensures that a desired number of Pod replicas are running on the system and in case of node failure, it ensures that replacement pods are getting created on the other healthy nodes.

- apiVersion is 'apps'

- 'rc' is an abbriviation of 'ReplicationController

- Enables Horizontal Scalling

- Replication Controller is only getting trigger when actual state and desired states are mismatching. 

- Selecting Pods based on the 'selector' field which must match with the 'labels' applied to pods. Supports only one 'label' as selector at time.

- Has three main components 'replicas', 'selector', 'template [defined the pod template]'.

- If we are changing the label of a running Pod which does not match with ReplicationController's 'selector' section, then that pod will be out of Replication Controller's scope and will be considered as standalone pod.

- It is a good idea, not to define any selector; that let's Kubernetes to automatically use the label used by the Pod's to determine which label to use as selector.

- It is possible to delete a ReplicationController without deleting the Pods managed by it by using '--cascade=false' or '--cascade=orphan' parameter.

---
apiVersion: v1
kind: ReplicationController
metadata:
  name: rc-nginx
spec:
  replicas: 3
  selector:
  template:
    metadata:
      labels:
        app: frontend-app
    spec:
      containers:
        - image: nginx
          name: frontend-app-cont
          ports:
            - containerPort: 80
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 30
            periodSeconds: 30

 


## ReplicaSet - 

Ensures that there are stable number of Pod replicas running on the kubernetes cluster. That ensures 
high availability of the application however ReplicaSet can't address application update properly.
Example if you are running with an nginx application running on v-1.30 and updating the configuration,
that change will be used to new Pods and nothing will change to existing pods.

- apiVersion is 'apps/v1'

- works in the similar way ReplicationController does

- supports extended 'selection' options than ReplicationController and provides 

  - 'matchLabels' under 'selector' that might contains multiple labels to match.

  - 'matchExpressions' allows ReplicaSet use extensive label expressions. This is a list of expressions. each list contains 'key', 'operator [In, NotIn, Exists, DoesNotExists]', 'values [list of label values]'

   Example:
    selector:
      matchExpressions:
       - key: app
         operator: In
         values:
           - frontend
       - key: env
         operator: In
         values:
          - qa
          - prod

- can supports label 'key' only instead of any 'value'

- 'rs' is an abbriviation of 'ReplicaSet'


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



## ReplicaSet with matchExpressions

- Creating one standalone pod with 'env=qa' and 'app=frontend-app' labels

- Creating another standaone pod with 'env=prod' and 'app=frontend-app' labels

- Creating ReplicaSet contains 'env' and 'app' both within template

## Creating a pod with env qa
---
apiVersion: v1
kind: Pod
metadata:
  name: frontend-qa-pod
  labels:
    env: qa
    app: frontend-app
spec:
  containers:
    - image: nginx
      name: qa-cont
      ports:
        - containerPort: 80
      livenessProbe:
        httpGet:
          path: /
          port: 80
        initialDelaySeconds: 30
        periodSeconds: 10
        failureThreshold: 1

## Creating a pod with env prod
---
apiVersion: v1
kind: Pod
metadata:
  name: frontend-prod-pod
  labels:
    env: prod
    app: frontend-app
spec:
  containers:
    - image: nginx
      name: prod-cont
      ports:
        - containerPort: 80
      livenessProbe:
        httpGet:
          path: /
          port: 80
        initialDelaySeconds: 30
        periodSeconds: 10
        failureThreshold: 1

## Creating a ReplicaSet
---
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: frontend-nginx-rs
spec:
  replicas: 3
  selector:
    matchExpressions:
      - key: env
        operator: In
        values:
          - qa
          - prod
      - key: app
        operator: In
        values:
          - frontend-app
  template:
    metadata:
      labels:
        app: frontend-app
        env: prod
    spec:
      containers:
        - image: nginx
          name: frontend-app
          ports:
            - containerPort: 80
          livenessProbe:
           httpGet:
             path: /
             port: 80
           initialDelaySeconds: 30
           periodSeconds: 10
           failureThreshold: 1



## Testing matchExpressions

#### Scenario 1 - Step 1: 
Create a ReplicaSet using below 'selector' 

selector:
    matchExpressions:
      - key: env
        operator: NotIn
        values:
          - qa
          - prod
      - key: app
        operator: In
        values:
          - frontend-app


When you will create this as per previous manifest file given, you will see that 5 Pods are running.

#### Scenario 2 - Step 2:

Now comment out above key-value pairs and add below key-value pairs under 'matchExpressions' in the manifest file

selector:
    matchExpressions:
      - key: env
        operator: Exists

Delete the ReplicaSet while keeping the Pods orphaed

kc delete rs frontend-nginx-rs --cascade=orphan

Recreate the ReplicaSet with modified manifest file

kc apply -f rs-matchExpressions-dynamic.yaml

You will now see 3 Pods are running as 'env' label is there in all pods


#### Scenario 3 - Deleting label of an existing pod

If you will delete 'env' label of an existing pod, ReplicaSet will create a new pod

kc delete pod <pod-name> env- #You can replace 'env' with any label-key followed by '-'

kc get pods # you will observ a new pod has cameup

