# Docker with Kubernetes (Overview)

## What is Kubernetes?

Kubernetes (K8s) is an **open-source container orchestration platform** created by Google. It automates the deployment, scaling, and management of containerized applications across multiple machines.

While Docker runs and manages individual containers, Kubernetes manages **hundreds or thousands of containers** across a **cluster of machines**.

---

## Docker vs Kubernetes

| Feature | Docker (Compose/Swarm) | Kubernetes |
|---------|----------------------|------------|
| **Scope** | Single machine or small cluster | Large clusters (thousands of nodes) |
| **Complexity** | Simple | Complex (steep learning curve) |
| **Setup** | Built into Docker | Separate installation |
| **Auto-scaling** | Manual (docker service scale) | Automatic (based on CPU/memory) |
| **Self-healing** | Basic (restart policies) | Advanced (rescheduling, health checks) |
| **Load balancing** | Basic | Advanced (Ingress, Services) |
| **Configuration** | docker-compose.yml | YAML manifests (Deployments, Services, etc.) |
| **Community** | Moderate | Very large ecosystem |
| **Best for** | Small-medium projects | Enterprise, microservices at scale |

---

## How Docker Fits into Kubernetes

Kubernetes doesn't replace Docker — it **uses containers** (built with Docker or other tools).

```
                    Your Workflow
                        │
    ┌───────────────────┼───────────────────┐
    │                   │                   │
    ▼                   ▼                   ▼
Build Image        Push to Registry     Deploy to K8s
(Docker)           (Docker Hub/ECR)     (Kubernetes)
                                             │
                                    ┌────────┼────────┐
                                    │        │        │
                                    ▼        ▼        ▼
                                  Node 1   Node 2   Node 3
                                  (containers running)
```

1. **Docker** builds and packages your app into an image.
2. **Registry** stores the image.
3. **Kubernetes** pulls the image and runs containers across your cluster.

---

## Kubernetes Architecture

```
┌─────────────────────── Kubernetes Cluster ────────────────────────┐
│                                                                    │
│  ┌──────────────── Control Plane (Master) ───────────────┐        │
│  │  API Server │ Scheduler │ Controller Manager │ etcd   │        │
│  └───────────────────────────────────────────────────────┘        │
│                           │                                       │
│          ┌────────────────┼────────────────┐                      │
│          ▼                ▼                ▼                       │
│  ┌──── Node 1 ────┐ ┌── Node 2 ────┐ ┌── Node 3 ────┐           │
│  │ ┌───┐ ┌───┐    │ │ ┌───┐ ┌───┐  │ │ ┌───┐        │           │
│  │ │Pod│ │Pod│    │ │ │Pod│ │Pod│  │ │ │Pod│        │           │
│  │ └───┘ └───┘    │ │ └───┘ └───┘  │ │ └───┘        │           │
│  │ kubelet        │ │ kubelet      │ │ kubelet      │           │
│  └────────────────┘ └─────────────┘ └──────────────┘           │
└────────────────────────────────────────────────────────────────────┘
```

### Key Components

| Component | What It Does |
|-----------|-------------|
| **API Server** | Entry point for all commands (kubectl talks to this) |
| **Scheduler** | Decides which node to run new containers on |
| **Controller Manager** | Ensures desired state matches actual state |
| **etcd** | Database that stores all cluster data |
| **kubelet** | Agent on each node, manages containers |
| **Pod** | Smallest unit — one or more containers running together |

---

## Core Kubernetes Concepts

### Pod
The smallest deployable unit. Usually contains one container, but can have multiple tightly-coupled containers.

```yaml
# pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-app
spec:
  containers:
    - name: web
      image: nginx:1.25
      ports:
        - containerPort: 80
```

### Deployment
Manages a set of identical Pods. Handles rolling updates and scaling.

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: web
          image: myapp:1.0
          ports:
            - containerPort: 3000
          resources:
            limits:
              memory: "512Mi"
              cpu: "500m"
```

### Service
Provides a stable network endpoint for accessing Pods. Pods come and go — Services give them a permanent address.

```yaml
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 3000
  type: LoadBalancer
```

### Namespace
Virtual cluster inside a real cluster. Used to organize resources.

```bash
kubectl create namespace staging
kubectl create namespace production
```

---

## Docker Compose vs Kubernetes YAML

### Docker Compose

```yaml
services:
  web:
    image: myapp:1.0
    ports:
      - "8080:3000"
    environment:
      - NODE_ENV=production
    deploy:
      replicas: 3
```

### Kubernetes (Equivalent)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: web
          image: myapp:1.0
          ports:
            - containerPort: 3000
          env:
            - name: NODE_ENV
              value: "production"
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: NodePort
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 3000
      nodePort: 30080
```

---

## Basic kubectl Commands

```bash
# Apply configuration
kubectl apply -f deployment.yaml

# Get resources
kubectl get pods
kubectl get services
kubectl get deployments

# Describe a resource (detailed info)
kubectl describe pod my-app-xyz

# View logs
kubectl logs my-app-xyz
kubectl logs -f my-app-xyz    # Follow logs

# Execute into a pod
kubectl exec -it my-app-xyz -- bash

# Scale a deployment
kubectl scale deployment web --replicas=5

# Update image (rolling update)
kubectl set image deployment/web web=myapp:2.0

# Rollback
kubectl rollout undo deployment/web

# Delete resources
kubectl delete -f deployment.yaml
kubectl delete pod my-app-xyz
```

---

## When to Use What

### Use Docker Compose When:
- Small to medium projects
- Single-server deployments
- Development and testing environments
- Small team with limited K8s expertise
- You need something simple and fast

### Use Docker Swarm When:
- You need multi-node orchestration but want simplicity
- Small to medium production workloads
- You're already comfortable with Docker CLI
- You don't need Kubernetes-level features

### Use Kubernetes When:
- Large-scale production applications
- Complex microservices architecture
- You need auto-scaling based on metrics
- You need advanced networking and service mesh
- Your team has Kubernetes expertise
- Using managed K8s (EKS, GKE, AKS)

---

## Local Kubernetes for Learning

You don't need a cloud cluster to learn Kubernetes.

### Docker Desktop

Docker Desktop includes a single-node Kubernetes cluster:
1. Open Docker Desktop → Settings → Kubernetes
2. Check "Enable Kubernetes"
3. Click "Apply & Restart"

### Minikube

```bash
# Install
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube

# Start
minikube start

# Open dashboard
minikube dashboard
```

### Kind (Kubernetes in Docker)

```bash
# Install
go install sigs.k8s.io/kind@latest

# Create cluster
kind create cluster

# Delete cluster
kind delete cluster
```

---

## Summary

| Docker Tool | Kubernetes Equivalent |
|------------|----------------------|
| `docker run` | Pod / Deployment |
| `docker compose up` | `kubectl apply` |
| Container | Pod |
| docker-compose.yml | Kubernetes YAML manifests |
| `docker service` (Swarm) | Deployment + Service |
| Docker volumes | PersistentVolume + PersistentVolumeClaim |
| Docker networks | Services + Ingress |
| Docker secrets | Kubernetes Secrets |

---

**Next:** [Monitoring & Observability →](23-monitoring.md)
