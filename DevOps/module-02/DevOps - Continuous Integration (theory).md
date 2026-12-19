---
icon: LiBook
---
# Table of Contents

1. [[#Overview]]
2. [[#Introduction]]
3. [[#Continuous Integration]]
4. [[#Continuous Delivery]]
5. [[#Continuous Deployment]]
6. [[#Traditional Development vs. Continuous Integration]]
7. [[#Working in Small Batches]]
8. [[#Automated Builds & Testing]]
9. [[#Benefits of Continuous Integration]]
10. [[#What's Next?]]

---

# Overview

![[undraw_version-control_e4yu.svg|316]]

In this lesson, we'll explore how Continuous Integration and Continuous Delivery allow developers to integrate, verify and deliver software changes more frequently.

We'll also look at why working in small batches, automating tests and maintaining a deployable codebase are important parts of working DevOps.

---

# Introduction

Imagine that Benny and Frida have been working on separate features for three weeks without integrating their changes. Although both features work perfectly on their respective branches, merging them introduces conflicts and unexpected problems. 

![[undraw_buggy-code_qtah.svg|182]]

Instead of developing new features, they now have to spend time resolving conflicts and figuring out why their combined code no longer works.

What if they had integrated their changes more frequently?

---

# Continuous Integration

**Continuous Integration (CI)** is the practice of frequently integrating code changes into a shared codebase. Each change is automatically built and tested to verify that it works alongside existing functionality before being merged.

![[undraw_scrum-board_7bgh.svg|251]]

Rather than waiting until several features are complete, developers integrate smaller changes regularly, preferably at least once a day. The objective is to identify problems early and maintain a potentially deployable codebase.

---

# Continuous Delivery

**Continuous Delivery (CD)** extends Continuous Integration by ensuring that verified software changes can be rapidly and safely released to production.

Changes are automatically prepared and deployed to a production-like environment, where they can be further verified before reaching customers. For example, if our production application runs in containers on Kubernetes, our testing environment should ideally use similar technologies.

The application remains ready for release, but deploying it to production may still require a manual decision. 

---

# Continuous Deployment

While CI/CD helps automate many aspects of software delivery, there are still a few challenges to consider.

![[devops-ci-cd-comparison-to-deployment-1-explained-diagram.png]]

**Continuous Deployment** takes Continuous Delivery one step further. Instead of requiring someone to initiate a production release, changes that successfully pass all required automated checks are automatically deployed to production.

![[devops-ci-cd-comparison-to-deployment-2-explained-diagram.png]]

Continuous Deployment removes the need to manually initiate every production release. By automatically deploying changes that pass all required checks, teams can deliver new features and bug fixes to users more frequently, reduce repetitive work and receive faster feedback from real-world usage.

However, this requires reliable automated testing, effective monitoring and the ability to recover quickly if something goes wrong. The goal is not simply to deploy faster, but to deploy frequently with confidence.

---

# Traditional Development vs. Continuous Integration

Traditionally, developers often worked on long-lived development branches that were periodically merged into a release branch. As development continued, these branches gradually became increasingly different from one another, making integration more complicated.

![[devops-long-lived-development-branches-diagram.png]]

Continuous Integration encourages developers to work with short-lived branches instead. Smaller changes are frequently built, tested, reviewed and merged into the main branch. Once a branch has been merged, it can be deleted.

![[devops-short-lived-feature-branches-diagram.png]]

Modern version control systems such as Git make creating and removing branches inexpensive, allowing developers to work this way without the limitations associated with some older version control systems.

---

# Working in Small Batches

The longer developers work independently without integrating their changes, the greater the opportunity for their code to diverge.

![[devops-working-in-small-batches-problem-diagram.png]]

Imagine that Benny and Frida are modifying the same application. If they integrate smaller changes every day, potential conflicts can be identified and resolved early. If they wait several weeks, identifying which changes caused a problem becomes considerably more difficult.

![[devops-working-in-small-batches-solution-diagram.png]]

Working in small batches reduces the complexity of integration, provides earlier feedback and allows developers to spend less time resolving accumulated problems.

> [!note] Pull Requests
> Pull requests also provide an opportunity for developers to communicate about their changes, review each other's code and share knowledge before integrating new functionality.

---

# Automated Builds & Testing

Every pull request should automatically trigger a build and execute the relevant tests. Tools such as GitHub Actions, Jenkins, CircleCI and Travis CI allow us to automate these tasks whenever changes are introduced to a repository.

The results are reported back to the pull request, allowing developers to identify problems before merging their changes. If a required test fails, the developer should investigate and resolve the problem before proceeding.

> [!important] Keep the Main Branch Deployable
> Imagine that Benny implements a new feature and merges it into the main branch, intending to write the tests tomorrow.
>
> Unfortunately, a critical security fix needs to be released that same afternoon. Can the team confidently deploy the main branch when Benny's new functionality has not been tested?
>
> Untested code introduces uncertainty. The main branch should remain in a deployable state rather than becoming a collection of unfinished or unverified changes.

---

# Benefits of Continuous Integration

By integrating smaller changes and automatically verifying them, developers receive faster feedback and reduce the risks associated with combining code from multiple contributors.

The primary benefits include:
- Earlier detection of integration problems.
- Faster feedback for developers.
- Reduced risk of complex merge conflicts.
- Improved code quality through code reviews.
- Less repetitive manual testing.
- Greater confidence in the shared codebase.

Continuous Integration is ultimately about making integration a routine part of development rather than a separate, time-consuming activity that takes place before a release.

---

# What's Next?

We've explored how Continuous Integration and Continuous Delivery help teams integrate changes frequently and maintain a deployable codebase. But what happens when the software delivery process itself fails?

Next, we'll dive deeper into Continuous Delivery.

Continue on: [[DevOps - Continuous Delivery (theory)]]