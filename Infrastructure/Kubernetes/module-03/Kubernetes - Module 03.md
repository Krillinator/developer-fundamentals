---
icon: LiWorkflow
---
# Overview

![[kubernetes-banner.jpg]]


In Module 02, we learned how Kubernetes manages containerized applications using **Pods, ReplicaSets, Deployments, and Services**. We also explored how to create these resources using `kubectl` and YAML configuration files.

We now know how to deploy an application, scale its replicas, and expose it through a Service.

But what happens when something goes wrong? Consider the following:
* container or application related crashes
* container fails to start
* deploying new versions

We'll begin by investigating application failures and learning how to troubleshoot Pods using commands we've already practiced. We'll intentionally break our applications, observe how Kubernetes responds, and explore how to identify and resolve common problems.

From there, we'll introduce **health checks**, allowing Kubernetes to determine whether an application is ready to receive traffic or needs to be restarted.

We'll also explore how to update applications using **rolling updates and rollbacks**, scale applications automatically based on resource usage, and manage configuration using **ConfigMaps and Secrets**.

Lastly, we'll introduce how Kubernetes applications can connect to external services without hardcoding connection details into their container images.

By the end, the goal isn't just to deploy applications. It's to understand **how Kubernetes helps us keep them running, update them safely, and recover when something goes wrong**.

---

## Recap: ReplicaSets

Let's talk about ReplicaSets again.

![[Infrastructure/Kubernetes/res/svg/resources/labeled/rs.svg|102]]

In Module 02, we learned that a **ReplicaSet** ensures a specified number of Pod replicas are running. The ReplicaSet we used was specified within the Deployment configuration YAML file.

This so that: if a Deployment specifies **3 replicas**, the ReplicaSet then works to maintain 3 Pods. Additionally:
- If a Pod is deleted or fails, it creates a replacement.
- If we increase the replica count, it creates additional Pods.
- If we decrease the replica count, it removes excess Pods.

![[kubernetes-deploy-replicaset-pod-diagram.png|249]]

**Summary**
**Deployments manages ReplicaSets**, while ReplicaSets maintain the desired number of Pods.
A ReplicaSet maintains the desired number of Pods, but it doesn't guarantee that the applications inside them are healthy. **So what does?**

---
# What's Next?

Now that we understand how **Deployments** and **ReplicaSets** manage our Pods, let's take a look at the bigger picture.

We've already explored the **Scheduler**, **Nodes**, and **kubelet**, but how do they all work together when running our applications?

In the next lesson, we will connect these concepts. Which will help us understand what happens when **containers crash, Pods disappear, or Nodes become unavailable**.

Continue on: [[Infrastructure/Kubernetes/module-03/Kubernetes - Understanding Pod Management (theory)]]