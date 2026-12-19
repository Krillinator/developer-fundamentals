---
icon: LiBook
---
# Table of Contents

1. [[#Overview]]
2. [[#Introduction]]
3. [[#You Get What You Measure]]
4. [[#Measuring Social Behaviour]]
5. [[#Measuring Continuous Improvement]]
6. [[#Establishing a Baseline]]
7. [[#Setting Measurable Goals]]
8. [[#Changing the Objective]]
9. [[#Vanity Metrics]]
10. [[#Actionable Metrics]]
11. [[#What's Next?]]

---

# Overview

![[undraw_progress-data_gvcq.svg|658]]

Imagine a company where you are being rewarded for how many lines of code you've written. Suddenly, that five-line code solution becomes a terrible idea. Because, why write five lines of code when you could write fifty and look ten times as productive? Sounds ridiculous, doesn't it?

Yet organisations unintentionally encourage this kind of behaviour all the time by measuring the wrong things. In this lesson, we'll explore how measurements influence behaviour and how we can use them to encourage collaboration and continuous improvement with DevOps.

---

# Introduction

Imagine that Benny and Frida work as software developers at the same company. Their manager introduces a new performance metric based on the number of lines of code each developer produces.

Benny writes 500 lines of code to solve a problem, while Frida solves the same problem using only 50 lines of code. Both solutions work equally well.

![[devops-metrics-culture-management-problem.png]]

According to their performance measurements, Benny appears to be ten times more productive than Frida. But is he really? If we measure the wrong things, we may unintentionally encourage the very behaviour that we want to avoid.

---

# You Get What You Measure

In 1975, **Steven Kerr** published a paper titled *On the Folly of Rewarding A, While Hoping for B*. The paper explores how people tend to adapt their behaviour according to the activities they are rewarded for.

The fundamental idea is quite simple. If we reward one type of activity while expecting another, we should not be surprised when people prioritise what is rewarded.

![[devops-metrics-culture-management-a-b-expectation.png]]

So an organisation that measures developers by the number of features they deliver but expects them to spend time helping colleagues, improving documentation and maintaining code quality.

Although these activities are valuable, they may receive less attention because they do not contribute directly to the developer's performance measurements.

> [!important] Measure What Matters
> Before introducing a metric, consider what behaviour it might encourage. A metric can improve the numbers on a report without necessarily improving the product or organisation.

---

# Measuring Social Behaviour

Say that Benny and Frida are competing for the same promotion. Their manager encourages them to collaborate but evaluates their performance by ranking them against each other.

Every time Benny helps Frida become more productive, he potentially reduces his own chances of receiving the promotion through the activity of helping.

So.. the organisation expects collaboration while rewarding competition. If we want people to share knowledge and help each other, the measurements and incentives should also support that behaviour.

## Social Coding Metrics

As we explored in the previous lesson on Social Coding, sharing and reusing code can reduce unnecessary work and also encourage collaboration across an organisation.

Two questions can help us evaluate this behaviour:
- **Who is leveraging your code?** 
  Are other developers or teams finding your code valuable enough to reuse?
  
- **Whose code are you leveraging?** 
  Are you making use of existing solutions rather than unnecessarily developing your own?

Both perspectives are important. 
One encourages developers to create reusable solutions, while the other encourages them to discover and reuse existing solutions.

> [!note] Avoid Creating Another Problem
> The objective is not to reuse as much code as possible. Reusing an unsuitable solution simply to improve a metric would defeat its purpose. Measurements should encourage meaningful collaboration rather than become targets in themselves.

---

# Measuring Continuous Improvement

Continuous improvement is a fundamental principle of DevOps. However, how do we know whether something has actually improved?

For example, let's say that deploying a new version of an application requires six team members and takes approximately ten hours. The organisation wants to make its deployment process more efficient.

Before introducing changes, we need to understand the current situation, determine what we want to achieve and establish how we will measure the progress.

This gives us a simple approach to continuous improvement:
1. Establish a baseline.
2. Define a measurable goal.
3. Introduce improvements.
4. Measure the results.
5. Evaluate and adjust.

Once the goal has been achieved, we can identify another opportunity for improvement and repeat the process.

---

# Establishing a Baseline

A **baseline** is a measurement of our current situation that serves as a reference point when evaluating future improvements.

For example, the organisation might establish the following baseline for its software delivery process:

| Metric                      | Current Measurement |
| --------------------------- | ------------------- |
| Deployment duration         | 10 hours            |
| Team members required       | 6 people            |
| Cost per deployment         | 30,000 SEK (~3k $)  |
| Defects found in production | 12 per month        |

These measurements help us understand where we are starting from. Without a baseline, it becomes very difficult to determine whether the changes we introduce have made a meaningful difference. How are we to compare results, if we have nothing to compare with?

---

# Setting Measurable Goals

Once we have established a baseline, we can define what we want to improve. Rather than simply saying that deployments should become faster, we can establish a specific and measurable goal.

Imagine that the organisation wants to reduce its deployment time from ten hours to two hours.

By introducing automated builds, testing and deployment procedures, the team gradually reduces the amount of time required to deploy a release.

| Measurement | Deployment Duration |
| --- | --- |
| Baseline | 10 hours |
| First improvement | 7 hours |
| Second improvement | 4 hours |
| Final improvement | 2 hours |

We can now determine whether our changes have helped us achieve the goal. If an improvement does not produce the expected results, we can reconsider our approach and try something different. The baseline remains.

> [!tip] Focus on One Improvement at a Time
> Rather than attempting to improve everything simultaneously, identify a particular problem and establish a measurable goal. This makes it easier to focus your efforts and evaluate whether your changes have been effective.

Have you ever felt that you weren't making progress at something, despite spending a lot of time practising? Imagine learning to play the guitar. You might feel that you're no better than you were a month ago, but without a recording of how you played back then, how can you even tell? Sometimes we improve without realising it, simply because we have nothing to compare our current progress with.

The same applies to software development. Establishing a baseline allows us to evaluate progress based on actual results rather than feelings or assumptions.

---

# Changing the Objective

Traditionally, organisations have placed considerable emphasis on preventing systems from failing. One metric associated with this approach is **Mean Time to Failure (MTTF)**, which measures the average operating time before a failure occurs. 

> Imagine three servers that operate for 100, 200 and 300 hours respectively before failing. Their Mean Time to Failure (MTTF) is 200 hours. 

DevOps also places significant emphasis on **Mean Time to Recovery (MTTR)**, which measures the average time required to recover from a failure.

> Imagine three server failures that take 10, 20 and 30 minutes respectively to recover from. Their Mean Time to Recovery (MTTR) is 20 minutes. 

As we explored in our lesson on Designing for Failure, failures are inevitable. Rather than focusing exclusively on preventing them, we should also design systems capable of recovering quickly.

## Measuring What the Customer Experiences

Consider a ride-sharing application that consists of several instances of the Trip Service. One of these instances unexpectedly crashes. It becomes unavailable.

The infrastructure detects the failure, redirects traffic to healthy instances in the cloud and successfully creates a replacement. And despite the failure, passengers can continue requesting rides without necessarily noticing that an instance has failed.

From the infrastructure's perspective, a failure occurred. Yet from the customer's perspective, the application continued to function as expected. 

By measuring recovery time and customer-facing availability, we can evaluate how effectively our systems respond to failures rather than simply counting how often individual components fail.

> [!question]- Something to Think About
> Your bus breaks down, but a replacement arrives and gets you to school on time. The bus company records a failure, yet you've received exactly the service you expected. Does counting failures alone tell us how well the service is performing? After all, what matters to you is getting to school on time, not which bus takes you there.

---

# Vanity Metrics

Imagine that Benny proudly announces during a team meeting that their website received 10,000 hits yesterday. Everyone is impressed. But wait, what does that number actually tell us?

Did they:
* Refresh the page 10,000 times?
* Visit by accident or by interest?
* Purchase anything?

A **vanity metric** is a measurement that may look impressive but provides limited insight into what is actually happening or what action should be taken next. These measurements are not necessarily useless. However, without context, they may tell us very little about whether we are achieving our objectives or not.

> [!important] Numbers Without Context
> Having 100,000 registered users sounds impressive, but what if only 200 of them actively use the application? A large number does not necessarily indicate success.

---

# Actionable Metrics

An **actionable metric** provides meaningful information that helps us make informed decisions and determine what action to take next.

Imagine that an online shopping platform introduces a redesigned checkout experience. Rather than immediately releasing it to everyone, they conduct an **A/B test**, where 50% of the customers experience the existing checkout and the remaining 50% experience the new one and after collecting sufficient data, they can compare results:

| Metric | Group A | Group B |
| --- | --- | --- |
| Checkout experience | Original | Redesigned |
| Revenue per customer | 500 SEK | 600 SEK |
| Revenue improvement | Baseline | +20% |

Unlike simply measuring website visits, we now have information that can help us make a decision. If the results are reliable, we could introduce the redesigned checkout to all customers or continue experimenting with similar improvements.

## Actionable Metrics in DevOps

**Nicole Forsgren** is a researcher specialising in DevOps, software delivery performance and developer productivity. She co-founded DORA (DevOps Research and Assessment).

In her 2017 talk *Tools Won't Fix Your Broken DevOps*, Nicole Forsgren highlighted four important metrics for evaluating software delivery and operational performance.

| Metric | What does it measure? |
| --- | --- |
| **Mean Lead Time** | How long does it take to turn a requested change into something available in production? |
| **Release Frequency** | How frequently can we release changes to production? |
| **Change Failure Rate** | What percentage of deployed changes result in failures? |
| **Mean Time to Recovery (MTTR)** | How long does it take to recover when something fails? |

Together, these measurements help us evaluate both the speed and stability of our software delivery process. After all, what good is deploying software ten times faster if every other deployment breaks the application?

---

# What's Next?

We've covered how measurements influence behaviour, how social metrics can encourage collaboration and how baselines and measurable goals support continuous improvement.

The objective is not simply to improve numbers, but to improve the way we work and the products we deliver.

Continue on: [[DevOps - Knowledge Check 03]]