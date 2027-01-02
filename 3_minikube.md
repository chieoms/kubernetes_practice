# minikube

**minikube** is a tool that allows Kubernetes cluster/environment to be run locally on computer.

It is primary used for learning Kubernetes, development and testing Kubernetes configurations without needing multiple physical servers or a cloud Kubernetes service.

When minikube start is run, it packages both the Control Plane and the Worker Node components onto the machine using a driver most commonly Docker, VirtualBox or Hyper-V.

## Essential Commands
`minikube start` - Creates and starts local cluster.
`minikube status` - Checks whether the COntrol Plane, kubelet and apiServer is running.
`minikube dashboard` - Opens the built-in Kubernetes web UI in browser.
`minikube stop` - Pauses the cluster without deleting deployments or state.
`minikube delete` - Wipes the local cluster completely.

## My verdict
**minikube** creates the kubernetes environment/cluster with Control Plane and Worker Node set. It does not have business with what is created or configured in it by kubectl.

<- [Kubernetes Architecture](2_k8s_architecture.md)
-> [kubectl](./4_kubectl.md)

end.