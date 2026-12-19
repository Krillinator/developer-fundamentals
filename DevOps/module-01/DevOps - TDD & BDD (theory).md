---
icon: LiBook
---
# Table of Contents

1. [[#Overview|Overview]]
2. [[#Introduction|Introduction]]
3. [[#Test-Driven Development (TDD)|Test-Driven Development]]
4. [[#Red, Green, Refactor|Red, Green, Refactor]]
5. [[#The Importance of Testing|The Importance of Testing]]
6. [[#Behaviour-Driven Development (BDD)|Behaviour-Driven Development]]
7. [[#Gherkin|Gherkin]]
8. [[#User Stories & Gherkin]]
9. [[#TDD & BDD|TDD & BDD]]
10. [[#Testing in DevOps|Testing in DevOps]]
11. [[#Acceptance Criteria]]
12. [[#What's Next?|What's Next?]]

---

# Overview

![[undraw_qa-engineers_kgp8.svg|386]]

In this lesson, we'll explore Test-Driven Development (TDD) and Behaviour-Driven Development (BDD), two approaches that encourage us to define what our software should do before implementing it.

>*"If it's worth building, it's worth testing.
> f it's not worth testing, why are you wasting your time working on it?"
>   -Scott Ambler*

---

# Introduction

Imagine that a company develops a discount system for an online store. Everything works as intended, but a few weeks later, another developer introduces a change that accidentally breaks it. Without automated tests, how would they know?

---

# Test-Driven Development (TDD)

**Test-Driven Development (TDD)** is an approach where tests guide the design and development of our code. Rather than writing the implementation first and testing it afterwards, we begin by defining what we expect the code to do. 

Let's return to the discount system as an example. 
Before the implementation of the functionality, a test is written in which a product is expected that costs 100 SEK and to cost 80 SEK after applying a 20% discount. 

By writing the test first, developers are encouraged to consider how the functionality should behave and how other developers might interact with it.

---

# Red, Green, Refactor

TDD follows a repeating workflow known as **Red, Green, Refactor**.

![[devops-tdd-red-green-refactor-diagram.png]]

1. **Red:** Write a test that fails because the expected functionality hasn't been implemented.
2. **Green:** Write just enough code to make the test pass.
3. **Refactor:** Improve the code without changing its intended behaviour.

Once satisfied with the implementation, the process is repeated for the next piece of functionality.

> [!NOTE] Why Red and Green?
> The names originate from testing tools that commonly display failing tests in red and passing tests in green.

---

# The Importance of Testing

A common argument against writing tests is that the developer already knows that their code works. But consider what happens if another developer tries to modify it six months later?

![[devops-automated-testing-regression-explained.png]]

And even if we never modify our own code, external libraries, dependencies and environments continue to change. 

Automated tests provide a baseline against which we can validate these changes.
This contributes to:
- Earlier discovery of defects.
- Greater confidence when modifying code.
- Safer refactoring and dependency updates.
- Reduced time spent debugging.

Writing tests takes time, but so does investigating problems that could have been discovered much earlier.

---

# Behaviour-Driven Development (BDD)

**Behaviour-Driven Development (BDD)** focuses on how the software should behave from the perspective of its users and other consumers.

Rather than immediately discussing technical implementation, developers, testers and stakeholders collaborate to establish what the system is expected to do.

![[devops-bdd-explained-diagram.png]]

Imagine that we are introducing discount codes to the online store. Before development begins, it's important to understand how the system should behave in different situations. 

Discovery typically takes place during user story creation, backlog refinement or a dedicated workshop. Developers, testers and business representatives, such as the Product Owner, come together to discuss the expected behaviour.

![[devops-bdd-discovery-phase.png]]

When discussing discount codes, several questions might arise:
- Can a discount code expire?
- Can customers combine multiple discount codes?
- What happens if a discount code is invalid?
- Are certain products excluded from discounts?

The goal is to establish a shared understanding of the expected behaviour before moving on to the next phase, **Formulation**.

---

# Gherkin

**Gherkin** is a structured, human-readable syntax commonly used in BDD to describe the expected behaviour of a system.

It uses the keywords:
- **Given:** The initial conditions.
- **When:** An action or event occurs.
- **Then:** The expected outcome.
- **And:** Additional conditions, actions or outcomes.

Let's return to the online store example and describe what should happen when a customer returns a product.

```gherkin
Feature: Product returns

  Scenario: Returned products are added back to inventory
    Given there are 3 black sweaters in stock
    And a customer has purchased a black sweater
    When the customer returns the sweater for a refund
    Then there should be 4 black sweaters in stock
```

These scenarios are understandable even without programming experience. Using tools such as Cucumber, Behave or JBehave, they can also serve as both specifications and a foundation for automated acceptance testing.

---
# User Stories & Gherkin

Continuing with the online store, imagine that the **Product Owner** wants to introduce discount codes to encourage customers to make purchases.

During the **Discovery phase**, the team discusses the requirements and agrees on the expected behaviour. These decisions can then be documented during the Formulation phase in what is known as a **feature file**.

``` Gherkin
Feature: Discount codes

  As a customer
  I want to apply discount codes to my order
  So that I can purchase products at a reduced price

  Scenario: Applying a valid discount code
    Given my shopping cart contains products worth 100 SEK
    And I have a valid 20% discount code
    When I apply the discount code
    Then my order total should be 80 SEK
```

The user story describes what the customer wants to achieve and why, while the scenario describes the expected behaviour in a specific situation. These scenarios provide concrete examples of the acceptance criteria.

A feature file contains one feature but can include multiple scenarios. Based on the discussions during Discovery, we could introduce additional scenarios, such as:
- Applying an expired discount code.
- Applying an invalid discount code.
- Combining multiple discount codes.
- Applying a discount code to an excluded product.

Since Gherkin uses natural language, stakeholders can review these scenarios and confirm whether they accurately describe the expected behaviour. Once agreed upon, developers and testers can turn them into automated acceptance tests during the **Automation** phase.

---

# TDD & BDD

While TDD and BDD share many principles, they approach software development from different perspectives.

| TDD                                 | BDD                                                |
| ----------------------------------- | -------------------------------------------------- |
| Focuses on the correctness of code. | Focuses on expected system behaviour.              |
| Commonly uses unit tests.           | Commonly uses acceptance tests.                    |
| Encourages better code design.      | Encourages a shared understanding of requirements. |
| Are we building the thing right?    | Are we building the right thing?                   |

These approaches complement each other rather than compete with one another.

---

# Testing in DevOps

DevOps aims to deliver software frequently and reliably. 
By incorporating automated tests into a CI/CD pipeline, we can validate changes before they reach production and quickly discover defects. TDD and BDD help establish a foundation for this automation by defining expected behaviour. After all, there's little value in delivering broken software faster.

---

### **Acceptance Criteria**

Acceptance criteria define the conditions that must be satisfied for a user story to be accepted. While a user story describes a need from the user's perspective, acceptance criteria clarify what the system must do to fulfil that need.

For our discount system, acceptance criteria could include:
- Valid discount codes must reduce the order total.
- Expired discount codes must be rejected.
- Customers cannot combine multiple discount codes.
- Invalid discount codes must display an error message.

**How does this relate to Gherkin?**
Gherkin provides a structured way of expressing acceptance criteria through concrete scenarios using the `Given`, `When` and `Then` syntax.

While acceptance criteria can be written as a simple list, Gherkin makes the expected behaviour more explicit by describing the initial conditions, the action taken and the expected outcome.

This also allows developers and testers to turn these scenarios into automated acceptance tests using tools such as Cucumber.

---

# **What's Next?**

We've now explored how BDD helps teams establish a shared understanding of expected behaviour and how Gherkin can be used to document it.

In the next lesson, we'll put this into practice through a small, realistic business case. We'll be given the outcome of an internal meeting between developers, testers and business stakeholders, where several requirements have been agreed upon.

Our task will be to interpret these requirements and translate them into Gherkin scenarios using the `Given`, `When` and `Then` syntax.

Continue on: [[DevOps/module-01/Kubernetes - Hands-On Writing Gherkin Scenarios]]