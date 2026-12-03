https://medium.com/@muppedaanvesh/blue-green-deployment-in-kubernetes-76f9153e0805

### Create a nodePort Service Manifest file:

kubectl create service nodeport mybackend-np-svc --node-port=31860 --tcp=<port>:<targetPort> --dry-run=client -o yaml > mybackend-np-svc.yaml

### [a] Backend Deployment 

vim mybackend-app.yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-app-deployment
  labels:
    app: backend-app
	dept: DB
    env: dev
spec:
  replicas: 3
  template:
    metadata:
	  name: backend-app
	  labels:
	    app: backend-app 
	spec:
	  containers:
	  - name: backend-app-cont 
	    image: hashicorp/http-echo:latest
		args:
		- "-text=Hello from the Backend!"
		ports:
		- containerPort: 5678
  selector:
    matchLabels:
	  app: backend-app 

kubectl apply -f mybackend-app.yaml

### [b] Creating ClusterIP Service for the Backend-app

vim mybackend-svc.yaml

apiVersion: v1
kind: Service
metadata:
  name: backend-app-svc
spec:
  type: ClusterIP
  selector: 
    app: backend-app
  ports:
    - port: 5678
	  targetPort: 5678
	  protocol: TCP

kubectl apply -f mybackend-svc.yaml


### [c] Get the endpoints of the service:

kubectl get endpoints backend-app-svc
 
### [d] Testing the backend application:

curl http://<Backend_Cluster_IP>:5678


### [e] Creating Frontend Deployment

vim myfrontend-app.yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend-app-deployment
  labels:
    app: frontend-app
	dept: Web
    env: dev
spec:
  replicas: 3
  template:
    metadata:
	  name: frontend-app
	  labels:
	    app: frontend-app
	spec:
	  containers:
	  - name: frontend-app-cont 
	    image: nginx:alpine
		ports:
		- containerPort: 80
  selector:
    matchLabels:
	  app: frontend-app 


kubectl apply -f myfrontend-app.yaml

### [f] Creating the Frontend Service:

vim myfrontend-svc.yaml


apiVersion: v1
kind: Service
metadata:
  name: app: frontend-app-svc
  labels:
    env: dev
spec:
  type: NodePort
  ports:
    - nodePort: 30001
      targetPort: 80
      port: 4080
  selector:
    app: frontend-app

kubectl apply -f myfrontend-svc.yaml
