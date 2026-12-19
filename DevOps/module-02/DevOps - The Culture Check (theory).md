---
icon: LiBook
---
# Table of Contents

1. [[#Overview]]
2. [[#Introduction]]
3. [[#Measuring Team Culture]]
4. [[#Information Is Actively Sought]]
5. [[#Developing a Blameless Culture]]
6. [[#Shared Responsibilities]]
7. [[#Encouraging Collaboration]]
8. [[#Learning from Failure]]
9. [[#Welcoming New Ideas]]
10. [[#Putting It into Practice]]
11. [[#What's Next?]]

---

# Overview

  ![[undraw_choose_5kz4.svg|454]]

How do we measure something like trust, openness or collaboration?

Can we actually measure how comfortable someone feels admitting a mistake or sharing an unpopular opinion with their colleagues?

In this lesson, we'll explore how we can measure team culture and use these measurements to identify opportunities for continuous improvement.

---

# Introduction

Have you ever been in a classroom where nobody dared to ask a question because they were afraid of looking stupid? Chances are that several other students were wondering exactly the same thing.

The same behaviour can occur within software development teams. People may hesitate to report problems, question decisions or suggest improvements because they are concerned about how others might respond.

And here's the interesting part. An organisation might have incredibly talented developers, sophisticated automation and excellent infrastructure, yet its own culture may prevent people from making the most of these resources.

So, how are these problems identified?

---

# Measuring Team Culture

**Dr. Nicole Forsgren**, during her time as CEO and Chief Scientist at DevOps Research and Assessment (DORA), presented a set of statements that can help us evaluate the culture within a team.

Team members respond to each statement using a scale from 1 to 7, depending on how strongly they agree or disagree.

| Rating | Response                   |
| ------ | -------------------------- |
| 1      | Strongly disagree          |
| 2      | Disagree                   |
| 3      | Somewhat disagree          |
| 4      | Neither agree nor disagree |
| 5      | Somewhat agree             |
| 6      | Agree                      |
| 7      | Strongly agree             |
Rather than simply asking whether a team has a good culture, these statements focus on specific behaviours and experiences that we can evaluate.

Let's explore each of them and what they actually mean.

---

# Information Is Actively Sought

> [!quote] Cultural Statement #1
> *"On my team, information is actively sought."*

This statement evaluates whether people are encouraged to be curious, ask questions and understand why things happen.

For example, Benny discovers that an application occasionally becomes unresponsive. Restarting it seems to resolve the problem, so he could simply continue with his work. But what caused the problem in the first place? Is there something the team has overlooked?

A culture that encourages curiosity makes room for these questions rather than treating them as unnecessary distractions.

> [!question] Something to Think About
> There's a difference between knowing that something works and understanding why it works. Which of these would be more valuable when it suddenly stops working?

---

# Developing a Blameless Culture

> [!quote] Cultural Statement #2
> *"On my team, failures are learning opportunities and messengers are not punished."*

You've probably heard the expression "Don't shoot the messenger."

If people are punished for reporting problems, they may eventually stop reporting them. The problems themselves haven't disappeared. We've simply made them harder to discover.

Let's say Frida accidentally introduces a change that causes an application to become unavailable in production. Rather than immediately blaming Frida, the team investigates how the change was able to reach production in the first place.

Were the automated tests insufficient? 
Was important information missing? 
Could the deployment process have prevented the incident?

Suddenly, instead of having one embarrassed developer, we have an entire team learning how to improve its delivery process. And that's a pretty significant difference, isn't it?

> [!important]- Blameless Does Not Mean Irresponsible
> A blameless culture does not mean that people are no longer accountable for their actions. It means that we focus on understanding why something happened and improving the conditions that allowed it to happen, rather than simply finding someone to blame.

---

# Shared Responsibilities

> [!quote] Cultural Statement #3
> *"On my team, responsibilities are shared."*

If you're sitting in a boat and discover a hole underneath someone else's seat, would you consider it exclusively their problem? 

Probably not. You're both sitting in the same boat.

The same principle applies to software development. When an application fails in production, it affects the entire team's ability to deliver value to its customers, regardless of who introduced the problem.

Shared responsibility encourages people to contribute their expertise and work together towards a solution rather than passing problems between departments.

---

# Encouraging Collaboration

> [!quote] Cultural Statement #4
> *"On my team, cross-functional collaboration is encouraged and rewarded."*

As we explored in the previous lesson on Metrics & Culture, the activities people are rewarded for can significantly influence their behaviour.

A developer who spends an afternoon helping a colleague might not deliver any new functionality that day. However, that afternoon could save the team several days of unnecessary work.

If we only measure individual output, we risk overlooking the value that collaboration brings to the organisation.

> [!note]- Remember Steven Kerr?
> Rewarding individual performance while expecting collective success can create conflicting incentives. If we want people to collaborate, our measurements and rewards should support that behaviour.

---

# Learning from Failure

> [!quote] Cultural Statement #5
> *"On my team, failure causes inquiry."*

Recovering from a failure is important, but what happens afterwards?

A team might successfully restore an application within minutes, only to experience exactly the same failure the following week. Although the team has become good at recovering, it hasn't necessarily learned how to address the underlying problem.

Investigating failures allows us to identify their underlying causes, introduce improvements and evaluate whether those improvements have been effective.

This is where failure becomes an opportunity for continuous improvement rather than simply an interruption to the work.

| Blame | Inquiry |
| --- | --- |
| Who caused the problem? | What caused the problem? |
| Who made the mistake? | What allowed the mistake to happen? |
| Who should be held responsible? | How can we reduce the likelihood of it happening again? |

The difference lies in what we hope to achieve through the investigation.

---

# Welcoming New Ideas

> [!quote] Cultural Statement #6
> *"On my team, new ideas are welcomed."*

Have you ever stopped yourself from sharing an idea because you already knew how someone would respond?

Perhaps you've heard expressions like "We've always done it this way" or "That's not how things work around here."

When people repeatedly experience this kind of response, they may eventually stop contributing ideas altogether. And the organisation loses access to potentially valuable perspectives without even realising it.

Welcoming new ideas does not mean that every suggestion must be implemented. It means that people feel comfortable contributing, questioning existing practices and discussing alternative approaches.

> [!question] Something to Think About
> If nobody ever questions the way things are done, does that mean everything is working perfectly, or have people simply stopped trying to change it?

---

# Putting It into Practice

Now that we've explored the six cultural statements, let's consider how we could use them to evaluate a team's culture.

Each team member responds to the statements independently. The collected responses can then help the team identify areas where its culture could improve.

For example, a team might receive the following average ratings:

| Cultural Statement | Average Rating |
| --- | --- |
| Information is actively sought | 6.2 |
| Failures are learning opportunities and messengers are not punished | 3.1 |
| Responsibilities are shared | 5.8 |
| Cross-functional collaboration is encouraged and rewarded | 5.4 |
| Failure causes inquiry | 4.2 |
| New ideas are welcomed | 6.5 |
Interestingly, this team appears to welcome new ideas and encourage curiosity, yet its members seem considerably less comfortable reporting failures.

We now have something meaningful to investigate. Rather than simply telling the team to improve its culture, we can identify a particular area, discuss why people feel this way and introduce changes.

And remember the previous lesson on establishing a baseline? We've just established one for team culture!

By repeating the survey after introducing improvements, we can evaluate whether people's experiences have actually changed.

> [!important]- Creating a Safe Environment
> People must feel comfortable providing honest responses. If employees believe that a negative response could have consequences for them, the measurements may reflect what management wants to hear rather than what people actually experience.
>
> Anonymous surveys can help encourage more honest feedback, but the organisation must also demonstrate that it takes the feedback seriously.

> [!note] Measure What Matters
> The objective is not to achieve a perfect score of 7. The objective is to create a healthier working environment. The measurements simply help us understand whether we are moving in the right direction.

---

# What's Next?

By encouraging curiosity, shared responsibility, collaboration and learning from failures, organisations can create an environment where continuous improvement becomes a natural part of everyday work.

Next up, the difference between DevOps and SRE. 

Continue on: [[DevOps - DevOps VS Site Reliability Engineering (theory)]]