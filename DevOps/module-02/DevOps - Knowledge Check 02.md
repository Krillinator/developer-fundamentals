---
icon: ☑
---
# Knowledge Check

![[quiz-test-img.jpg|361]]

Test your understanding of:
- Taylorism & Silos
- Infrastructure as Code
- Continuous Integration
- Continuous Delivery & Deployment
- Deployment Strategies
- Organisational Impact of DevOps
- Shared Ownership & Responsibility

Read each question carefully. Some questions may have multiple correct answers.

---

### 1. Specialisation & Collaboration

Which statement best describes the difference between Taylorism and DevOps?

- [ ] DevOps encourages managers to make all technical decisions.
- [ ] Taylorism encourages cross-functional teams with shared ownership.
- [ ] DevOps encourages collaboration, while Taylorism emphasises specialisation and the separation of planning from execution.
- [ ] DevOps requires every team member to have identical technical skills.

---

### 2. Thinking in Products

An organisation creates temporary development teams that are dissolved once their applications have been delivered.

Which organisational approach would better align with DevOps?

- [ ] Create long-lasting teams responsible for their products throughout their lifecycle.
- [ ] Introduce additional handover procedures between development and operations.
- [ ] Assign all maintenance responsibilities to a separate operations team.
- [ ] Consider the product complete once its initial requirements have been implemented.

---

### 3. The Wall of Confusion

Why might an operations team traditionally be concerned about frequent software releases?

- [ ] Operations teams are primarily responsible for developing new features.
- [ ] Frequent releases always increase the number of software defects.
- [ ] Operations teams prefer applications with more functionality.
- [ ] Changes that lack sufficient testing and rollback procedures may threaten production stability.

---

### 4. Working DevOps

Which behaviours are encouraged within a DevOps organisation?

**Select THREE answers.**

- [ ] Sharing responsibility for application quality and stability.
- [ ] Separating development and operational goals.
- [ ] Encouraging collaboration across organisational boundaries.
- [ ] Automating repetitive and error-prone activities.
- [ ] Avoiding production changes whenever possible.

---

### 5. Temporary Environments

Frida needs an environment to test a new application version. She automatically provisions the required infrastructure, performs her tests and removes the environment when she is finished.

Which concept best describes this approach?

- [ ] Server drift
- [ ] Ephemeral infrastructure
- [ ] Continuous Deployment
- [ ] Command-and-control management

---

### 6. Integrating Changes

Benny and Frida work on separate features for several weeks before integrating their changes into the main branch.

Although every commit is automatically built and tested on its respective branch, the developers frequently encounter integration problems.

Which change would better align their workflow with Continuous Integration?

- [ ] Introduce longer development branches to reduce interruptions.
- [ ] Perform all integration testing immediately before a production release.
- [ ] Integrate smaller changes into the shared branch more frequently.
- [ ] Automatically deploy every feature branch to production.

---

### 7. Ready for Production

Every change introduced into the main branch is automatically built, tested and deployed to a production-like environment.

The application remains ready for production, but a team member must manually approve the production release.

**True or False?**

The team is practising Continuous Delivery without necessarily practising Continuous Deployment.

- [ ] True
- [ ] False

---

### 8. Learning from Knight Capital

An organisation manually deploys a new application version across eight servers. One server is accidentally overlooked and continues running obsolete code.

Which practices could help reduce the risk of a similar incident?

**Select THREE answers.**

- [ ] Automate deployments across all intended servers.
- [ ] Assume that a successful deployment to one server means all servers are correctly configured.
- [ ] Automatically verify the application version running on each server.
- [ ] Gradually introduce the new version while monitoring its behaviour.
- [ ] Allow each administrator to develop their own deployment procedure.

---

### 9. Deployment & Activation

Frida has completed a new payment feature, but the organisation is not yet ready to make it available to customers.

She wants to deploy the code today and activate the functionality next week without redeploying the application.

Which approach would best meet this requirement?

- [ ] Blue-Green Deployment
- [ ] Continuous Integration
- [ ] Feature Flags
- [ ] Ephemeral infrastructure

---

### 10. Everyone Is Responsible

Benny introduces a change that causes the automated build to fail. Since Frida did not write the failing code, she continues working without acknowledging the problem.

Meanwhile, the operations team is waiting for a verified application version to become available.

Which behaviours would better align with the principles of Continuous Delivery and DevOps?

**Select THREE answers.**

- [ ] Treat the broken build as a shared team responsibility.
- [ ] Disable the failing tests to allow the release to continue.
- [ ] Collaborate to identify and resolve the problem.
- [ ] Introduce a separate team responsible for fixing all failed builds.
- [ ] Investigate the underlying cause and identify opportunities to improve the delivery process.

---

**See how you did below.**

# Quiz Answers

