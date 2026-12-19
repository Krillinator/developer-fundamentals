---
icon: ☑
---
# Quiz

![[quiz-test-img.jpg|361]]


Test your understanding of **Kubernetes components, objects, workloads, cluster management, Deployments, Services, and imperative vs declarative configuration**.

Some answers may sound correct, but pay attention to which component or operation is actually responsible.

---

### 1. A Deployment has three replicas and two worker Nodes.

How does Kubernetes decide where the Pods should run?

- [x] The ReplicaSet distributes Pods based on available resources.
- [ ] The kubelet selects Nodes and manages their Pods.
- [ ] The Scheduler assigns Pods to suitable Nodes, where the kubelet manages them.
- [ ] The Controller Manager selects Nodes to maintain the desired state.

---

### 2. You run:

```bash
kubectl get pods
```

Which explanation best describes how Kubernetes handles this request?

- [ ] The API Server processes the request and retrieves Pod information.
- [ ] etcd stores the cluster state and receives `kubectl` requests directly.
- [ ] The kubelet manages Pods and returns information for the entire cluster.
- [ ] The Controller Manager monitors Pods and processes `kubectl` requests.

---

### 3. Consider this manifest:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-one
spec:
  replicas: 3
```

Assume the remaining required fields are configured correctly.

Which statement is correct?

- [ ] `apiVersion` identifies the installed Kubernetes version.
- [x] `replicas` specifies the number of containers per Pod.
- [ ] `metadata` identifies the object, while `spec` describes its desired state.
- [ ] `spec` describes the current state, while `metadata` controls scheduling.

---

### 4. True or False?

Running `kubectl get pods -A` displays all Kubernetes system components, including CoreDNS and kubelets.

- [ ] True
- [ ] False

---

### 5. Your Deployment has three replicas running across two worker Nodes.

**Select TWO commands** that help you investigate where the Pods are running and which Nodes are available in your cluster.

- [ ] `kubectl get deployments -o wide`
- [ ] `kubectl get pods`
- [ ] `kubectl describe deployment <deployment-name>`
- [ ] `kubectl get pods -o wide`
- [ ] `kubectl get nodes -o wide`

---

### 6. A Deployment has three replicas. One worker Node becomes unavailable, and two Pods are lost.

How does Kubernetes attempt to recover?

- [ ] The Scheduler creates replacements and assigns them to Nodes.
- [ ] The ReplicaSet restores the replica count, and the Scheduler places new Pods.
- [ ] The kubelet recreates missing Pods on another Node.
- [ ] The Service requests replacements to maintain network availability.

---

### 7. Consider this Service:

```yaml
spec:
  selector:
    app: app-one
  ports:
    - port: 80
      targetPort: 5000
