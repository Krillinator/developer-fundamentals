---
icon: LiBook
---
# Table of Contents

1. [[#Overview]]
2. [[#Infrastructure as Code]]
3. [[#Configuration Management]]
4. [[#Version Control]]
5. [[#Server Drift]]
6. [[#Cattle, Not Pets]]
7. [[#Ephemeral Infrastructure]]
8. [[#Parallel Infrastructure]]
9. [[#Immutable Delivery]]
10. [[#Development & Production Parity]]
11. [[#Rolling Updates & Rollbacks]]
12. [[#What's Next?]]

---

# Overview

![[undraw_setup-wizard_45kx.svg|397]]

Imagine spending hours configuring a server, only to realise that you need to repeat the entire process on five other servers. What's worse: what happens if you forget a step or someone else configures a server differently?

Rather than relying on people to perform these tasks manually, we can describe our infrastructure using code and let automation do the work for us.

In this lesson, we'll explore how this approach allows us to create consistent, reproducible and replaceable infrastructure.

---

# Infrastructure as Code

**Infrastructure as Code (IaC)** is the practice of describing and managing infrastructure through code rather than manually configuring it.

Instead of installing software, creating users and configuring servers ourselves, we describe how the infrastructure should look and allow tools to perform these tasks automatically.

``` hcl
provider "aws" {
  region = "eu-north-1"
}

resource "aws_instance" "web_server" {
  count         = 3
  ami           = "ami-xxxxxxxxxxxxxxxxx"
  instance_type = "t3.micro"

  tags = {
    Name = "WebServer-${count.index + 1}"
  }
}
```
*A simple **Terraform** example that describes three virtual servers in AWS*

This makes it possible to recreate infrastructure consistently without having to remember every individual configuration step.

> [!note] Code, Not Documentation
> Infrastructure as Code is not simply a document explaining how to configure a server. It is a description that a tool can interpret and use to automatically create or configure infrastructure.

---

# Configuration Management

**Configuration management** involves defining and maintaining the desired configuration of systems. 

Tools such as Ansible, Puppet and Chef allow us to define software, users and system settings once and automatically apply them across multiple servers. Technologies such as Terraform, Docker, Vagrant and Kubernetes extend this approach to other aspects of infrastructure and application environments.

Read more on kubernetes: [[Kubernetes - Module 02]]

---

# Version Control

Just like application code, infrastructure code should be stored in a version control system such as Git.

![[Git branch - Benefits.png]]

This allows teams to track changes, review configurations, understand why changes were introduced and access previous versions.

---

# Server Drift

Imagine that we initially configure three identical servers. Over time, different people install updates, modify configurations and introduce temporary fixes.

![[devops-server-drift-explained-diagram.png]]

Although the servers were originally identical, their configurations gradually become different. This is known as **server drift**, or **configuration drift**. The consequence of having different server environment can introduce unexpected problems that are more difficult to reproduce and investigate.

By managing infrastructure through code, we can reduce configuration drift and maintain greater consistency across our environments.

---

# Cattle, Not Pets

The expression **"Cattle, not pets"** describes a philosophy where servers are treated as replaceable resources rather than individually maintained machines.

Instead of spending hours manually repairing a problematic server, we should ideally be able to replace it with a new one created from the same configuration.

If the problem originates from the configuration itself, we fix the infrastructure code so that future servers receive the correction.

---

# Ephemeral Infrastructure

**Ephemeral infrastructure** refers to infrastructure that is created when needed and removed when it is no longer required. Imagine that our development team needs a separate environment to test a new feature.

![[devops-ephemeral-infrastrucute-diagram.png]]

Rather than keeping a test environment running indefinitely, we can automatically create it, perform our tests and remove it afterwards. Whenever we need the environment again, we simply recreate it using the same infrastructure code, reducing unnecessary resource consumption.

> [!important] Infrastructure Is Temporary
> Treating infrastructure as temporary does not mean that important application data should be temporary. Data that needs to be preserved should be stored independently of replaceable infrastructure.

---

# Parallel Infrastructure

Infrastructure as Code allows us to create multiple environments with equivalent configurations. Instead of immediately replacing our production environment, we can create a separate environment, deploy the new application version and verify that it works as expected before redirecting traffic to it. 

![[devops-blue-green-deployment-diagram.png]]

The previous environment remains temporarily available in case we need to switch back. This deployment strategy is known as **Blue-Green Deployment**.

---

# Immutable Delivery

Traditionally, updating an application might involve connecting to a running server, installing new dependencies and modifying its configuration.

**Immutable delivery** takes a different approach. Rather than modifying an existing application instance, we create an updated version and replace the old instance.

Docker allows us to apply this approach through container images.

A Dockerfile describes how a container image should be built. Containers can then be created from that image with the application and its required software dependencies already packaged together.

Read more: [[Docker - Dockerfile]]

**Updating Containers**
Imagine that a security vulnerability is discovered in one of the dependencies used by our application.

``` Dockerfile
FROM eclipse-temurin:21.0.1_12-jre

WORKDIR /app

COPY target/app.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Rather than manually patching every running container, we update the Dockerfile or its dependencies, build a new image and replace the existing containers.

``` Dockerfile
FROM eclipse-temurin:21.0.9_10-jre # UPDATED

WORKDIR /app

COPY target/app.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

This ensures that future containers created from the updated image also contain the security fix.

> [!warning] Don't Patch Running Containers
> If you manually fix a running container and that container is later replaced, your changes may disappear. The image used to create the container has not changed.
> Update the source of the configuration, not just the running instance.

---

# Development & Production Parity

Remember the Twelve-Factor App principle of keeping development and production environments as similar as possible?

Containers help us achieve this by allowing the same application image to run on a developer's computer, in a testing environment and in production.

![[devops-container-environment-parity-diagram.png]]

This reduces differences between environments and helps prevent situations where an application works on a developer's computer but fails in production.

---

# Rolling Updates & Rollbacks

Containers also make it easier to introduce new application versions without replacing every running instance at once.

A **rolling update** gradually replaces instances running an older version of an application with instances running a newer version.

![[kubernetes-rolling-out-updates-showcase-1-diagram.png|428]]
![[kubernetes-rolling-out-updates-showcase-2-diagram.png|428]]

This allows the application to remain available while the update is being performed, provided that enough healthy instances remain operational.

Read more: [[Kubernetes - Rolling Updates]]

**Rollbacks**
If a new version introduces an unexpected problem, we can redeploy containers using the previous working image rather than manually undoing every change. This is known as a **rollback** and allows teams to recover from unsuccessful deployments without having to reconstruct the previous application environment.

---

# What's Next?

We've explored how Infrastructure as Code, ephemeral infrastructure and immutable delivery allow us to create consistent and replaceable application environments. Rather than manually maintaining individual servers and containers, we can focus on maintaining the code and images used to create them.

Now it's time to end module-01 with a quiz:

Continue on: [[DevOps/module-01/DevOps - Knowledge Check 01]]