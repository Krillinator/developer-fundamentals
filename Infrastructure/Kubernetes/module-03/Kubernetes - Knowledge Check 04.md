---
icon: ☑
---
# Knowledge Check

![[quiz-test-img.jpg|361]]

Test your understanding on: 
* Deployments
* ReplicaSets
* Pods
* Scheduler 
* Kubelet

Pay attention to which component is responsible for each task.

---

### 1. Pod Scheduling

Consider the following Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-one
spec:
  replicas: 3
```

*Assume the remaining required fields are configured correctly.*

Our cluster has **2 worker Nodes**. How does Kubernetes handle the 3 replicas?

- [ ] Each worker Node must run exactly one Pod.
- [ ] The ReplicaSet decides which worker Node receives each Pod.
- [ ] The Scheduler assigns Pods to suitable Nodes based on scheduling requirements.
- [ ] The kubelet distributes the Pods evenly across the cluster.

---

### 2. Deleting a Pod

Our Deployment has **3 running Pods**, and we execute the following command to delete one of them:

```bash
kubectl delete pod <pod-name>
```

What happens next?

- [ ] The kubelet restores the deleted Pod on its original Node.
- [ ] The ReplicaSet Controller creates a replacement Pod.
- [ ] The Scheduler recreates the deleted Pod on another Node.
- [ ] Kubernetes waits until we apply the Deployment again.

---

### 3. Container Crash

A container crashes, but its Pod still exists. Which component is responsible for attempting to restart the container?

- [ ] Scheduler
- [ ] Deployment Controller
- [ ] ReplicaSet Controller
- [ ] kubelet

---

### 4. Container Failure

**True or False?** 
If a container crashes but its Pod still exists, the ReplicaSet Controller creates a replacement Pod.

- [ ] True
- [ ] False

---

### 5. Inspecting the Cluster

Our Deployment has **3 replicas** running across **2 worker Nodes**. We want to see which Nodes are available and where our Pods are running.

**Select TWO commands** that provide this information.

- [ ] `kubectl get deployments`
- [ ] `kubectl get pods -o wide`
- [ ] `kubectl get nodes`
- [ ] `kubectl get services`

---

### 6. Node Failure

Our Deployment has 3 Pods distributed across 2 worker Nodes. One worker Node becomes unavailable, affecting 2 Pods. How does Kubernetes attempt to recover?

- [ ] The Scheduler moves the existing Pods to another Node.
- [ ] The kubelet on the remaining Node recreates the missing Pods.
- [ ] After the affected Pods are removed, the ReplicaSet Controller creates replacements that the Scheduler can assign to available Nodes.
- [ ] The Deployment immediately restarts the failed worker Node.

---

### 7. Pending Pods

A Pod remains `Pending` because Kubernetes cannot find a suitable Node. Which component is responsible for finding a Node for this Pod?

- [ ] ReplicaSet Controller
- [ ] Scheduler
- [ ] kubelet
- [ ] Node Controller

---

### 8. Scaling Down

**True or False?** 
When we reduce the desired replica count, the ReplicaSet Controller can remove excess Pods.

- [ ] True
- [ ] False

---

### 9. Troubleshooting Pods

One of our Pods is repeatedly restarting its container. Which command helps us investigate the Pod's conditions and recent events?

- [ ] `kubectl get services`
- [ ] `kubectl describe pod <pod-name>`
- [ ] `kubectl get deployments`
- [ ] `kubectl get nodes`

---

### 10. Desired vs Actual State

Our Deployment specifies **3 replicas**, but only **2 Pods** currently exist. What happens?

- [ ] We must manually create the missing Pod.
- [ ] The Scheduler increases the replica count.
- [ ] Kubernetes controllers work to reconcile the actual state with the desired state.
- [ ] The kubelet automatically updates our Deployment YAML file.

---

**See how you did below.**

> [!SUCCESS]- Quiz Answers
>
> ### 1. Pod Scheduling
>
> - [ ] Each worker Node must run exactly one Pod.
> - [ ] The ReplicaSet decides which worker Node receives each Pod.
> - [x] The Scheduler assigns Pods to suitable Nodes based on scheduling requirements.
> - [ ] The kubelet distributes the Pods evenly across the cluster.
>
> The **Scheduler** determines where unscheduled Pods should run. Multiple Pods can run on the same Node if resources and scheduling requirements allow it.
>
> ---
>
> ### 2. Deleting a Pod
>
> - [ ] The kubelet restores the deleted Pod on its original Node.
> - [x] The ReplicaSet Controller creates a replacement Pod.
> - [ ] The Scheduler recreates the deleted Pod on another Node.
> - [ ] Kubernetes waits until we apply the Deployment again.
>
> The **ReplicaSet Controller** detects that fewer Pods exist than requested and creates a replacement. The Scheduler then assigns the new Pod to a suitable Node.
>
> ---
>
> ### 3. Container Crash
>
> - [ ] Scheduler
> - [ ] Deployment Controller
> - [ ] ReplicaSet Controller
> - [x] kubelet
>
> The **kubelet** manages containers on its Node and attempts to restart failed containers according to their restart policies.
>
> ---
>
> ### 4. Container Failure
>
> - [ ] True
> - [x] False
>
> If the Pod still exists, the **kubelet** can restart its failed container without replacing the Pod. The ReplicaSet Controller maintains the number of Pods, not individual containers.
>
> ---
>
> ### 5. Inspecting the Cluster
>
> - [ ] `kubectl get deployments`
> - [x] `kubectl get pods -o wide`
> - [x] `kubectl get nodes`
> - [ ] `kubectl get services`
>
> `kubectl get pods -o wide` shows which Node each Pod is running on, while `kubectl get nodes` displays the Nodes and their status.
>
> ---
>
> ### 6. Node Failure
>
> - [ ] The Scheduler moves the existing Pods to another Node.
> - [ ] The kubelet on the remaining Node recreates the missing Pods.
> - [x] After the affected Pods are removed, the ReplicaSet Controller creates replacements that the Scheduler can assign to available Nodes.
> - [ ] The Deployment immediately restarts the failed worker Node.
>
> The **Node Controller** detects Node failures. Once the affected Pods are removed, the **ReplicaSet Controller** creates replacements, and the **Scheduler** assigns them to suitable Nodes. Recovery may take time and requires sufficient resources on the remaining Nodes.
>
> ---
>
> ### 7. Pending Pods
>
> - [ ] ReplicaSet Controller
> - [x] Scheduler
> - [ ] kubelet
> - [ ] Node Controller
>
> The **Scheduler** evaluates available Nodes and their scheduling requirements. If no suitable Node is available, the Pod remains `Pending` until it can be scheduled.
>
> ---
>
> ### 8. Scaling Down
>
> - [x] True
> - [ ] False
>
> The **ReplicaSet Controller** maintains the desired number of Pods in both directions. When the replica count decreases, it removes excess Pods to match the new desired state.
>
> ---
>
> ### 9. Troubleshooting Pods
>
> - [ ] `kubectl get services`
> - [x] `kubectl describe pod <pod-name>`
> - [ ] `kubectl get deployments`
> - [ ] `kubectl get nodes`
>
> `kubectl describe pod` provides information about a Pod's container states, restart counts, conditions, and recent events. This helps us investigate why a container might be repeatedly restarting.
>
> ---
>
> ### 10. Desired vs Actual State
>
> - [ ] We must manually create the missing Pod.
> - [ ] The Scheduler increases the replica count.
> - [x] Kubernetes controllers work to reconcile the actual state with the desired state.
> - [ ] The kubelet automatically updates our Deployment YAML file.
>
> **Reconciliation** is how Kubernetes continuously works to match the actual state with the desired state. In this example, the ReplicaSet Controller detects that a Pod is missing and creates a replacement.

**Passing grade: 80%**

---

**Moving on**
Next, we'll use the Deployment and Service YAML files from our two applications to deliberately introduce a problem, then learn how to investigate, troubleshoot, and fix it using Kubernetes.Next, we'll use the Deployment and Service YAML files from our two applications to deliberately introduce a problem, then learn how to investigate, troubleshoot, and fix it using Kubernetes.

Continue on [[Infrastructure/Kubernetes/module-03/Kubernetes - Troubleshooting]]