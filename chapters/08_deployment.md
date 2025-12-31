# Chapter 8: Deployment - Running Microservices in Production

## Introduction

Building microservices is one thing. Running them reliably in production is another challenge entirely.

Consider these questions:
- How do you deploy 50 microservices to production?
- What happens when a server dies?
- How do you scale from 3 to 300 instances?
- How do you roll back quickly when something breaks?
- How do you manage secrets and configuration?

This chapter explores:
- **Containers**: Packaging applications with Docker
- **Orchestration**: Managing containers at scale with Kubernetes
- **Deployment Strategies**: Blue-green, canary, rolling updates
- **Configuration Management**: Handling secrets and environment config
- **Infrastructure as Code**: Reproducible infrastructure
- **Serverless**: Functions-as-a-Service (FaaS)

By the end, you'll understand how to deploy and operate microservices reliably at scale.

## Containers: Packaging Microservices

### What Are Containers?

Containers package an application with all its dependencies into a single, portable unit that runs consistently anywhere.

```
Traditional Deployment:
┌─────────────────────────────────────┐
│         Physical Server             │
├─────────────────────────────────────┤
│         Operating System            │
├───────────┬───────────┬─────────────┤
│   App A   │   App B   │    App C    │
│  Python   │   Node.js │    Java     │
│  v3.8     │   v16     │    v11      │
└───────────┴───────────┴─────────────┘

Problems:
• Dependency conflicts (Python 3.8 vs 3.9)
• "Works on my machine" syndrome
• Hard to isolate applications
• Slow to provision


Container Deployment:
┌─────────────────────────────────────────┐
│         Physical Server or VM           │
├─────────────────────────────────────────┤
│         Operating System                │
├─────────────────────────────────────────┤
│      Container Runtime (Docker)         │
├────────────┬────────────┬───────────────┤
│ Container A│ Container B│  Container C  │
│ ┌────────┐ │ ┌────────┐ │  ┌────────┐  │
│ │ App A  │ │ │ App B  │ │  │ App C  │  │
│ │Python  │ │ │Node.js │ │  │  Java  │  │
│ │  3.8   │ │ │  v16   │ │  │   11   │  │
│ │+deps   │ │ │ +deps  │ │  │ +deps  │  │
│ └────────┘ │ └────────┘ │  └────────┘  │
└────────────┴────────────┴───────────────┘

Benefits:
✓ Isolated environments
✓ Consistent across dev/staging/prod
✓ Lightweight (share OS kernel)
✓ Fast startup (seconds)
✓ Portable
```

### Docker Basics

**Dockerfile** defines how to build a container image:

```dockerfile
# Dockerfile for Python Flask microservice

# Base image: Official Python runtime
FROM python:3.11-slim

# Set working directory
WORKDIR /app

# Install system dependencies
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Copy requirements first (better caching)
COPY requirements.txt .

# Install Python dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Create non-root user for security
RUN useradd -m -u 1000 appuser && \
    chown -R appuser:appuser /app
USER appuser

# Expose port
EXPOSE 8000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s \
  CMD curl -f http://localhost:8000/health || exit 1

# Command to run the application
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "4", "app:create_app()"]
```

**Build and Run:**

```bash
# Build image
docker build -t user-service:1.0.0 .

# Run container
docker run -d \
  --name user-service \
  -p 8000:8000 \
  -e DATABASE_URL=postgres://db:5432/users \
  -e LOG_LEVEL=info \
  user-service:1.0.0

# View logs
docker logs user-service

# Execute command in container
docker exec -it user-service /bin/bash

# Stop and remove
docker stop user-service
docker rm user-service
```

### Container Best Practices

**1. Use Small Base Images**

```dockerfile
# Bad: Large base image (1.2 GB)
FROM python:3.11

# Better: Slim variant (200 MB)
FROM python:3.11-slim

# Best: Alpine (50 MB) - but watch for compatibility issues
FROM python:3.11-alpine
```

**2. Multi-Stage Builds** (from Chapter 7)

```dockerfile
# Build stage (large, with build tools)
FROM python:3.11 AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --user -r requirements.txt

# Production stage (small, runtime only)
FROM python:3.11-slim
WORKDIR /app
COPY --from=builder /root/.local /root/.local
COPY . .
ENV PATH=/root/.local/bin:$PATH
CMD ["python", "app.py"]
```

**3. Layer Caching**

```dockerfile
# Order matters for caching!

# COPY changes frequently → Put last
# Dependencies change rarely → Put first

# Good order:
COPY requirements.txt .      # Changes rarely
RUN pip install -r requirements.txt
COPY . .                      # Changes often

# Bad order:
COPY . .                      # Changes often
COPY requirements.txt .
RUN pip install -r requirements.txt

# Changing source code invalidates pip install cache!
```

