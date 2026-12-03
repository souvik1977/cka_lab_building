## ConfigMap -
[ 
Mounts configuration files to Pod.
There are various ways to use ConfigMap to pod 

1. As Environment Variable
	spec:
	  env:
	   - name: APP_COLOR
	     valueFrom:
		   configMapRef:
		     name: app-config  #name of the config map
			 key: APP_COLOR    #key to import
			 
2. Import all keys from ConfigMap 
	spec:
	 envFrom:
	   - configMapRef:
	       name: app-config #name of the config map

3. Mount as volumeMounts
]

#### [a - Creating configMap - Imparative ways]

kubectl create config-map app-config --from-literals=APP_COLOR=blue --from-literals=APP_DEBUG=log

#### [b - creating configMap for ui_color - Declarative ways]

vim page-color-ConfigMap.yaml

apiVersion: v1
kind: ConfigMap 
metadata:
  name: nginx-color-config 
data:
  ui_color: "blue"

kubectl apply -f page-color-ConfigMap.yaml

#### [c - creating configMap for index.html - Declarative ways]

vim nginx-html-ConfigMap.yaml 


apiVersion: v1
kind: ConfigMap 
metadata:
  name: nginx-index-page-config
  labels:
    app: nginx-color-pod
data:
  index.html: |
    <!DOCTYPE html>
    <html>
    <head>
        <title>Dynamic Color App</title>
        <style>
            body {
                font-family: sans-serif;
                display: flex;
                justify-content: center;
                align-items: center;
                height: 100vh;
                margin: 0;
                transition: background-color 0.5s ease;
            }
            .card {
                background: white;
                padding: 30px;
                border-radius: 8px;
                box-shadow: 0 4px 6px rgba(0,0,0,0.1);
                text-align: center;
            }
        </style>
    </head>
    <body>
        <div class="card">
            <h1>Kubernetes ConfigMap Demo</h1>
            <p>The background color is driven by a live-updating ConfigMap file.</p>
            <p>Current Color: <strong id="color-name">Loading...</strong></p>
        </div>

        <script>
            function updateColor() {
                // Fetch the plain text color file from the mounted ConfigMap volume
                fetch('/config/ui_color')
                    .then(response => response.text())
                    .then(color => {
                        const cleanColor = color.trim();
                        document.body.style.backgroundColor = cleanColor;
                        document.getElementById('color-name').innerText = cleanColor;
                    })
                    .catch(err => console.error('Error fetching color config:', err));
            }
            
            // Poll the file every 2 seconds to catch live updates without reloading the page
            updateColor();
            setInterval(updateColor, 2000);
        </script>
    </body>
    </html>


kubectl apply -f nginx-html-ConfigMap.yaml


#### [d - Use the ConfigApp as volume mount]

vim nginx-pod-with-configMap.yaml

apiVersion: v1
kind: Pod
metadata:
  name: nginx-color-pod
spec:
 containers:
 - name: web-cont 
   image: nginx
   ports:
   - containerPort: 80
   volumeMounts:
    - name: config-volume
	  mountPath: /usr/share/nginx/html/config
	- name: index-volume
	  mountPath: /usr/share/nginx/html/index.html
	  subPath: index.html
	
 volumes:
   - name: config-volume
     configMap:
	   name: nginx-color-config
   - name: index-volume
     configMap:
	   name: nginx-index-page-config


kubectl apply -f nginx-pod-with-configMap.yaml

#### [e - crate a nodePort Service ]

[Supported values - "ClusterIP", "ExternalName", "LoadBalancer", "NodePort"]

vim nginx-color-service.yaml

apiVersion: v1
kind: Service
metadata:
  name: nginx-color-service
spec:
  type: NodePort
  selector:
    app: nginx-color-pod
  ports:
    - port: 80
	  targetPort: 80
	  nodePort: 32080


kubectl apply -f nginx-color-service.yaml



#### [f - Test the Application ]

kubectl get pods --show-labels

kubectl get endpoints nginx-color-service

[Fix the pod by adding a label if no level defined]

kubectl label pod nginx-color-pod app=nginx-color-pod

curl http://<WORKER_NODE_KVM_IP>:32080/config/ui_color

