# TP4: Deploying a MERN Application with Kubernetes

Author: Amal Mselmi  
Class: 5th year, Software Engineering, Ecole Polytechnique de Sousse  
Course: DevOps 2026-27, Dr. Salah Gontara  
Date: December 2026

## 1. Objective

The goal of this lab is to deploy the MERN application from the previous labs (React client, Express API and MongoDB) on a local Kubernetes cluster. The application is described with Deployment, Service and ConfigMap objects. We then test horizontal scaling and a rolling update.

## 2. Environment

- Windows, Docker Desktop with Kubernetes enabled (kubeadm, single node, v1.34.1)
- kubectl v1.34.1
- Docker Hub account: `amalmselmi`
- Project: `tp2devops-mern-app`, with the Kubernetes files in the `k8s` folder

## 3. Architecture

| Component | Kubernetes objects | Replicas | Access |
|---|---|---|---|
| MongoDB | `mongodb-deployment`, `mongodb-service` (ClusterIP, port 27017) | 1 | Inside the cluster only |
| Server (Express) | `server-deployment`, `server-service` (NodePort 5000 to 30001) | 3, then 5 | http://localhost:30001 |
| Client (React) | `client-deployment`, `client-service` (NodePort 3000 to 30002) | 3 | http://localhost:30002 |
| Configuration | `app-configmap` | not applicable | Used by the server and the client |

The browser loads the React application from port 30002. The React code then calls the API on port 30001. The server reaches MongoDB inside the cluster with the Service name `mongodb-service`.

## 4. Steps

### 4.1 Building and pushing the images

React reads its environment variables when the application is built, so the API URL must be given at build time. The client Dockerfile was modified to accept the variable `REACT_APP_SERVER_URL` and to pass it to `REACT_APP_API_URL`, which is the variable used by the React code:

```dockerfile
ARG REACT_APP_SERVER_URL=http://localhost:30001
ENV REACT_APP_SERVER_URL=$REACT_APP_SERVER_URL
ENV REACT_APP_API_URL=$REACT_APP_SERVER_URL
```

Build and push:

```bash
cd server
docker build -t amalmselmi/mern-server:latest .
cd ../client
docker build --build-arg REACT_APP_SERVER_URL=http://localhost:30001 -t amalmselmi/mern-client:latest .
cd ..
docker push amalmselmi/mern-server:latest
docker push amalmselmi/mern-client:latest
```

Both repositories are public on Docker Hub, so the cluster can pull them without credentials.

### 4.2 ConfigMap

`app-configmap.yaml` contains the settings shared by the components:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-configmap
data:
  MONGO_URI: mongodb://mongodb-service:27017/mern-app
  REACT_APP_SERVER_URL: http://localhost:30001
  PORT: "5000"
