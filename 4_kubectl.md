# kubectl

**kubectl** is the official command-line tool used to interact and manage Kubernetes cluster through its apiServer. it create, inspect, update and delete resources like Pods, Deployments, Services, ConfigMaps, Secrets etc. across any cluster.

## How it works

1. When command is run in the terminal e.g `kubectl apply -f deploy.yaml`.
2. **kubectl** reads the local *kubeconfig* file (at `~/.kube/config`) to find the target cluster's apiServer address and the authentication credentials.
3. it sends a REST API request over HTTPS to kube-apiServer.
4. The apiServer validates the request, interacts with etcd and the others, and sends the response back to the terminal.

## Common `kubectl` commands

| Command | Description |
| :--- | :--- |
| `kubectl cluster-info` | Displays the Control Plane and CoreDNS endpoints. |
| `kubectl get nodes` | Lists all Control Plane and Worker Nodes in the cluster. |
| `kubectl get pods/deployments/services, -A for all namespaces` | Lists resources and their status. |
| `kubectl describe pod podname` | Shows detailed configuration, resource usage, and recent events for troubleshooting. |
| `kubectl logs podname` | Prints logs from a container insida a Pod. |
| `kubectl apply -f deploy.yaml` | creates or updates resources defined in a Kubernetes manifest. |
| `kubectl exec -it podname -- /bin/bash` | Opens an interactive terminal inside a running container. |
| `kubectl delete` | Deletes resources from the cluster. |
| `kubectl config get-contexts` | Lists all configured clusters (e.g. minikube, dev, prod). |
| `kubectl config use-context contextname` | Switches which cluster your commands target. |

## Verdict

**kubectl** creates, configures and manages resources in the environment(also known as **cluster**) created by minikube. Also, kubectl cannot modify the environment but can only get information concerning the environment.

<- [minikube](./3_minikube.md)
-> [kubeconfig](./5_kubeconfig.md)

end.