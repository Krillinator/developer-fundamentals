---
icon: ☑
---
# Knowledge Check

![[quiz-test-img.jpg|361]]

Test your understanding of:
- Measuring Team Culture
- Blameless Culture
- Shared Responsibilities & Collaboration
- Site Reliability Engineering (SRE)
- Reducing Toil 
- Combining DevOps & SRE

Read each statement carefully and determine whether it is true or false.

---

### 1. Measuring Team Culture

An organisation asks its employees to evaluate statements about collaboration, shared responsibility and openness using a scale from 1 to 7.

By repeating the survey after introducing improvements, the organisation can evaluate whether employees' experiences have changed.

- [ ] True
- [ ] False

---

### 2. Developing a Blameless Culture

Benny accidentally introduces a change that causes an application to become unavailable in production.

Since the organisation practises a blameless culture, the team should restore the application without investigating Benny's mistake or the circumstances that allowed it to happen.

- [ ] True
- [ ] False

---

### 3. Shared Responsibilities & Welcoming New Ideas

Frida discovers a potential improvement to a deployment procedure that is normally maintained by another colleague.

Since the procedure is outside her immediate responsibilities, she should avoid questioning it or suggesting changes.

This behaviour aligns with a healthy DevOps culture.

- [ ] True
- [ ] False

---

### 4. Reducing Toil

An engineer spends several hours each week manually provisioning and configuring servers.

Rather than continuing to perform these tasks manually, the engineer develops an automated solution using Infrastructure as Code.

This is an example of applying software engineering principles to operational work and reducing toil.

- [ ] True
- [ ] False

---

### 5. Error Budgets

An online shopping platform has a Service Level Objective (SLO) of 99.9% availability over a 30-day period.

This provides an error budget of approximately 43 minutes of downtime. If the budget is exhausted, the organisation may temporarily prioritise reliability improvements over releasing new functionality.

- [ ] True
- [ ] False

---

### 6. DevOps VS Site Reliability Engineering

An organisation has a dedicated SRE team responsible for maintaining reliable infrastructure and several cross-functional product teams responsible for developing, deploying and maintaining their applications.

Since DevOps and SRE approach operational responsibilities differently, the organisation must choose one approach and abandon the other.

- [ ] True
- [ ] False

---

**See how you did below.**

# Quiz Answers

> [!success]- Question 1 - Measuring Team Culture
> - [x] True
> - [ ] False
>
> The initial survey establishes a baseline against which future measurements can be compared.
>
> By repeating the survey after introducing improvements, the organisation can evaluate whether people's experiences have changed.
>
> However, the objective is not simply to achieve higher scores. It is to create a healthier working environment where people feel comfortable collaborating, sharing ideas and reporting problems.

> [!success]- Question 2 - Developing a Blameless Culture
> - [ ] True
> - [x] False
>
> A blameless culture does not mean ignoring mistakes or removing accountability. It means investigating failures without focusing on punishing individuals.
>
> Rather than blaming Benny, the team should investigate how the change was able to reach production. Were the automated tests insufficient? Was important information missing? Could the deployment process be improved?
>
> Restoring the application resolves the immediate problem. Investigating the failure creates an opportunity to prevent similar incidents in the future.

> [!success]- Question 3 - Shared Responsibilities & Welcoming New Ideas
> - [ ] True
> - [x] False
>
> A healthy DevOps culture encourages curiosity, shared responsibility and the exchange of ideas.
>
> Frida should feel comfortable discussing her suggestion with the colleague responsible for the deployment procedure. Although her suggestion might not be implemented, it deserves to be considered.
>
> Remember the boat analogy? Just because the hole is underneath someone else's seat doesn't mean it won't affect you.

> [!success]- Question 4 - Reducing Toil
> - [x] True
> - [ ] False
>
> Within SRE, toil refers to repetitive, manual operational work that could be automated and provides little lasting value.
>
> By developing an automated provisioning solution, the engineer reduces repetitive work while making the process more consistent and repeatable.
>
> The time previously spent provisioning servers can now be invested in improving the reliability and efficiency of the infrastructure.
>
> This is one of the fundamental ideas behind Site Reliability Engineering.

> [!success]- Question 5 - Error Budgets
> - [x] True
> - [ ] False
>
> An error budget represents the amount of unreliability a service can tolerate while still meeting its Service Level Objective.
>
> | Availability Objective | Monthly Downtime Budget (30 days) |
> | --- | --- |
> | 99% | 7 hours and 12 minutes |
> | 99.9% | 43 minutes and 12 seconds |
> | 99.99% | 4 minutes and 19 seconds |
> | 99.999% | Approximately 26 seconds |
>
> Once the error budget is exhausted, the organisation may pause non-essential releases according to its agreed policy and focus on improving reliability.
>
> Error budgets help organisations balance the need for innovation with the need for stable and reliable services.

> [!success]- Question 6 - DevOps VS Site Reliability Engineering
> - [ ] True
> - [x] False
>
> DevOps and SRE are complementary approaches that share many of the same objectives, including automation, collaboration, continuous improvement and reliable software delivery.
>
> For example, an SRE team can maintain a reliable shared infrastructure platform while cross-functional product teams use that platform to develop, deploy and maintain their applications.
>
> devops-sre-platform-and-product-teams.png
>
> Having different responsibilities does not necessarily mean working in silos. What matters is that the teams collaborate and work towards shared objectives.

---

**Passing grade: 5/6 correct answers**

Continue on: [[DevOps - Scenarios 01]]