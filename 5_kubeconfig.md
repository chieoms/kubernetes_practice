# kubeconfig

**kubeconfig** is a YAML configuration file that tells *kubectl* and other Kubernetes clients which cluster to connect to and how to authenticate it.

Without a **kubeconfig** file, *kubectl* wouldn't know the network address of the cluster's apiServer or have the credentials required to know who.

## The 3 Main Sections Inside `kubeconfig`

1. **clusters:** A list of available Kubernetes cluster, containing each cluster's apiServer URL and Certificate Authority (CA) data so kubectl can verify the server's identity.
2. **users:** A list of user credentials (such as client certificates, bearer tokens, or cloud provider login plugins) used to authenticate requests.
3. **Contexts:** Named profiles that link a cluster, a user, and an optional default namespace together (e.g. minikube, dev-cluster, prod-cluster).

## `kubectl config` Commands

| Command | Description |
| :--- | :--- |
| `kubectl config view` | Displays the merged `kubeconfig` settings with sensitive keys redacted. |
| `kubectl config get-contexts` | Lists all available cluster contexts and marks the active one with an asterisk (*). |
| `kubectl config current-context` | Prints the name of the cluster context. |
| `kubectl config use-context context-name` | Switches `kubectl` to target a different cluster. |

## Verdict

**kubeconfig** is a configuration file created by minikube(`minikube start`) with default settings and kubectl reads it everytime kubectl command is run.

<- [kubectl](./4_kubectl.md)
-> [Kubernetes YAML Manifest](./6_manifest_yaml.md)

end.