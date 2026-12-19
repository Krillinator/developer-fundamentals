---
icon: LiBook
---
# Table of Contents

1. [[#Overview|Overview]]
2. [[#Introduction|Introduction]]
3. [[#Understanding Red Hat OpenShift|Understanding Red Hat OpenShift]]
4. [[#Understanding Hybrid Cloud|Understanding Hybrid Cloud]]
5. [[#OpenShift Architecture|OpenShift Architecture]]
6. [[#Understanding OKD|Understanding OKD]]
7. [[#What's Next?|What's Next?]]

---

# Overview

![[Logotype_RH_OpenShiftContainerPlatform_wLogo_CMYK_Black.jpg]]

In this lesson, we'll introduce **Red Hat OpenShift**, an application platform built on Kubernetes. We'll explore how it extends Kubernetes, understand its architecture, and learn about its open-source foundation, **OKD**.

---

# Introduction

We know that Docker helps build container images, registries store those images, and monitoring tools help track application performance.

But what if these capabilities were provided together as part of a single platform?

Unlike tools that simply work alongside Kubernetes, OpenShift is built directly on Kubernetes and extends its capabilities.

---

# Understanding Red Hat OpenShift

**Red Hat OpenShift** is a hybrid cloud enterprise Kubernetes application platform developed by Red Hat.

While Kubernetes primarily focuses on container orchestration, OpenShift provides additional tools for managing the entire application lifecycle, from building and deploying applications to monitoring and logging.

For example, OpenShift provides capabilities for:
- **Building applications** and container images.
- **CI/CD** to automate development and deployment.
- **Monitoring and logging** to observe applications.
- **Container registries** to store and distribute images.
- **Developer tools** to simplify application management.

The important distinction is that **OpenShift isn't simply another tool that works with Kubernetes. It's a platform built on top of Kubernetes.**

Kubernetes remains responsible for orchestrating containers, while OpenShift provides additional services around it.

> [!NOTE]- What Is an Application Platform?  
> An **application platform** provides tools and services that help developers build, deploy, run, and manage applications.
> 
> Instead of configuring every tool separately, developers can use capabilities provided by the platform.

---

# Understanding Hybrid Cloud

A hybrid cloud combines different computing environments, such as an organization's own servers and cloud infrastructure. OpenShift is described as a hybrid cloud platform.

For example, a company might run some applications on servers inside its own building while running others in a public cloud such as AWS or Azure.

|Environment|Description|
|---|---|
|**On-premises**|Infrastructure hosted and managed within an organization's own facilities|
|**Cloud**|Infrastructure provided by a cloud provider|
|**Hybrid cloud**|Combines on-premises and cloud environments|

OpenShift can run in both on-premises and cloud environments, allowing organizations to use a consistent application platform across different infrastructure. This can make it easier to manage applications across multiple environments.

---

# OpenShift Architecture

Now that we understand what OpenShift provides, let's explore how its architecture is organized.
OpenShift builds on the same fundamental concepts as Kubernetes, including control plane components, worker Nodes, Pods, and Services. However, it introduces additional layers of functionality.

The architecture can be divided into several parts:

|Layer|Purpose|
|---|---|
|**Infrastructure and Operating System**|Provides the servers and operating systems running the cluster|
|**Kubernetes**|Handles container orchestration|
|**Cluster Services**|Provides monitoring, networking, registries, and other cluster capabilities|
|**Platform Services**|Supports CI/CD, logging, and service communication|
|**Application Services**|Provides tools and runtimes for developing applications|
|**Developer Services**|Provides CLI tools, IDE integrations, and extensions|

OpenShift provides tools that make application development easier, including support for different programming languages, runtimes, and databases. It also offers developer tools such as command-line interfaces and integrations with development environments. For example, OpenShift provides its own command-line interface called `oc`.

Similar to `kubectl`, it allows developers to interact with an OpenShift cluster.

``` shell
oc get pods
```

This command lists Pods, just like:

``` shell
kubectl get pods
```

However, `oc` also includes commands for OpenShift-specific features.

> [!IMPORTANT]- Does OpenShift Replace Kubernetes Components?  
> No. OpenShift still relies on Kubernetes for container orchestration. Components such as the API Server, Scheduler, kubelet, and controllers continue to play their familiar roles.
> 
> OpenShift extends this foundation with additional tools and services.

---

# Understanding OKD

**OKD (Origin Kubernetes Distribution)** is the free, open-source community distribution that serves as the upstream project for **Red Hat OpenShift**. It builds on Kubernetes by adding tools for application development, deployment, monitoring, and management. 

While OKD is maintained by the open-source community, Red Hat OpenShift is the commercial enterprise product that provides official support, tested releases, and additional services.

|                 | OKD                    | Red Hat OpenShift                 |
| --------------- | ---------------------- | --------------------------------- |
| **Type**        | Community distribution | Commercial enterprise platform    |
| **Open-source** | Yes                    | Built on open-source technologies |
| **Cost**        | Free to use            | Commercial subscription           |
| **Support**     | Community              | Official Red Hat support          |
| **Foundation**  | Kubernetes             | Kubernetes                        |

A useful comparison is the relationship between the **Linux kernel** and Linux distributions such as Fedora and Red Hat Enterprise Linux. The kernel provides the foundation, while distributions add software and tools around it. Similarly, Kubernetes provides the orchestration foundation, while OKD and OpenShift extend it into a broader application platform.

---

# What's Next?

Next, we'll take a closer look at the relationship between Kubernetes and OpenShift, including their similarities and differences.

Continue on: [[Kubernetes - Kubernetes VS OpenShift (theory)]]