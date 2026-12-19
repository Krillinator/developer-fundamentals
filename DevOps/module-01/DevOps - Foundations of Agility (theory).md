---
icon: LiBook
---
# Table of Contents

1. [[#Overview|Overview]]
2. [[#Introduction|Introduction]]
3. [[#The Evolution of Software Delivery|Software Delivery Evolution]]
4. [[#The Three Pillars of Agility|Pillars of Agility]]
5. [[#The Three Dimensions of DevOps|Dimensions of DevOps]]
6. [[#Changing the Way We Work|Changing the Way We Work]]
7. [[#From Waterfall to DevOps]]
8. [[#What's Next?|What's Next?]]

---

# Overview

![[agile-methodology-mia-elysia.png|266]]

So, we've learned why organizations adopt DevOps, how collaboration influences software delivery and why the ability to recover from failures is so important.

But how did we get here? And what enables organizations to introduce changes so frequently without constantly disrupting their services?

In this lesson, we'll explore how software development has evolved and how culture, methods and technology complement one another.

---

# Introduction

Imagine running an online store where introducing a **simple discount feature** takes three months. By the time the feature reaches customers, the holiday season might already be over.

![[devops-discount-store-devops-agility-methodology-diagram.png]]

Now imagine being able to introduce that feature within days, observe how customers respond and make adjustments based on their actual behaviour.

This ability to respond to change is commonly referred to as **agility**.

The goal isn't necessarily to work faster, but to shorten the time between having an idea, putting it into practice and learning from the results.

---

# The Evolution of Software Delivery

The way we develop, deliver and operate software has evolved considerably over time. This evolution can be observed across three areas: software delivery, application architecture and infrastructure.

![[devops-application-evolution-delivery-architecture-infrastructure-diagram.png]]

Together, these developments have introduced more flexible ways of building, delivering and maintaining software, enabling organizations to respond more effectively to change.

> [!NOTE]
> The illustration represents broader industry trends rather than strict stages of evolution. These approaches can coexist and are not dependent on one another.

---

# The Three Pillars of Agility

Being able to respond quickly to change isn't just about how people work together. How we design, deploy and maintain our applications also plays an important role.

Let's return to the music streaming application from the previous lesson. Imagine we want to improve its recommendation algorithm without disrupting the rest of the application.

This means that DevOps, microservices and containers can complement one another.

![[devops-agility-three-pillars-diagram.png]]

- **DevOps** contributes to cultural change, automated pipelines, Infrastructure as Code and immutable infrastructure.
- **Microservices** promote loose coupling, communication through RESTful APIs, resilience to failures and fail-fast testing.
- **Containers** provide portability, developer-centric environments and fast startup, while supporting a broader ecosystem and improved availability.

Together, these approaches make it easier to introduce changes, experiment with new ideas and recover when something goes wrong. This creates favourable conditions for rapid and reliable software delivery.

> [!NOTE]- Further Reading
> - [IBM - What are Microservices?](https://www.ibm.com/think/topics/microservices)
> - [Docker - What is a Container?](https://www.docker.com/resources/what-container/)
> - [Kubernetes - Overview](https://kubernetes.io/docs/concepts/overview/)

---

# The Three Dimensions of DevOps

DevOps can be viewed through three different dimensions: **Culture, Methods and Tools**.

![[devops-culture-methods-process-diagram.png]]

| Dimension | Purpose |
| --- | --- |
| Culture | How people think, communicate and collaborate. |
| Methods | How people organize and carry out their work. |
| Tools | The technologies that support and simplify their work. |

Imagine purchasing the best tools available, automating every deployment and introducing modern infrastructure, while the teams responsible for maintaining the software barely communicate with one another.

Would that really solve the underlying problem?

Tools and methods are important, but neither can replace a culture built on trust, transparency and shared responsibility.

---

# Changing the Way We Work

Changing organizational culture is rarely straightforward. People become accustomed to certain responsibilities, routines and expectations. If DevOps was just a set of tools, we could buy it. We can't buy culture. 

Consider this: an organization that measures developers by the number of features they deliver, while measuring operations by how rarely production systems fail.

Although both teams are doing their jobs, their individual objectives may work against one another. What if instead, both teams were measured by how reliably and efficiently they deliver value to customers?

Changing what we measure can also change what we prioritize.

> [!IMPORTANT]
> Cultural change requires support from management as well as participation from the people carrying out the work. It cannot simply be introduced through a new policy or tool.

---
# From Waterfall to DevOps

Imagine being given a thousand-piece puzzle, but you're only allowed to look at the completed picture once. You and your colleagues are then assigned different sections of the puzzle to complete independently, without seeing each other's progress.

It's not until everyone has finished their respective sections that you discover whether the pieces actually fit together. If something is wrong, you may have to undo hours of work.

![[1000-jigsaw-puzzle.avif]]

This resembles some of the challenges associated with traditional **Waterfall development**, where software is developed through a series of sequential phases. Requirements are gathered, designs are created, code is written, components are integrated, and the application is tested before finally being delivered.

![[devops-waterfall-chart.png|249]]

The problem with this approach is that many assumptions remain untested until much later in the development process. A misunderstanding during the design phase might not be discovered until months later, when correcting it becomes considerably more expensive and time-consuming.

Much like swimming against the current of a waterfall, returning to an earlier phase can be difficult. Requirements may have changed, people may have moved on to other projects, and entire components may need to be redesigned.

Let's take a realistic scenario: an organization develops a banking application. Once development is complete, the testing team begins testing the entire application, reporting defects and sending the code back to the developers until all critical and high-severity issues have been resolved. This process could repeat for months before the application was considered ready for deployment. The code was then handed over to the operations team, who had to figure out how to configure, deploy and maintain a system they had barely been involved in developing. As a result, some projects could take up to two years before the software finally reached its intended users. 

---

# The Problems with Waterfall

One of the biggest limitations of Waterfall is its lack of flexibility. Each phase has specific requirements that must be fulfilled before the next phase begins. Returning to an earlier phase can be both difficult and expensive, particularly if the people responsible have already moved on to other projects.

With Waterfall, problems are often discovered late in development, making changes costly and time-consuming. Working in separate phases creates organizational silos, where information can be lost between teams and people remain unaware of how their decisions affect others. Without continuous feedback or intermediate deliveries, customers may wait months or even years before receiving a working product.

Perhaps the most concerning aspect is that the operations team, often the least familiar with the application, is ultimately responsible for deploying it and keeping it running.

What if we involved these teams throughout the development process instead, integrated and tested our code regularly, and delivered smaller changes rather than waiting until the entire application was complete?

---
# What's Next?

Next up is Agile and Extreme Programming (XP) and how it introduced more flexible ways of developing software and how these practices helped lay the foundation for DevOps.

Continue on: [[DevOps/module-01/DevOps - From Agile to DevOps (theory)]]

---

### References

- [IBM - What is DevOps?](https://www.ibm.com/think/topics/devops)
- [IBM - What are Microservices?](https://www.ibm.com/think/topics/microservices)
- [Atlassian - DevOps Culture](https://www.atlassian.com/devops/what-is-devops/devops-culture)
- [Agile Manifesto](https://agilemanifesto.org/)
- [DORA - Software Delivery Performance Metrics](https://dora.dev/guides/dora-metrics-four-keys/)
* Banner image by Mia Elysia: https://www.flaticon.com/authors/mia-elysia