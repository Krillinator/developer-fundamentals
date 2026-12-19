---
icon: ☑
---
# Knowledge Check

![[quiz-test-img.jpg|361]]

Test your understanding of:
- Foundations of Agility
- From Agile to DevOps
- Social Coding
- TDD & BDD
- Cloud-Native Microservices
- Preparing for Failure
- Taylorism & Silos
- Infrastructure as Code

Read each scenario carefully. Some questions require you to combine concepts from multiple lessons.

---

### 1. Building the Right Product

Benny and Frida are developing a new ride-sharing application. Instead of spending six months implementing every planned feature, they release a basic version that allows passengers to request rides.

They collect customer feedback before deciding which features to develop next.

Which two concepts are being applied?

**Select TWO answers.**

- [ ] Waterfall development
- [ ] Minimum Viable Product (MVP)
- [ ] Command-and-control management
- [ ] Iterative development

---

### 2. Working Together

Frida discovers a problem in a repository maintained by another team. Rather than waiting for that team to resolve it, she submits a pull request containing a proposed solution.

Benny, who maintains the repository, reviews her changes and provides feedback before merging them.

Which approach best describes this way of working?

- [ ] Taylorism and working in silos
- [ ] InnerSource and collaborative code reviews
- [ ] Open Source and public contributions
- [ ] Immutable delivery and configuration management

*Assume the repository is private and belongs to their organisation.*

---

### 3. Understanding Requirements

Before implementing a new payment feature, Benny, Frida and a business representative discuss how the feature should behave. They describe the expected behaviour using Given, When and Then.

Benny then writes a failing unit test before implementing the functionality.

**True or False?**

The team is combining Behaviour-Driven Development (BDD) with Test-Driven Development (TDD).

- [ ] True
- [ ] False

---

### 4. Independent Development

Benny is developing a payment feature while Frida is improving the notification functionality of their ride-sharing application.

Both functionalities belong to the same monolithic application. Benny introduces a change that causes the shared CI/CD pipeline to fail, preventing Frida from releasing her completed feature.

Which architectural change could allow Frida to release her feature independently?

- [ ] Introducing more approval stages into the shared pipeline.
- [ ] Creating additional instances of the monolithic application.
- [ ] Separating payments and notifications into independently deployable microservices.
- [ ] Moving the monolithic application to a cloud provider.

---

### 5. Replacing a Failed Instance

The Trip Service stores important trip information in an external database. One of its instances crashes, and the infrastructure automatically creates a replacement.

The replacement instance can access previously saved trip information without requiring anyone to manually restore it.

Which concepts contribute to this behaviour?

**Select THREE answers.**

- [ ] Stateless service instances
- [ ] Cattle, not pets
- [ ] Server drift
- [ ] Automated failure recovery
- [ ] Command-and-control management

---

### 6. Identical Servers

Benny and Frida initially configure three identical servers. Over time, they manually install different software versions and introduce temporary fixes.

Eventually, the application behaves differently depending on which server handles a request.

**True or False?**

Moving these servers to a cloud provider automatically resolves configuration drift and ensures that their configurations remain identical.

- [ ] True
- [ ] False

---

### 7. Preventing Cascading Failures

The Payment Service becomes temporarily unavailable. The Trip Service repeatedly attempts to contact it, while incoming requests continue to accumulate.

Eventually, the Trip Service runs out of available resources, preventing passengers from accessing unrelated functionality.

Which approaches could help prevent this situation?

**Select THREE answers.**

- [ ] Retry failed requests immediately and indefinitely.
- [ ] Use exponential backoff and limit the number of retries.
- [ ] Use a circuit breaker to temporarily block requests to the failing service.
- [ ] Use bulkheads to isolate resources used by different functionalities.
- [ ] Allow the Trip Service to directly access the Payment Service's database.

---

### 8. Who Owns the Problem?

A development team completes a new application and hands it over to an operations team. The developers are immediately assigned to another project.

