---
icon: LiBook
---
# Table of Contents

1. [[#Overview|Overview]]
2. [[#Introduction|Introduction]]
3. [[#Understanding Microservices|Understanding Microservices]]
4. [[#Challenges with Microservices|Challenges with Microservices]]
5. [[#Understanding Service Meshes|Understanding Service Meshes]]
6. [[#Understanding Istio|Understanding Istio]]
7. [[#Understanding Traffic Management|Understanding Traffic Management]]
    - [[#Canary Deployments|Canary Deployments]]
    - [[#A/B Testing|A/B Testing]]
8. [[#Understanding Istio Security|Understanding Istio Security]]
9. [[#Understanding Observability|Understanding Observability]]
10. [[#What's Next?|What's Next?]]

---

# Overview

![[undraw_connect-the-dots_4p4i.svg|469]]

In this lesson, we'll explore **Istio**, a service mesh that helps manage communication between microservices running in Kubernetes. We'll learn about **traffic management**, **security**, and **observability**, and how Istio makes distributed applications easier to manage.

---

# Introduction

We've previously learned how Kubernetes manages containerized applications and how OpenShift extends Kubernetes with additional capabilities.

However, as applications grow, they often consist of multiple services that need to communicate with each other. Managing this communication introduces new challenges, particularly around **security, reliability, and monitoring**.

This is where **service meshes**, such as Istio, can become useful.

![[istio-logo.jpeg|442]]

**Istio is an open-source service mesh that helps manage communication between microservices**, particularly in Kubernetes. **Istio is a separate project** that can be installed alongside Kubernetes to extend its networking capabilities. It helps manage _how applications communicate with each other_.

---

# Understanding Microservices

A **microservices architecture** divides an application into smaller, independent services that communicate through well-defined APIs. Each service handles a specific responsibility and can be developed, deployed, and scaled independently.

![[Screenshot 2026-11-16 at 20.33.23.png|187]]

For example, an online shopping application might consist of several services.

This approach allows developers to update individual services without redeploying the entire application. It also allows teams to use different technologies and scale services independently based on demand.

---

# Challenges with Microservices

Although microservices provide flexibility, they also introduce challenges because services depend on communication over a network.

For example, what happens if the **Inventory Service** becomes unavailable while the **Ordering Service** is processing a purchase?

The Ordering Service might fail or become unresponsive, potentially affecting other parts of the application. Common challenges include:

| Challenge              | Description                                                                   |
| ---------------------- | ----------------------------------------------------------------------------- |
| **Security**           | Communication between services needs to be protected.                         |
| **Traffic Management** | Requests may need to be distributed between different service versions.       |
| **Reliability**        | Failures in one service should not spread to others.                          |
| **Observability**      | Developers need to understand how services communicate and identify problems. |

![[kubernetes-microservices-problems-easy-diagram.png|339]]

Handling these requirements individually within every microservice can become difficult as an application grows.

---

# Understanding Service Meshes

A **service mesh** is a dedicated infrastructure layer that manages communication between services in a distributed application.

Instead of requiring each microservice to implement all its own networking, security, and monitoring logic, a service mesh provides shared capabilities for managing communication.

The three main capabilities are:

|Capability|Description|
|---|---|
|**Traffic Management**|Controls how requests are routed between services.|
|**Security**|Protects communication through encryption and access policies.|
|**Observability**|Collects information about service communication and performance.|

A service mesh can also improve reliability through mechanisms such as **retries** and **circuit breaking**, helping prevent failures from spreading between services.

> [!NOTE]- What Is Circuit Breaking?  
> **Circuit breaking** temporarily stops requests to a service that is repeatedly failing, preventing unnecessary requests from overwhelming it.
> 
> Once the service recovers, requests can gradually resume.

---

# Understanding Istio

**Istio** is an open-source service mesh that provides traffic management, security, and observability for microservices. Although Istio can operate across different environments, it's commonly used with Kubernetes.

Istio helps developers control how services communicate without having to implement every networking feature directly inside their application code. For example, we could use Istio to manage communication between the Ordering Service and Inventory Service, including how requests are routed, secured, and monitored.

![[istio-service-mesh-diagram.png]]

*"Easily build cloud native workloads securely and reliably with Istio, with or without sidecars."*
*Source: https://istio.io/

A **sidecar** is an additional container that runs alongside your application container inside the same Kubernetes Pod. In Istio, sidecars are commonly used to manage network communication between microservices.

---

# Understanding Traffic Management

One of Istio's main capabilities is **traffic management**, which allows developers to control how requests are distributed between services.

This is particularly useful when introducing new application versions, since developers may want to test changes before sending all users to the updated service.

## Canary Deployments

A **canary deployment** gradually introduces a new application version by directing a small percentage of traffic to it.

For example, imagine we've developed a new version of our Ordering Service. Instead of immediately replacing the original version, Istio can gradually shift traffic:

|Stage|Version 1|Version 2|
|---|---|---|
|Initial rollout|95%|5%|
|Testing|50%|50%|
|Complete rollout|0%|100%|

This allows developers to monitor the new version and identify problems before completing the rollout.

## A/B Testing

**A/B testing** allows developers to compare different versions of a service by directing selected users to different versions.

For example, an online shopping application might introduce a new checkout experience for a subset of users while keeping the original experience for everyone else.

Unlike canary deployments, which focus on gradually releasing changes, **A/B testing focuses on comparing results**, such as user engagement or application performance.

> [!NOTE] Comparison  
> Let's compare the two:
> * **Canary Deployments** gradually introduce a new version to reduce deployment risks.
> * **A/B Testing** compares different versions to determine which performs better.

---

# Understanding Istio Security

Istio helps secure communication between microservices through **authentication, authorization, and encryption**. Using **mutual TLS (mTLS)**, it can encrypt traffic and verify service identities, while access policies control which services can communicate. For example, in a shopping application, Istio can allow the User Interface to access the Ordering Service while preventing direct access to the Inventory Service.

> [!NOTE]- What Is Mutual TLS (mTLS)?  
> **Mutual TLS (mTLS)** is a form of TLS where both communicating parties verify each other's identity using digital certificates.
> 
> It also encrypts communication, helping protect data while it travels between services.

---

# Understanding Observability

As applications become distributed across multiple microservices, identifying performance problems becomes more difficult. 

**Observability** helps developers understand how services behave and communicate.

Istio provides telemetry that can be used to monitor four important measurements:

|Measurement|Description|
|---|---|
|**Latency**|How long requests take to complete.|
|**Traffic**|How many requests services receive.|
|**Errors**|How frequently requests fail.|
|**Saturation**|How heavily services use available resources.|

For example, if the Ordering Service becomes slow, Istio's metrics can help identify whether requests to the Inventory Service are taking longer than expected.

Istio also supports distributed tracing integrations, allowing developers to follow requests across multiple services and identify where delays or failures occur.

This information makes it easier to troubleshoot and optimize distributed applications.

---

# What's Next?

With this lesson, we've completed our introduction to **Kubernetes and the OpenShift ecosystem**, covering container orchestration, application deployment, automation, and service-to-service communication.

It's time to work hands-on with the Sandbox.

Continue on: [[Kubernetes - Hands-on OpenShift Web Console Practice 09]]