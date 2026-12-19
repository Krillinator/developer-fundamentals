---
icon: LiBook
---
# Table of Contents

1. [[#Overview]]
2. [[#Introduction]]
3. [[#Monolithic Architecture]]
4. [[#Microservices Architecture]]
5. [[#Cloud-Native Applications]]
6. [[#The Twelve-Factor App]]
7. [[#Stateless Microservices]]
8. [[#Independent Scaling]]
9. [[#Independent Deployment]]
10. [[#Loose Coupling]]
11. [[#Monoliths & Microservices]]
12. [[#Microservices in DevOps]]
13. [[#What's Next?]]

---

# Overview

![[undraw_server-cluster_7ugi_devops.svg|619]]

In this lesson, we'll explore how application architecture influences our ability to deliver, maintain and scale software.

We'll look at the differences between monolithic and microservices architectures, what it means for an application to be cloud-native, and how these concepts relate to DevOps.

---

# Introduction

Imagine a ride-sharing application like Uber, where different functionalities handle ride requests, payments, driver management and notifications. As the application grows, some functionalities may require more resources or more frequent updates than others.

If everything is built and deployed as a single application, making changes or scaling individual functionalities becomes more difficult. 

How can we design a application to address this problem?

---

# Monolithic Architecture

A **monolithic architecture** is an approach where all functionalities of an application are packaged and deployed as a single unit. In a ride-sharing application, this means that driver management, trip management, payments and notifications all belong to the same deployable application.

![[devops-monolithic-example-diagram.png]]

Although the code can be organised into separate modules, changing the notification functionality typically requires redeploying the entire application. Monoliths are often simpler to develop and maintain initially, but as the application grows, updating and scaling individual functionalities can become more challenging.

> [!example]- The problem
> Imagine two developers: Benny works on payments while Frida works on notifications. 
> Frida has just finished her new feature, and everything works perfectly. She's ready to deploy!
>
> Meanwhile, Benny pushes a change that breaks a few tests in their shared CI/CD pipeline. And BOOM! The deployment fails. Frida now has to wait for Benny to fix his code or find a way to exclude his changes from the release.
>
> Now imagine having 20 developers working on the same application. 

---

# Microservices Architecture

A **microservices architecture** takes a different approach by dividing an application into smaller, independently deployable services.

Each service is typically designed around a specific business capability and is responsible for a particular part of the application.

![[devops-microservice-example-diagram.png]]

Instead of developing the ride-sharing application as a single deployable unit, we could divide it into several services:
- **Driver Service:** Manages drivers and their availability.
- **Passenger Service:** Manages passenger information.
- **Trip Service:** Handles ride requests and ongoing trips.
- **Payment Service:** Processes payments.
- **Notification Service:** Sends messages and notifications.

These services run independently and communicate through well-defined interfaces, such as REST APIs or asynchronous messaging.

This allows developers to work on individual services without necessarily modifying or redeploying the entire application.

> [!note]- Brief history on Microservices
> In 2014, James Lewis and Martin Fowler published an influential article describing the microservices architectural style. They emphasised independent deployment, lightweight communication and organising services around business capabilities.
>
> Read more: https://martinfowler.com/articles/microservices.html

---

# Cloud-Native Applications

**Cloud-native** refers to an approach to designing, developing and operating applications that take advantage of modern cloud environments.

Rather than simply moving an existing application to the cloud, cloud-native design encourages us to consider how applications can benefit from capabilities such as automation, scalability and resilience.

For example, deploying a traditional application to a virtual machine in the cloud does not necessarily make it cloud-native.

![[devops-cloud-hosted-traditional-app-design-diagram.png|431]]

Simply running an application on cloud infrastructure does not necessarily mean that it is designed to take full advantage of its capabilities.

This is because a cloud-native application is designed to take advantage of the environment in which it operates.

Common characteristics include:
- Automated deployments.
- Horizontal scalability.
- Resilience to infrastructure failures.
- Replaceable application instances.

> [!note] What You Need to Know
> You are not expected to understand every AWS service or technical detail presented in these illustrations. They are intended to demonstrate how different architectural approaches can influence scalability, resilience and resource management.
>
> At this stage, you should understand the fundamental difference between cloud hosting and cloud-native design. Cloud hosting describes where an application runs, while cloud-native describes how an application is designed to take advantage of cloud capabilities.

![[devops-cloud-native-example-diagram.png]]

Microservices are commonly associated with cloud-native applications because they allow individual parts of an application to be developed, deployed and scaled independently.

However, microservices are not a requirement for an application to be cloud-native.

If we want to take it a step further we can include the many components that exist within AWS.

![[devops-aws-example-of-cloud-native-diagram.png]]

In this example, the application is distributed across multiple EC2 instances and Availability Zones to improve scalability and resilience. Incoming traffic is distributed between the instances, while resources can automatically scale based on demand. Data is stored externally, reducing the application's dependency on individual instances. If an instance fails, it can be replaced while the remaining instances continue serving users. The overall goal is to create a system that can adapt to changing demands and recover from failures with minimal disruption.

---

# The Twelve-Factor App

In 2011, developers at Heroku introduced **The Twelve-Factor App**, a methodology describing twelve principles for building applications that are portable, scalable and suitable for modern deployment environments.

These principles address several aspects of application development, including how dependencies are managed, how configuration is stored and how applications are executed.

![[devops-twelve-factor-principles-for-modern-clout-native-diagram.png]]

Read more: https://12factor.net/

---

# Stateless Microservices

A **stateless service** does not depend on locally stored state between requests. This does not mean that the service has no state. Instead, information that needs to be preserved is stored externally, typically in a database.

Imagine that a passenger requests a ride through a ride-sharing application. If the Trip Service stores the trip information exclusively in memory, that information could be lost if the instance crashes. By storing it in an external database, other instances of the Trip Service can access the same information.

![[devops-do-not-store-locally-diagram.png]]

This allows individual service instances to be restarted, replaced or scaled without losing important application data.

![[devops-stateless-service-pros-diagram.png]]

For this approach to work, all instances of the Trip Service must have access to the same external database and be able to handle requests independently. Important information must be stored externally, and the infrastructure must be capable of detecting failures, replacing instances and redirecting traffic to healthy instances. Interrupted requests should also be safe to retry without creating duplicate bookings.

> [!important] Debugging & Observability
> As requests can be handled by different service instances, debugging and tracing errors becomes more challenging. Centralised logging, event streams, distributed tracing and careful monitoring should therefore be considered to help developers understand what is happening throughout the system, identify failures and investigate unexpected behaviour.

## Data Ownership

In a microservices architecture, each service should be responsible for managing its own data.

For example, the Payment Service should manage payment information, while the Trip Service should manage information about trips.

![[devops-data-ownership-database-examples-diagram.png]]

If the Trip Service needs payment information, it should communicate with the Payment Service through its API rather than directly accessing its database tables.

This separation allows services to change how their data is stored without unnecessarily affecting other services.

> [!note] Separate Databases
> Each service should have ownership over its data. This does not necessarily mean that every service requires a separate physical database server. Services can use the same database infrastructure while maintaining separate databases or schemas and clear ownership boundaries.

---

# Independent Scaling

One of the advantages of microservices is the ability to scale individual services independently. Imagine that our ride-sharing application experiences increased demand for notifications during New Year's Eve.

With a monolithic architecture, we would typically create additional instances of the entire application. With microservices, we can instead create additional instances of the Notification Service while leaving the other services unchanged.

![[devops-monolithic-vs-microservice-scaling-comparison-diagram.png]]

However, microservices give us greater control over where resources are allocated, potentially reducing infrastructure costs.

In cloud-native environments, we often encounter the expression **"Cattle, not pets."**

Application instances should be treated as replaceable. Tools like Kubernetes can replace failed instances and add or remove instances based on demand. Instead of manually repairing individual instances, developers can focus on fixing the underlying problem and deploying a permanent solution.

---

# Independent Deployment

Microservices allow teams to deploy services independently. Imagine introducing SMS notifications to our ride-sharing application. With a monolithic architecture, this would typically require redeploying the entire application, whereas with microservices, only the Notification Service needs to be redeployed. 

![[devops-monolithic-vs-microservice-scaling-comparison-example-2-diagram.png]]

This allows teams to release changes at their own pace, although changes affecting other services may still require coordination.

---

# Loose Coupling

**Coupling** describes how dependent different parts of a system are on one another. If the Trip Service directly accesses the Passenger Service's database, changes to its database structure could break the Trip Service. 

Better yet: Imagine that three microservices use the **Stripe SDK** as a dependency in their respective projects. If the company later decides to switch payment providers, all three services may need to be modified, tested and redeployed, making a single change unnecessarily complicated.

![[devops-loose-coupling-without-it-problematic-explained-diagram.png]]

This is known as **tight coupling**. Loose coupling allows different parts of a system to evolve independently, making changes easier to introduce without unnecessarily affecting other services.

**Something to keep in mind**
Simply dividing an application into multiple services does not automatically provide the benefits of microservices.

If services share data without clear ownership, depend heavily on each other's internal implementation or must always be deployed together, we may end up with what is commonly referred to as a **distributed monolith**.

We have introduced the complexity of a distributed system without achieving the independence that microservices are intended to provide.

> [!tip]- When Should You Create a Microservice?
> Imagine separating fare calculation into its own microservice. What was previously a simple function call now requires network communication, a separate deployment, monitoring and additional error handling.
>
> Unless this separation solves an actual problem, we have introduced complexity without gaining much in return.
>
> Start by organising functionality into modules within the same application. Consider extracting a module into a microservice when there is a concrete reason, such as a performance bottleneck, conflicting release schedules or the need to isolate failures.
>
> Don't separate functionality simply because you can. Separate it because keeping it together causes problems, or because separation provides a meaningful benefit.

---

# Monoliths & Microservices

While microservices offer greater flexibility, they also introduce challenges such as network failures, distributed debugging and increased operational complexity. A well-designed monolith may therefore be a better choice when independent scaling and deployment are unnecessary.

The goal is to choose an architecture that meets the application's needs without introducing unnecessary complexity.

---

# Microservices in DevOps

Imagine that Benny is working on a new payment feature while Frida is improving the Notification Service. Both developers are ready to release their changes, but their services need to be built, tested and deployed separately.

Now imagine having ten different services, each with its own development lifecycle. Manually managing these releases would quickly become time-consuming and difficult to coordinate.

This is where CI/CD pipelines come into play. Rather than performing these tasks manually, each service can have its own pipeline consisting of automated steps that build the code, run tests, prepare the software for deployment and deploy new versions. This allows developers to release changes independently while reducing the amount of manual work involved.

---

# What's Next?

We've explored how microservices and cloud-native design allow applications to scale and evolve independently. However, more moving parts also mean more opportunities for failure.

In the next lesson, we'll learn about how to design resilient applications that can handle failures and recover quickly. A way to design for failure.

Continue on: [[DevOps/module-01/DevOps - Preparing for Failure (theory)]]