**4. Don't Run as Root**

```dockerfile
# Create non-root user
RUN addgroup --gid 1000 appgroup && \
    adduser --uid 1000 --gid 1000 --disabled-password appuser

# Switch to non-root user
USER appuser

# Now container runs with limited permissions
```

**5. Use .dockerignore**

```
# .dockerignore (like .gitignore for Docker)
node_modules/
*.log
.git/
.env
coverage/
dist/
*.md
__pycache__/
```

### Docker Compose: Multi-Container Development

Run multiple services together:

```yaml
# docker-compose.yml
version: '3.8'

services:
  user-service:
    build: ./user-service
    ports:
      - "8001:8000"
    environment:
      - DATABASE_URL=postgres://postgres:password@db:5432/users
      - REDIS_URL=redis://redis:6379
    depends_on:
      - db
      - redis
    networks:
      - microservices

  product-service:
    build: ./product-service
    ports:
      - "8002:8000"
    environment:
      - DATABASE_URL=postgres://postgres:password@db:5432/products
    depends_on:
      - db
    networks:
      - microservices

  db:
    image: postgres:15-alpine
    environment:
      - POSTGRES_PASSWORD=password
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - microservices

  redis:
    image: redis:7-alpine
    networks:
      - microservices

networks:
  microservices:
    driver: bridge

volumes:
  postgres-data:
```

```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f user-service

# Stop all services
docker-compose down

# Rebuild and restart
docker-compose up -d --build
```

## Kubernetes: Container Orchestration

**Kubernetes (K8s)** automates deployment, scaling, and management of containerized applications.

### Why Kubernetes?

```
Without Orchestration (Manual):
┌────────────────────────────────────┐
│  Server 1                          │
│  • user-service (3 containers)     │
│  • product-service (2 containers)  │
└────────────────────────────────────┘

Problems:
• What if server dies? Services go down!
• What if more traffic? Manual scaling!
• Updates? Manually update each container!
• Configuration? Manually configure each!


With Kubernetes (Automated):
┌────────────────────────────────────┐
│  Kubernetes Cluster                │
│  ┌──────────────────────────────┐  │
│  │ Control Plane (Brain)        │  │
│  │ • Scheduler                  │  │
│  │ • API Server                 │  │
│  │ • Controller Manager         │  │
│  └──────────────────────────────┘  │
│  ┌──────┐ ┌──────┐ ┌──────┐       │
│  │Node 1│ │Node 2│ │Node 3│       │
│  │ [C1] │ │ [C2] │ │ [C3] │       │
│  │ [C2] │ │ [C3] │ │ [C1] │       │
│  └──────┘ └──────┘ └──────┘       │
└────────────────────────────────────┘

Kubernetes handles:
✓ Automatic scheduling
✓ Self-healing (restarts failed containers)
✓ Horizontal scaling
✓ Rolling updates
✓ Service discovery
✓ Load balancing
✓ Secret management
```

### Kubernetes Architecture

```
┌─────────────────────────────────────────────────┐
│          Kubernetes Cluster                     │
│                                                 │
│  ┌───────────────────────────────────────────┐ │
│  │         Control Plane (Master)            │ │
│  │  ┌──────────────┐  ┌─────────────────┐   │ │
│  │  │  API Server  │  │  Scheduler      │   │ │
│  │  │ (Entry point)│  │ (Assigns pods)  │   │ │
│  │  └──────────────┘  └─────────────────┘   │ │
│  │  ┌──────────────┐  ┌─────────────────┐   │ │
│  │  │   etcd       │  │ Controller Mgr  │   │ │
│  │  │(Config store)│  │(Maintains state)│   │ │
│  │  └──────────────┘  └─────────────────┘   │ │
│  └───────────────────────────────────────────┘ │
│                                                 │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────┐│
│  │   Node 1    │  │   Node 2    │  │  Node 3 ││
│  │ ┌─────────┐ │  │ ┌─────────┐ │  │┌───────┐││
│  │ │  Pod    │ │  │ │  Pod    │ │  ││  Pod  │││
│  │ │[userSvc]│ │  │ │[prodSvc]│ │  ││[ordSvc│││
│  │ └─────────┘ │  │ └─────────┘ │  │└───────┘││
│  │ ┌─────────┐ │  │ ┌─────────┐ │  │┌───────┐││
│  │ │  Pod    │ │  │ │  Pod    │ │  ││  Pod  │││
│  │ │[prodSvc]│ │  │ │[ordSvc] │ │  ││[paymt]│││
│  │ └─────────┘ │  │ └─────────┘ │  │└───────┘││
│  │             │  │             │  │         ││
│  │  kubelet    │  │  kubelet    │  │ kubelet ││
│  │  kube-proxy │  │  kube-proxy │  │k-proxy ││
│  └─────────────┘  └─────────────┘  └─────────┘│
└─────────────────────────────────────────────────┘

Components:
• Control Plane: Makes decisions about cluster
• Nodes: Worker machines (VMs or physical)
• Pods: Smallest deployable units (1+ containers)
• kubelet: Agent on each node
• kube-proxy: Network proxy on each node
```

