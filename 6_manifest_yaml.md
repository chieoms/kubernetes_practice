# Kubernetes YAML Manifest

Kubernetes YAML Manifest 4 top level fields.

## apiVersion

**apiVersion** specifies which version of the Kubernetes API is being used to create the object.

Because Kubernetes is modular and evolves over time, different **kind** resources live in different API groups and versions. Pairing a `kind` with the wrong `apiVersion` will cause *kubectl apply* to fail with a validation error.

Generally, each **apiVersion** has its own group of `kind` values. e.g., you can see `kind` values in ***v1*** and ***apps/v1***, e.g.:

| apiVersion | Common kind Values |
| :--- | :--- |
| `v1` | Pod, Service, ConfigMap, Secret, Namespace, PersistentVolume, PersistentVolumeClaim, ServiceAccount |
| `apps/v1` | Deployment, StatefulSet, DaemonSet, ReplicaSet |
| `batch/v1` | Job, CronJob |

## kind

The `kind` field specifies the type of Kubernetes resource (object) you want to create or manage, e.g.:

- `kind: Service`
- `kind: Deployment`
- `kind: Pod`

To check the list of resources and their versions supported by the running Minikube cluster:

```bash
kubectl api-resources
```

## metadata

**metadata** is the section that uniquely identifies, organizes, and attaches descriptive context to the resource that is being created.

### Common fields inside **metadata**

1. **name** (required)  
   The unique name of the resource within its Namespace. This name is used when running *kubectl* commands, e.g. `kubectl describe deployment nginx-deployment`.  
   **Rules:** Must be lowercase alphanumeric characters, `-`, or `.` (DNS subdomain format) and cannot exceed 253 characters.

2. **namespace** (Optional)  
   Specifies which virtual cluster (Namespace) the resource belongs to. If omitted, Kubernetes places the resource into the *default* namespace.  
   Cluster-wide resources (like `Node`, `PersistentVolume`, or `ClusterRole`) do not use a namespace.

## spec

**spec** defines the desired state of the resource. **spec** tells Kubernetes how it should look, behave, and operate. Kubernetes controllers continuously work to make sure the actual state of the cluster matches whatever is written inside the `spec`.

> Note: Every resource does a different job; the contents of `spec` change completely depending on the **kind** value.

### How to check Allowed **spec** fields

Valid **spec** fields can be viewed in the terminal using ***kubectl explain***:

```bash
kubectl explain deployment.spec
kubectl explain service.spec
kubectl explain pod.spec.containers
```
  

<- [kubeconfig](./5_kubeconfig.md)

end.