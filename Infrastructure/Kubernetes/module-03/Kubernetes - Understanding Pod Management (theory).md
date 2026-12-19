---
icon: LiBook
---
# Table of Contents

1. [[#Overview|Overview]]
2. [[#From Deployment to Container|From Deployment to Container]]
3. [[#Where Do Our Pods Actually Run?|Where Do Our Pods Actually Run?]]
4. [[#The Scheduler|The Scheduler]]
5. [[#The kubelet|The kubelet]]
6. [[#ReplicaSet vs kubelet|ReplicaSet vs kubelet]]
7. [[#What Happens When a Pod Disappears?|What Happens When a Pod Disappears?]]
8. [[#What Happens When a Container Crashes?|What Happens When a Container Crashes?]]
9. [[#What Happens When a Node Fails?|What Happens When a Node Fails?]]
10. [[#Putting Everything Together|Putting Everything Together]]
11. [[#Exploring the Bigger Picture|Exploring the Bigger Picture]]
12. [[#What Makes This Module Different?|What Makes This Module Different?]]

---

# Overview

![[undraw_processing-thoughts_wakg.svg|512]]


We recently touched on how Deployments, ReplicaSets, Pods, Nodes, the Scheduler, and kubelet works individually. 

The goal is to connect these components to better understand how Kubernetes takes an application from Deployment all the way to running their containers, how their responsibilities relate to one another, and what actually happens when something goes wrong.

Before we begin, let's take a quick look back at the Kubernetes architecture we've explored so far.

---
# From Deployment to Container

In Module 02, we created a Deployment for our application with **3 replicas**.
Remember how these resources relate to each other?

![[kubernetes-service-whole-relationship-diagram.png]]

As shown in the figure above, the Deployment manages the ReplicaSet, which maintains the desired number of Pods, each containing one or more containers running our application.

**Why is this important now?**
Understanding which Nodes our Pods run on helps us explore how Kubernetes distributes workloads and manages them as we scale our applications.

---

# Where Do Our Pods Actually Run?

**Remember our kind cluster?**
It currently contains:
- 1 Control Plane Node
- 2 Worker Nodes
- 6 pods

We can easily verify this with `$ kubectl get nodes`.

![[kubernetes-get-nodes-result-terminal.png]]

All three Nodes belong to the same Kubernetes cluster, where the Scheduler assigns Pods based on available resources and scheduling requirements. We can see where each Pod is running using `kubectl get pods -o wide` and checking the `NODE` column. 

![[kubernetes-get-pods-o-wide-results-terminal.png]]

Interestingly, they've already been assigned their designated nodes.
How does Kubernetes decide which Node receives each Pod?

---

# The Scheduler

We've already encountered the **Scheduler** as one of the Control Plane components.

![[kubernetes-components-diagram-overview.png]]

Its responsibility is to find suitable Nodes for Pods that haven't been assigned one yet.

Imagine our ReplicaSet creates three Pods, well at first, these Pods won't have an assigned Node. It is The Scheduler that evaluates the available Nodes and considers things such as:
- Available CPU and memory resources
- Scheduling constraints
- Node availability
- Pod placement requirements

![[kubernetes-cluster-scheduler-pod-node-relationship-diagram.png]]

The Scheduler selects a suitable Node for each Pod, but it doesn't start the containers itself, so who takes care of that?

---

# The kubelet

This component ensures its assigned Pods' containers are running as expected as it monitors the pods' health.

![[kubernetes-node-agent-kublet-diagram.png]]

The kubelet ensures containers are running on its Node, so what happens if an entire Pod disappears or we need more Pods?

Well, the ReplicaSet ensures the desired number of Pods are running, automatically creating replacements when Pods disappear. Sounds similar, right?

Let's follow that chain of responsibilities and see how they work together.

---
# ReplicaSet vs kubelet

We know that the **ReplicaSet** maintains the desired number of Pods, while the **kubelet** manages the containers running inside them. 

| Component  | Responsibility                                      |
| ---------- | --------------------------------------------------- |
| ReplicaSet | Maintains the desired number of Pods                |
| Scheduler  | Assigns unscheduled Pods to suitable Nodes          |
| kubelet    | Manages the containers of Pods assigned to its Node |

For example, when we deploy an application with **3 replicas**, the ReplicaSet ensures that 3 Pods exist. The Scheduler assigns these Pods to suitable Nodes, where each Node's kubelet ensures their containers are running as specified.

Together, these components help Kubernetes maintain our application's desired state, but their different responsibilities become especially important **when something goes wrong**.

Let's explore what happens when a Pod disappears or a container crashes.

> [!NOTE]- How does a ReplicaSet know which Pods to manage?
> Remember the `matchLabels` selector from the Deployment YAML? 
> 
> ![[kubernetes-matchlabels-management-results-terminal.png]]
> 
> A ReplicaSet uses this selector to identify matching Pods, while Kubernetes tracks their ownership. Although ReplicaSets can exist independently, they're normally created and managed automatically by a **Deployment**.

---

# What Happens When a Pod Disappears?

Imagine that the Deployment has 3 replicas.

```text
ReplicaSet
    Pod 1  (WORKING)
    Pod 2  (WORKING)
    Pod 3  (WORKING)
```

Everything is running.

**Let's imagine deleting Pod #2**

```text
ReplicaSet
    Pod 1
    Pod 2 - DELETED / FAILURE
    Pod 3
```

Now the ReplicaSet has fewer Pods than its desired replica count: `2/3`.

The ReplicaSet controller detects the missing Pod and creates a replacement, which the Scheduler assigns to a suitable Node, where the kubelet starts its containers.

![[kubernetes-cluster-scheduler-pod-node-relationship-diagram.png]]

The result?

```text
ReplicaSet
    Pod 1
    Pod 3
    Pod 4  <- Replacement
```

We're back to `3/3` Pods.

> [!IMPORTANT]
> The ReplicaSet doesn't repair the deleted Pod. 
> Instead, a **new Pod** is created to replace the missing one.

This is an example of Kubernetes continuously working to maintain our desired state.

> [!TIP]- ReplicaSets work in both directions
> A ReplicaSet doesn't just replace missing Pods. It also removes excess Pods when the desired replica count decreases.
>
> For example, changing `replicas: 3` to `replicas: 2` causes the ReplicaSet Controller to remove one Pod.
>
> This is another example of **reconciliation**, where Kubernetes continuously works to make the actual state match the desired state.

However, an application can crash without the Pod itself disappearing.

```text
ReplicaSet
    Pod 1 - WORKING
    Pod 2 - CONTAINER CRASHED
    Pod 3 - WORKING
```

Since Pod 2 still exists, the **kubelet** can restart its failed container according to its restart policy. The Scheduler isn't needed because the Pod is already assigned to a Node.

> [!warning]- Automatic recovery, so what can go wrong then?  
> If a container repeatedly crashes after restarting, the kubelet introduces increasing delays between restart attempts, potentially resulting in a status such as `CrashLoopBackOff`.
> 
> We'll explore this further in our upcoming troubleshooting exercises.

So far, we've explored how Kubernetes handles missing Pods and crashed containers. These examples assume the Node itself is still running.

---

# What Happens When a Node Fails?

Imagine our Pods are distributed across two Worker Nodes.

```text
Worker Node 1 (UNAVAILABLE)
	Kubelet
	    Pod 1 (LOST)
	    Pod 2 (LOST)

Worker Node 2
	Kubelet
	    Pod 3
```

If Worker Node 1 becomes unavailable, its kubelet may lose communication with the Control Plane, leaving Pod 1 and Pod 2 affected. Depending on where the application stores its data, recovery can become increasingly challenging.

**How does it work?**
Kubernetes detects Node failures through the **Node Controller**, which monitors health updates sent by each Node's kubelet. If a Node stops responding, Kubernetes marks it as unreachable, and its Pods may eventually be evicted.

The **ReplicaSet Controller** detects that fewer active Pods remain than desired and creates replacements. The **Scheduler** assigns these new Pods to suitable Nodes, where the **kubelet** starts their containers.

For example:

```
Worker Node 1
    Unavailable

Worker Node 2
    Pod 3
    Pod 4
    Pod 5
```

This assumes Worker Node 2 has enough resources to run the additional Pods and meets their scheduling requirements.

> [!important] Important  
> Kubernetes doesn't replace Pods immediately when a Node fails. Detection and replacement can take time, and new Pods are created rather than migrated between Nodes.

> [!NOTE]- Taints & Tolerations (deep dive)
> When a Node becomes unreachable, Kubernetes adds a **Taint** to it.
> A **Toleration** determines whether a Pod can tolerate that taint and for how long.
>
> By default, most Pods tolerate an unreachable Node for 5 minutes before Kubernetes begins evicting them, allowing replacement Pods to be created on healthy Nodes.
> 
> Read more: https://v1-36.docs.kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/

---

# Putting Everything Together

Let's revisit the entire process.

When we create a Deployment with 3 replicas:
1. The **Deployment** manages a ReplicaSet.
2. The **ReplicaSet** creates and maintains the desired number of Pods.
3. The **Scheduler** assigns unscheduled Pods to suitable Nodes.
4. The **kubelet** on each assigned Node ensures the Pod's containers are started and managed.
5. Kubernetes controllers continuously work to reconcile the actual state with the desired state.

![[kubernetes-pod-lifecycle-and-management-diagram.png|700]]
*Figure: C-M has been omitted for clarity*

Each component has a different responsibility, but together they allow Kubernetes to manage our application across the cluster.

And now we can distinguish between two important situations:

| Failure | What happens? |
|---|---|
| A Pod is deleted | ReplicaSet creates a replacement |
| A container crashes | kubelet can restart the container |
| A Node becomes unavailable | Kubernetes may eventually replace affected Pods on available Nodes |
| A Pod cannot be scheduled | It remains Pending until scheduling becomes possible |
| A container repeatedly crashes | It may enter CrashLoopBackOff |

These are exactly the kinds of situations we'll investigate next.

---
# Exploring the Bigger Picture

Now it's time to learn how to investigate what's happening inside the cluster and troubleshoot problems.

Remember some of the commands we've already practiced?

```bash
kubectl get nodes
kubectl get deployments
kubectl get replicasets
kubectl get pods -o wide
```

These commands give us a useful overview of our cluster. We can see which Nodes are available, how many replicas our Deployments expect, which Pods exist, and where they're running.

And when we want to investigate a particular resource more closely, we can use `describe`:

```bash
kubectl describe deployment <deployment-name>
kubectl describe rs <replicaset-name>
kubectl describe pod <pod-name>
kubectl describe node <node-name>
```

This gives us additional information about a resource, including its configuration, conditions, and events. This is something we will use a lot for troubleshooting.

---
## What Makes This Module Different?

This is where things start to get interesting. We've spent quite a bit of time learning about Kubernetes and its different parts, but what happens when something doesn't work as expected? In this module, we'll put what we've learned into practice and start figuring out how to identify and solve problems on our own.

---
# What's Next?

Before moving on, test your knowledge.

Continue on: [[Infrastructure/Kubernetes/module-03/Kubernetes - Knowledge Check 04]]