### Key Kubernetes Concepts

**1. Pod**: Smallest deployable unit

```yaml
# pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: user-service-pod
  labels:
    app: user-service
spec:
  containers:
  - name: user-service
    image: mycompany/user-service:1.0.0
    ports:
    - containerPort: 8000
    env:
    - name: DATABASE_URL
      value: "postgres://db:5432/users"
    resources:
      requests:
        memory: "128Mi"
        cpu: "100m"
      limits:
        memory: "256Mi"
        cpu: "200m"
```

**2. Deployment**: Manages replicated pods

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service
  labels:
    app: user-service
spec:
  replicas: 3  # Run 3 instances
  selector:
    matchLabels:
      app: user-service
  template:  # Pod template
    metadata:
      labels:
        app: user-service
    spec:
      containers:
      - name: user-service
        image: mycompany/user-service:1.0.0
        ports:
        - containerPort: 8000
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: url
        livenessProbe:  # Health check
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 10
          periodSeconds: 5
        readinessProbe:  # Ready to serve traffic?
          httpGet:
            path: /ready
            port: 8000
          initialDelaySeconds: 5
          periodSeconds: 3
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "200m"
```

```bash
# Apply deployment
kubectl apply -f deployment.yaml

# View deployments
kubectl get deployments

# View pods
kubectl get pods

# Scale deployment
kubectl scale deployment user-service --replicas=5

# View logs
kubectl logs -f deployment/user-service

# Delete deployment
kubectl delete deployment user-service
```

**3. Service**: Exposes pods to network

```yaml
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: user-service
spec:
  selector:
    app: user-service  # Select pods with this label
  ports:
  - protocol: TCP
    port: 80        # Service port
    targetPort: 8000  # Container port
  type: ClusterIP  # Internal to cluster


# Load balancing:
┌──────────────────┐
│  user-service    │ (Service)
│  (Load Balancer) │
└────────┬─────────┘
         │
    ┌────┴────┬────────┐
    │         │        │
┌───▼────┐ ┌──▼─────┐ ┌▼────────┐
│ Pod 1  │ │ Pod 2  │ │  Pod 3  │
└────────┘ └────────┘ └─────────┘

Requests to service are load-balanced across pods
```

**Service Types:**

```yaml
# ClusterIP (default): Internal only
type: ClusterIP

# NodePort: Exposes on each node's IP
type: NodePort
nodePort: 30080  # Accessible at <NodeIP>:30080

# LoadBalancer: Cloud provider load balancer
type: LoadBalancer
# AWS creates ELB, GCP creates Cloud Load Balancer

# ExternalName: DNS CNAME redirect
type: ExternalName
externalName: api.external-service.com
```

**4. ConfigMap & Secret**: Configuration management

```yaml
# configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  log_level: "info"
  max_connections: "100"
  feature_flags: |
    {
      "new_ui": true,
      "beta_feature": false
    }

---
# secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
type: Opaque
data:
  # Base64 encoded values
  url: cG9zdGdyZXM6Ly91c2VyOnBhc3N3b3JkQGRiOjU0MzIvdXNlcnM=
  password: c2VjcmV0cGFzc3dvcmQ=
```

```yaml
# Use in deployment
spec:
  containers:
  - name: user-service
    image: mycompany/user-service:1.0.0
    env:
    # From ConfigMap
    - name: LOG_LEVEL
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: log_level
    # From Secret
    - name: DATABASE_URL
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: url
    # Mount entire ConfigMap as volume
    volumeMounts:
    - name: config-volume
      mountPath: /etc/config
  volumes:
  - name: config-volume
    configMap:
      name: app-config
```

**5. Ingress**: HTTP/HTTPS routing

```yaml
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
  - host: api.mycompany.com
    http:
      paths:
      - path: /users
        pathType: Prefix
        backend:
          service:
            name: user-service
            port:
              number: 80
      - path: /products
        pathType: Prefix
        backend:
          service:
            name: product-service
            port:
              number: 80
      - path: /orders
        pathType: Prefix
        backend:
          service:
            name: order-service
            port:
              number: 80

# Routes traffic based on URL path:
# api.mycompany.com/users     → user-service
# api.mycompany.com/products  → product-service
# api.mycompany.com/orders    → order-service
```

```
Traffic Flow:
┌──────────────┐
│   Internet   │
└──────┬───────┘
       │
       ↓
┌──────────────┐
│   Ingress    │
│ (nginx/etc)  │
└──────┬───────┘
       │
   ┌───┴────┬──────────┬───────────┐
   │        │          │           │
