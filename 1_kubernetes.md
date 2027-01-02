# Kubernetes

Kubernetes (K8s) is an open-source container orchestration platform. It is a system that automatically deploys, scales and manages containerized applications across a group of servers.

## Why it exists: The Evolution of Deployment

### Era 1: Physical Servers

Companies ran apps directly on physical hardware. if one app spiked in traffic, it starved other apps of resources, and scaling meant buying more physical machines and if traffic is less, the machines becomes idle.

### Era 2: Virtual Machines

Virtualization allowed multiple virtual machines (VMs) to run on one physical server. Each VM had its own full Operating System (OS), which improved isolation, but VMs were heavy, slow to boot.

### Era 3: Container Deployment

Containers stripped away the extra OS. They package only the application and its dependencies, sharing the host OS kernel. Containers became lightweight, portable and started in miliseconds.

### Era 4: Container Orchestration (Kubernetes Solved)

Containers solved packaging, but created a management nightmare at scale. Running 5 containers on laptop is easy but running 5000 containers accross 100 servers in production is chaos:

### Problems vs Kubernetes Solutions

| Problem | Kubernetes solution |
|---|---|
| Managing many containers | Container orchestration |
| Container crashes | Self-healing |
| Increased traffic | Auto-scaling |
| Distributing traffic | Services and load balancing |
| Changing Pod IP addresses | Service discovery and DNS |
| Application updates | Rolling updates |
| Failed deployments | Rollbacks |
| Resource competition | Resource requests and limits |
| Application configuration | ConfigMaps |
| Sensitive configuration | Secrets |
| Selecting servers | Scheduler |
| Application storage | Persistent Volumes |

-> [Kubernetes Architecture](./2_k8s_architecture.md)