> [!success]- Question 1 - Specialisation & Collaboration
> - [ ] DevOps encourages managers to make all technical decisions.
> - [ ] Taylorism encourages cross-functional teams with shared ownership.
> - [x] DevOps encourages collaboration, while Taylorism emphasises specialisation and the separation of planning from execution.
> - [ ] DevOps requires every team member to have identical technical skills.
>
> Taylorism separates planning from execution and divides work into specialised tasks. DevOps encourages people with different areas of expertise to collaborate towards a shared goal.
>
> Specialisation itself is not the problem. Isolation is.

> [!success]- Question 2 - Thinking in Products
> - [x] Create long-lasting teams responsible for their products throughout their lifecycle.
> - [ ] Introduce additional handover procedures between development and operations.
> - [ ] Assign all maintenance responsibilities to a separate operations team.
> - [ ] Consider the product complete once its initial requirements have been implemented.
>
> Unlike temporary projects, software products continue to evolve. Dependencies require updates, security vulnerabilities need to be addressed and customers introduce new requirements.
>
> Product thinking encourages long-lasting teams with end-to-end ownership.

> [!success]- Question 3 - The Wall of Confusion
> - [ ] Operations teams are primarily responsible for developing new features.
> - [ ] Frequent releases always increase the number of software defects.
> - [ ] Operations teams prefer applications with more functionality.
> - [x] Changes that lack sufficient testing and rollback procedures may threaten production stability.
>
> Development teams traditionally focus on delivering changes, while operations teams focus on maintaining stability.
>
> DevOps aims to resolve this conflict through collaboration, automation and shared responsibility rather than avoiding change.

> [!success]- Question 4 - Working DevOps
> - [x] Sharing responsibility for application quality and stability.
> - [ ] Separating development and operational goals.
> - [x] Encouraging collaboration across organisational boundaries.
> - [x] Automating repetitive and error-prone activities.
> - [ ] Avoiding production changes whenever possible.
>
> DevOps encourages teams to break down silos, establish shared goals and automate repetitive activities.
>
> The objective is to manage change safely rather than avoid it.

> [!success]- Question 5 - Temporary Environments
> - [ ] Server drift
> - [x] Ephemeral infrastructure
> - [ ] Continuous Deployment
> - [ ] Command-and-control management
>
> **Ephemeral infrastructure** is infrastructure that is created when needed, used for a particular purpose and discarded afterwards.
>
> Infrastructure as Code makes this approach practical by allowing environments to be provisioned automatically and consistently.

> [!success]- Question 6 - Integrating Changes
> - [ ] Introduce longer development branches to reduce interruptions.
> - [ ] Perform all integration testing immediately before a production release.
> - [x] Integrate smaller changes into the shared branch more frequently.
> - [ ] Automatically deploy every feature branch to production.
>
> Continuous Integration is not simply about automatically building and testing code. Developers must also integrate their changes frequently.
>
> Working in small batches reduces the number of accumulated changes, makes integration problems easier to identify and provides faster feedback.

> [!success]- Question 7 - Ready for Production
> - [x] True
> - [ ] False
>
> **Continuous Delivery** ensures that software can be safely released to production at any time.
>
> **Continuous Deployment** takes this further by automatically deploying changes to production once all required checks have passed.
>
> Continuous Delivery can therefore include a manual production release decision.

> [!success]- Question 8 - Learning from Knight Capital
> - [x] Automate deployments across all intended servers.
> - [ ] Assume that a successful deployment to one server means all servers are correctly configured.
> - [x] Automatically verify the application version running on each server.
> - [x] Gradually introduce the new version while monitoring its behaviour.
> - [ ] Allow each administrator to develop their own deployment procedure.
>
> Automated deployments reduce opportunities for human error, while automated verification helps identify inconsistencies between servers.
>
> Gradual deployments and effective monitoring can also help detect unexpected behaviour before it affects the entire production environment.

> [!success]- Question 9 - Deployment & Activation
> - [ ] Blue-Green Deployment
> - [ ] Continuous Integration
> - [x] Feature Flags
> - [ ] Ephemeral infrastructure
>
> Feature flags allow functionality to be enabled or disabled independently of the deployment process, provided the application supports runtime configuration.
>
> This is known as **decoupling deployment from activation**. The code can already exist in production without being available to customers.

> [!success]- Question 10 - Everyone Is Responsible
> - [x] Treat the broken build as a shared team responsibility.
> - [ ] Disable the failing tests to allow the release to continue.
> - [x] Collaborate to identify and resolve the problem.
> - [ ] Introduce a separate team responsible for fixing all failed builds.
> - [x] Investigate the underlying cause and identify opportunities to improve the delivery process.
>
> Continuous Delivery relies on shared responsibility, built-in quality and continuous improvement.
>
> A broken build affects the entire team's ability to deliver software. Rather than assigning blame or passing the problem to someone else, the team should collaborate to restore a working state and learn from the incident.

---

**Passing grade: 80%**

When you're ready, continue on: [[DevOps - Conway's Law & Culture (theory)]]