---
icon: LiBook
---
# Table of Contents

1. [[#Overview]]
2. [[#Introduction]]
3. [[#Continuous Delivery]]
4. [[#The CI/CD Pipeline]]
5. [[#The Five Principles of Continuous Delivery]]
6. [[#Continuous Deployment]]
7. [[#Managing Risk in DevOps]]
8. [[#Deployment Strategies]]
9. [[#What's Next?]]

---

# Overview

![[undraw_push-to-production_6yhb.svg|380]]

In the previous lesson, we explored how Continuous Integration allows developers to frequently integrate and verify their changes.

In this lesson, we'll take it a step further by exploring CI/CD pipelines, the principles behind Continuous Delivery and how DevOps practices help reduce the risks associated with releasing software.

---

# Introduction

Imagine that Benny has finished developing a new feature. His code has been reviewed, tested and successfully merged into the main branch. But how do we get that feature into the hands of our customers?

![[devops-continuous-delivery-comparison-to-manual-labor-diagram.png]]

Building, packaging, testing and deploying software manually can be both time-consuming and error-prone. A CI/CD pipeline allows us to automate these activities, making software delivery more consistent and reliable.

---

# Continuous Delivery

Martin Fowler describes **Continuous Delivery** as a software development discipline where software is built in such a way that it can be released to production at any time. This relies on Continuous Integration to ensure that every change is built and verified. By automatically deploying changes to production-like environments, we can continuously verify both the application and the deployment process before releasing software to customers.

Read more: https://martinfowler.com/bliki/ContinuousDelivery.html

---

# The CI/CD Pipeline

A **CI/CD pipeline** consists of a series of automated stages that take software from source code to a deployable application. The output of one stage becomes the input for the next.

![[devops-ci-cd-pipeline-diagram.png]]

Throughout the pipeline, automated checks verify different aspects of the application, such as functionality, code quality, security and known vulnerabilities.

These checks act as **quality gates**, preventing changes that fail to meet the required criteria from progressing further through the pipeline.

A CI/CD pipeline typically relies on several tools and components working together to automate the software delivery process.
- **Code Repository:** Stores and manages source code.
- **Build Server:** Builds the application from its source code.
- **Orchestrator:** Coordinates the execution of pipeline stages and automated checks.
- **Artifact Repository:** Stores application artifacts, such as JAR files, Python wheels and Docker images.
- **Deployment Tools:** Configure deployment environments and deploy application artifacts.

Tools such as GitHub Actions, Jenkins and Travis CI provide capabilities for automating several of these activities.

> [!note] Artifacts
> An artifact is an output produced during the build process. For example, a Java application may produce a JAR file, while a containerised application may produce a Docker image.
>
> Rather than rebuilding the application for every environment, we can deploy the same verified artifact throughout the delivery process.

---

# The Five Principles of Continuous Delivery

Continuous Delivery is not simply about automating deployments. It is built around five principles that influence how teams develop, verify and deliver software.

1. **Build Quality In:** Continuously verify software quality throughout development rather than treating testing as a final activity.
2. **Work in Small Batches:** Introduce smaller changes that are easier to test, understand and integrate.
3. **Automate Repetitive Tasks:** Let computers handle repetitive activities while people focus on solving problems.
4. **Continuously Improve:** Measure existing processes, identify weaknesses and act on opportunities for improvement.
5. **Everyone Is Responsible:** Establish shared responsibility for the quality and delivery of software.

![[devops-five-principles-of-continuous-delivery-diagram.png]]

Together, these principles help teams deliver software more frequently without unnecessarily compromising quality.

---

# Continuous Deployment

As we explored in the previous lesson, **Continuous Deployment** extends Continuous Delivery by automatically deploying verified changes to production.

Rather than waiting for someone to initiate a release, changes that successfully pass all required checks automatically reach the production environment.

This reduces manual work and allows customers to receive improvements more frequently.

---

# Managing Risk in DevOps

It might seem reasonable to assume that deploying software less frequently would reduce the risk of something going wrong. However, less frequent deployments often mean that more changes accumulate between releases.

![[devops-working-in-small-batches-problem-diagram.png|371]]

DevOps takes a different approach by encouraging smaller, more frequent and repeatable deployments.

![[devops-working-in-small-batches-solution-diagram.png|374]]

By repeatedly deploying software to development, testing and staging environments using the same automated procedures, teams gain confidence in the deployment process before introducing changes to production.

The diagrams might look familiar and that's because they are, this was covered in the previous lesson as well. The objective is still the same, to make deployments a routine activity rather than a stressful event that happens once every few months.

---

# Deployment Strategies

Deploying new code does not necessarily mean making its functionality immediately available to every customer. Several techniques allow us to control how and when changes are introduced.

## Feature Flags

Imagine that Frida has developed a new payment feature, but the company is not yet ready to make it available to customers.

Using a **feature flag**, Frida can deploy the code to production while keeping the functionality disabled.

![[devops-feature-flags-diagram.png]]

The feature can later be enabled or disabled without redeploying the application. This is known as decoupling deployment from activation.

## Blue-Green Deployment

As we explored when discussing Infrastructure as Code, **Blue-Green Deployment** involves maintaining two environments. A new application version is deployed and verified in one environment while the other continues serving customers.

![[devops-blue-green-deployment-diagram.png]]

Once the new version is ready, traffic can be redirected to it. If something goes wrong, the previous environment may still be available for a rollback.

## Canary Deployment

A **Canary Deployment** introduces a new application version to a smaller portion of users before making it available to everyone.

For example, we could initially direct 10% of incoming traffic to the new version while the remaining 90% continues using the previous version.

![[devops-canary-deployment.png]]

If monitoring indicates that the new version behaves as expected, we can gradually increase the percentage of traffic until everyone uses the new version. If problems arise, traffic can be redirected to the previous version.

> [!note] Zero-Downtime Deployment
> Deployment strategies such as Blue-Green and Canary Deployment can allow teams to introduce new application versions without interrupting service availability.

There is no single deployment strategy that works best for every application. The appropriate approach depends on the product, its requirements and the risks associated with introducing changes.

> [!example]- Knight Capital: The $460 Million Deployment Mistake
> Imagine being one of the largest trading companies in the United States and losing almost everything in just 45 minutes. That's exactly what happened to Knight Capital on August 1, 2012.
>
> The company was preparing to introduce new trading functionality across eight servers. The deployment was performed manually, and while seven servers were successfully updated, someone forgot about the eighth. When the new functionality was activated using a repurposed feature flag, the outdated server began executing obsolete trading code instead.
>
> And BOOM! Within approximately 45 minutes, over 4 million trades involving more than 397 million shares were executed. Stock prices were disrupted, and Knight Capital suffered losses exceeding $460 million. The company was brought to the brink of collapse and required emergency financing to survive. All of this started with one forgotten server.
>
> Now imagine if Knight Capital had automated its deployments, verified that every server was running the correct software version and gradually introduced the new functionality while monitoring its behaviour. The mistake could potentially have been detected before it caused catastrophic damage.
>
> This is why Continuous Delivery, consistent environments and automated verification are so important. Human error is inevitable, but we can design our systems and processes to prevent a simple mistake from becoming a catastrophe.

---

# What's Next?

We've explored how CI/CD pipelines automate software delivery and how deployment strategies help teams introduce changes while managing risk. 

Continue on: [[DevOps - Knowledge Check 02]]