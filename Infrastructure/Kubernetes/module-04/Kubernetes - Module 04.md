---
icon: LiWorkflow
---
# Overview

![[kubernetes-banner.jpg]]


In Module 02, we learned how Kubernetes manages containerized applications using **Pods, ReplicaSets, Deployments, and Services**. We also explored how to create these resources using `kubectl` and YAML configuration files.

We now know how to deploy an application, scale its replicas, and expose it through a Service.

But what happens when something goes wrong? Consider:
* crashes
* container fails to start
* deploying new versions

In this module, we'll explore how Kubernetes manages applications after they've been deployed.

We'll begin by investigating application failures and learning how to troubleshoot Pods using commands we've already practiced. We'll intentionally break our applications, observe how Kubernetes responds, and explore how to identify and resolve common problems.

From there, we'll introduce **health checks**, allowing Kubernetes to determine whether an application is ready to receive traffic or needs to be restarted.

We'll also explore how to update applications using **rolling updates and rollbacks**, scale applications automatically based on resource usage, and manage configuration using **ConfigMaps and Secrets**.

Finally, we'll introduce how Kubernetes applications can connect to external services without hardcoding connection details into their container images.

By the end, the goal isn't just to deploy applications. It's to understand **how Kubernetes helps us keep them running, update them safely, and recover when something goes wrong**.

---
# Goals

After completing this module, you should be able to:
- Troubleshoot application and Pod failures using `kubectl`
- Understand Pod lifecycles, restart behavior, and health checks
- Perform **rolling updates and rollbacks**
- Configure **Horizontal Pod Autoscaling (HPA)**
- Understand resource requests and limits
- Manage application configuration using **ConfigMaps and Secrets**
- Explain how applications connect to external services


---

## Recap: ReplicaSets

![[Infrastructure/Kubernetes/res/svg/resources/labeled/rs.svg|150]]

In Module 02, we learned that a **ReplicaSet** ensures a specified number of Pod replicas are running.

For example, if a Deployment specifies **3 replicas**, the ReplicaSet works to maintain 3 Pods.
- If a Pod is deleted or fails, the ReplicaSet creates a replacement.
- If we increase the replica count, the ReplicaSet creates additional Pods.
- If we decrease the replica count, the ReplicaSet removes excess Pods.

![[kubernetes-deploy-replicaset-pod-diagram.png|249]]

Remember that **Deployments manage ReplicaSets**, while ReplicaSets maintain the desired number of Pods.

A ReplicaSet maintains the desired number of Pods, but it doesn't guarantee that the applications inside them are healthy. **So what does?**

---
# What's Next?

Now that we understand how **Deployments** and **ReplicaSets** manage our Pods, let's take a look at the bigger picture.

We've already explored the **Scheduler**, **Nodes**, and **kubelet**, but how do they all work together when running our applications?

In the next section, we'll connect these concepts and revisit their individual responsibilities.

This will help us understand what happens when **containers crash, Pods disappear, or Nodes become unavailable**.

Continue on: [[Kubernetes - Kubernetes VS OpenShift (theory)]]