┌──▼──┐ ┌──▼───┐ ┌────▼────┐ ┌───▼─────┐
│User │ │Product│ │ Order  │ │Payment │
│ Svc │ │  Svc │ │  Svc   │ │  Svc   │
└─────┘ └──────┘ └─────────┘ └────────┘
```

### Complete Microservice Deployment Example

```yaml
# user-service-complete.yaml

# Deployment
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service
  namespace: production
  labels:
    app: user-service
    version: v1.2.0
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: user-service
  template:
    metadata:
      labels:
        app: user-service
        version: v1.2.0
    spec:
      containers:
      - name: user-service
        image: mycompany/user-service:a3f8c92
        ports:
        - containerPort: 8000
          name: http
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: user-db-credentials
              key: url
        - name: LOG_LEVEL
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: log_level
        - name: ENVIRONMENT
          value: "production"
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
          timeoutSeconds: 5
          failureThreshold: 3
        readinessProbe:
          httpGet:
            path: /ready
            port: 8000
          initialDelaySeconds: 10
          periodSeconds: 5
          timeoutSeconds: 3
          failureThreshold: 2
      affinity:
        podAntiAffinity:  # Don't schedule multiple pods on same node
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchExpressions:
                - key: app
                  operator: In
                  values:
                  - user-service
              topologyKey: kubernetes.io/hostname

# Service
---
apiVersion: v1
kind: Service
metadata:
  name: user-service
  namespace: production
spec:
  selector:
    app: user-service
  ports:
  - protocol: TCP
    port: 80
    targetPort: 8000
  type: ClusterIP

# Horizontal Pod Autoscaler
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: user-service-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: user-service
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

```bash
# Deploy everything
kubectl apply -f user-service-complete.yaml

# Watch rollout
kubectl rollout status deployment/user-service -n production

# View running pods
kubectl get pods -n production -l app=user-service

# View autoscaler
kubectl get hpa -n production

# Test service
kubectl port-forward svc/user-service 8080:80 -n production
curl http://localhost:8080/health
```

## Deployment Strategies

### 1. Rolling Update (Default)

Gradually replace old pods with new ones.

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1        # How many extra pods during update
      maxUnavailable: 0  # How many can be unavailable
```

```
Rolling Update Process:
Start: 3 pods running v1
┌──────┐ ┌──────┐ ┌──────┐
│ v1   │ │ v1   │ │ v1   │
└──────┘ └──────┘ └──────┘

Step 1: Create 1 new pod (maxSurge=1)
┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐
│ v1   │ │ v1   │ │ v1   │ │ v2   │ ← New
└──────┘ └──────┘ └──────┘ └──────┘

Step 2: Wait for v2 to be ready, then terminate 1 v1 pod
┌──────┐ ┌──────┐ ┌──────┐
│ v1   │ │ v1   │ │ v2   │
└──────┘ └──────┘ └──────┘

Step 3: Create another v2 pod
┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐
│ v1   │ │ v1   │ │ v2   │ │ v2   │
└──────┘ └──────┘ └──────┘ └──────┘

Step 4: Terminate v1 pod
┌──────┐ ┌──────┐ ┌──────┐
│ v1   │ │ v2   │ │ v2   │
└──────┘ └──────┘ └──────┘

Step 5: Create final v2 pod
┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐
│ v1   │ │ v2   │ │ v2   │ │ v2   │
└──────┘ └──────┘ └──────┘ └──────┘

Step 6: Terminate last v1 pod
┌──────┐ ┌──────┐ ┌──────┐
│ v2   │ │ v2   │ │ v2   │
└──────┘ └──────┘ └──────┘
Done!

Benefits:
✓ No downtime
✓ Gradual transition
✓ Can roll back mid-update

Drawbacks:
✗ Both versions run simultaneously
✗ Can complicate database migrations
```

### 2. Blue-Green Deployment

Run two environments: Blue (current) and Green (new). Switch traffic instantly.

```
Blue-Green Process:

Initial State (Blue is live):
┌─────────────────┐
│  Load Balancer  │
└────────┬────────┘
         │ 100% traffic
         ↓
┌────────────────────┐
│ Blue (v1)          │
│ ┌──┐ ┌──┐ ┌──┐   │
│ │v1│ │v1│ │v1│   │
│ └──┘ └──┘ └──┘   │
└────────────────────┘

Deploy Green (v2):
┌─────────────────┐
│  Load Balancer  │
└────────┬────────┘
         │ 100% traffic
         ↓
