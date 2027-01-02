# Kubernetes Architecture

A kubernetes setup is called a **Cluster**, which is divided into two parts: The ***Control Plane*** (the brain) and the ***Worker Nodes*** (the muscle).

Control Plane is a ***server*** that controls ***other servers*** (Worker Nodes).

## Diagram Overview
![K8s Architecture](./images/k8s_architecture.drawio.png)

## Execution Flow:
1. **kubectl** reads `deploy.yaml` and sends an API request to the apiServer.
2. **apiServer** authenticates, authorize and validates the request, including admission controls.
3. The apiServer persists the Deployment's desired state in **etcd**.
4. **Controller** detects the deployment and ensures an appropriate replicaSet exists. replicaSet creates the required pod objects through the API Server.
5. **Scheduler** detects unscheduled pods and selects suitable Worker Nodes.
6. **kubelet** on each selected Worker Node, detects assigned pods and coordinated their execution.
7. **Container Runtime** pulls the container image if necessary, creates and starts the containers.
8. **CNI Plugin** configures Pod networking.
9. **kubelet** reports pod and container status back to the API Server.

## Summary
From the diagram, in Control plane, all communicates through ***apiServer***. In workernodes, *kubelet* manages the pod assigned to it and reports to apiServer.  
  
<- [Kubernetes](./1_kubernetes.md)
-> [Minikube](./3_minikube.md)

end.