```

Three Pods have the label `app: app-one` and listen on port `5000`.

**Select TWO correct statements.**

- [ ] The Service selects Pods using their labels.
- [ ] The Service uses the Deployment name to find its Pods.
- [ ] The Service forwards traffic from port 80 to port 5000 on matching Pods.
- [ ] The Service automatically exposes port 80 outside the cluster.

---

### 8. True or False?

A Deployment created using `kubectl create deployment` is no longer managed declaratively by Kubernetes controllers because it was created using an imperative command.

- [x] True
- [ ] False

---

### 9. You change a Deployment's replica count from 2 to 4 in `deployment.yaml` and run:

```bash
kubectl apply -f deployment.yaml
```

What happens?

- [ ] The Deployment controller continuously monitors the local YAML file.
- [ ] The API Server receives the update, and controllers reconcile the desired state.
- [ ] The Scheduler detects the change and creates two additional Pods.
- [ ] The ReplicaSet reads the YAML file and updates the Deployment.

---

### 10. Multiple Choice:

Which statement best explains the difference between imperative and declarative approaches?

- [ ] Imperative commands create resources directly, while declarative configuration allows Kubernetes to create resources without using its API.
- [ ] Imperative commands are useful for quick operations, but cannot be used to reproduce applications in another cluster.
- [x] Declarative configuration stores the desired state in reusable files, while imperative commands specify operations directly.
- [ ] Declarative configuration automatically synchronizes resources between clusters, while imperative commands only affect the current cluster.
- [ ] Imperative commands bypass Kubernetes controllers, while declarative configuration uses controllers to maintain resources.
- [ ] Declarative configuration describes the current cluster state, while imperative commands define the desired state.

---

**See how you did below.**

> [!SUCCESS]- Quiz Answers
>
> 
> ### 1. The Scheduler assigns Pods to suitable Nodes.
>
> - [ ] The ReplicaSet distributes Pods based on available resources.
> - [ ] The kubelet selects Nodes and manages their Pods.
> - [x] The Scheduler assigns Pods to suitable Nodes, where the kubelet manages them.
> - [ ] The Controller Manager selects Nodes to maintain the desired state.
>
> The **Scheduler** evaluates available Nodes and assigns unscheduled Pods to suitable ones, considering resources and scheduling requirements.
>
> - **ReplicaSet:** Maintains the desired number of Pods, but doesn't decide which Nodes they run on.
> - **kubelet:** Runs on each Node and ensures its assigned Pods are running, but doesn't choose where Pods are scheduled.
> - **Controller Manager:** Runs controllers that monitor and reconcile the cluster's desired state, but doesn't directly assign Pods to Nodes.
>
> ---
>
> ### 2. The API Server processes the request.
>
> - [x] The API Server processes the request and retrieves Pod information.
> - [ ] etcd stores the cluster state and receives `kubectl` requests directly.
> - [ ] The kubelet manages Pods and returns information for the entire cluster.
> - [ ] The Controller Manager monitors Pods and processes `kubectl` requests.
>
> `kubectl` communicates with the **API Server**, which provides access to Kubernetes resources. Although etcd stores cluster state, it does not receive `kubectl` requests directly.
>
> ---
>
> ### 3. metadata identifies the object, while spec describes its desired state.
>
> - [ ] `apiVersion` identifies the installed Kubernetes version.
> - [ ] `replicas` specifies the number of containers per Pod.
> - [x] `metadata` identifies the object, while `spec` describes its desired state.
> - [ ] `spec` describes the current state, while `metadata` controls scheduling.
>
> `metadata` contains identifying information, while `spec` defines the desired state. The `status` field reports the observed state of the object. `replicas` specifies the number of Pods, not the number of containers inside each Pod.
>
> ---
>
> ### 4. False.
>
> - [ ] True
> - [x] False
>
> The `-A` option means `--all-namespaces`. It displays Pods across all namespaces, including system Pods such as **CoreDNS** in `kube-system`.
>
> However, the **kubelet** is a process running directly on each Node, not a Kubernetes Pod. Therefore, it won't appear when listing Pods.
>
> ---
>
> ### 5. Investigating Pods and Nodes.
>
> - [ ] `kubectl get deployments -o wide`
> - [ ] `kubectl get pods`
> - [ ] `kubectl describe deployment <deployment-name>`
> - [x] `kubectl get pods -o wide`
> - [x] `kubectl get nodes -o wide`
>
>`kubectl get pods -o wide` shows which Node each Pod has been assigned to, while `kubectl get nodes -o wide` provides an overview of the Nodes in the cluster.
> The other commands provide information about Pods or Deployments, but don't directly provide the Node-level information we're investigating.
>
> ---
>
> ### 6. The ReplicaSet restores replicas, and the Scheduler places them.
>
> - [ ] The Scheduler creates replacements and assigns them to Nodes.
> - [x] The ReplicaSet restores the replica count, and the Scheduler places new Pods.
> - [ ] The kubelet recreates missing Pods on another Node.
> - [ ] The Service requests replacements to maintain network availability.
>
> Once the lost Pods are removed from consideration, the **ReplicaSet** works to restore the desired replica count. The **Scheduler** assigns replacement Pods to suitable Nodes. Recovery may take time and requires sufficient resources.
>
> ---
>
> ### 7. The Service selects Pods by labels and forwards traffic.
>
> - [x] The Service selects Pods using their labels.
> - [ ] The Service uses the Deployment name to find its Pods.
> - [x] The Service forwards traffic from port 80 to port 5000 on matching Pods.
> - [ ] The Service automatically exposes port 80 outside the cluster.
>
> The `selector` identifies matching Pods, while `port` and `targetPort` define how traffic reaches their applications. A Service is not automatically accessible outside the cluster.
> 
> Getting into the nitty gritty: 
> Service doesn't necessarily forward packets itself. Kubernetes configures networking components to route traffic to matching Pod endpoints.
>
> ---
>
> ### 8. False.
>
> - [ ] True
> - [x] False
>
> Imperative commands directly specify operations, but the resulting Kubernetes objects are still managed by controllers. The distinction concerns **how we communicate our intentions**, not whether Kubernetes maintains the desired state.
>
> ---
>
> ### 9. Kubernetes reconciles the updated desired state.
>
> - [ ] The Deployment controller continuously monitors the local YAML file.
> - [x] The API Server receives the update, and controllers reconcile the desired state.
> - [ ] The Scheduler detects the change and creates two additional Pods.
> - [ ] The ReplicaSet reads the YAML file and updates the Deployment.
>
> `kubectl apply` submits the updated configuration through the Kubernetes API. The Deployment controller and ReplicaSet then work to match the new replica count. Kubernetes does not continuously monitor local YAML files.
>
> ---
>
> ### 10. Declarative configuration describes state, while imperative commands specify operations.
>
> - [ ] Imperative commands create resources directly, while declarative configuration allows Kubernetes to create resources without using its API.
> - [ ] Imperative commands are useful for quick operations, but cannot be used to reproduce applications in another cluster.
> - [x] Declarative configuration stores the desired state in reusable files, while imperative commands specify operations directly.
> - [ ] Declarative configuration automatically synchronizes resources between clusters, while imperative commands only affect the current cluster.
> - [ ] Imperative commands bypass Kubernetes controllers, while declarative configuration uses controllers to maintain resources.
> - [ ] Declarative configuration describes the current cluster state, while imperative commands define the desired state.
>
> Both approaches use the Kubernetes API and controllers. However, declarative configuration provides reusable files that make applications easier to reproduce, version-control, and maintain.

**Passing grade: 80%**
