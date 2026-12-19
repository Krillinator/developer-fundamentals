---
icon: LiBook
---
# Table of Contents

1. [[#Overview|Overview]]
2. [[#Introduction|Introduction]]
3. [[#Similarities Between Kubernetes and OpenShift|Similarities Between Kubernetes and OpenShift]]
4. [[#Differences Between Kubernetes and OpenShift|Differences Between Kubernetes and OpenShift]]
5. [[#Understanding the OpenShift CLI|Understanding the OpenShift CLI]]
6. [[#Understanding the Web Console|Understanding the Web Console]]
    - [[#Exploring the Learning Resources|Exploring the Learning Resources]]
7. [[#Understanding OpenShift Projects|Understanding OpenShift Projects]]
    - [[#Working with Projects|Working with Projects]]
8. [[#Understanding Deployments and DeploymentConfigs|Understanding Deployments and DeploymentConfigs]]
9. [[#Deploying Applications|Deploying Applications]]
10. [[#Managing Applications|Managing Applications]]
11. [[#What's Next?|What's Next?]]

---

# Overview

![[Logotype_RH_OpenShiftContainerPlatform_wLogo_CMYK_Black.jpg]]

In this lesson, we'll compare **Kubernetes** and **Red Hat OpenShift** to understand their similarities and differences. We'll explore their command-line tools, web console, Projects, deployment resources, and approaches to developing and managing applications.

---

# Introduction

**OpenShift is an application platform built on Kubernetes**, providing additional tools for developing, deploying, and managing containerized applications.

Since OpenShift uses Kubernetes underneath, many concepts we've already covered remain the same. However, OpenShift also introduces additional features that make certain development and operational tasks easier.

Let's explore what these platforms have in common and where they differ.

---

# Similarities Between Kubernetes and OpenShift

Both Kubernetes and OpenShift provide **container orchestration**, allowing developers to deploy, manage, and scale containerized applications. 

Since OpenShift is built on Kubernetes, it supports the same resources, such as **Pods, Deployments, Services, ConfigMaps, and Secrets**, along with the underlying Kubernetes components.

> [!NOTE]- Is OpenShift a Different Orchestration System?  
> No. OpenShift uses Kubernetes for container orchestration.
> 
> The main difference is that OpenShift provides additional tools and services around Kubernetes, creating a more integrated application platform.

---

# Differences Between Kubernetes and OpenShift

Although both platforms share the same Kubernetes foundation, **Kubernetes is an open-source project**, while **Red Hat OpenShift is a commercial enterprise platform** that provides additional capabilities for building, monitoring, securing, and managing applications. 

Kubernetes offers greater flexibility when choosing tools, while OpenShift takes a more **opinionated approach** with integrated features and recommended workflows.

> [!NOTE]- What Does Opinionated Mean?  
> An **opinionated platform** provides recommended ways of performing certain tasks instead of leaving every decision to the developer.
> 
> This can simplify development and management, but it may also introduce additional conventions and restrictions.

---

# Understanding the OpenShift CLI

We've already used `kubectl` to interact with Kubernetes clusters through the terminal.

OpenShift provides its own command-line interface called `**oc**`, which supports standard Kubernetes commands alongside additional OpenShift-specific functionality.

For example, listing Pods with Kubernetes:

``` shell
kubectl get pods
```

In the previous lesson we saw that with OpenShift, we can use:

``` shell
oc get pods
```

Both commands retrieve Pods from the current Namespace.

However, `oc` also includes commands for managing OpenShift-specific resources, such as Builds, BuildConfigs, ImageStreams, and Projects.

For example:

``` shell
oc get builds
```

This lists OpenShift Build resources in the current Project.

> [!TIP]- Exploring the OpenShift CLI  
> Just like `kubectl`, we can explore the available commands using:
> 
> ```
> oc help
> ```
> 
> To learn more about a particular command:
> 
> ```
> oc get -h
> ```

---

# Understanding the Web Console

Kubernetes can be managed through command-line tools, APIs, and optional graphical interfaces, such as the separately installed Kubernetes Dashboard.

Documentation and lesson is readily available at:
https://developers.redhat.com/learning/learn:openshift:foundations-openshift/resource/resources:overview-web-console

OpenShift provides an **integrated web console** that allows developers and administrators to interact with applications and cluster resources through a graphical interface.

For example, the console can be used to:
- View and manage Pods, Deployments, and Services.
- Create and deploy applications.
- Monitor application and cluster performance.
- Investigate problems and inspect logs.
- Manage builds and other OpenShift resources.

In modern OpenShift versions, the console provides a unified experience for development and administration, with available features depending on the user's permissions.

This makes it possible to perform many common tasks without using terminal commands.

## Exploring the Learning Resources

Since OpenShift provides many features, its web console also includes resources to help developers learn how to use the platform.

These can be accessed through the **question mark (?) icon** in the upper-right corner of the web console.

![[openshift-openshift-1-overview.png]]
*Figure: showcase built-in learning resources*

Depending on the OpenShift version and environment, available resources may include:

|Resource|Description|
|---|---|
|**Quick Starts**|Interactive tutorials that guide developers through tasks in the console.|
|**Documentation**|Official technical documentation for OpenShift.|
|**Guided Tour**|Introduces the main features and navigation of the console, when available.|
|**Learning Resources**|Additional tutorials and educational material.|

For example, **Quick Starts** provide step-by-step instructions that can be followed directly within the web console.

This is especially useful when learning OpenShift for the first time.

---

# Understanding OpenShift Projects

One important concept in OpenShift is the **Project**, which is how OpenShift organizes applications and resources within a cluster.

A Project is essentially an OpenShift representation of a Kubernetes **Namespace**, a concept we've already explored.

![[openshift-openshift-2-projects.png|516]]

Just like Namespaces, Projects allow developers to organize resources such as Pods, Deployments, Services, and ConfigMaps into separate groups.

![[openshift-openshift-3-projects.png]]

For example, imagine a company developing two applications:
- `website`
- `payment-service`

Each application could have its own Project, keeping its resources organized separately.

Projects also provide a way to manage access permissions and resource limits for different teams or applications.

> [!NOTE]- Projects vs Namespaces  
> In Kubernetes, we use **Namespaces** to organize resources within a cluster.
> 
> In OpenShift, we commonly work with **Projects**, which build on Kubernetes Namespaces and provide additional project-management features.
> 
> Projects don't automatically prevent all communication between applications. Network isolation depends on the cluster's network policies and configuration.

## Working with Projects

OpenShift allows developers to view and manage Projects through the web console or the `oc` CLI.

For example, we can list the available Projects using:

``` shell
oc get projects
```

To see which Project we're currently working in:

``` shell
oc project
```

We can also switch to another Project:

``` shell
oc project website
```

This changes the active Project for subsequent commands.

In the web console, Projects can be explored through the navigation menu. The exact location depends on the OpenShift version and your permissions.

Selecting a Project allows you to inspect its resources, configuration, and other available details.

---

# Understanding Deployments and DeploymentConfigs

OpenShift supports standard Kubernetes **Deployments**, which use ReplicaSets to manage Pods and application updates. It also introduced **DeploymentConfig**, a resource that uses ReplicationControllers and supports automated deployment triggers, such as changes to container images. 

However, **DeploymentConfig has been deprecated since OpenShift 4.14**, and standard Kubernetes Deployments are now recommended for new applications.

> [!WARNING]- DeploymentConfig Is Deprecated  
> DeploymentConfig is a legacy OpenShift resource. For new applications, use standard Kubernetes **Deployments**.
> 
> DeploymentConfigs may still appear in older projects and tutorials, so it's useful to recognize them.

---

# Deploying Applications

In previous lessons, we've deployed our `app-one` application by building a Docker image, pushing it to a container registry, and creating a Kubernetes **Deployment and Service**.

OpenShift offers another approach called **Source-to-Image (S2I)**, which builds container images directly from application source code, such as a GitHub repository, using a suitable builder image.

This allows developers to build applications within OpenShift without manually creating Docker images locally. We'll explore how OpenShift builds applications in more detail in the next lesson.

> [!NOTE]- Does OpenShift Automatically Create CI/CD Pipelines?  
> Not necessarily. OpenShift provides tools for building applications and implementing CI/CD workflows.
> 
> For example, **OpenShift Pipelines** can automate tasks such as building, testing, and deploying applications.
> 
> However, developers still need to define and configure the automation they want.

---

# Managing Applications

Once an application is deployed, developers need to monitor its performance, investigate problems, and manage updates. In Kubernetes, this can be done using `kubectl` and additional tools such as **Prometheus** and **Grafana**. 

OpenShift simplifies these tasks by providing **integrated monitoring** and a **web console** for managing applications and cluster resources. Ultimately, Kubernetes emphasizes flexibility, while OpenShift provides a more integrated application platform.

> [!NOTE]- What Are Prometheus and Grafana?  
> **Prometheus** is an open-source monitoring tool that collects and stores metrics, such as CPU usage, memory consumption, and application performance. 
> Read more: https://prometheus.io/
> 
> **Grafana** is a visualization tool that displays these metrics through interactive dashboards and graphs, making it easier to monitor applications and identify problems.
> Read more: https://grafana.com/

---

# What's Next?

We'll explore **OpenShift Builds** and how they automate the creation of container images. We'll introduce **BuildConfigs**, different build strategies such as **Docker and Source-to-Image (S2I)**, and how **build triggers** and **ImageStreams** help automate the build process.

Continue on: [[Kubernetes - OpenShift Builds (theory)]]