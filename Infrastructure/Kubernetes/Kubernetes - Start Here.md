---
icon: LiGoal
unDraw color: "#6c63ff"
---
# Table of Contents

1. [[#Introduction to Kubernetes & OpenShift|Introduction to Kubernetes & OpenShift]]
2. [[#Why Kubernetes?|Why Kubernetes?]]
3. [[#What Does Kubernetes Actually Do?|What does it do?]]
4. [[#Beyond Kubernetes|Beyond Kubernetes]]
5. [[#Run Kubernetes Anywhere|Flexibility]]
6. [[#Hands-On Learning|Practice Modules]]
7. [[#Prerequisites|Prerequisites]]
8. [[#Learning Objectives|Learning Objectives]]
9. [[#Course Structure|Course Structure]]
10. [[#What's Next?|What's Next?]]

---
# Introduction to Kubernetes & OpenShift

![[kubernetes-banner.jpg]]

> [!NOTE]- kubectl Version
> This course uses **kubectl v1.36.1**.
>
> Your version may differ, so some commands, fields or help text may change over time.
>
> When working with Kubernetes, use the built-in documentation such as `kubectl explain` and `--help`, and refer to the official Kubernetes documentation for the latest changes and deprecations:
>
> - **Kubernetes Documentation:** https://kubernetes.io/docs/
> - **Deprecation Guide:** https://kubernetes.io/docs/reference/using-api/deprecation-guide/

We've already seen how **Docker** can package an application and its dependencies into **containers**, making it easier to run the same application across different environments. 

We then took those containers beyond a single Docker host and introduced **container orchestration** with **Docker Swarm**, allowing multiple machines to work together as a cluster.

![[docker-swarm.png|348]]

But **Docker Swarm** was only our first introduction to orchestration. 
We're now going to explore **Kubernetes**, an open-source container orchestration platform designed to automate the deployment, scaling and management of containerized applications.

Many of the problems will feel familiar: applications need to be distributed across machines, scaled when necessary, updated without unnecessary downtime and recovered when something fails. 

![[kubernetes-intro-failed-pods.png|307]]
*Figure: An unhealthy Pod hosting a running application container.*

Kubernetes gives us another way of solving these problems and introduces a much larger ecosystem around them.

---

# Why Kubernetes?

Containerization isn't a new idea, but the release of **Docker in 2013** played a major role in making containers much more accessible to developers. As containers became increasingly common, another problem became more important: 
*How do we manage all of these containers when applications grow beyond a single machine?* 

Running a few containers manually is manageable. Running many containers across multiple machines while dealing with failures, updates, networking and scaling is a very different problem.

This is where **container orchestration** becomes important.

Kubernetes was originally developed at Google and later released as an open-source project. Today it sits at the center of a much larger **cloud-native ecosystem**, with technologies for networking, security, monitoring, service meshes and application platforms built around it.

In this course, we're going to explore both Kubernetes itself and some of that surrounding ecosystem.

---

# What Does Kubernetes Actually Do?

**We've already established the problem:** as the number of containers and machines grows, managing everything manually becomes increasingly difficult. **Kubernetes acts as the orchestrator that manages this for us.**

![[kubernetes-from-containers-to-kubernetes-diagram 1.png|394]]
*Architecture is simplified for clarity*

In the diagram above, we start with several **containerized workloads** that need somewhere to run. Kubernetes sits between those workloads and the machines that provide the resources needed to run them.

Those machines are called **nodes**.

![[Infrastructure/Kubernetes/res/svg/infrastructure_components/labeled/node.svg|150]]

A node is simply a **computer that Kubernetes can use to run our applications**. A node could be a physical computer, but it is commonly a virtual machine running locally or in the cloud.

Just like the Ubuntu Server VMs in our Docker Swarm setup became nodes, Kubernetes also uses nodes as the machines that make up its cluster and provide resources for running applications.

![[node-summary-diagram-overview.png]]

So the idea of a node isn't new to us. 
We've already used multiple machines as nodes in Docker Swarm. Kubernetes follows the same basic principle, but organizes and manages those nodes using its own architecture. 

**And for its roles and responsibilities?**
We've already seen this separation of responsibilities with **Docker Swarm**. 
The **manager** coordinated the cluster, decided where tasks should run and maintained the desired state, while the **worker nodes** provided the machines where those tasks and their containers actually ran. 

![[docker-swarm-explained-diagram.png]]

Kubernetes follows a similar overall idea, but uses different terminology and architecture. Instead of a Swarm manager coordinating worker nodes, Kubernetes has a **Control Plane** that coordinates the cluster, while **worker nodes** provide the resources where our application workloads run.

When multiple nodes are managed together by Kubernetes, they form a **Kubernetes cluster**.

**Many unanswered questions..**
We'll explore **Kubernetes architecture**, the resources Kubernetes uses to represent applications, how those resources can be described using **YAML**, and how we interact with a cluster using **kubectl**.

What happens if we want several copies running? What happens when demand increases? How can we update an application without stopping everything at once? And how should applications receive configuration or sensitive information?

Those questions will introduce concepts such as **ReplicaSets, autoscaling, rolling updates, ConfigMaps, Secrets and Service Bindings**. Some of which already sound familiar coming from the previous module. We'll dive deeper into their meaning later.

---

# Beyond Kubernetes

Kubernetes itself is only part of the picture.

A large ecosystem of tools and platforms has developed around it. Later in the course, we'll explore **Red Hat OpenShift**,

![[openshift-logo.png|235]]

an application platform built around Kubernetes, and **Istio**, 

![[istio-logo.jpeg|238]]

which introduces us to the idea of a service mesh.

We'll also encounter **Operators**, which provide a way of automating the management of applications running on Kubernetes.

The goal isn't to master every tool in the Kubernetes ecosystem immediately. It's to understand **where these technologies fit and what problems they're trying to solve**.

---

# Run Kubernetes Anywhere

Kubernetes is **open source** and isn't tied to one particular cloud provider.

It can be used with:
- Local development environments
- Private infrastructure
- Public cloud platforms
- Hybrid cloud environments

This portability is an important part of the cloud-native approach. Applications can be described and managed using Kubernetes concepts without designing everything around one particular infrastructure provider.

---

# Hands-On Learning

![[undraw_fill-the-blank_n29z.svg|312]]

A large part of this course will be practical. We'll use hands-on labs to apply the concepts as they're introduced rather than only reading about them. 

Our previous Docker work will be useful here. We're not starting again from zero: concepts such as containers, images, registries, clusters, scaling, desired state and orchestration already give us a foundation for understanding what Kubernetes is doing.

---

# Prerequisites

Before getting started, there are a few things that will make the course easier to follow. 
You don't need to be an expert in any of these areas, but having a basic understanding will help you along the way:
- Basic knowledge of terminal and shell commands
- Familiarity with Docker and containers *([[Docker - Start Here]])*

---

# Learning Objectives

After completing this course, you should be able to:
- Build and run containers using Docker.
- Understand how Kubernetes works.
- Deploy and expose applications.
- Manage application configuration and storage.
- Scale, update, and troubleshoot applications.
- Understand the basics of application security.
- Explore OpenShift, Operators, and Istio.
- Navigate documentation and continue learning independently.

---

# Course Structure

The course is divided into four modules. We'll begin with container fundamentals before moving into Kubernetes architecture, application management and finally the wider Kubernetes ecosystem.

---

# What's Next?

We know what direction the course is taking, but before we start writing YAML or deploying applications, we need to understand the system we're about to use.

So we'll start with the fundamental question:

> **What exactly is Kubernetes, and how does it manage containerized applications?**

Glossary:
* [:LiBook:] The Book symbol are for theoretical lectures
* [:LiTestTubeDiagonal:] The Diagonal Test Tube are for hands-on practical lectures

**Module 01 - Docker Recap** (START HERE)
1. [[Kubernetes - Understanding the Benefits of Containers (theory)]]
2. [[Kubernetes - Hands-On Container Practice 01]]
3. [[Kubernetes - Knowledge Check 01]]

**Module 02 - The Components of Kubernetes**
1. [[Kubernetes - Module 02]]
2. [[Kubernetes - Kubernetes Components (theory)]]
3. [[Kubernetes - Kubernetes Objects (theory)]]
4. [[Kubernetes - Kubernetes Workloads (theory)]]
5. [[Kubernetes - Installation]]
6. [[Kubernetes - Hands-On kubectl Practice 02]]
7. [[Kubernetes - Exploring Our Kubernetes Cluster]]
8. [[Kubernetes - Hands-On Cluster Exploration Practice 03]]
9. [[Kubernetes - Deploying Our Applications]]
10. [[Kubernetes - Hands-On Deployment & Service Practice 04]]
11. [[Kubernetes - Knowledge Check 02]]
12. [[Kubernetes - Imperative vs Declarative (theory)]]

**Module 03 - Managing & Securing Applications in Kubernetes**
1. [[Kubernetes - Module 03]]
2. [[Kubernetes - Understanding Pod Management (theory)]]
3. [[Kubernetes - Knowledge Check 04]]
4. [[Kubernetes - Troubleshooting]]
5. [[Kubernetes - Horizontal Pod Autoscaling]]
6. [[Kubernetes - Knowledge Check 05]]
7. [[Kubernetes - Hands-On Horizontal Pod Autoscaling Practice 04]]
8. [[Kubernetes - Rolling Updates]]
9. [[Kubernetes - Hands-On Rolling Updates Practice 05]]
10. [[Kubernetes - Config Maps & Secrets]]
11. [[Kubernetes - Hands-On Config Maps & Secrets Practice 06]]
12. [[Kubernetes - Securing Secrets (theory)]]
13. [[Kubernetes - Volumes]]
14. [[Kubernetes - Hands-On Managing Secrets Practice 07]]
15. [[Kubernetes - Service Binding]]
16. [[Kubernetes - Hands-on Service Binding Practice 08]]
17. [[Kubernetes - Knowledge Check 06]]

**Module 04 - The Kubernetes Ecosystem & OpenShift**
1. [[Kubernetes - Module 04]]
2. [[Kubernetes - Ecosystem (theory)]]
3. [[Kubernetes - Introduction To OpenShift (theory)]]
4. [[Kubernetes - Kubernetes VS OpenShift (theory)]]
5. [[Kubernetes - OpenShift Builds (theory)]]
6. [[Kubernetes - OpenShift Operators (theory)]]
7. [[Kubernetes - Istio (theory)]]
8. [[Kubernetes - Hands-on OpenShift Web Console Practice 09]]
9. [[Kubernetes - Hands-on Operators Practice 10 (optional)]]
10. [[Kubernetes - Hands-on Istio Practice 11 (optional)]]
11. [[Kubernetes - Knowledge Check 07]]
12. [[Kubernetes - Summary]]

**Commands**
1. [[Kubernetes - Commands 02]]
2. [[Kubernetes - Commands 03]]
3. [[Kubernetes - Commands 04]]

---

### Credits 
Icons from: https://github.com/kubernetes/community/tree/main/icons
Banners from: https://undraw.co/