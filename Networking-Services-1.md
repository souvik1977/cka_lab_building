## [1] Kubernetes Networking Options

[a] Container-To-Container => IPC [Inter Process Communication]

[b] Pod-To-Pod => CNI Plugins [Ex: Calico] 

[c] Serivce-To-Pod => Service-Resource

[d] External-To-Service => Service-Resource + LB / Ingress / Gateway API


### [2] Network Types Mapping by managing Resource

[a] Cluster Network => Created and Managed by 'API Server'

[b] Pod Network => Created and Managed by Network Plugins

### [3] Handing Incoming Traffic

[a] Ingress Controller
	- Supports HTTP/HTTPS traffic only
	- Supports one or more Virtual Hostnames
	- Can access Services directly
	- Explicitly needs installed 'Ingress Controller' Plugins

[b] Gateway API 


### [4] Network Flow:

[a] Using LoadBalancer [LB]:

Traffic types: HTTP/HTTPS, TCP, UDP Traffic

Connection Flow: user -> DNS -> LB -> External Network -> NodePort -> Node -> Cluster-IP -> Service Object -> Pod Network -> Pod 

[b] Using Ingress:

Traffic types: HTTP/HTTPS traffic only

Connection Flow: user -> DNS -> Ingress -> Service Object -> Pod Network -> Pod 

### [5] Exposing Services using 'kubectl expose':

We can expose a deployment/ReplicaSet to the external world using 'kubectl expose'

kubectl expose deploy <deployment-name> --type=<NodePort/ClusterIP> --port=80

### [6] Service Types:

[a] ClusterIP -

    - Internal to cluster 
	- Default Service Type
	- Load Balanced between Pods
	- kind: Service
	- spec.type: ClusterIP
	- ports:
	   - targetPort: <Your Container Port Number>
	     port: <Any Port number for the service>

[b] NodePort - 

	- Exposes Services to External world
	- Users can access applications using <node-ip>:<node-port>
	- Internally routing traffic between nodes to Pods 
	- Kind: Service
	- spec.type: NodePort
	- ports:
	  - nodePort: <Any Port Number between 30000 - 32767>
	    targetPort: <Your Container Port Number>
		port: <Any Port number for the service>
		
	- Flow of Traffic:
		User -> nodePort -> port -> targetPort

[c] LoadBalancer -

	- Provided by the Cloud Provider 
	- Uses LoadBalancer DNS names to exposes application to users 
	- Kind: Service 
	- spec.type: LoadBalancer
	- ports:
	   - protocol: TCP 
	     targetPort: 80
		 port: 80