┌────────────────────┐       ┌────────────────────┐
│ Blue (v1)          │       │ Green (v2)         │
│ ┌──┐ ┌──┐ ┌──┐   │       │ ┌──┐ ┌──┐ ┌──┐   │
│ │v1│ │v1│ │v1│   │       │ │v2│ │v2│ │v2│   │
│ └──┘ └──┘ └──┘   │       │ └──┘ └──┘ └──┘   │
└────────────────────┘       └────────────────────┘
                               (Not receiving traffic)

Test Green:
• Smoke tests
• Integration tests
• Manual verification

Switch Traffic (Instant):
┌─────────────────┐
│  Load Balancer  │
└────────┬────────┘
         │ 100% traffic
         ↓
┌────────────────────┐       ┌────────────────────┐
│ Blue (v1)          │       │ Green (v2)         │
│ ┌──┐ ┌──┐ ┌──┐   │       │ ┌──┐ ┌──┐ ┌──┐   │
│ │v1│ │v1│ │v1│   │       │ │v2│ │v2│ │v2│   │
│ └──┘ └──┘ └──┘   │       │ └──┘ └──┘ └──┘   │
└────────────────────┘       └────────────────────┘
  (Idle, ready for rollback)

Rollback (if needed):
Just switch traffic back to Blue!
```

**Kubernetes Implementation:**

```yaml
# Blue deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service-blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: user-service
      version: blue
  template:
    metadata:
      labels:
        app: user-service
        version: blue
    spec:
      containers:
      - name: user-service
        image: mycompany/user-service:v1.0.0

---
# Green deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service-green
spec:
  replicas: 3
  selector:
    matchLabels:
      app: user-service
      version: green
  template:
    metadata:
      labels:
        app: user-service
        version: green
    spec:
      containers:
      - name: user-service
        image: mycompany/user-service:v2.0.0

---
# Service (points to active version)
apiVersion: v1
kind: Service
metadata:
  name: user-service
spec:
  selector:
    app: user-service
    version: blue  # Change to 'green' to switch traffic
  ports:
  - port: 80
    targetPort: 8000
```

```bash
# Switch to green
kubectl patch service user-service -p '{"spec":{"selector":{"version":"green"}}}'

# Rollback to blue
kubectl patch service user-service -p '{"spec":{"selector":{"version":"blue"}}}'
```

**Benefits:**
```
✓ Instant switchover
✓ Easy rollback
✓ Test in production environment
✓ Zero downtime
```

**Drawbacks:**
```
✗ Requires double resources (2x capacity)
✗ Database migrations complex
✗ Managing two environments
```

### 3. Canary Deployment

Release to small subset of users first.

```
Canary Process:

Step 1: Majority stable, small canary
┌─────────────────┐
│  Load Balancer  │
└────┬────────┬───┘
     │ 95%    │ 5%
     ↓        ↓
┌─────────┐  ┌────────┐
│ Stable  │  │ Canary │
│  (v1)   │  │  (v2)  │
│ 9 pods  │  │ 1 pod  │
└─────────┘  └────────┘

Monitor canary:
• Error rate
• Latency
• Business metrics

Step 2: If metrics good, increase canary
┌─────────────────┐
│  Load Balancer  │
└────┬────────┬───┘
     │ 80%    │ 20%
     ↓        ↓
┌─────────┐  ┌────────┐
│ Stable  │  │ Canary │
│  (v1)   │  │  (v2)  │
│ 8 pods  │  │ 2 pods │
└─────────┘  └────────┘

Step 3: Gradually increase until 100%
┌─────────────────┐
│  Load Balancer  │
└────────┬────────┘
         │ 100%
         ↓
    ┌────────┐
    │Canary  │
    │ (v2)   │
    │10 pods │
    └────────┘
```

**Kubernetes Implementation with Flagger:**

```yaml
# Install Flagger (progressive delivery tool)
# kubectl apply -k github.com/fluxcd/flagger//kustomize/linkerd

# Canary resource
apiVersion: flagger.app/v1beta1
kind: Canary
metadata:
  name: user-service
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: user-service
  service:
    port: 80
  analysis:
    interval: 1m
    threshold: 5  # Number of failed checks before rollback
    maxWeight: 50  # Max percentage of canary traffic
    stepWeight: 10  # Increase traffic by 10% each step
    metrics:
    - name: request-success-rate
      thresholdRange:
        min: 99  # 99% success rate required
      interval: 1m
    - name: request-duration
      thresholdRange:
        max: 500  # Max 500ms latency
      interval: 1m
    webhooks:
    - name: load-test
      url: http://flagger-loadtester/
      timeout: 5s
      metadata:
        cmd: "hey -z 1m -q 10 -c 2 http://user-service/"
```

**Canary Deployment Script:**

```go
// Manual canary deployment script
package main

import (
	"encoding/json"
	"fmt"
	"net/http"
	"time"
)

type Metrics struct {
	ErrorRate   float64 `json:"error_rate"`
	P95Latency  float64 `json:"p95_latency"`
}

