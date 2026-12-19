---
icon: LiBook
---
# Table of Contents

1. [[#Overview]]
2. [[#Introduction]]
3. [[#Site Reliability Engineering]]
4. [[#Reducing Toil]]
5. [[#Error Budgets]]
6. [[#SRE & DevOps]]
7. [[#Working Together]]
8. [[#What's Next?]]

---

# Overview

![[undraw_split-testing_eo23.svg|326]]

How do companies like Google manage to continuously introduce new functionality while keeping their services available to millions of users? Surely, introducing more changes also introduces more opportunities for things to go wrong?

How can automation reduce operational work and how can organisations balance the need for innovation with the need for reliable services?

---

# Introduction

Think about the last time you used Google Maps, watched a video on YouTube or searched for something on Google. These services are continuously being developed, maintained and updated, yet we rarely have to think about what's happening behind the scenes.

Servers require maintenance, software needs updating, infrastructure fails and customer demand constantly changes. Now consider the amount of work that would be required if someone had to manage all of this manually.

![[undraw_setup-wizard_45kx.svg|252]]

What if, instead of hiring more people to manage these repetitive tasks, we could develop software that performs them automatically? This would allow engineers to spend more time improving the systems rather than simply maintaining them.

---

# Site Reliability Engineering

**Site Reliability Engineering (SRE)** is an approach to managing reliable software systems by applying software engineering principles to operational work. The approach originated at Google and places considerable emphasis on automation, reliability and measurable service objectives.

Let's say Benny is responsible for provisioning new servers. The first time, he performs the installation and configuration manually. A few days later, he receives another request for an identical server and repeats the procedure. By the time the third request arrives, Benny starts wondering why he's still doing this himself.

Instead of continuing to provision servers manually, Benny writes code that performs the procedure automatically. Not only has he reduced his own workload, but he has also made the process more consistent, repeatable and less dependent on human intervention.

Remember Infrastructure as Code? 
This is a perfect example of how software engineering can be applied to operational responsibilities.

---

# Reducing Toil

In SRE, **toil** refers to repetitive, manual operational work that could be automated and provides little lasting value.

Examples of potential toil include:
- Manually provisioning and configuring servers.
- Repeatedly restarting failed applications.
- Manually collecting and processing operational logs.
- Performing repetitive deployment procedures.
- Repeatedly resolving the same operational incidents.

Google's SRE approach aims to limit operational work to approximately 50% of an engineer's time, leaving at least half for engineering work that improves the reliability, scalability and efficiency of the systems they maintain.

Consider an engineer who spends two hours every morning performing the same maintenance procedure. Over a five-day working week, that's ten hours spent repeating the same task. If the engineer spends one working day automating the procedure, that investment could already pay for itself within the following week.

And here's the beautiful part. The benefits don't stop there. Every new server that requires the same maintenance can potentially benefit from the very same automation.

> [!important]- Automating Yourself Out of a Job
> A somewhat humorous way of describing the objective of SRE is that engineers should continuously try to automate themselves out of a job.
>
> Of course, the objective is not to make engineers redundant. It's to free them from repetitive work so they can spend their time solving more meaningful problems.

---

# Error Budgets

One of the most interesting concepts within SRE is the **error budget**. Rather than expecting a service to never experience a failure, we establish an acceptable level of unreliability based on what the service is expected to deliver.

For example, an online shopping platform might establish a **Service Level Objective (SLO)** of 99.9% availability over a 30-day period. This leaves an error budget of 0.1%, which corresponds to approximately 43 minutes of downtime if availability is measured using time.

| Availability Objective | Monthly Downtime Budget (30 days) |
| --- | --- |
| 99% | 7 hours and 12 minutes |
| 99.9% | 43 minutes and 12 seconds |
| 99.99% | 4 minutes and 19 seconds |
| 99.999% | Approximately 26 seconds |

Notice how dramatically the available error budget decreases with every additional nine. Maintaining higher availability can require considerable engineering effort and additional resources. But does every service actually need that level of reliability?

## Managing the Error Budget

Let's say Benny and Frida are developing new functionality for an online shopping platform with an error budget of approximately 43 minutes per month.

| Event | Downtime | Remaining Budget |
| --- | --- | --- |
| Beginning of the month | 0 minutes | 43 minutes |
| First incident | 10 minutes | 33 minutes |
| Second incident | 15 minutes | 18 minutes |
| Third incident | 18 minutes | 0 minutes |

As long as the service operates within its error budget, the developers can continue introducing changes according to the agreed release policy. However, once the budget has been exhausted, the team may need to temporarily pause non-essential releases and prioritise reliability improvements.

What's particularly interesting about this approach is that development and operations no longer need to argue about whether the application is stable enough to introduce another change. They have an agreed and measurable objective to guide that decision.

> [!note]- SLI, SLO & SLA
> These three terms are commonly used within Site Reliability Engineering:
>
> - **Service Level Indicator (SLI):** What we actually measure, such as availability, latency or the percentage of successful requests.
> - **Service Level Objective (SLO):** The target we want to achieve, such as 99.9% availability.
> - **Service Level Agreement (SLA):** A formal agreement describing the level of service promised to a customer and potentially the consequences of not meeting it.
>
> Error budgets are typically derived from SLOs.

> [!important]- An Error Budget Is Not a Target
> Having an error budget of 43 minutes does not mean that we should deliberately make our service unavailable for 43 minutes every month.
>
> The budget represents how much unreliability we can tolerate while still meeting our service objective. It helps us balance the risks of introducing changes against the benefits of delivering new functionality.

---

# SRE & DevOps

At this point, you might be wondering whether Site Reliability Engineering is simply another name for DevOps. After all, both encourage automation, collaboration, continuous improvement and shared responsibility for reliable software.

The difference lies primarily in their focus. DevOps describes a broader organisational culture and way of working, while SRE provides concrete engineering practices for managing the reliability of software systems.

| DevOps | Site Reliability Engineering |
| --- | --- |
| Breaking down organisational silos | Applying engineering to operational work |
| Improving software delivery | Improving service reliability |
| Automating the software lifecycle | Reducing operational toil |
| Encouraging shared ownership | Establishing measurable reliability objectives |
| Continuous Integration & Delivery | SLOs and error budgets |
| Blameless culture | Blameless culture |

In organisations with dedicated SRE teams, developers may periodically participate in operational work to better understand the challenges involved in maintaining their applications. Similarly, when operational workloads become excessive, developers may contribute to resolving reliability problems and reducing toil.

Both approaches encourage people to understand the consequences of their work. Neither benefits from developers introducing changes without understanding their operational impact, or operations preventing changes simply because they introduce risk.

> [!quote]- You Build It, You Run It
> The idea behind this expression is that the responsibility for software does not end once it has been developed and deployed. Understanding how software behaves in production is an important part of developing better software.

---

# Working Together

DevOps and SRE do not need to compete with one another. In fact, they can complement each other quite naturally.

Consider a cloud environment where a dedicated SRE team maintains a shared platform that provides application hosting, monitoring, automated recovery and infrastructure provisioning. Development teams can then use this platform to build, deploy and maintain their own applications without having to manage every underlying infrastructure component themselves.

The SRE team focuses on making the platform reliable and reducing operational toil, while the product teams focus on delivering customer value through their applications. Both contribute to the reliability of the overall service and collaborate when problems cross their respective areas of responsibility.

Comparing this to public transport, someone needs to maintain the railway infrastructure, while someone else operates the trains and provides the passenger service. Their responsibilities differ, but neither can successfully deliver the service without the other.

> [!important]- Are We Introducing Another Silo?
   Having dedicated specialists is not the same as working in silos.
>
> A dedicated SRE team can provide valuable expertise and infrastructure without becoming an organisational barrier. What matters is that teams communicate, collaborate and work towards shared objectives rather than simply passing responsibilities between each other.

> [!question]- What About A.I Agents & Silo's?
> DevOps emerged partly as a response to the problems caused by separating development, testing and operations into isolated teams. But with the emergence of artificial intelligence and autonomous agents, something rather fascinating is happening.
>
> Consider a workflow where one AI agent interprets the requirements, another writes the code, a third performs testing and a fourth handles deployment. Doesn't this sound remarkably similar to the traditional assembly line we explored when discussing Taylorism?
>
> AI agents and DevOps can work hand in hand by improving automation, accelerating feedback and reducing repetitive work. However, they can also work against each other. If agents operate in isolation with separate objectives, limited context and insufficient communication, we risk introducing a new anti-pattern: automated silos. In essence, we could be recreating Taylorism, but replacing human workers with AI agents.
>
> **DevOps was never about how many people perform the work. It was about how the work flows, how information is shared and how responsibility is maintained. Replacing people with agents does not eliminate those challenges.**
>
> This also raises an interesting question about ownership. If one agent writes the code, another verifies it and a third maintains it in production, who actually understands the system as a whole?
>
> Perhaps the emergence of AI makes the principles of DevOps more important than ever. The challenge is not simply to automate more work, but to ensure that automation supports collaboration, shared understanding and accountability.
>
> Are we moving beyond traditional software engineering, or are we using modern technology to reinvent the very problems we once tried to solve?

---

# What's Next?

We've explored how Site Reliability Engineering applies software engineering principles to operational work, how reducing toil creates opportunities for meaningful improvements and how error budgets help balance reliability with innovation.

DevOps and SRE share a common ambition: delivering better software without compromising the reliability of the services that customers depend on.

Continue on: [[DevOps - Knowledge Check 04]]