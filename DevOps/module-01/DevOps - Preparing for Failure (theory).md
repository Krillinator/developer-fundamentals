---
icon: LiBook
---
# Table of Contents

1. [[#Overview]]
2. [[#Introduction]]
3. [[#Designing for Failure]]
4. [[#Recovering from Failure]]
5. [[#Graceful Degradation]]
6. [[#The Retry Pattern]]
7. [[#The Circuit Breaker Pattern]]
8. [[#The Bulkhead Pattern]]
9. [[#Chaos Engineering]]
10. [[#What's Next?]]

---

# Overview

![[devops_undraw_server-failure_syqp.svg|266]]

It might seem strange to prepare for failure rather than focus entirely on preventing it. But in reality, every system can fail. It's not a matter of if, but when.

Remember the example from an earlier lesson: would you rather trust a doctor who handles cardiac emergencies once a year or one who handles them every day? Experience, preparation and the ability to respond quickly make a difference.

The same philosophy applies to software development. By embracing failure, preparing for the unexpected and encouraging collaboration between teams, we can build more resilient systems.

**Embrace failures, they will happen.**

---

# Introduction

Imagine that a passenger requests a ride through the ride-sharing application. Everything appears to be working, but the Payment Service suddenly stops responding.

Should the entire application become unavailable simply because one service is experiencing problems?

![[devops-designing-for-failure-problem-explained-diagram.png]]

As we introduce more microservices, we also introduce more components, dependencies and network communication. Each of these represents another potential point of failure.

How can we design our application to handle these situations?

---

# Designing for Failure

**Designing for failure** is an approach where we acknowledge that failures are inevitable and prepare our applications to handle them.

Servers can crash, network connections can be interrupted, databases can become unavailable and external services can experience outages.

![[devops-points-of-failures-examples-diagram.png]]

Rather than assuming that everything will always work as expected, developers should consider what happens when something goes wrong.

An application that can withstand failures and recover from them is considered **resilient**.

> [!important] Embrace Failure
> Designing for failure does not mean that we should stop trying to prevent failures. It means recognising that we cannot prevent every failure and must therefore prepare for them.

---

# Recovering from Failure

Imagine two applications experiencing the same technical problem. One takes two hours to recover, while the other recovers within seconds. Although both applications experienced a failure, the impact on their users was significantly different.

![[devops-recovery-preparation-explained-showcase-diagram.png|482]]

In DevOps, **Mean Time to Recovery (MTTR)** measures the average time it takes to restore a system after a failure. 

Both applications failed. However, Application B was designed to recover much faster, meaning its users experienced significantly less disruption. **The point isn't necessarily to fail less often, but to become better at recovering when failures occur.**

---

# Graceful Degradation

Imagine that the Notification Service in our ride-sharing application becomes temporarily unavailable. Although passengers may no longer receive notifications, they should still be able to request rides, drivers should still be able to accept them and payments should still be processed.

This is known as **graceful degradation**, where an application continues providing essential functionality even when some features become unavailable. Rather than allowing a single failure to disrupt the entire system, we design our application to operate with reduced functionality until the affected service recovers.

---

# The Retry Pattern

Not every failure is permanent. Sometimes a service is temporarily unavailable, overloaded or experiencing network problems.

The **Retry Pattern** allows an application to automatically retry a failed operation rather than immediately giving up. Imagine that the Trip Service attempts to retrieve information from an external service but receives a temporary error. 

![[devops-retry-pattern-diagram.png|486]]

Instead of immediately returning an error to the passenger, it waits briefly before trying again.

## Exponential Backoff

Repeatedly sending requests to an already overloaded service could make the situation even worse.

**Exponential backoff** is an approach where the waiting time between retry attempts gradually increases.

![[devops-retry-pattern-exponential-backoff-diagram.png|412]]

This gives the affected service time to recover. If all retry attempts fail, the application stops retrying and handles the error appropriately.

## Rate Limiting & Throttling

External services often limit how many requests an application can make within a certain period.

Imagine that an external API allows a maximum of 20 requests per second. Exceeding this limit may result in an HTTP response with the status code `429 Too Many Requests`.

![[devops-retry-pattern-rate-limiting-explained-diagram.png]]

Rather than continuing to send requests, our application should wait before trying again, respecting any retry instructions provided by the service.

> [!warning]- Be Careful When Retrying
> Imagine that a payment succeeds, but the response is lost due to a network failure. If we simply retry the payment, the passenger could be charged twice.
>
> Operations should therefore be designed to be safe to retry where appropriate. This is closely related to a concept known as **idempotency**. Not every error should be retried, and retry attempts should always have a limit.
>

---

# The Circuit Breaker Pattern

Imagine that our Payment Service becomes unavailable. Despite this, other services continue sending requests and waiting for responses.

As more requests accumulate, resources become occupied and other services may eventually experience problems as well.

![[devops-problems-propagating-part-1-diagram.png]]

This is known as a **cascading failure**, where a failure in one part of a system causes problems to spread to other parts.

![[devops-problems-propagating-part-2-diagram.png]]

Think of it as a domino effect. The problem essentially boils over into other parts of the system. 

The **Circuit Breaker Pattern** helps prevent cascading failures by temporarily blocking requests to a service that is repeatedly failing. To understand how this works, let's follow a client making requests to our Trip Service.

**1. Closed**

Initially, both instances of the Trip Service are operational. The circuit breaker remains closed, allowing requests to pass through normally while keeping track of any failures.

![[devops-circuit-breaker-pattern-open-diagram.png]]

**2. Open**

Suddenly, Instance 2 becomes unavailable. After a number of failed requests, the circuit breaker reaches its configured failure threshold and opens. Further requests to Instance 2 are temporarily blocked rather than repeatedly waiting for unsuccessful responses.

![[devops-circuit-breaker-pattern-closed-diagram.png]]

**3. Half-Open**

After a predetermined waiting period, the circuit breaker enters the half-open state. A limited number of requests are allowed through to determine whether Instance 2 has recovered.

![[devops-circuit-breaker-pattern-half-open-diagram.png]]

If the requests succeed according to the configured recovery criteria, the circuit breaker closes and normal communication resumes. Otherwise, it opens again and waits before making another attempt.

> [!note] Monitoring Failures
> The circuit breaker automatically keeps track of successful and failed requests. Nobody needs to manually monitor these requests. Instead, we configure a limit for how many failures we are willing to tolerate, and the circuit breaker uses this information to decide when to open. You could even say that it passively monitors and observes the outcome of existing requests.

---

# The Bulkhead Pattern

The **Bulkhead Pattern** is inspired by the design of ships, where separate compartments prevent water from spreading throughout the entire vessel if one compartment becomes damaged.

![[devops-bulkhead-pattern-explained-diagram.png]]

The same principle can be applied to software by isolating resources so that a failure in one area does not consume resources needed by other parts of the application.

Let's take a supermarket with four checkout counters as an example. 
If all four cashiers are dealing with customers whose payments aren't going through, everyone else has to wait, even those who simply want to pay with cash. 

By dedicating two counters to card payments and two to cash payments, we can ensure that a problem with the card payment system doesn't prevent cash-paying customers from completing their purchases. 

---

# Chaos Engineering

How do we know that our application will actually recover when something goes wrong?

![[devops-inbefore-chaos-engineering-diagram.png]]

**Chaos Engineering** is the practice of deliberately introducing controlled failures into a system to observe how it responds.

![[devops-chaos-engineering-showcase-diagram.png]]

For example, we could deliberately stop an instance of our Trip Service and observe whether:
- The failure is detected.
- Traffic is redirected to healthy instances.
- A replacement instance is created.
- Passengers can continue requesting rides.

The goal is to identify weaknesses before unexpected failures expose them.

> [!important] Controlled Experiments
> Chaos Engineering is not about randomly breaking things without a plan.
>
> Experiments should have a clear purpose, a limited scope and appropriate monitoring. They should also be stopped if the impact becomes greater than expected.

---

# What's Next?

We've explored how to design systems that can withstand failures and recover quickly. But what happens when the problem isn't technical, but organisational?

Imagine that developers, testers and operations teams work independently, each focusing on their own responsibilities with little communication between them. Who takes responsibility when something goes wrong?

Continue on: [[DevOps/module-01/DevOps - Taylorism & Silos (theory)]]