```

The server reads `MONGO_URI` and `PORT` at startup through `envFrom`. For the client, the value in the ConfigMap has no effect at runtime because the URL is already included in the compiled JavaScript. The build argument is what matters.

### 4.3 Deployments and Services

| File | Content |
|---|---|
| `mongodb-deployment.yaml` | 1 replica of `mongo:latest`, port 27017 |
| `mongodb-service.yaml` | ClusterIP service `mongodb-service` |
| `server-deployment.yaml` | 3 replicas of `amalmselmi/mern-server:latest`, port 5000, environment from the ConfigMap |
| `server-service.yaml` | NodePort 30001 to port 5000 |
| `client-deployment.yaml` | 3 replicas of `amalmselmi/mern-client:latest`, port 3000 |
| `client-service.yaml` | NodePort 30002 to port 3000 |

The objects were applied in this order. The ConfigMap comes first because the Pods read it when they start, and MongoDB comes before the server because the server stops if it cannot connect to the database.

```bash
kubectl apply -f app-configmap.yaml
kubectl apply -f mongodb-deployment.yaml
kubectl apply -f mongodb-service.yaml
kubectl rollout status deployment/mongodb-deployment
kubectl apply -f server-deployment.yaml
kubectl apply -f server-service.yaml
kubectl apply -f client-deployment.yaml
kubectl apply -f client-service.yaml
```

### 4.4 Verification

```bash
kubectl get pods
kubectl get services
kubectl logs -l app=mern-server --prefix
curl http://localhost:30001/
curl http://localhost:30001/record
```

The 7 Pods (1 MongoDB, 3 server, 3 client) reached the Running state. The logs of the three server Pods show the message "Successfully connected to MongoDB." and "Server is running on port: 5000". The API answers "App is running" on `/` and an empty list on `/record`.

![Pods and services](screenshots/get_pods_and_services.png)

*Figure 1: Pods and Services after the deployment*

The application was then opened at http://localhost:30002. Creating, editing and deleting an employee works.

![Application working](screenshots/app_working.png)

*Figure 2: The application running on the cluster*

## 5. Scaling

The number of server replicas was increased from 3 to 5. A second terminal with `kubectl get pods -w` was used to watch the Pods.

```bash
kubectl scale deployment server-deployment --replicas=5
kubectl get deployments
kubectl get pods
```

![Scale command and deployments](screenshots/scaledeployment_getdeployment.png)

*Figure 3: Scaling the server deployment to 5 replicas*

![Watching the Pods during scaling](screenshots/scaling_watch_pods.png)

*Figure 4: Two new server Pods created during scaling*

## 6. Rolling update

A visible change was made in the client code, then a new image with the tag `v2` was built and pushed:

```bash
cd client
docker build --build-arg REACT_APP_SERVER_URL=http://localhost:30001 -t amalmselmi/mern-client:v2 .
docker push amalmselmi/mern-client:v2
```

![Building and pushing the v2 image](screenshots/rolling_update_dockerimage.png)

*Figure 5: Building and pushing the client image v2*

In `client-deployment.yaml`, the image was changed to `amalmselmi/mern-client:v2`:

![Image tag changed in the deployment file](screenshots/client_deployment_image_number_changed.png)

*Figure 6: client-deployment.yaml with the new image tag*

The change was applied while the Pods were being watched:

```bash
kubectl apply -f client-deployment.yaml
kubectl rollout status deployment/client-deployment
kubectl get deployments
kubectl get pods
```

![Watch window during the update](screenshots/updated_watch_window.png)

*Figure 7: Old Pods terminating and new Pods starting*

![New running Pods](screenshots/new_running_pods.png)

*Figure 8: The client Pods running the new version*

## 7. Observations

- The three server Pods all connect to the same MongoDB through the Service name, and the `server-service` distributes the requests between them.
- Scaling is immediate and needs no change in the application. Kubernetes only creates the two missing Pods.
- During the rolling update, the old client Pods are replaced progressively by new ones. Kubernetes does not stop all the Pods at the same time.
- The Deployment keeps the desired number of Pods, so a Pod that stops is recreated automatically.

## 8. Difficulties and solutions

| Problem | Cause | Solution |
|---|---|---|
| `docker push` failed with "tag does not exist" | The lab text uses the placeholder `dockerhub-user`, and the images had not been built yet | Used the real username `amalmselmi` and built the images before pushing |
| `kubectl` showed "current-context is not set" and could not connect | The Kubernetes cluster of Docker Desktop was still starting and downloading its images | Waited until the status became Running, then checked with `kubectl get nodes` |
| The Pods stayed in `ContainerCreating` for several minutes | The cluster had to download the images, and the MongoDB image is large | Waited and followed the progress with `kubectl get pods -w` |
| Creating an employee failed with `ERR_CONNECTION_REFUSED` on `localhost:9000` | The client Dockerfile still used the old variable with the default value, so the build argument was ignored | Changed the Dockerfile (section 4.1), rebuilt and pushed the image, then ran `kubectl rollout restart deployment/client-deployment` |

## 9. Limits of this deployment

- MongoDB has no persistent storage and no authentication. Its data is lost when the Pod is replaced.
- The client and the API are exposed with NodePort and plain HTTP, which is acceptable for a lab only.
- The `latest` tag does not identify a precise version, so a versioned tag such as `v2` is better for updates.

## 10. Cleanup

```bash
kubectl delete -f app-configmap.yaml
kubectl delete -f mongodb-deployment.yaml
kubectl delete -f mongodb-service.yaml
kubectl delete -f server-deployment.yaml
kubectl delete -f server-service.yaml
kubectl delete -f client-deployment.yaml
kubectl delete -f client-service.yaml
kubectl get all
```

After the cleanup, only the default `kubernetes` service remains.

## 11. Delivered files

- `k8s/app-configmap.yaml`
- `k8s/mongodb-deployment.yaml` and `k8s/mongodb-service.yaml`
- `k8s/server-deployment.yaml` and `k8s/server-service.yaml`
- `k8s/client-deployment.yaml` and `k8s/client-service.yaml`
- `client/Dockerfile` (modified)
- Screenshots in the `screenshots` folder
