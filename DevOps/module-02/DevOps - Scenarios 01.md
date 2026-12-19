---
icon: ☑
---
# Knowledge Check

![[quiz-test-img.jpg|361]]

Test your understanding of:

- DevOps Culture & Organisational Structure
- Working in Silos & Shadow IT
- Continuous Integration & Continuous Delivery
- Infrastructure as Code
- Social Coding & InnerSource
- Conway's Law
- Measuring Performance & Rewarding Behaviour
- Continuous Improvement

Read each scenario carefully before answering the associated questions. Some questions may have more than one correct answer.

---

## Scenario 1 - Another Team, Another Problem

A company called **Northstar Solutions AB** has decided to adopt DevOps. Management believes that introducing a dedicated DevOps team would allow the organisation to modernise its development processes without restructuring its existing departments.

Benny joins the newly established DevOps team. His responsibilities include maintaining CI/CD pipelines, coordinating infrastructure requests and facilitating communication between developers and operations.

Frida, an application developer, is working on a new customer portal. To test the application, she needs a separate environment with a database and an application server. She contacts Benny, who submits an infrastructure request to the operations team.

Thomas, who works in operations, explains that several other requests must be completed before Frida's environment can be provisioned. He estimates that it will take approximately two weeks.

Frida cannot wait that long. The customer demonstration is scheduled for Friday. Together with another developer, she creates an environment using a personal cloud account and uploads a copy of the company's customer database to test the application.

The demonstration is successful, and management congratulates the development team for meeting the deadline.

However, nobody questions why the developers had to circumvent the organisation's established procedures to accomplish their work.

---

### 1. Organisational Structure

What is the fundamental problem with Northstar Solutions' approach to adopting DevOps?

- [ ] Benny does not have enough technical experience.
- [ ] The organisation has introduced another functional silo without addressing its existing communication barriers.
- [ ] The operations team should be responsible for all software development.
- [ ] The organisation should replace its ticket system with a different ticket system.

---

### 2. Meeting the Deadline

Frida and her colleague successfully provisioned an environment outside the organisation's approved infrastructure.

Which statements describe this situation? **Select all that apply.**

- [ ] This is an example of Shadow IT.
- [ ] The developers have potentially introduced security and compliance risks.
- [ ] Meeting the deadline means their approach was necessarily appropriate.
- [ ] The situation indicates that existing organisational processes may not adequately support the development team's needs.

---

### 3. Infrastructure as Code

What could the organisation introduce to reduce the likelihood of similar situations occurring?

- [ ] Require developers to submit infrastructure requests earlier.
- [ ] Give every developer unrestricted administrative access to production.
- [ ] Provide approved, automated infrastructure provisioning through reusable Infrastructure as Code templates.
- [ ] Hire another person to coordinate infrastructure requests.

---

### 4. Rewarding Behaviour

Management congratulates the developers for meeting the deadline without investigating how they accomplished it.

Which principle does this potentially violate?

- [ ] Dev/Prod Parity
- [ ] Rewarding A while hoping for B
- [ ] The Circuit Breaker Pattern
- [ ] Test-Driven Development

---

## Scenario 2 - The Friday Release

Frida works as a developer at an online furniture retailer. The company has organised its technical departments according to their areas of expertise: frontend development, backend development, database administration and operations.

Frida has been assigned a feature that allows customers to save multiple delivery addresses. Implementing the feature requires changes to the user interface, application logic and database schema. She completes the backend functionality within three days. However, the frontend and database teams are occupied with other assignments. While waiting, Frida begins working on another feature.

Three weeks later, the remaining changes are completed. Frida returns to her original feature and discovers that several parts of the application have changed since she created her development branch. She spends most of the afternoon resolving merge conflicts.

On Friday, Thomas from operations receives the release instructions. The release contains several weeks' worth of changes from multiple developers. He follows the instructions and manually deploys the application. Shortly afterwards, customers report that they cannot complete their purchases.

The team eventually discovers that the production database is missing a required column. Although the application worked in the development environment, the database migration was never applied to production. The release is rolled back.

When Frida suggests introducing automated deployment and integration tests, her manager responds:

"We don't have time to improve the deployment process. We're already behind schedule."

---

### 5. Conway's Law

Which statement best describes the relationship between the company's organisational structure and its development process?