[ex: curl http://192.168.122.193:32080/config/ui_color ]

#### [g - Patch the configmap with green color ]

kubectl patch configmap nginx-color-config --type merge -p '{"data":{"ui_color": "green"}}'


#### [h - Testing the change ]

kubectl get configmap

kubectl describe configmap/nginx-color-config

curl http://192.168.122.193:32080/config/ui_color


#### Creating a configMap for DB Backend:

[step-1] - Create a configMap for the Postgre-DB

vim workloads/configMaps/devpgdb-configMap.yaml

apiVersion: v1
kind: ConfigMap
metadata:
  name: devpgdb-config
data:
  POSTGRES_DB: "orders_db"
  POSTGRES_USER: "app_user"
  POSTGRES_PASSWORD: "devpassword123"
  DB_HOST: "devpgdb-svc"
  DB_PORT: "5432"

kc apply -f workloads/configMaps/devpgdb-configMap.yaml

[step-2] - Creating postgre database Pod and Service 

vim Services/devpgdb.yaml

apiVersion: v1
kind: Pod
metadata:
  labels:
    app: devpg-db
  name: devpg-pod
spec:
  containers:
  - image: postgres:16-alpine
    name: devpg-pod
	ports:
	- containerPort: 5432
    envFrom:
	- configMapRef:
	    name: devpgdb-config
    resources: {}
  dnsPolicy: ClusterFirst
  restartPolicy: Always

---

apiVersion: v1
kind: Service
metadata:
  labels:
    app: devpgdb-svc  #should be same as specified into "devpgdb-configMap.yaml" file as DB_HOST
  name: devpgdb-svc   #should be same as specified into "devpgdb-configMap.yaml" file as DB_HOST
spec:
  ports:
  - name: 5432-5432
    port: 5432
    protocol: TCP
    targetPort: 5432
  selector:
    app: devpg-db
  type: ClusterIP



kc apply -f Services/devpgdb.yaml


[step-3] Creating the configMap to query postgreDB

vim workloads/configMaps/node-script-config.yaml


apiVersion: v1
kind: ConfigMap
metadata:
  name: node-query-script
data:
  query.js: |
    const { Client } = require('pg');

    const client = new Client({
      host: process.env.DB_HOST,
      port: process.env.DB_PORT,
      database: process.env.POSTGRES_DB,
      user: process.env.POSTGRES_USER,
      password: process.env.POSTGRES_PASSWORD,
    });

    async function runQuery() {
      try {
        await client.connect();
        console.log('Connected to PostgreSQL successfully!');

        // Create a sample table and insert a row
        await client.query(`
          CREATE TABLE IF NOT EXISTS users (
            id SERIAL PRIMARY KEY,
            name VARCHAR(50),
            role VARCHAR(50)
          );
        `);

        await client.query(`
          INSERT INTO users (name, role)
          VALUES ('Alice', 'DevOps Engineer')
          ON CONFLICT DO NOTHING;
        `);

        // Query the data and display it
        const res = await client.query('SELECT * FROM users;');
        console.table(res.rows);
      } catch (err) {
        console.error('Database query failed:', err);
      } finally {
        await client.end();
      }
    }

    runQuery();

kc apply -f workloads/configMaps/node-script-config.yaml

[step-4] Creating the nodejs application 

vim workloads/pods/nodejs-app.yaml

apiVersion: v1
kind: Pod
metadata:
  name: nodejs-backend-app
  labels:
    app: nodejs-backend-app
spec:
 containers:
   - name: nodejs-backend-app-cont 
     image: node:20-alpine
	 workingDir: /app
	 command:
	 - sh
	 - -c 
	 - |
	   npm install pg --silent &&
	   node /app/query.js &&
	   sleep 3600
	 envFrom:
	 - configMap:
	    name: devpgdb-config
     volumeMounts:
	   - name: script-volume
	     mountPath: /app/query.js
		 subPath: query.js
  volumes:
    - name: script-volume
	  configMap:
	    name: node-query-script

kc apply -f workloads/pods/nodejs-app.yaml


[Step-5] - Getting the output

kc logs -f pods/nodejs-pod

kc exec  pods/nodejs-pod -- node /app/query.js




#### Creating a ConfigMap and use that inside a Pod as ConfigMapRefKey:

- We will use a single file to create the ConfigMap and Pod. 
- Post creation we will update the ConfigMap data to check how that effects to the application
- For single stand-alone pod, we need to delete and recreate the Pod
- For Deployment, we need to perform rollout

##### [a] Using Single Pod:

vim pod-with-configMap-as-literals.yaml


---
apiVersion: v1
kind: ConfigMap
metadata:
  name: sport-config
  namespace: test-namespace
data:
  sport: cricket

---
apiVersion: v1
kind: Pod
metadata:
  name: sport-pod
  namespace: test-namespace
  labels:
    app: sport-pod
spec:
  containers:
    - name: sport-pod
      image: alpine
      ports:
        - containerPort: 80
      env:
        - name: SPORTS
          valueFrom:
            configMapKeyRef:
              name: sport-config
              key: sport
      command:
        - /bin/sh
        - -c
        - while true; do echo "$(date) Students are playing $SPORTS"; sleep 10; done;



kc apply -f pod-with-configMap-as-literals.yaml


Modify: vim pod-with-configMap-as-literals.yaml

Change: sport: from "cricket" to "football"

Delete the Pod: kubectl delete -n test-namespace pod/sport-pod

Recreate the Pod: kc apply -f pod-with-configMap-as-literals.yaml



##### [b] Creating a Deployment:

vim deployment-with-configMap-as-literals.yaml

---
apiVersion: v1
kind: ConfigMap
metadata:
  name: sport-config
  namespace: test-namespace
data:
  sport: cricket

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sport-pod
  namespace: test-namespace
  labels:
    app: sport-pod
spec:
  replicas: 3
  selector:
    matchLabels:
      app: sport-pod
  template:
    metadata:
      labels:
        app: sport-pod
    spec:
     containers:
      - name: sport-pod
        image: alpine
        ports:
        - containerPort: 80
        env:
        - name: SPORTS
          valueFrom:
            configMapKeyRef:
              name: sport-config
              key: sport
        command:
        - /bin/sh
        - -c
        - while true; do echo "$(date) Students are playing $SPORTS"; sleep 10; done;


Create the Deployment: kc apply -f deployment-with-configMap-as-literals.yaml

Check the logs of an existing pod: kc logs -n test-namespace pod/sport-pod-<string>-<string>  # it should return cricket

Change the ConfigMap: from 'cricket' to 'busketball'

Apply that change: kc apply -f deployment-with-configMap-as-literals.yaml

Rolling Restart of the Deployment: kc rollout restart -n test-namespace deployment sport-pod

Watch the rolling restart status: kc rollout status -n test-namespace deployment sport-pod --watch=true

Check the logs: kc get pods -n test-namespace && kc logs -n test-namespace pod/sport-pod-<string>-<string>  # should return busketball now 


