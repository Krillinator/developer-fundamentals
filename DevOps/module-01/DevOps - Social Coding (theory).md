---
icon: LiBook
---
# Table of Contents

1. [[#Overview|Overview]]
2. [[#Introduction|Introduction]]
3. [[#Social Coding|Social Coding]]
4. [[#InnerSource|InnerSource]]
5. [[#Social Coding in Practice|Social Coding in Practice]]
6. [[#Pair Programming|Pair Programming]]
7. [[#Git Repository Guidelines|Git Repository Guidelines]]
8. [[#Git Feature Branch Workflow|Git Feature Branch Workflow]]
9. [[#What's Next?|What's Next?]]

---

# Overview

![[undraw_pair-programming_9jyg.svg|588]]

In the previous lesson, we explored how DevOps encourages collaboration, shared responsibility and continuous improvement.

In this lesson, we'll explore social coding, how developers can contribute to projects across teams and how pair programming can improve both code quality and knowledge sharing.

---

# Introduction

Imagine that you're developing a payment system for an online store. Unknown to you, another team within the same organization has already developed something similar.

![[devops-social-coding-problem-explained-diagram.png]]

Because their repository is inaccessible to your team, you end up developing the same functionality from scratch.

The organization is essentially paying two teams to solve the same problem. This is one of the problems that social coding aims to solve.

---

# Social Coding

**Social coding** is an approach to software development where developers are encouraged to share code, exchange knowledge and contribute to each other's projects.

Rather than treating code as something that exclusively belongs to a particular team, it becomes a shared resource within the organization.

![[devops-social-coding-solution.png|627]]

This encourages:
- Code reuse.
- Knowledge sharing.
- Collaboration across teams.
- Reduced duplication of work.
- Shared responsibility.

---

# InnerSource

The open-source community has been working collaboratively for decades, allowing developers from different backgrounds to contribute to the same projects.

In traditional development, teams often maintain their own repositories and take responsibility for their own components. This provides clear ownership, makes responsibilities easier to manage and gives teams greater control over their codebase.

![[devops-traditional-development-diagram.png]]

**InnerSource** applies these principles within an organization.

![[devops-inner-source-diagram.png]]

Rather than making repositories available to the general public, organizations make their code accessible internally wherever appropriate, allowing employees from different teams to discover, reuse and contribute to existing projects.

**Open source** allows anyone to access, study, modify and contribute to software under an open-source licence.

![[devops-open-source-diagram.png]]

The difference between Open Source and InnerSource is who has access to the code. 
Open Source encourages collaboration across the public community, while InnerSource applies the same principles within an organization.

---

# Social Coding in Practice

Let's return to the payment system example. 
Imagine that another team has already developed 80% of the functionality needed.

Would it make sense to rebuild the entire system just to introduce the remaining 20%?

Instead, discuss the missing functionality with the repository owner and offer to develop it yourself.

A typical contribution process might look like this:
1. Discuss the proposed feature with the repository owner.
2. Create an issue describing the feature.
3. Fork the repository and create a branch.
4. Implement and test the changes.
5. Submit a pull request.
6. Have the changes reviewed and potentially merged.

The team gets the functionality it needs, the other team receives an improvement to its project and the organization avoids unnecessary development costs.

---

# Pair Programming

As we briefly explored in the previous lesson, **pair programming** originates from Extreme Programming (XP) and involves two developers working together on the same programming task.

The developers alternate between two roles:
- **Driver:** Writes the code and focuses on the immediate implementation.
- **Navigator:** Reviews the code, considers alternative solutions and thinks about what comes next.

By regularly switching roles, both developers remain actively involved in the development process.

**Why Pair Programming?**
Having another developer involved means that decisions are discussed, mistakes can be discovered earlier and knowledge is continuously exchanged.

This can lead to:
- Higher code quality.
- Earlier discovery of defects.
- Reduced maintenance costs.
- Improved technical skills.
- A broader understanding of the codebase.

Consider what happens when the only developer who understands a particular part of the application goes on vacation. Pair programming helps reduce this dependency by ensuring that knowledge is shared rather than isolated.

---

# Git Repository Guidelines

Social coding encourages developers to contribute to each other's projects, but how do we manage these contributions without creating chaos?

Establishing repository guidelines helps teams maintain a consistent way of working while ensuring that contributions are reviewed before becoming part of the project.

Some common guidelines include:
- Organize repositories around individual components where appropriate.
- Create a new branch for each issue or feature.
- Avoid unnecessarily long-lived branches.
- Use pull requests to introduce changes to the main branch.
- Have another developer review your contributions.
- Delete feature branches once they have been merged.

**Repository Structure**
Let's take an online store as an example which consists of three microservices responsible for payments, orders and inventory.

Giving each microservice its own repository allows teams to develop and maintain individual components independently.

> [!NOTE]- Monorepos
> A monorepo is a single repository containing multiple projects or components. While separate repositories can encourage independence, monorepos are also used successfully in production. The appropriate structure depends on the organization's needs.

---

# Git Feature Branch Workflow

Imagine that you've been assigned an issue to introduce discount codes to our online store.

Rather than making changes directly to the main branch, you create a separate branch where you can develop and test your feature without affecting the existing codebase.

![[Git Branch - Workflow.png]]

A typical Git Feature Branch Workflow looks like this:

1. Clone the repository, or fork it first if necessary.
2. Create a branch for the issue you're working on.
3. Implement, test and commit your changes.
4. Push your branch to the remote repository.
5. Create a pull request.
6. Have another developer review your changes.
7. Merge the approved changes into the main branch.
8. Delete the feature branch.

**Pull Requests & Code Reviews**

A pull request provides an opportunity for other developers to review your changes, ask questions and suggest improvements before the code becomes part of the project.

![[Pull Request - Overview.png|540]]

Having another developer review your code encourages knowledge sharing, helps discover mistakes earlier and ensures that more than one person understands the changes being introduced.

This is how the Git Feature Branch Workflow supports the principles of social coding.
Remember: Every pull request, is a chance to review someone's code.

Read more: [[Branches - Basics]]
Read more: [[Agile - MVP]]

---

# What's Next?

Next up, we'll explore Behaviour-Driven Development (BDD) and Test-Driven Development (TDD), and how defining expected behaviour and writing tests before implementation can help us build more reliable software.

Continue on: [[DevOps/module-01/DevOps - TDD & BDD (theory)]]

---