Several months later, a security vulnerability is discovered in one of the application's dependencies. The operations team struggles to resolve it because they lack knowledge about how the application was developed.

Which organisational change best addresses the underlying problem?

- [ ] Introduce more detailed handover documentation while maintaining the same team structure.
- [ ] Create long-lasting, cross-functional teams responsible for developing, operating and continuously improving their products.
- [ ] Assign all technical decisions to management.
- [ ] Create a separate team responsible exclusively for updating dependencies across every application.

---

### 9. A Temporary Security Fix

A security vulnerability is discovered in the Java version used by a containerised application.

Benny connects to a running container and manually updates Java. The application continues working, but several days later, the container crashes and is automatically replaced.

The replacement container contains the vulnerable Java version again.

Which actions would address the underlying problem?

**Select THREE answers.**

- [ ] Update the Dockerfile to reference a patched Java version.
- [ ] Build a new container image and store it in an image registry.
- [ ] Manually apply the same security patch whenever a container is replaced.
- [ ] Replace the existing containers using the updated image.
- [ ] Increase the number of replicas running the vulnerable image.

---

### 10. Designing for Change and Failure

A ride-sharing company is preparing for New Year's Eve, when demand for notifications is expected to increase significantly.

The company also plans to release a new version of its Notification Service. However, the developers are concerned that the new version might introduce unexpected failures.

They want to achieve the following:

- Increase notification capacity without unnecessarily scaling other services.
- Release the new version without immediately removing the previous version.
- Recover quickly if the new version introduces problems.
- Ensure notification failures do not prevent passengers from requesting rides.
- Reproduce infrastructure configurations without manual intervention.

Which approaches would help achieve these goals?

**Select FIVE answers.**

- [ ] Independently scale the Notification Service.
- [ ] Use Blue-Green Deployment to maintain the previous environment during the release.
- [ ] Manually configure each additional server to meet its individual requirements.
- [ ] Retain previous container images to support rollbacks.
- [ ] Allow all microservices to directly access each other's databases.
- [ ] Apply resilience patterns and graceful degradation to isolate notification failures.
- [ ] Use Infrastructure as Code to provision consistent environments.
- [ ] Require every microservice to be redeployed whenever the Notification Service changes.

---

**See how you did below.**

# Quiz Answers

> [!success]- Question 1 - Building the Right Product
> - [ ] Waterfall development
> - [x] Minimum Viable Product (MVP)
> - [ ] Command-and-control management
> - [x] Iterative development
>
> An **MVP** allows the team to validate assumptions with a basic product. Iterative development allows them to continuously improve that product based on feedback rather than implementing every planned feature upfront.

> [!success]- Question 2 - Working Together
> - [ ] Taylorism and working in silos
> - [x] InnerSource and collaborative code reviews
> - [ ] Open Source and public contributions
> - [ ] Immutable delivery and configuration management
>
> **InnerSource** applies practices commonly associated with Open Source within an organisation. Developers can contribute across team boundaries, while code reviews encourage collaboration, knowledge sharing and quality.

> [!success]- Question 3 - Understanding Requirements
> - [x] True
> - [ ] False
>
> **BDD** helps stakeholders establish a shared understanding of expected behaviour, which can be described using Gherkin.
>
> **TDD** guides implementation by writing a failing test, implementing the functionality and refactoring the code.
>
> BDD helps us build the right thing, while TDD helps us build the thing right.

> [!success]- Question 4 - Independent Development
> - [ ] Introducing more approval stages into the shared pipeline.
> - [ ] Creating additional instances of the monolithic application.
> - [x] Separating payments and notifications into independently deployable microservices.
> - [ ] Moving the monolithic application to a cloud provider.
>
> By separating payments and notifications into independently deployable services, each service can have its own CI/CD pipeline.
>
> Assuming Frida's changes do not depend on Benny's, she can release her feature without waiting for him to resolve his failing tests.