func canaryDeploy(stableURL, canaryURL string, steps int) bool {
	// Gradually shift traffic from stable to canary
	for step := 1; step <= steps; step++ {
		canaryPercentage := step * 10
		stablePercentage := 100 - canaryPercentage
		
		fmt.Printf("Step %d: %d%% stable, %d%% canary\n", 
			step, stablePercentage, canaryPercentage)
		
		// Update load balancer weights
		updateTrafficSplit(stablePercentage, canaryPercentage)
		
		// Monitor for 2 minutes
		time.Sleep(2 * time.Minute)
		
		// Check metrics
		metrics, err := getMetrics(canaryURL)
		if err != nil {
			fmt.Printf("⚠️  Error fetching metrics: %v\n", err)
			updateTrafficSplit(100, 0)
			return false
		}
		
		if metrics.ErrorRate > 0.01 { // > 1% error rate
			fmt.Println("⚠️  High error rate detected! Rolling back...")
			updateTrafficSplit(100, 0)
			return false
		}
		
		if metrics.P95Latency > 500 { // > 500ms latency
			fmt.Println("⚠️  High latency detected! Rolling back...")
			updateTrafficSplit(100, 0)
			return false
		}
		
		fmt.Println("✓ Metrics healthy")
	}
	
	fmt.Println("🚀 Canary deployment successful!")
	return true
}

func getMetrics(url string) (*Metrics, error) {
	// Fetch metrics from monitoring system
	resp, err := http.Get(url + "/metrics")
	if err != nil {
		return nil, err
	}
	defer resp.Body.Close()
	
	var metrics Metrics
	if err := json.NewDecoder(resp.Body).Decode(&metrics); err != nil {
		return nil, err
	}
	
	return &metrics, nil
}

func updateTrafficSplit(stablePercent, canaryPercent int) {
	// Implementation to update load balancer weights
	// This would call your load balancer API
	fmt.Printf("Updating traffic split: %d%% stable, %d%% canary\n", 
		stablePercent, canaryPercent)
}
```

**Benefits:**
```
✓ Minimize blast radius (affects few users)
✓ Early detection of issues
✓ Gradual rollout
✓ Easy rollback
```

**Drawbacks:**
```
✗ Requires sophisticated monitoring
✗ Longer deployment time
✗ Need traffic management (service mesh helpful)
```

### 4. Feature Flags

Deploy code but control feature activation.

```go
// Feature flag implementation
package main

import (
	"net/http"
	
	"github.com/gorilla/mux"
)

type FeatureFlags struct {
	// Feature flag store (could be database, Redis, etc.)
}

func (ff *FeatureFlags) IsEnabled(featureName string, userID int) bool {
	// Check if feature is enabled for this user
	// Implementation would check your feature flag service
	return false // placeholder
}

func listUsersHandler(w http.ResponseWriter, r *http.Request) {
	ff := &FeatureFlags{}
	currentUserID := getUserIDFromContext(r)
	
	if ff.IsEnabled("new_user_list_ui", currentUserID) {
		// New implementation
		renderNewUserList(w, r)
	} else {
		// Old implementation
		renderOldUserList(w, r)
	}
}

func main() {
	r := mux.NewRouter()
	r.HandleFunc("/users", listUsersHandler).Methods("GET")
	http.ListenAndServe(":8000", r)
}

func getUserIDFromContext(r *http.Request) int {
	// Extract user ID from request context
	return 0 // placeholder
}

func renderNewUserList(w http.ResponseWriter, r *http.Request) {
	// New UI implementation
}

func renderOldUserList(w http.ResponseWriter, r *http.Request) {
	// Old UI implementation
}
```

```
Deployment with Feature Flags:

Week 1: Deploy v2 with flag OFF for everyone
┌──────────────────┐
│  All Users       │ → Flag: OFF → Old Feature (v1 code)
└──────────────────┘

Week 2: Enable for internal users
┌──────────────────┐
│ Internal Users   │ → Flag: ON  → New Feature (v2 code)
├──────────────────┤
│ External Users   │ → Flag: OFF → Old Feature (v1 code)
└──────────────────┘

Week 3: Enable for 10% of external users
┌──────────────────┐
│ Internal Users   │ → Flag: ON  → New Feature
├──────────────────┤
│ 10% External     │ → Flag: ON  → New Feature
├──────────────────┤
│ 90% External     │ → Flag: OFF → Old Feature
└──────────────────┘

Week 4: Enable for everyone
┌──────────────────┐
│  All Users       │ → Flag: ON  → New Feature
└──────────────────┘

