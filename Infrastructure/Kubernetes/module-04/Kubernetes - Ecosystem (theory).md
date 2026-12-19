---
icon: LiBook
---
# Table of Contents

1. [[#Overview|Overview]]
2. [[#Introduction|Introduction]]
3. [[#Why Does Kubernetes Need an Ecosystem?|Why Does Kubernetes Need an Ecosystem?]]
4. [[#Understanding the CNCF|Understanding the CNCF]]
5. [[#Exploring the Cloud Native Trail Map|Exploring the Cloud Native Trail Map]]
6. [[#Exploring the CNCF Landscape|Exploring the CNCF Landscape]]
7. [[#Examples of Kubernetes Ecosystem Tools|Examples of Ecosystem Tools]]
8. [[#What's Next?|What's Next?]]

---

# Overview

![[undraw_mind-map_i9bv.svg|336]]

In this lesson, we'll explore the **Kubernetes ecosystem** and understand why Kubernetes relies on additional tools for cloud-native development.

We'll also introduce the **Cloud Native Computing Foundation (CNCF)** and explore two resources that help us discover tools within this growing ecosystem.

---

# Introduction

Until now, we've used Kubernetes to deploy, manage, and scale containerized applications.

However, Kubernetes doesn't provide every tool needed to develop and operate applications.

For example, we've already used **Docker** to build container images and a **container registry** to store them.

---

# Why Does Kubernetes Need an Ecosystem?

Kubernetes focuses primarily on **container orchestration**, which involves deploying, scheduling, scaling, and managing containerized applications. Unlike an all-inclusive **Platform as a Service (PaaS)**, Kubernetes doesn't provide every development and operational tool out of the box. Instead, it offers a flexible foundation where developers can choose additional tools based on their needs.

For example, developing and running an application might involve:

|Task|Purpose|
|---|---|
|Containerization|Package applications into container images|
|Container registries|Store and distribute images|
|CI/CD|Automate building, testing, and deployment|
|Orchestration|Deploy and manage containers|
|Monitoring|Track application performance|
|Logging|Collect and investigate application logs|

Kubernetes handles orchestration, while other tools support the remaining tasks.

Together, these tools form the **Kubernetes ecosystem**.

> [!NOTE]- Why Not Include Everything in Kubernetes?  
> Including every feature directly in Kubernetes would create a much larger and more complex platform.
> 
> Instead, Kubernetes focuses on orchestration and allows developers to choose tools for other tasks.
> 
> This provides greater flexibility without requiring everyone to use the same development tools.

---

# Understanding the CNCF

The **Cloud Native Computing Foundation (CNCF)** is an organization that hosts Kubernetes and supports many other open-source cloud-native projects.

![[cloud-native-computing-foundation.png]]

Its goal is to help organizations develop and operate applications using cloud-native technologies. This commonly involves containers, microservices, automation, and scalable infrastructure.

The CNCF provides resources to help developers understand the available technologies and how they fit together.

Two particularly useful resources are:

- **Cloud Native Trail Map:** Shows the different stages of cloud-native development.
- **CNCF Landscape:** Provides an overview of available cloud-native tools and projects.

Let's explore both.

---

# Exploring the Cloud Native Trail Map

The **Cloud Native Trail Map** illustrates the different stages involved in adopting cloud-native technologies. This demonstrates that container orchestration is only one part of the development process.

![[CNCF_TrailMap_latest.png]]
_Source:_ https://github.com/cncf/trailmap

For example, organizations also need tools for containerization, CI/CD, monitoring, and other tasks. Notice that **Kubernetes appears in the orchestration and application definition stage**.

This demonstrates why Kubernetes needs an ecosystem rather than attempting to handle every task itself.

> [!IMPORTANT] Kubernetes Is Only One Piece  
> Kubernetes manages containerized applications, but building and operating those applications involves many other tasks. Meanwhile, the Cloud Native Trail Map helps guiding where Kubernetes fits into the larger development process.

---

# Exploring the CNCF Landscape

Another useful resource is the **CNCF Landscape**, an interactive collection of cloud-native technologies.

Visit: [https://landscape.cncf.io/](https://landscape.cncf.io/)

The landscape includes both open-source and commercial tools organized into different categories.

These categories include technologies for:

- Container runtimes and orchestration
- CI/CD and automation
- Monitoring and observability
- Networking and service communication
- Security and configuration

The number of available tools can seem overwhelming, but that's also what makes the ecosystem useful. Developers choose technologies that fit their applications instead of relying on a single platform to provide everything.

As cloud-native development evolves, new tools and projects continue to expand the ecosystem. 

**So..?**
Kubernetes is the orchestration platform, while the CNCF Landscape shows the much larger collection of technologies that can work alongside it. You don't install the CNCF Landscape itself, and you certainly don't install everything listed there. Look at it as a collection of useful technologies that can be used and help with development.

---

# Examples of Kubernetes Ecosystem Tools

We've already worked with several technologies that support Kubernetes.

Let's look at some examples:

|Tool|Purpose|
|---|---|
|**Docker**|Builds container images|
|**Container registries**|Store and distribute container images|
|**Metrics Server**|Provides CPU and memory metrics for autoscaling|
|**Red Hat OpenShift**|Extends Kubernetes with application platform features|
|**Istio**|Manages communication between microservices|

Remember that not every tool in the Kubernetes ecosystem is part of Kubernetes itself.

For example, Docker builds our container images, while Kubernetes manages the containers created from those images.

Similarly, **Istio** adds capabilities for managing communication between services, while **OpenShift** provides a broader platform built around Kubernetes.

We'll explore OpenShift and Istio in more detail throughout this module.

---

# What's Next?

We've learned why Kubernetes relies on an ecosystem and how the **CNCF** helps developers discover cloud-native technologies.

We've also explored the Cloud Native Trail Map and CNCF Landscape, which demonstrate how many different tools contribute to cloud-native development.

Next, we'll introduce **Red Hat OpenShift**, a platform built on Kubernetes that provides additional tools for developing, deploying, and managing applications.

Continue on: [[Kubernetes - Introduction To OpenShift (theory)|Introduction to OpenShift]]