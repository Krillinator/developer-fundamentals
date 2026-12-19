---
icon: LiBook
---
# Table of Contents

1. [[#Overview]]
2. [[#Introduction]]
3. [[#Working DevOps]]
4. [[#Taylorism]]
5. [[#Command-and-Control Management]]
6. [[#Working in Silos]]
7. [[#Factory Work vs. Craftwork]]
8. [[#Breaking Down Silos]]
9. [[#Civil Engineering vs. Software Engineering]]
10. [[#Software Is Constantly Evolving]]
11. [[#Project Thinking vs. Product Thinking]]
12. [[#What's Next?]]

---

# Overview

![[undraw_shared-goals_ijlg.svg|415]]

Having the right tools and technologies doesn't necessarily mean that we are working effectively together. Sometimes, the biggest problems within an organisation come from how people are expected to work.

In this lesson, we'll explore where some of our traditional working practices come from, why they can be problematic in software development and how DevOps challenges them.

---

# Introduction

Imagine that Benny is developing a new feature. Once he's finished, he hands it over to Frida for testing. Frida discovers a problem but doesn't fully understand why Benny implemented the feature the way he did.

Meanwhile, the operations team is waiting for the feature to be ready for deployment. Everyone is doing their job, yet the entire process is slowing down.

*Could there be a better way of working?*

---

# Working DevOps

DevOps is about creating a culture where people collaborate, share knowledge and work towards a common goal.

This philosophy is reflected in one of the values of the Agile Manifesto:

> Individuals and interactions over processes and tools.

Automation plays an important role in supporting this culture. By automating repetitive tasks, teams can spend less time performing manual work and more time solving actual problems.

Delivering smaller releases more frequently also allows teams to receive feedback earlier, minimise risk and learn from their mistakes.

> [!important] DevOps Is More Than Automation
> Having automated pipelines doesn't necessarily mean that an organisation has adopted DevOps. If people still work independently with little communication, many of the original problems remain.

---

# Taylorism

**Taylorism**, also known as Scientific Management, is a management philosophy developed by the American industrial engineer Frederick Winslow Taylor.

In 1911, Taylor published *The Principles of Scientific Management*, describing how work could be organised and optimised to improve productivity.

![[devops-taylorism-problematic-methodology-1-explained.png|403]]

One of the central ideas was to divide work into smaller, specialised tasks. Rather than having one worker assemble an entire product, each worker would focus on a specific part of the process.

Imagine a car factory where one worker installs the doors, another installs the windows and another installs the wheels.

![[devops-taylorism-problematic-methodology-2-explained.png|444]]

By repeatedly performing the same task, workers could become more efficient without constantly switching between different tools and responsibilities.

This approach makes sense when manufacturing large quantities of standardised products. But does the same philosophy make sense when developing software?

---

# Command-and-Control Management

Another characteristic of Taylorism is the separation of decision-making from the work itself.

Managers are responsible for planning and deciding how work should be performed, while workers are responsible for carrying out their instructions.

This is known as **command-and-control management**.

![[devops-command-and-control-management-problem-explained.png|422]]

If every decision needs to be approved by someone else, the team's ability to respond to changes can become limited.

---

# Working in Silos

A **silo** is a team or department that works relatively independently from other parts of an organisation, with limited communication and collaboration.

In a traditional software development organisation, work might be passed between several specialised teams.

![[devops-wall-of-confusion-diagram.png]]

Project managers provide directions, architects design the system, developers write the code, testers verify it and operations teams deploy it.

Every time work is passed from one team to another, we introduce what is known as a **handoff**.

These handoffs can introduce several problems:
- Information and context can be lost.
- Teams may misunderstand each other's requirements.
- Work may accumulate while waiting for another team.
- Problems may be discovered late in development.
- Teams may focus on their own goals rather than the overall product.

> [!example] Benny and Frida
> Imagine that Benny develops a feature without speaking to Frida, who is responsible for testing it. When Frida finally receives the feature, she discovers that Benny misunderstood one of the requirements.
>
> Benny now needs to revisit his work, Frida needs to test it again and the operations team needs to wait even longer.
>
> A simple conversation earlier in the process could have prevented much of this additional work.

---

# Factory Work vs. Craftwork

Manufacturing a car involves assembling standardised components through a process that can be repeated thousands of times. Software development, however, involves creating new solutions, solving problems and discovering requirements along the way. 

It is therefore considered **knowledge work** and can be compared to **craftwork**, where creativity, experimentation and independent thinking are essential. This is why treating software development like a factory assembly line can be problematic.

---

# Breaking Down Silos

Rather than passing work between isolated departments, DevOps encourages people with different areas of expertise to collaborate throughout the development process.

Developers, testers, operations and security specialists can contribute their knowledge early, rather than waiting until the work reaches their department.

This doesn't mean that everyone needs to know how to do everything. Specialised knowledge is still valuable. The difference is that people work together towards a shared goal rather than focusing exclusively on their individual responsibilities.

> [!tip] Specialisation Is Not the Problem
> Having people who specialise in development, testing or operations is perfectly reasonable. The problem arises when these people become isolated from one another, making collaboration and communication unnecessarily difficult.

---

# Civil Engineering vs. Software Engineering

Imagine constructing an office building. An architect creates a blueprint, a construction team builds according to its specifications and a maintenance team takes over once the building is complete.

Software development is often organised in a similar way. Architects design the system, developers implement it, testers verify it and operations take over once the software is released.

However, unlike an office building, software is rarely considered finished.

---

# Software Is Constantly Evolving

Even if we don't make changes to our application, the technology surrounding it continues to evolve. Operating systems receive updates, dependencies introduce changes and new security vulnerabilities are discovered.

At the same time, customer expectations change and new features are introduced. Software development is therefore an ongoing process rather than something with a clearly defined endpoint.

Software is constantly evolving. By keeping the same team responsible for developing, operating and maintaining the product, we preserve knowledge, encourage ownership and reduce unnecessary handoffs.

This is a fundamental principle of **end-to-end ownership** in DevOps

---

# Project Thinking vs. Product Thinking

In a traditional project-based approach, a team is assembled to deliver something within a specific timeframe. Once the project is complete, team members move on to other projects, leaving others to maintain what they built.

DevOps encourages a product-based approach instead, where long-lasting teams take responsibility for developing, operating and continuously improving their software.

By maintaining ownership throughout the product's lifecycle, teams retain valuable knowledge about the system and develop a better understanding of how their decisions affect its users.

> [!important] End-to-End Ownership
> The people who build the software should also be involved in running, maintaining and improving it. Releasing software is not the end of their responsibility.

---

# What's Next?

We've explored why traditional management practices and working in silos can create unnecessary delays, misunderstandings and bottlenecks. DevOps challenges this approach by encouraging collaboration, shared responsibility, automation and continuous learning.

Next, we'll explore **Infrastructure as Code (IaC)** and how automation allows us to create consistent, reproducible and replaceable environments.

Continue on: [[DevOps/module-01/DevOps - Infrastructure as Code (theory)]]