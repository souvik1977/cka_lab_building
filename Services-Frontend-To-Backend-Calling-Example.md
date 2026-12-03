### [a] Creating Backend Deployment and Service

vim workloads/Deployments/my-demo-backend-deploy-svc.yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: mydemo-backend-app
spec:
  replicas: 3
  template:
    metadata:
      labels:
        app: mydemo-backend-app
    spec:
      containers:
        - name: mydemo-backend-app
          image: hashicorp/http-echo
          args:
          - "-text=Hello from Backend Application"
          - "-listen=:8080"
          ports:
            - containerPort: 8080
  selector:
    matchLabels:
      app: mydemo-backend-app

# Defining the service
---
apiVersion: v1
kind: Service
metadata:
  name: mydemo-backend-svc
spec:
  type: ClusterIP
  ports:
    - name: 8080-8080
      port: 8080
      targetPort: 8080
  selector:
    app: mydemo-backend-app



kc apply -f workloads/Deployments/my-demo-backend-deploy-svc.yaml

### [b] - Testing the connection

kc run curl-test --image=curlimages/curl -i --tty --rm -- curl http://mydemo-backend-svc.default.svc.lab.example.com:8080


### [c] - Creating the ConfigMap for the frontend Service 

vim workloads/configMaps/frontend-nginx-config.yaml

apiVersion: v1
kind: ConfigMap
metadata:
  name: mydemo-backend-app-config
data:
  default.conf: |
    server {
      listen 80;
      location / {
        return 200 'Frontend application is running.\n';
        add_header Content-type text/plain;
      }

      location /api/ {
        proxy_pass http://mydemo-backend-svc:8080/;
      }
    }





### [e] Testing 

Checking Frontend: curl http://192.168.122.193:31043

Checking Backend: curl http://192.168.122.193:31043/api/

