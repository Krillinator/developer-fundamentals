---
icon: LiBook
---
# Table of Contents

1. [[#Overview]]
2. [[#Introduction]]
3. [[#Organising for DevOps]]
4. [[#Conway's Law]]
5. [[#Organising Around Technology]]
6. [[#Organising Around Business Domains]]
7. [[#Building High-Performing Teams]]
8. [[#There Is No DevOps Team]]
9. [[#DevOps as an Organisational Mindset]]
10. [[#What's Next?]]

---

# Overview

![[undraw_teamwork_zplp.svg|404]]

In this lesson, we'll explore how the structure of an organisation influences the software it produces and its ability to work DevOps.

Let's consider three separate teams working on the same product. Halfway through development, the customer changes some of the requirements. How do we ensure that all three teams adapt to these changes and still work towards the same goal? What happens if each team interprets the requirements differently?

In this lesson, we'll explore Conway's Law, how organisational structures can shape the products we build and why collaboration is such a fundamental part of DevOps.

---

# Introduction

Imagine that a customer requests a new online shopping platform with a simple and seamless checkout experience. The organisation assigns the work to three separate teams responsible for the frontend, backend and database.

![[devops-customer-request-taylorism-problem.png]]

Each team focuses on its own responsibilities and technical requirements. However, when their work is finally combined, the customer receives a product that technically works but provides a fragmented and unnecessarily complicated shopping experience.

Each team delivered what was expected of them individually, but nobody took ownership of the customer's experience as a whole.

Could the way we organise our teams influence the very product we create?

---

# Organising for DevOps

Adopting DevOps requires more than introducing automation, cloud infrastructure and CI/CD pipelines. It also requires an organisation to embrace the Agile mindset and reconsider how its people work together.

Agile teams should ideally be:
- **Small:** Reduce communication overhead and simplify collaboration.
- **Dedicated:** Allow members to focus on a shared product or mission.
- **Cross-functional:** Include the skills necessary to deliver and maintain the product.
- **Self-organising:** Give teams the autonomy to determine how their work should be carried out.

Rather than distributing people across several projects and departments, the objective is to create teams capable of delivering customer value together.

---

# Conway's Law

In 1968, computer scientist Melvin Conway introduced an observation about the relationship between organisational communication and system design, now known as **Conway's Law**.

> [!quote] Conway's Law
> *"Any organization that designs a system (defined broadly) will produce a design whose structure is a copy of the organization's communication structure."*
>
> ~ Melvin Conway, 1968

The way people are organised and communicate tends to influence the architecture of the systems they create.

Imagine asking four separate teams to develop a compiler. Each team is responsible for a different part of the compilation process. According to Conway's observation, we should not be surprised if the resulting compiler consists of four separate passes.

Conway's Law is not necessarily a bad thing. By recognising this relationship, it's possible to organise the teams around the architecture and products.

---

# Organising Around Technology

Traditional software organisations often divide their teams according to technical expertise. Frontend developers belong to one team, backend developers to another and database administrators to a third.

Although each team has the expertise required for its respective task, delivering a single feature requires coordination across multiple organisational boundaries.

This can introduce several challenges:
- Waiting for other teams to become available.
- Conflicting priorities between departments.
- Loss of context during handovers.
- Limited ownership of the complete customer experience.

> [!important]- Losing Sight of the Product
> When teams are measured primarily by their individual responsibilities, they may optimise their own work rather than the product as a whole.
>
> A frontend team can deliver an excellent interface, a backend team can deliver an efficient API and a database team can deliver a well-designed database. Yet the combined product may still fail to meet the customer's expectations.
>
> Individual success does not necessarily translate into collective success.

The problem is not technical specialisation itself, but the organisational barriers that prevent specialists from working together effectively.

---

# Organising Around Business Domains

Instead of organising teams around individual technologies, we can organise them around **business domains**. A business domain represents a particular area of responsibility within the business, such as payments, account management or inventory.

Imagine an online shopping platform consisting of three cross-functional teams:
- **Account Team:** Responsible for registration, authentication and user profiles.
- **Personalisation Team:** Responsible for product recommendations and personalised experiences.
- **Warehouse Team:** Responsible for inventory, shipping and receiving.

Each team possesses the technical skills necessary to develop, test, deploy and maintain its respective functionality.

Then, if the Warehouse Team needs to introduce a new inventory feature, it can handle the necessary frontend, backend and database changes within its own team rather than opening tickets with three separate departments. This approach also happens to complement the microservices architecture.

Teams may still need to collaborate when their services interact, but unnecessary dependencies between teams can be reduced.

---

# Building High-Performing Teams

A DevOps team should have a clear, long-term mission aligned with a particular business domain. Rather than constantly moving people between projects, organisations should encourage stable teams that develop knowledge, trust and ownership over time.

These teams should ideally operate like small start-ups within the organisation, with enough autonomy and expertise to make decisions about their own products.

A high-performing team should be:
- Small and dedicated.
- Cross-functional and self-organising.
- Empowered to make technical decisions.
- Responsible for the entire software lifecycle.
- Aligned with a long-term business mission.

A team of around five to seven engineers is suggested as a practical guideline, although the appropriate size depends on its responsibilities and circumstances.

By giving teams end-to-end responsibility, we encourage them to consider not only how their software is developed, but also how it is tested, deployed, monitored and maintained.

---

# There Is No DevOps Team

A common misconception is that DevOps is a separate technical discipline responsible for infrastructure, automation and CI/CD pipelines.

However, if the objective of DevOps is to break down organisational silos, what happens when we introduce another team between development and operations?

Traditionally, development teams are encouraged to deliver new functionality, while operations teams are encouraged to maintain stability. These conflicting objectives contribute to what is known as the **Wall of Confusion**.

![[devops-wall-of-confusion-diagram.png|627]]

Some organisations attempt to solve this problem by introducing a separate DevOps team responsible for coordinating deployments, managing infrastructure and facilitating communication between Dev and Ops.

But wait. Haven't we just introduced another silo?

> [!quote] Jez Humble
> *"The DevOps movement addresses the dysfunction that results from organizations composed of functional silos. Thus, creating another functional silo that sits between Dev and Ops is clearly a poor (and ironic) way to solve these problems."*

Creating a separate team does not automatically resolve the underlying communication problems. It may instead introduce another organisational boundary, additional handovers and another department that developers need to contact to get their work done.

Instead, development and operations should collaborate throughout the entire software lifecycle, preferably within the same cross-functional team, working towards shared goals and measurements.

> [!note] What About DevOps Engineers?  
> There is nothing wrong with having specialists such as DevOps Engineers or Platform Engineers. Their expertise in infrastructure, automation and software delivery can be incredibly valuable to an organisation.
> 
> The problem arises when DevOps becomes exclusively their responsibility while everyone else continues working in silos. Having DevOps engineers does not necessarily mean that an organisation is practising DevOps.

---

# DevOps as an Organisational Mindset

DevOps is a cultural transformation that encourages development and operations to work together throughout the software lifecycle, following Lean and Agile principles.

Rather than measuring development by the number of features delivered and operations by the number of incidents avoided, both should work towards shared goals. Delivering functionality, maintaining stability and continuously improving the product are collective responsibilities.

This requires a culture built on openness, transparency, trust and collaboration.

> [!example]- Becoming DevOps
> Benny develops a feature that causes an unexpected problem in production.
> And in a siloed organisation, Benny might consider his work complete because the feature has already been handed over to operations. Jerry, who works in operations, is now left to investigate a problem in code she did not write.
>
> In a DevOps organisation, Benny and Jerry work together to resolve the problem, understand why it occurred and improve their delivery process to reduce the likelihood of it happening again. The question is no longer "Whose problem is this?" but rather "How do we solve this together?"

You cannot delegate an organisational culture to a single department any more than you can create an Agile team and suddenly declare the entire organisation Agile.

---

# What's Next?

Now that we have established DevOps and that it is not something a team does on behalf of an organisation and instead how the organisation works.

Next we'll cover what usually happens when management rewards A while expecting B and how measurements and rewards influence behaviour and why measuring the right things is essential to building a successful DevOps culture.

Continue on: [[DevOps - Metrics & Culture (theory)]]