> [!success]- Question 5 - Replacing a Failed Instance
> - [x] Stateless service instances
> - [x] Cattle, not pets
> - [ ] Server drift
> - [x] Automated failure recovery
> - [ ] Command-and-control management
>
> Stateless service instances do not depend on locally stored state between requests. By preserving important information externally, instances can be treated as replaceable resources.
>
> Automated failure recovery allows the infrastructure to replace failed instances without requiring manual intervention.

> [!success]- Question 6 - Identical Servers
> - [ ] True
> - [x] False
>
> Cloud hosting describes where infrastructure runs. It does not automatically prevent configuration drift.
>
> Infrastructure as Code and configuration management help teams establish consistent, reproducible configurations rather than relying on individual manual changes.

> [!success]- Question 7 - Preventing Cascading Failures
> - [ ] Retry failed requests immediately and indefinitely.
> - [x] Use exponential backoff and limit the number of retries.
> - [x] Use a circuit breaker to temporarily block requests to the failing service.
> - [x] Use bulkheads to isolate resources used by different functionalities.
> - [ ] Allow the Trip Service to directly access the Payment Service's database.
>
> **Exponential backoff** reduces pressure on a failing service by increasing the waiting time between retry attempts.
>
> A **circuit breaker** temporarily prevents further requests when failures exceed a configured threshold.
>
> **Bulkheads** isolate resources so that problems affecting one functionality are less likely to affect unrelated functionalities.
>
> Together, these patterns improve resilience and reduce the risk of cascading failures.

> [!success]- Question 8 - Who Owns the Problem?
> - [ ] Introduce more detailed handover documentation while maintaining the same team structure.
> - [x] Create long-lasting, cross-functional teams responsible for developing, operating and continuously improving their products.
> - [ ] Assign all technical decisions to management.
> - [ ] Create a separate team responsible exclusively for updating dependencies across every application.
>
> Traditional project thinking often separates development from maintenance, creating handovers and potential knowledge loss.
>
> DevOps encourages **product thinking** and **end-to-end ownership**, where teams retain responsibility for their products throughout their lifecycle.
>
> Documentation is valuable, but it does not replace shared knowledge and responsibility.

> [!success]- Question 9 - A Temporary Security Fix
> - [x] Update the Dockerfile to reference a patched Java version.
> - [x] Build a new container image and store it in an image registry.
> - [ ] Manually apply the same security patch whenever a container is replaced.
> - [x] Replace the existing containers using the updated image.
> - [ ] Increase the number of replicas running the vulnerable image.
>
> Benny modified the running container rather than the image used to create it. Consequently, the replacement container was created using the original vulnerable image.
>
> **Immutable delivery** encourages us to update the source definition, build a new image and replace existing instances rather than manually modifying them.
>
> This also helps maintain consistency between development, testing and production environments.

> [!success]- Question 10 - Designing for Change and Failure
> - [x] Independently scale the Notification Service.
> - [x] Use Blue-Green Deployment to maintain the previous environment during the release.
> - [ ] Manually configure each additional server to meet its individual requirements.
> - [x] Retain previous container images to support rollbacks.
> - [ ] Allow all microservices to directly access each other's databases.
> - [x] Apply resilience patterns and graceful degradation to isolate notification failures.
> - [x] Use Infrastructure as Code to provision consistent environments.
> - [ ] Require every microservice to be redeployed whenever the Notification Service changes.
>
> This scenario combines several DevOps principles:
>
> - **Independent scaling:** Allocate additional capacity where it is needed.
> - **Blue-Green Deployment:** Introduce a new version while retaining the previous environment temporarily.
> - **Immutable delivery:** Preserve previous images to support reproducible deployments and rollbacks.
> - **Designing for failure:** Isolate failures and allow essential functionality to remain available.
> - **Infrastructure as Code:** Automatically provision consistent and reproducible infrastructure.
>
> These approaches complement each other, allowing teams to manage change, respond to increased demand and recover from failures with less manual intervention.

---

**Passing grade: 80%**

Each question is worth one point. For questions with multiple correct answers, all correct answers must be selected without selecting any incorrect answers.

---

Continue on: [[DevOps - Module 02]]

