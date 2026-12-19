---
icon: LiBook
---
# Table of Contents

1. [[#Overview|Overview]]
2. [[#Introduction|Introduction]]
3. [[#Understanding Custom Resources|Understanding Custom Resources]]
4. [[#Understanding Custom Controllers|Understanding Custom Controllers]]
5. [[#Understanding Operators|Understanding Operators]]
6. [[#How Operators Work|How Operators Work]]
7. [[#When Are Operators Useful?|When Are Operators Useful?]]
8. [[#Understanding OperatorHub|Understanding OperatorHub]]
9. [[#What's Next?|What's Next?]]

---

# Overview

![[Logotype_RH_OpenShiftContainerPlatform_wLogo_CMYK_Black.jpg]]

In this lesson, we'll explore **Kubernetes Operators**, which automate the installation, configuration, and management of applications within a cluster. We'll learn about **Custom Resources**, **Custom Controllers**, and how **OpenShift OperatorHub** makes Operators easier to discover and install.

---

# Introduction

Applications often require ongoing maintenance, configuration, updates, and backups.
Kubernetes provides a powerful approach to automating these tasks through something called the **Operator pattern**.

---

# Understanding Custom Resources

We've already worked with built-in Kubernetes resources such as **Pods, Deployments, Services, and ConfigMaps**. Kubernetes also allows developers to extend its API by defining their own resource types.

These are called **Custom Resources (CRs)**. 
To create a new type of Custom Resource, we first define it using a **CustomResourceDefinition (CRD)**.

![[openshift-custom-resource-definitions-example.png]]
Figure: explaining CRD's. Source from: https://openshift.guide/getting-started/crds.html

For example, Kubernetes can manage **Pods** and **Deployments**, but doesn't know how to manage a database as a complete application. We can introduce a new resource type called `Database` using a **CustomResourceDefinition (CRD)**, allowing us to describe the database we want in YAML. A **Custom Controller** then reads this configuration and manages the necessary Kubernetes resources to make it happen.

OpenShift extends Kubernetes with additional resources, such as **Projects** for organizing resources into namespaces, **Routes** for exposing applications externally, and **BuildConfigs** for automating container image builds. These resources provide additional functionality while building on Kubernetes' existing architecture.

Let's take a light quick look at what Project, Route and BuildConfig looks like:

![[openshift-custom-resource-definitions-project-namespace-example.png]]
*Figure: CRD Project (namespace) example. Source: https://openshift.guide/getting-started/crds.html#_project


![[openshift-custom-resource-definitions-route-example.png]]
*Figure: Route object for apps outside of clusters. Source: https://openshift.guide/getting-started/crds.html#_route


![[openshift-custom-resource-definitions-build-config-example.png]]
*Figure: BuildConfig describing the required data for the build process of an application. Source: https://openshift.guide/getting-started/crds.html#_buildconfig

Once a CRD is installed, its resources can be accessed through `kubectl`:

``` shell
kubectl get databases
```

When we install a **CustomResourceDefinition (CRD)**, Kubernetes registers a new resource type with its API server. This makes the resource accessible through `kubectl`, just like built-in resources such as Pods and Deployments.

> [!NOTE]- Custom Resource vs CRD  
> A **CustomResourceDefinition** defines a new resource type within the Kubernetes API.
> 
> A **Custom Resource** is an instance of that resource type, similar to how a Deployment is an instance of the built-in Deployment resource.
> 
> CRDs must be installed in a cluster before their Custom Resources can be created.

However, **Custom Resources alone don't perform actions**. They primarily store information about the desired configuration.

To make Kubernetes act on that information, a controller is needed.

---

# Understanding Custom Controllers

**Custom Controllers** manage Custom Resources by comparing their **desired state** with their **actual state** and correcting differences. 

For example, if a Database requires three replicas but only two exist, its Custom Controller can create the missing replica. This process is called **reconciliation**.

Optional reading material: https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/#custom-controllers

---

# Understanding Operators

An **Operator** combines **Custom Resources** and **Custom Controllers** to automate the management of applications and services in Kubernetes.

The idea is to capture the knowledge of a human system administrator and turn it into software that can perform repetitive or complex tasks automatically.

For example, instead of manually installing, configuring, updating, and maintaining a database, an Operator can automate many of these responsibilities.

Optional reading material: https://openshift.guide/advanced/operators.html

> [!NOTE]- What Is the Operator Pattern?  
> The **Operator pattern** extends Kubernetes with application-specific knowledge.
> 
> **Custom Resources** describe what should exist, while **Custom Controllers** work to make it happen.
> 
> Together, they allow Kubernetes to manage more complex applications using its familiar declarative approach. Read more about the operator pattern here: https://kubernetes.io/docs/concepts/extend-kubernetes/operator/

---

# How Operators Work

Operators are a powerful way to automate the deployment and management of Kubernetes-native applications on OpenShift.

Let's imagine we want to deploy a database application. Normally, we might need to create several Kubernetes resources, such as:
- Deployments or StatefulSets
- Services
- ConfigMaps and Secrets
- PersistentVolumeClaims

Instead of managing these resources individually, an Operator can automate the process. 
This is called **abstraction**. It hides much of the underlying complexity, making applications easier to deploy and maintain. So by describing what we want, the Operator handles much of the implementation for developers.

For example, we could create a Custom Resource describing the database we want:

``` yaml
apiVersion: example.com/v1
kind: Database
metadata:
  name: app-database
spec:
  replicas: 3
```

The Operator's controller would then read this resource and create or manage the necessary Kubernetes objects. Instead of writing five separate YAML files, we describe the database we want, and the Operator handles the underlying resources for us.

And if the database stops matching the desired configuration, the Operator can detect the difference and attempt to correct it. Much like how we configured it in previous modules.

---

# When Are Operators Useful?

Operators are especially useful for applications that require more than a simple Deployment.

For example, they can automate tasks such as:

|Task|Description|
|---|---|
|**Installation**|Deploy applications and their required Kubernetes resources.|
|**Configuration**|Apply application-specific settings.|
|**Updates**|Manage application upgrades.|
|**Backups**|Automate backup and restoration processes.|
|**Recovery**|Detect problems and perform application-specific recovery actions.|

For example, a database Operator might automatically configure storage, create database replicas, and manage backups.

Kubernetes provides the foundation for Operators, while OpenShift makes them easier to install and manage. 

Optional reading material: https://kubernetes.io/docs/concepts/extend-kubernetes/operator/

---

# Understanding OperatorHub

OpenShift provides **OperatorHub**, a catalog available through the OpenShift web console that makes it easier to discover and install Operators.

![[openshift-operatorhub-optional-example.png]]
*Figure: A public catalog where you can discover Kubernetes Operators.
Source: https://operatorhub.io/?category=OpenShift+Optional

Instead of manually downloading and configuring every Operator, developers can browse available Operators and install them through the interface.

> *Operators are packaged, deployed, and managed through OperatorHub, a registry of certified operators from software vendors and open-source projects. Users can browse and install operators from the OperatorHub with a few clicks, and get updates and patches automatically. Operators can also expose configuration options through custom resource definitions (CRDs), allowing users to fine-tune their applications according to their needs.*
> *Source: https://openshift.guide/advanced/operators.html#_operators

OperatorHub includes different categories of Operators:

|Category|Description|
|---|---|
|**Red Hat Operators**|Operators provided and supported by Red Hat under applicable subscriptions.|
|**Certified Operators**|Operators from independent software vendors that have been certified for OpenShift.|
|**Community Operators**|Open-source Operators without official Red Hat support.|
|**Custom Operators**|Operators developed for specific organizational requirements.|

> [!NOTE]- OperatorHub vs Operators  
> **OperatorHub** helps developers discover and install Operators.
> 
> An **Operator** is the software that actually manages applications and performs automation within the cluster.

OperatorHub provides access to many technologies from the Kubernetes ecosystem, including tools for databases, monitoring, networking, and application management.

Here are some real examples of Operators you can find through **OpenShift OperatorHub**:

| Operator | Purpose |
|---|---|
| **Crunchy Postgres for Kubernetes** | Automates PostgreSQL deployment, backups, and recovery. |
| **Prometheus Operator** | Manages Prometheus monitoring instances. |
| **OpenShift GitOps** | Manages Argo CD for GitOps workflows. |
| **OpenShift Service Mesh** | Manages service mesh components, including Istio. |
| **OpenShift Pipelines** | Manages Tekton components for CI/CD pipelines. |
| **AMQ Streams** | Deploys and manages Apache Kafka clusters. |

This makes Operators easier to adopt without having to develop them from scratch.

---

# What's Next?

Next, we'll explore **Istio**, a service mesh that helps manage communication, traffic, and security between microservices running in Kubernetes.

Continue on: [[Kubernetes - Istio (theory)]]