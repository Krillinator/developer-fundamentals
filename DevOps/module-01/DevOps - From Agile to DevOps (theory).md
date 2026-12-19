---
icon: LiBook
---
# Table of Contents

1. [[#Overview|Overview]]
2. [[#Introduction|Introduction]]
3. [[#Extreme Programming (XP)|Extreme Programming]]
4. [[#The Agile Manifesto|The Agile Manifesto]]
5. [[#Agile in Practice|Agile in Practice]]
6. [[#When Agile Isn't Enough|When Agile Isn't Enough]]
7. [[#Two-Speed IT & Shadow IT|Two-Speed IT & Shadow IT]]
8. [[#Beyond Agile|Beyond Agile]]
9. [[#Brief History of DevOps]]
10. [[#What's Next?|What's Next?]]

---

# Overview

![[undraw_product-iteration_r2wg.svg|364]]

So, we've explored some of the challenges associated with traditional Waterfall development, including delayed feedback, expensive corrections and organizational silos.

But what if we could discover problems earlier, involve customers throughout development and continuously improve our software rather than waiting until the very end?

In this lesson, we'll explore Extreme Programming (XP), Agile development and why improving the way developers work wasn't enough to solve the challenges of software delivery.

---

# Introduction

Let's return to the thousand-piece puzzle from the previous lesson.

Instead of completing our assigned sections independently, imagine working together, regularly connecting smaller sections and checking whether the pieces fit. If something doesn't look right, we can make adjustments before continuing.

![[1000-jigsaw-puzzle.avif]]

We're still working towards the same goal, but we're validating our progress along the way rather than waiting until everything is complete.

This is the idea behind **iterative development**.

---

# Extreme Programming (XP)

In 1996, Kent Beck began developing an approach known as **Extreme Programming (XP)**, which aimed to improve software quality and responsiveness to changing customer requirements.

A central concept of XP is shortening feedback loops. Rather than discovering problems months after writing the code, developers should receive feedback as frequently as possible.

![[devops-extreme-programming-diagram.png]]

The sooner we discover a problem, the sooner we can address it before it affects other parts of the application.

**Pair Programming**
One of the practices emphasized by Extreme Programming is **pair programming**, where two developers work together on the same code.

![[devops-pair-programming-what-is-it-diagram.png]]

Imagine an experienced Python developer working alongside someone who has just started learning the language. Rather than simply handing over a finished solution, they can discuss their decisions, exchange ideas and learn from one another throughout the process.

This encourages knowledge sharing, continuous feedback and shared ownership of the code.

---

# The Agile Manifesto

In February 2001, seventeen software developers gathered in Snowbird, Utah, to discuss alternative approaches to software development. Extreme Programming was among the emerging methods that influenced these discussions.

The result was the **Manifesto for Agile Software Development**, commonly referred to as the Agile Manifesto.

![[devops-agile-manifesto.png]]

The manifesto introduced four core values:
- Individuals and interactions over processes and tools.
- Working software over comprehensive documentation.
- Customer collaboration over contract negotiation.
- Responding to change over following a plan.

This doesn't mean that documentation, planning, processes or tools are unimportant. Rather, Agile emphasizes that these should support software development instead of becoming obstacles to it.

> [!NOTE]- The Original Manifesto
> The Agile Manifesto also introduces twelve principles that emphasize early delivery, collaboration, sustainable development and continuous improvement.
>
> - [Manifesto for Agile Software Development](https://agilemanifesto.org/)
> - [Principles Behind the Agile Manifesto](https://agilemanifesto.org/principles.html)

---

# Agile in Practice

Rather than planning an entire project in detail before development begins, Agile encourages teams to adapt their plans as they learn more about the product and its users.

Let's return to our online store. Instead of spending several months developing an entire discount system, we could introduce its functionality incrementally.

| Iteration | Functionality |
| --- | --- |
| 1 | Apply a discount to a product. |
| 2 | Introduce discount codes. |
| 3 | Support time-limited discounts. |
| 4 | Introduce personalized offers based on customer feedback. |

Each iteration provides an opportunity to evaluate what has been developed, gather feedback and reconsider what should be prioritized next.

![[devops-agile-methodology.png]]

In Scrum, a commonly used Agile framework, these short development cycles are called **sprints**.

![[devops-agile-iterations-sprints.png]]

> [!NOTE]- Agile & Scrum
> Agile is a collection of values and principles, whereas Scrum is a framework that helps teams put many of these principles into practice. Not every Agile team necessarily works in sprints.

---

# When Agile Isn't Enough

Imagine that the development team has successfully adopted Agile. 
They are working in two-week sprints, testing their code regularly and producing working software. 

However, whenever they want to deploy a new feature, they need to submit a ticket to the operations team and wait for the necessary infrastructure to become available. 

But, creating a virtual machine might only take twenty minutes, finding someone available to process the request could take two weeks. Meanwhile, the developers continue working on new features and improvements, leaving an increasing amount of completed work waiting to be deployed. 

Although development has become more agile, the overall software delivery process remains slow. The result of this situation is called *two-speed IT*.

---

# Two-Speed IT & Shadow IT

Imagine a developer who needs a server to test an application. Rather than waiting two weeks for the operations team, the developer creates a virtual machine through an external cloud provider within minutes all on their own.

This illustrates a form of **Two-Speed IT**, where different parts of an organization operate at significantly different speeds.

When employees begin using external services without the knowledge or approval of the organization, it can also lead to something known as **Shadow IT**.

This introduces several concerns, including:
- Security vulnerabilities.
- Unexpected infrastructure costs.
- Unmanaged access to sensitive information.
- Resources that the organization is unaware of.

The underlying problem isn't necessarily that employees want to bypass processes, but that those processes may no longer meet their needs which in this case happens to be too slow.

![[devops-2-speed-it-part-1-explained.png]]

And as a result, the emergence of Shadow IT can sometimes seem inevitable as employees grow increasingly impatient with existing processes.

![[devops-shadow-it-part-2-explained.png]]

So then, how does an organization move forward with these problems in mind?

---

# Beyond Agile

Developing software and delivering software are not necessarily the same thing.
Consider this: What value does a two-week development cycle provide if deploying the resulting software takes another six months?

DevOps extends many of the principles behind Agile and beyond development, encouraging operations to participate throughout the software lifecycle.

So by establishing shared responsibilities and automating repetitive processes by introducing continuous integration and continuous delivery (CI/CD), organizations can reduce the gap between developing software and making it available to customers.

The objective is not simply to make development faster, but to improve the entire software delivery process and the culture behind it.

---

# Brief History of DevOps

**2007 - The Beginning**

Patrick Debois was a Belgian IT consultant and system administrator. 

![[devops-patrick-debois.jpg|165]]
*Figure: Patrick Debois*

In 2007, while working on a data centre migration project, he became frustrated with the lack of collaboration between development and operations and began exploring how Agile principles could bring the two together.

**2008 - Birds of a Feather**

At the Agile Conference in Toronto, Andrew Clay Shafer organized an informal session called _Agile Infrastructure_. 

![[devops-andrew-clay-shafer.jpg|283]]
*Figure: Andrew Clay Shafer*

Interestingly, Shafer missed his own session, but Patrick Debois, who had shown up, sought him out afterwards.

Their conversation about extending Agile principles to operations became one of the foundational moments of the DevOps movement.

**2009 - The Birth of DevOps**

While Debois and Shafer were exploring ways to bridge the gap between development and operations, two engineers at Flickr were already putting similar ideas into practice.

John Allspaw, responsible for technical operations, and Paul Hammond, director of engineering, presented their experiences at the Velocity Conference in June 2009. Their presentation, _10+ Deploys Per Day: Dev and Ops Cooperation at Flickr_, demonstrated how automation, trust and collaboration enabled frequent software deployments.

![[velocity-conferance-john-paul-flickr.jpg|351]]

Patrick Debois watched the presentation online and realized that others shared his vision. Inspired by their experiences, he organized the first DevOpsDays conference in Ghent, Belgium, in October 2009, bringing like-minded practitioners together and giving the movement its name.

**2010 - Continuous Delivery**

In 2010, Jez Humble and David Farley published _Continuous Delivery_, a book that explored how organizations could move away from infrequent, complex software releases towards a more continuous approach.

![[devops-continuous-delivery-book-by-jez-humble-david-farley.jpg|254]]
_Figure: Continuous Delivery (2010)_

The book introduced principles and practices for automating the build, testing and deployment processes while encouraging closer collaboration between teams. The goal was to make software releases faster, more reliable and less risky.

**2013 - The Phoenix Project**

Gene Kim, Kevin Behr and George Spafford published _The Phoenix Project_, a fictional story demonstrating how DevOps and lean principles could transform a struggling IT organization.

**2015 - Measuring DevOps**

DevOpsDays, which began as a small conference in 2009, had grown into an international community where practitioners shared experiences, ideas and lessons learned from adopting DevOps.

In 2015, Bridget Kromhout took over its leadership from Patrick Debois.

![[devops-bridget-kromhout.jpg|272]]
_Figure: Bridget Kromhout_

During her leadership, she helped expand the DevOps community worldwide, encouraging knowledge sharing and collaboration through conferences, community initiatives and the _Arrested DevOps_ podcast.

**2016 - The DevOps Handbook**

Gene Kim, Jez Humble, Patrick Debois and John Willis published _The DevOps Handbook_, building upon the ideas previously introduced in _The Phoenix Project_.

![[devops-handbook-book.jpg]]
_Figure: The DevOps Handbook (2016)_

While _The Phoenix Project_ illustrated DevOps through a fictional story, _The DevOps Handbook_ provided practical guidance on how organizations could adopt its principles, drawing on 
real-world experiences and successful transformations.

**2019 - A Global Movement**

What began as a conversation between practitioners had grown into an international movement, with conferences, research and communities dedicated to improving how software is developed, delivered and maintained.

**2025 - Psychological Safety and AI Adoption**

As artificial intelligence became increasingly integrated into software development, organizations faced new cultural challenges. Employees expressed concerns about job security, losing their technical skills and adapting to new ways of working.

DORA's research highlighted how organizational culture and management behaviour could influence employees' willingness to adopt AI.

![[devops-impact-of-organizational-culture-on-ai-adoption-2025-graph.png]]
_Figure: Estimated percentage increase in team AI adoption compared to organizations that do not implement the respective practice_

The graph shows that employees are more likely to adopt AI when their concerns are taken seriously and they are given time to learn. This highlights the importance of a healthy DevOps culture where people feel supported and comfortable asking questions, making mistakes and exploring new technologies.

As technology evolves, organizations must invest in their people just as much as they invest in their tools.

**2026 - DevOps in the Age of AI**

As artificial intelligence accelerated software development, organizations faced a familiar challenge: writing code faster did not necessarily mean delivering software faster or more reliably.

![[devops-maturity-2026-ai-integration.png|465]]
_Figure: State of DevOps Report (2026)_

Perforce's 2026 research showed that organizations with mature DevOps practices were better at integrating AI into their software development processes.

What this means is that simply introducing AI tools is not enough. 
Collaboration, automation, testing and reliable delivery processes are still essential. AI can improve how we work, but it cannot replace the foundations of good DevOps practices.

---

# What's Next?

From Waterfall to Agile, DevOps and now AI, technology and practices have changed, but the underlying challenge remains the same: getting people to work together effectively. Making one part of the process faster means very little if the rest cannot keep up.

Next up we'll check how these ideas are put into practice through social coding principles and Git repository guidelines.

Continue on: [[DevOps/module-01/DevOps - Social Coding (theory)]]

---

### References

- [Manifesto for Agile Software Development](https://agilemanifesto.org/)
- [Principles Behind the Agile Manifesto](https://agilemanifesto.org/principles.html)
- [Agile Alliance - Extreme Programming](https://agilealliance.org/glossary/xp/)
- [Agile Alliance - Pair Programming](https://agilealliance.org/glossary/pair-programming/)
- [The Scrum Guide](https://scrumguides.org/)
- [IBM - What is DevOps?](https://www.ibm.com/think/topics/devops)
- [IBM - What is CI/CD?](https://www.ibm.com/think/topics/ci-cd-pipeline)
- [Original photograph and article of birds of a feather conference](https://mralancooper.medium.com/how-far-have-we-come-792a80625c94)
- [Original conference advertisement from 2008 (PDF, page 12)](https://www.methodsandtools.com/PDF/mt200802.pdf?page=12)
- [Patrick Debois's own blog post about the conference, October 2008](https://www.jedi.be/blog/2008/agile-2008-toronto-agile-infrastructure-and-operations-presentation/)
- [State of DevOps A.I](https://www.perforce.com/press-releases/state-of-devops-2026)
- [DORA - Gen A.I Report 2025](https://dora.dev/ai/gen-ai-report/report/)