- [ ] Organising teams by technical expertise guarantees independent software delivery.
- [ ] The organisation's communication structure creates dependencies and handovers between technical departments.
- [ ] The company must adopt microservices before its employees can collaborate.
- [ ] Conway's Law only applies to the physical architecture of computer systems.

---

### 6. Continuous Integration

What could have reduced the integration problems Frida experienced? **Select all that apply.**

- [ ] Integrating small, tested changes into the main branch more frequently.
- [ ] Keeping development branches isolated for longer periods.
- [ ] Using automated builds and tests to provide early feedback.
- [ ] Using feature flags where appropriate to separate deployment from feature activation.

---

### 7. Continuous Delivery

Which improvement would most directly address the deployment failure described in the scenario?

- [ ] Ask Thomas to read the deployment instructions more carefully.
- [ ] Release software less frequently to reduce the number of deployments.
- [ ] Automate and verify the database migration as part of the deployment pipeline.
- [ ] Perform all future testing directly in production.

---

### 8. Continuous Improvement

The manager argues that the team cannot afford to spend time improving its deployment process.

Why is this reasoning problematic?

- [ ] Deployment automation guarantees that failures will never occur.
- [ ] Developers should never be concerned with delivery deadlines.
- [ ] Repeatedly dealing with preventable failures consumes time that could otherwise be invested in delivering value.
- [ ] Continuous improvement requires the organisation to stop developing new functionality indefinitely.

---

## Scenario 3 - The Cost of Being Helpful

A company called BrightCart operates an e-commerce platform built using microservices. Its development teams are organised around business domains, including Accounts, Orders, Payments and Products.

Benny works in the Orders team and has been assigned a feature that automatically generates downloadable invoices for customers. He discovers that the Payments team already maintains a library for generating PDF documents. Rather than developing another solution from scratch, Benny contacts Frida, a developer in the Payments team.

Unfortunately, the library is maintained in a repository that only members of the Payments team can access. Frida explains that sharing the repository would require approval from her manager. Benny decides to develop his own PDF generation library instead.

Several days later, he encounters problems with document formatting, character encoding and large invoices. Frida offers to help him and spends several afternoons reviewing his implementation. With her assistance, Benny eventually completes the feature.

At the end of the quarter, management evaluates individual employee performance based on the number of completed features. Benny receives recognition for delivering his invoice functionality. Frida, however, has completed fewer features than expected because she spent considerable time helping Benny.

During her performance review, Thomas, her manager, encourages her to focus more on her own assignments. The next time Benny asks Frida for assistance, she politely declines.

---

### 9. Social Coding

What could BrightCart have done to encourage collaboration and reduce duplicated work? **Select all that apply.**

- [ ] Make suitable repositories accessible to other teams within the organisation.
- [ ] Encourage developers to contribute improvements to existing shared libraries.
- [ ] Require every team to develop its own implementation of common functionality.
- [ ] Establish contribution guidelines and code review procedures for shared repositories.

---

### 10. Rewarding A While Hoping for B

Which statement best describes the problem with BrightCart's performance evaluation?

- [ ] Frida should have completed more features instead of helping Benny.
- [ ] The organisation rewards individual feature delivery while expecting employees to collaborate and share knowledge.
- [ ] Benny should not receive recognition for completing his feature.
- [ ] Measuring employee performance is inherently incompatible with DevOps.

---

### 11. Measuring What Matters

Which measurements could help BrightCart better understand and encourage social coding? **Select all that apply.**

- [ ] Contributions made to repositories maintained by other teams.
- [ ] The number of lines of code written by each developer.
- [ ] The extent to which teams benefit from existing shared solutions.
- [ ] Feedback from employees about collaboration and knowledge sharing.

---

### 12. Establishing a Baseline

BrightCart decides to introduce InnerSource practices and improve collaboration between its teams.

What should the organisation do before attempting to evaluate whether these changes are successful?

- [ ] Assume that collaboration will improve once repositories become accessible.
- [ ] Establish a baseline of existing collaboration, code reuse and employee experiences.
- [ ] Compare the number of employees in each development team.
- [ ] Reward the developer who submits the largest number of pull requests.

---

**See how you did below.**

# Quiz Answers

