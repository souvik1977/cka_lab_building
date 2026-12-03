### Deployments - 
Kubernetes workload object that ensures high availability, rolling updates of your application.
While ReplicationController [Can only manage the pods newly created with specific label] or 
ReplicaSet [Can manage new and existing pods created with specific label] can handle the high-availability
but it does not support rolling updates of an application.

Deployments are another layer on top of ReplicaSet which gives additional functionality to ensure minimal
application downtime.

Deployment
-------------------------|
                         |
ReplicaSet               |
----------------------|  |
                      |  |
------------|         |  |
Pod         |         |  |
            |         |  |
------------|         |  |
----------------------|  |
-------------------------|

apiVersion: apps/v1
kind: Deployment
metdata:
spec:
 template:
   metadata:
   spec:
     containers:
 replicas:
 selector:
   matchLabels:
 strategy: (optional)
	type: Recreate/RollingUpdate 
 progressDeadlineSeconds: 600
 
 
#### [Creating a Deployment YAML file]

kubectl create deployment my-frontend-app --replicas 5 --image nginx --dry-run=client -o yaml > my-frontend-app.yaml

##### [Creating a Deployment]

vim nginx-deploy.yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: frontend-deployment
spec:
  template:
    metadata:
      labels:
        app: frontend-app
    spec:
      containers:
        - name: frontend-app-ngin-cont
          image: nginx:1.30.6
          ports:
            - containerPort: 80
  replicas: 3
  selector:
    matchLabels:
      app: frontend-app

kubectl apply -f nginx-deploy.yaml

#### Generating manifests for Deployment

kubectl create deploy nginx-new --image=nginx:1.30.6 --dry-run=client -o yaml > nginx-new.yaml

#### Changin Image to rollout a new version [Imparative]

kubectl edit deploy/nginx-deploy

- scroll to the container spec section
- image: 1.30.6 -> 1.31.8

#### Get the rollout history

kubectl rollout status

#### Scaling up deployment 
kubectl scale --replicas=10 deploy/nginx-deploy

#### Roll out history:

kubectl rollout history deploy/nginx-deploy

#### Pausing a rollout:

kubectl rollout pause deploy/nginx-deploy

#### Resume a rollout:

kubectl rollout resume deploy/nginx-deploy


#### Undo a rollout

kubectl rollout undo deploy/nginx-deploy


## Update Strategy-

Deployment has two specific 'strategy - types' to control update 

[a] Recreate - existing pods will get deleted before creating new pods. Involves app outage.
[b] RollingUpdate (default) - Control updates based on
	maxUnavailable - Number that defines how many pods can be taken out during update 
	maxSurge - Number defines how many new pods can be created during update 
	

apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-1-19-deployment
  labels:
    app: nginx-1-19-frontend
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 10%
      maxSurge: 10%
  replicas: 3
  selector:
    matchLabels:
	  <label-selector>
  template:
    metadata:
	spec:


[Example of deployment strategy]

vim workloads/Deployments/nginx-deploy-rollingUpdate.yaml

### Deployment to explain deployment strategy with rollingupdate

apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-1-19-deployment
  labels:
    app: nginx-1-19-frontend
spec:
  replicas: 3
  selector:
    matchLabels:
      tier: nginx-1-19-frontend-app
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 10%
      maxSurge: 10%
  template:
    metadata:
      labels:
        tier: nginx-1-19-frontend-app
    spec:
      containers:
        - name: nginx-1-19-cont
          image: nginx:1.19
          ports:
            - containerPort: 80

[applying/creating the deployment]

kubectl apply -f workloads/Deployments/nginx-deploy-rollingUpdate.yaml

[testing - Update]
[a] Change the image:

kubectl set image deploy/nginx-1-19-deployment nginx-1-19-cont=nginx:1.30.6

[b] Check the status:

kubectl rollout status deployment nginx-1-19-deployment

[c] Check what exactly happened with the revision:

kubectl rollout history deployment nginx-1-19-deployment

kubectl rollout history deployment nginx-1-19-deployment --revision=2

#### Blue/Green Deployments
- Multiple Deployments running side by side 
	- Blue version (application with old features)
	- Green version (application with new features)
- both versions should have same number of pods
- Post testing we can route full load to Greeen version using "instant migration"
- Zero Downtime, easy Rollback

#### Canary Deployments 
- Used to test functionality of new applications 
- Small number of pods with new applications are running with new features
- Routing a small group of users to the new Deployment 


#### A/B Deployments
variation of Canary deployment. The difference of A/B Deployment with Canary is that "A/B" deals with
frontend and users are unaware that they are being treated as testers.


