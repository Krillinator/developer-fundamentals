---
icon: ☑
---
# Knowledge Check

![[quiz-test-img.jpg|361]]

Test your understanding of:
- Conway's Law
- Organisational Structure & Culture
- Cross-Functional Teams
- Shared Ownership & Responsibility
- Metrics & Behaviour
- Baselines & Continuous Improvement
- Vanity & Actionable Metrics
- Measuring Customer Value

Read each statement carefully and determine whether it is true or false.

---

### 1. Conway's Law

An organisation's communication structure can influence the architecture of the software it produces, even if the resulting architecture was not intentionally designed to reflect that structure.

- [ ] True
- [ ] False

---

### 2. Individual vs. Collective Success

The frontend, backend and database teams have all successfully achieved their individual objectives.

This means that the resulting product necessarily meets the customer's expectations.

- [ ] True
- [ ] False

---

### 3. Organising Around Business Domains

Organising cross-functional teams around business domains rather than individual technologies can reduce unnecessary dependencies and handovers between teams.

- [ ] True
- [ ] False

---

### 4. There Is No DevOps Team

An organisation can successfully adopt DevOps by creating a dedicated DevOps department, even if development and operations continue working independently with conflicting objectives.

- [ ] True
- [ ] False

---

### 5. Ownership & Responsibility

Benny develops a feature that causes an unexpected problem in production. Since the feature has already been handed over to operations, resolving the problem should no longer be Benny's responsibility.

This approach aligns with the principles of DevOps.

- [ ] True
- [ ] False

---

### 6. You Get What You Measure

A manager encourages developers to collaborate and share knowledge but rewards them based on how many features they individually deliver.

This measurement may unintentionally discourage collaboration, despite the manager's intentions.

- [ ] True
- [ ] False

---

### 7. Measuring Social Behaviour

When evaluating social coding, it is valuable to consider both how other developers reuse your code and how you make use of existing solutions.

- [ ] True
- [ ] False

---

### 8. Measuring Continuous Improvement

An organisation introduces several changes to its deployment process without measuring its original performance.

The organisation can still reliably determine how much the deployment process has improved without establishing a baseline.

- [ ] True
- [ ] False

---

### 9. Measuring What the Customer Experiences

Several instances of an application have failed during the past month. However, automated recovery procedures have ensured that customers could continue using the application without interruption.

The number of instance failures alone is insufficient to determine how well the service performed from the customer's perspective.

- [ ] True
- [ ] False

---

### 10. Vanity & Actionable Metrics

An online shopping platform receives significantly more website visits than it did last month.

Without any additional information about customer behaviour, purchases or revenue, the organisation can conclude that its business performance has improved.

- [ ] True
- [ ] False

---

**See how you did below.**

# Quiz Answers

> [!success]- Question 1 - Conway's Law
> - [x] True
> - [ ] False
>
> Conway's Law describes how the communication structure of an organisation tends to influence the architecture of the systems it creates.
>
> By recognising this relationship, organisations can deliberately structure their teams around the products and architectures they want to create.

> [!success]- Question 2 - Individual vs. Collective Success
> - [ ] True
> - [x] False
>
> Individual success does not necessarily translate into collective success.
>
> ![[devops-taylorism-problematic-methodology-2-explained.png]]
>
> Each team may achieve its own technical objectives while the combined product fails to meet the customer's expectations. Teams should work towards shared objectives that reflect the value delivered to the customer.
> 
> ![[devops-customer-request-taylorism-problem.png]]

> [!success]- Question 3 - Organising Around Business Domains
> - [x] True
> - [ ] False
>
> Cross-functional teams possess the different areas of expertise required to develop, test, deploy and maintain their products.
>
> Organising around business domains allows teams to handle more of their work independently, reducing unnecessary handovers and dependencies.

> [!success]- Question 4 - There Is No DevOps Team
> - [ ] True
> - [x] False
>
> DevOps is an organisational mindset rather than the exclusive responsibility of a particular department.
>
> Creating another team between development and operations does not automatically resolve the underlying communication problems. It may instead introduce another organisational silo.
>
> Having DevOps specialists is valuable, but everyone must contribute to the DevOps culture.

> [!success]- Question 5 - Ownership & Responsibility
> - [ ] True
> - [x] False
>
> DevOps encourages shared ownership throughout the entire software lifecycle.
>
> Benny and the operations team should collaborate to resolve the problem, understand why it occurred and identify opportunities for improvement.
>
> The question should not be "Whose problem is this?" but rather "How do we solve this together?"

> [!success]- Question 6 - You Get What You Measure
> - [x] True
> - [ ] False
>
> As Steven Kerr explored in his paper *On the Folly of Rewarding A, While Hoping for B*, people tend to prioritise the activities they are rewarded for.
>
> ![[devops-metrics-culture-management-a-b-expectation.png]]
>
> If collaboration takes time away from activities that contribute to individual performance measurements, developers may become less inclined to help each other.
>
> The organisation expects collaboration while rewarding individual performance.

> [!success]- Question 7 - Measuring Social Behaviour
> - [x] True
> - [ ] False
>
> Both perspectives are valuable when evaluating social coding:
> - Who is leveraging your code?
> - Whose code are you leveraging?
>
> One encourages developers to create reusable solutions, while the other encourages them to discover and reuse existing solutions.
>
> However, the objective is meaningful collaboration, not simply increasing the amount of reused code.

> [!success]- Question 8 - Measuring Continuous Improvement
> - [ ] True
> - [x] False
>
> A baseline provides a reference point against which future measurements can be compared.
>
> Without understanding the original situation, it becomes difficult to reliably determine how much progress has been made.
>
> Continuous improvement should be based on measurable results rather than assumptions.

> [!success]- Question 9 - Measuring What the Customer Experiences
> - [x] True
> - [ ] False
>
> The number of instance failures provides valuable information about the infrastructure, but it does not necessarily reflect the customer's experience.
>
> By also measuring recovery time and customer-facing availability, we can better understand how effectively the system continues to deliver its intended service despite failures.
>
> What we measure should reflect what we want to achieve.

> [!success]- Question 10 - Vanity & Actionable Metrics
> - [ ] True
> - [x] False
>
> An increase in website visits may look impressive, but it does not necessarily mean that customers are purchasing more products or that the business is performing better.
>
> Without additional context, website visits may become a vanity metric.
>
> Actionable metrics provide meaningful information that helps us evaluate results and make informed decisions about what to do next.

---

**Passing grade: 80%**

Continue on: [[DevOps - The Culture Check (theory)]]