> [!success]- Question 1 - Organisational Structure
> - [ ] Benny does not have enough technical experience.
> - [x] The organisation has introduced another functional silo without addressing its existing communication barriers.
> - [ ] The operations team should be responsible for all software development.
> - [ ] The organisation should replace its ticket system with a different ticket system.
>
> Northstar Solutions has attempted to adopt DevOps without fundamentally changing how its employees work together.
>
> Instead of removing the Wall of Confusion between development and operations, the organisation has introduced another team to manage communication between them.
>
> ![[devops-wall-of-confusion.png]]
>
> Having dedicated DevOps specialists is not inherently problematic. The problem arises when those specialists become another isolated department responsible for coordinating work between existing silos.

> [!success]- Question 2 - Meeting the Deadline
> - [x] This is an example of Shadow IT.
> - [x] The developers have potentially introduced security and compliance risks.
> - [ ] Meeting the deadline means their approach was necessarily appropriate.
> - [x] The situation indicates that existing organisational processes may not adequately support the development team's needs.
>
> Shadow IT occurs when employees introduce or use technology outside the organisation's approved IT processes.
>
> Frida's decision introduces several potential risks, particularly because customer data has been transferred to an unapproved environment.
>
> However, rather than simply blaming Frida, the organisation should also investigate why its existing infrastructure provisioning process was unable to meet the development team's needs.
>
> Addressing the underlying problem may help prevent similar situations in the future.

> [!success]- Question 3 - Infrastructure as Code
> - [ ] Require developers to submit infrastructure requests earlier.
> - [ ] Give every developer unrestricted administrative access to production.
> - [x] Provide approved, automated infrastructure provisioning through reusable Infrastructure as Code templates.
> - [ ] Hire another person to coordinate infrastructure requests.
>
> Infrastructure as Code allows infrastructure to be provisioned in a consistent, repeatable and automated manner.
>
> By providing approved infrastructure templates through a self-service platform, developers could provision environments without waiting for someone to perform the work manually.
>
> The organisation can still enforce security policies, access restrictions and infrastructure standards.
>
> Automation does not have to come at the expense of governance.

> [!success]- Question 4 - Rewarding Behaviour
> - [ ] Dev/Prod Parity
> - [x] Rewarding A while hoping for B
> - [ ] The Circuit Breaker Pattern
> - [ ] Test-Driven Development
>
> The organisation wants employees to follow secure and approved procedures, but it rewards them for meeting deadlines without considering how those deadlines were met.
>
> | Rewarding A | Hoping for B |
> | ----------- | ------------ |
> | Meeting deadlines regardless of the approach | Secure and sustainable software delivery |
>
> By recognising the outcome without considering the behaviour that produced it, management may unintentionally encourage employees to circumvent established procedures in the future.
>
> This illustrates Steven Kerr's concept of rewarding A while hoping for B.

> [!success]- Question 5 - Conway's Law
> - [ ] Organising teams by technical expertise guarantees independent software delivery.
> - [x] The organisation's communication structure creates dependencies and handovers between technical departments.
> - [ ] The company must adopt microservices before its employees can collaborate.
> - [ ] Conway's Law only applies to the physical architecture of computer systems.
>
> Conway's Law describes how the structure of a system tends to reflect the communication structure of the organisation that designs it.
>
> Frida cannot deliver a complete feature independently because the necessary technical responsibilities are distributed across several departments.
>
> Organising cross-functional teams around business capabilities could reduce these dependencies by bringing the necessary expertise together.
>
> Remember that specialisation itself is not the problem. The problem is when specialisation leads to isolation and unnecessary handovers.

> [!success]- Question 6 - Continuous Integration
> - [x] Integrating small, tested changes into the main branch more frequently.
> - [ ] Keeping development branches isolated for longer periods.
> - [x] Using automated builds and tests to provide early feedback.
> - [x] Using feature flags where appropriate to separate deployment from feature activation.
>
> Continuous Integration encourages developers to integrate small, working changes frequently rather than allowing branches to diverge over extended periods.
>
> The longer Frida's branch remains isolated, the greater the opportunity for conflicting changes to accumulate.
>
> Automated builds and tests provide early feedback, while feature flags can allow unfinished functionality to remain inactive after integration.
>
> The objective is to discover integration problems when they are still small and relatively inexpensive to resolve.

