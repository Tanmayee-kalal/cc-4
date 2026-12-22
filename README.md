# cc-4
# Kubernetes Resource Allocation

## Project Overview
This project demonstrates Kubernetes resource allocation and container orchestration using Deployments, Services, Pods, and resource requests and limits.

## Objectives
- Deploy an application using Kubernetes.
- Configure CPU and memory requests and limits.
- Understand pod distribution across cluster nodes.
- Scale deployments by changing replica counts.
- Expose an application using a NodePort Service.
- Observe resource allocation and load balancing.

## Technologies Used
- Kubernetes
- Docker
- NGINX
- YAML
- kubectl

## Project Structure

```text
cc-4/
├── Kubernetes-Resource-Allocation/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── README.md
│   └── screenshots/
└── README.md
```

## Configuration Details

**Deployment (`deployment.yaml`)**
- Application: NGINX
- Replicas: 6
- CPU request: 100m
- Memory request: 64Mi
- CPU limit: 200m
- Memory limit: 128Mi

**Service (`service.yaml`)**
- Type: NodePort
- Port: 80
- Target port: 80
- NodePort: 30080

## Screenshots
The `Kubernetes-Resource-Allocation/screenshots/` folder contains project screenshots covering:
- Cluster nodes and node metrics
- Deployment configuration
- Initial and scaled deployments
- Pod distribution
- Control-plane and worker allocation
- Pod resource details
- Load-balancing test

## Conclusion
This project demonstrates how Kubernetes manages application deployment, resource allocation, scaling, service exposure, and workload distribution.