Week 5: Remove flag (cleanup)
┌──────────────────┐
│  All Users       │ → New Feature (flag removed)
└──────────────────┘
```

**Benefits:**
```
✓ Decouple deployment from release
✓ Test in production
✓ Gradual rollout
✓ Instant rollback (toggle flag)
✓ A/B testing
```

## Infrastructure as Code (IaC)

Define infrastructure in version-controlled files.

### Terraform Example

```hcl
# main.tf - Provision Kubernetes cluster on AWS (EKS)

provider "aws" {
  region = "us-east-1"
}

# VPC
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "3.14.0"

  name = "microservices-vpc"
  cidr = "10.0.0.0/16"

  azs             = ["us-east-1a", "us-east-1b", "us-east-1c"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24", "10.0.103.0/24"]

  enable_nat_gateway = true
  single_nat_gateway = false
}

# EKS Cluster
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "18.26.0"

  cluster_name    = "microservices-cluster"
  cluster_version = "1.27"

  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets

  eks_managed_node_groups = {
    main = {
      min_size     = 3
      max_size     = 10
      desired_size = 3

      instance_types = ["t3.medium"]
      capacity_type  = "ON_DEMAND"

      labels = {
        Environment = "production"
      }

      tags = {
        Name = "microservices-node"
      }
    }
  }

  tags = {
    Environment = "production"
    Terraform   = "true"
  }
}

# Output kubeconfig
output "kubeconfig" {
  value = module.eks.kubeconfig
}
```

```bash
# Initialize Terraform
terraform init

# Plan changes
terraform plan

# Apply changes
terraform apply

# Destroy infrastructure
terraform destroy
```

### Helm: Kubernetes Package Manager

```yaml
# values.yaml - Configuration for Helm chart
replicaCount: 3

image:
  repository: mycompany/user-service
  tag: "1.0.0"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: true
  hosts:
    - host: api.mycompany.com
      paths:
        - path: /users
          pathType: Prefix

resources:
  requests:
    memory: "256Mi"
    cpu: "250m"
  limits:
    memory: "512Mi"
    cpu: "500m"

autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70

env:
  - name: LOG_LEVEL
    value: "info"

secrets:
  DATABASE_URL: "postgres://user:pass@db:5432/users"
```

```bash
# Install chart
helm install user-service ./user-service-chart \
  --values values.yaml \
  --namespace production

# Upgrade
helm upgrade user-service ./user-service-chart \
  --values values.yaml \
  --namespace production

# Rollback
helm rollback user-service 1

# Uninstall
helm uninstall user-service --namespace production
```

## Serverless / Functions-as-a-Service (FaaS)

**Serverless**: Run code without managing servers.

```
Traditional Microservice:
┌─────────────────────────────────┐
│  Your Responsibility:           │
│  • Provision servers            │
│  • Configure OS                 │
│  • Install dependencies         │
│  • Deploy application           │
│  • Scale instances              │
│  • Monitor/patch servers        │
│  • Handle failures              │
└─────────────────────────────────┘

Serverless (FaaS):
┌─────────────────────────────────┐
│  Your Responsibility:           │
│  • Write function code          │
│  • Define triggers              │
└─────────────────────────────────┘
┌─────────────────────────────────┐
│  Provider Handles:              │
│  • Servers                      │
│  • Scaling                      │
│  • Availability                 │
│  • Patching                     │
└─────────────────────────────────┘
```

### AWS Lambda Example

```go
// lambda_function.go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"time"
	
	"github.com/aws/aws-lambda-go/events"
	"github.com/aws/aws-lambda-go/lambda"
	"github.com/aws/aws-sdk-go/aws"
	"github.com/aws/aws-sdk-go/aws/session"
	"github.com/aws/aws-sdk-go/service/dynamodb"
	"github.com/aws/aws-sdk-go/service/dynamodb/dynamodbattribute"
)

type UserRequest struct {
	Email string `json:"email"`
	Name  string `json:"name"`
}

type User struct {
	Email     string `json:"email"`
	Name      string `json:"name"`
	CreatedAt string `json:"created_at"`
}

type ErrorResponse struct {
	Error string `json:"error"`
}

type SuccessResponse struct {
	Message string `json:"message"`
	Email   string `json:"email"`
}

func handler(ctx context.Context, request events.APIGatewayProxyRequest) (events.APIGatewayProxyResponse, error) {
	// Parse input
	var userReq UserRequest
	if err := json.Unmarshal([]byte(request.Body), &userReq); err != nil {
		return errorResponse(400, "Invalid request body")
	}
	
	// Validate
	if userReq.Email == "" || userReq.Name == "" {
		return errorResponse(400, "Missing required fields")
	}
	
	// Save to database (using AWS SDK)
	sess := session.Must(session.NewSession())
	svc := dynamodb.New(sess)
	
	user := User{
		Email:     userReq.Email,
		Name:      userReq.Name,
		CreatedAt: time.Now().Format(time.RFC3339),
	}
	
	av, err := dynamodbattribute.MarshalMap(user)
	if err != nil {
		return errorResponse(500, "Failed to marshal user")
	}
	
	_, err = svc.PutItem(&dynamodb.PutItemInput{
		TableName: aws.String("Users"),
		Item:      av,
	})
	if err != nil {
		return errorResponse(500, "Failed to save user")
	}
	
	// Return response
	response := SuccessResponse{
		Message: "User created",
		Email:   userReq.Email,
	}
	
	body, _ := json.Marshal(response)
	return events.APIGatewayProxyResponse{
		StatusCode: 201,
		Body:       string(body),
		Headers: map[string]string{
			"Content-Type": "application/json",
		},
	}, nil
}

