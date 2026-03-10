# Scalable Todo Application with Docker & Kubernetes

A complete DevOps project for a scalable Todo application using React, Node.js, MongoDB, Docker, and Kubernetes.

## Architecture

- **Frontend**: React application built with Vite, containerized using Nginx for production.
- **Backend API**: Node.js Express API connecting to MongoDB.
- **Database**: MongoDB (Standard image from Docker Hub).
- **Orchestration**: Kubernetes for managing containers, services, and horizontal scaling.

## Project Structure

```text
todo-k8s-project
├── frontend/         # React Frontend
│   ├── src/          # App logic and styles
│   ├── Dockerfile    # Multi-stage Docker build
│   └── ...
├── backend/          # Node.js Express API
│   ├── index.js      # API endpoints
│   ├── Dockerfile    # Backend Docker build
│   └── ...
├── k8s/              # Kubernetes Manifests
│   ├── mongo-deployment.yaml
│   ├── backend-deployment.yaml
│   ├── frontend-deployment.yaml
│   └── hpa.yaml      # Autoscaling config
└── README.md
```

## Windows Setup Instructions

### 1. Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (includes Docker and Kubernetes).
- Enable Kubernetes in Docker Desktop settings.
- PowerShell (Run as Administrator recommended).

### 2. Build Docker Images
Navigate to each folder and build the images:

```powershell
# Build Backend
cd backend
docker build -t <your-docker-hub-username>/todo-backend:latest .

# Build Frontend
cd ../frontend
docker build -t <your-docker-hub-username>/todo-frontend:latest .
```

### 3. Push images to Docker Hub
Log in and push your images:

```powershell
docker login
docker push <your-docker-hub-username>/todo-backend:latest
docker push <your-docker-hub-username>/todo-frontend:latest
```

> [!NOTE]
> Update the image names in `k8s/backend-deployment.yaml` and `k8s/frontend-deployment.yaml` with your Docker Hub username.

### 4. Deploy to Kubernetes
Apply the manifests in the following order:

```powershell
cd ../k8s
kubectl apply -f mongo-deployment.yaml
kubectl apply -f backend-deployment.yaml
kubectl apply -f frontend-deployment.yaml
kubectl apply -f hpa.yaml
```

### 5. Verify Deployment
Check the status of your pods and services:

```powershell
kubectl get pods
kubectl get services
kubectl get hpa
```

Access the frontend via the `frontend-service` External IP (usually `localhost:8080` on Docker Desktop).

## Autoscaling Explanation
The `hpa.yaml` defines a Horizontal Pod Autoscaler for both the frontend and backend. 
- **Target CPU Utilization**: 50%
- **Min Replicas**: 2
- **Max Replicas**: 10

Kubernetes will automatically spin up more pods if the CPU usage exceeds the threshold and scale back down when the load decreases.