> [!success]- Question 7 - Continuous Delivery
> - [ ] Ask Thomas to read the deployment instructions more carefully.
> - [ ] Release software less frequently to reduce the number of deployments.
> - [x] Automate and verify the database migration as part of the deployment pipeline.
> - [ ] Perform all future testing directly in production.
>
> The application depended on a database schema change that was never applied to production.
>
> Rather than relying on Thomas to remember every manual deployment step, the organisation could incorporate version-controlled database migrations into its deployment pipeline.
>
> By testing the application and its migrations together in a production-like environment, the team could discover missing dependencies before releasing the application to customers.
>
> This makes the deployment process more consistent, repeatable and reliable.

> [!success]- Question 8 - Continuous Improvement
> - [ ] Deployment automation guarantees that failures will never occur.
> - [ ] Developers should never be concerned with delivery deadlines.
> - [x] Repeatedly dealing with preventable failures consumes time that could otherwise be invested in delivering value.
> - [ ] Continuous improvement requires the organisation to stop developing new functionality indefinitely.
>
> The organisation is caught in a rather unfortunate cycle.
>
> ![[knowledge-check-continuous-improvement-cycle.png]]
>
> Because deployments are unreliable, the team spends considerable time resolving deployment problems. Because the team spends considerable time resolving deployment problems, management believes there is no time to improve the deployment process.
>
> Unless the organisation invests time in addressing the underlying problems, this cycle is likely to continue.
>
> Continuous improvement means recognising that improving how we work is itself valuable work.

> [!success]- Question 9 - Social Coding
> - [x] Make suitable repositories accessible to other teams within the organisation.
> - [x] Encourage developers to contribute improvements to existing shared libraries.
> - [ ] Require every team to develop its own implementation of common functionality.
> - [x] Establish contribution guidelines and code review procedures for shared repositories.
>
> InnerSource applies open-source collaboration principles within an organisation.
>
> Rather than restricting access to the PDF library, the Payments team could allow other teams to use it and contribute improvements through an established contribution process.
>
> Benny could then build upon an existing solution instead of spending several days solving problems that his colleagues had already encountered.
>
> The Payments team can retain ownership of the library while welcoming contributions from other teams.

> [!success]- Question 10 - Rewarding A While Hoping for B
> - [ ] Frida should have completed more features instead of helping Benny.
> - [x] The organisation rewards individual feature delivery while expecting employees to collaborate and share knowledge.
> - [ ] Benny should not receive recognition for completing his feature.
> - [ ] Measuring employee performance is inherently incompatible with DevOps.
>
> Frida's contribution helped the organisation deliver valuable functionality. However, the organisation's performance evaluation does not recognise that contribution.
>
> | Rewarding A | Hoping for B |
> | ----------- | ------------ |
> | Individual feature delivery | Collaboration and knowledge sharing |
>
> By encouraging Frida to focus exclusively on her own assignments, management has effectively discouraged her from helping other teams.
>
> Frida's behaviour has changed, but not in the direction the organisation originally intended.

> [!success]- Question 11 - Measuring What Matters
> - [x] Contributions made to repositories maintained by other teams.
> - [ ] The number of lines of code written by each developer.
> - [x] The extent to which teams benefit from existing shared solutions.
> - [x] Feedback from employees about collaboration and knowledge sharing.
>
> Social coding encourages us to consider both how others benefit from our work and how we benefit from theirs.
>
> Measuring cross-team contributions, code reuse and employee experiences can help the organisation understand whether collaboration is taking place.
>
> However, these measurements must be interpreted carefully. Rewarding the number of contributions alone could encourage employees to submit unnecessary changes simply to improve their statistics.
>
> Remember, the objective is to improve collaboration, not to maximise a number.

> [!success]- Question 12 - Establishing a Baseline
> - [ ] Assume that collaboration will improve once repositories become accessible.
> - [x] Establish a baseline of existing collaboration, code reuse and employee experiences.
> - [ ] Compare the number of employees in each development team.
> - [ ] Reward the developer who submits the largest number of pull requests.
>
> Before introducing improvements, the organisation needs to understand its current situation.
>
> By establishing a baseline, BrightCart can compare future measurements with its initial results.
>
> For example, the organisation could evaluate whether duplicated development work has decreased, whether cross-team contributions have increased and whether employees feel more comfortable asking other teams for assistance.
>
> Without a baseline, how would the organisation know whether its changes actually made things better?

---

**Passing grade: 9/12 correct answers**

For questions with multiple correct answers, all correct options must be selected without selecting any incorrect options.

Continue on: [[Docker - Start Here]]