func errorResponse(statusCode int, message string) (events.APIGatewayProxyResponse, error) {
	errResp := ErrorResponse{Error: message}
	body, _ := json.Marshal(errResp)
	
	return events.APIGatewayProxyResponse{
		StatusCode: statusCode,
		Body:       string(body),
		Headers: map[string]string{
			"Content-Type": "application/json",
		},
	}, nil
}

func main() {
	lambda.Start(handler)
}
```

```yaml
# serverless.yml (Serverless Framework)
service: user-service

provider:
  name: aws
  runtime: go1.x
  region: us-east-1
  environment:
    TABLE_NAME: Users

functions:
  register:
    handler: lambda_function.lambda_handler
    events:
      - http:
          path: /register
          method: post
    iamRoleStatements:
      - Effect: Allow
        Action:
          - dynamodb:PutItem
        Resource: arn:aws:dynamodb:us-east-1:*:table/Users
```

```bash
# Deploy
serverless deploy

# Invoke
serverless invoke -f register --data '{"email":"test@example.com","name":"Test"}'

# View logs
serverless logs -f register
```

### When to Use Serverless

```
Good Fit:
✓ Event-driven tasks
✓ Scheduled jobs (cron)
✓ API endpoints with variable traffic
✓ Data processing pipelines
✓ Webhooks
✓ Low/intermittent traffic

Examples:
• Image thumbnail generation
• Email notifications
• Data ETL jobs
• Slack bot
• Payment webhooks


Not a Good Fit:
✗ Long-running tasks (> 15 min limit)
✗ Stateful applications
✗ Consistent high traffic (cost)
✗ Low latency requirements (cold starts)
✗ Large dependencies (deployment size limits)
```

## Summary and Key Takeaways

### Containers

```
✓ Package application + dependencies
✓ Consistent across environments
✓ Lightweight and fast
✓ Use multi-stage builds
✓ Don't run as root
✓ Small base images
```

### Kubernetes

```
Core Concepts:
• Pods: Smallest unit
• Deployments: Manage replicas
• Services: Networking
• ConfigMaps/Secrets: Configuration
• Ingress: HTTP routing

Benefits:
✓ Automatic scaling
✓ Self-healing
✓ Rolling updates
✓ Service discovery
✓ Load balancing
```

### Deployment Strategies

```
Rolling Update:
✓ Gradual replacement
✓ Zero downtime
✗ Both versions coexist

Blue-Green:
✓ Instant switchover
✓ Easy rollback
✗ Double resources

Canary:
✓ Minimize risk
✓ Gradual rollout
✗ Requires monitoring

Feature Flags:
✓ Decouple deploy/release
✓ Instant rollback
✗ Code complexity
```

### Checklist

```
□ Containerize applications (Docker)
□ Define resource requests/limits
□ Implement health checks
□ Use ConfigMaps for configuration
□ Store secrets securely
□ Set up horizontal autoscaling
□ Define deployment strategy
□ Implement monitoring
□ Plan rollback procedure
□ Use infrastructure as code
```

### The Path Forward

```
Chapter 8: Deployment ✓
    ↓
Chapter 9: Testing
    → Testing microservices
    → Contract testing
    → End-to-end testing
```

## Practical Exercise

**Scenario**: Deploy a microservice to Kubernetes

**Given**: A Python Flask API

**Tasks**:

1. **Create Dockerfile**:
   - Multi-stage build
   - Run as non-root user
   - Include health check

2. **Create Kubernetes Manifests**:
   - Deployment with 3 replicas
   - Service (ClusterIP)
   - ConfigMap for configuration
   - Secret for database URL
   - Ingress for external access

3. **Deploy**:
   - Apply manifests
   - Verify pods are running
   - Test service

4. **Implement Rolling Update**:
   - Build new image version
   - Update deployment
   - Monitor rollout

5. **Bonus**:
   - Add Horizontal Pod Autoscaler
   - Implement canary deployment
   - Set up blue-green deployment

**Starter Files**: See repository for complete exercise files!

---

**Congratulations!** You now understand how to deploy and manage microservices in production. Next, we'll explore testing strategies for distributed systems.
