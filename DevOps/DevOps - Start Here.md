---
icon: LiGoal
unDraw color: "#6c63ff"
---
# Table of Contents

1. [[#Introduction to DevOps|Introduction to DevOps]]
2. [[#The Challenge of Disruption|Disruption]]
3. [[#Technology as an Enabler|Technology & Innovation]]
4. [[#The Importance of Adaptability|Adaptability]]
5. [[#Why DevOps?|Why DevOps?]]
6. [[#Speed Without Sacrificing Quality|Speed & Quality]]
7. [[#The DevOps Mindset|The Devops Mindset]]
8. [[#The Culture Behind DevOps]]
9. [[#What DevOps Is NOT]]
10. [[#Other References]]
11. [[#What's Next?|What's Next?]]

---

# Introduction to DevOps

![[dev-ops-banner-by-magnific.jpg]]

Developing software involves more than simply writing code. Applications need to be tested, deployed, maintained and continuously improved as customer needs and business requirements evolve.

But how do we deliver new features efficiently? 
How do we ensure that changes are properly tested before reaching users? 
And how can development and operations work together without compromising quality or reliability?

Before exploring the technical aspects of DevOps, it's important to understand why traditional approaches to software development and delivery can become a limitation, and why organizations who adapt and pivot survive.


---

# The Challenge of Disruption

**Disruption** refers to a significant change within an industry that challenges established businesses, products or ways of working. But what happens when organizations fail, or outright refuse, to adapt to technological advancements, shifting market demands and evolving customer needs?

Technology, customer expectations and business models are constantly evolving. Companies that were once considered industry leaders can quickly lose their position when competitors introduce better or more convenient solutions.

![[devops-disruption-explained.png]]

Imagine two competing banks. One introduces a feature that allows customers to deposit checks using their smartphones. The other bank has the technical knowledge to implement the same feature, but its development and release processes take six months.

During those six months, customer expectations may already have changed.

The problem isn't necessarily a lack of technology or technical competence. It may instead be the organization's ability to turn an idea into a working solution and deliver it to its customers.

---

# Technology as an Enabler

Having access to modern technology doesn't automatically make a company innovative.

Consider **Uber**, which combined several technologies that already existed:
- GPS and location tracking
- Electronic payments
- Smartphones
- Internet connectivity

None of these technologies were particularly new on their own. The innovation came from combining them into a business model that introduced a different way of accessing transportation.

Technology made the idea possible, but the idea itself provided the value.

![[taxi-ride-hailing-chart-line.png]]

*The graph illustrates how ride-hailing services gained an increasing share of recorded business transportation transactions, challenging traditional transportation providers.*

*Although a declining market share does not necessarily imply declining revenue, the shift demonstrates how new business models can significantly influence customer preferences and reshape an established industry.*

> [!NOTE]- Data & References
> The graph illustrates changes in business transportation preferences between 2014 and 2017, based on expense transactions collected by Certify.
>
> - [Business Travel and Car Rental (2017) - Figure 1](https://www.nedrelid-ca.com/wp-content/uploads/2017/09/Business-travel-and-car-rental.pdf)
> - [Certify - 2017 SpendSmart Report](https://www.globenewswire.com/news-release/2018/01/31/1314708/0/en/Certify-Adds-Up-the-Year-in-Business-Travel-and-Entertainment-Expense-Spending.html)
> - [National Academies - Between Public and Private Mobility (2016)](https://doi.org/10.17226/21875)

---

# The Importance of Adaptability

Another example of disruption is the transition from physical video rentals to online streaming.

**Blockbuster** built its business around physical rental stores, while **Netflix** initially introduced a subscription-based DVD rental service through the mail.

As internet connectivity improved, Netflix began offering online streaming in 2007, gradually reducing its dependence on physical media.

![[netflix-blockbuster-chart-line.png]]

> [!NOTE]- Data & References
> - [Netflix – 2007 Annual Report](https://s22.q4cdn.com/959853165/files/doc_financials/annual_reports/AR_10K_final_2007.pdf)
> - [McKinsey & Company – Disruptive Dynamics](https://www.idos-research.de/uploads/tx_veranstaltung/13_Grosman__McKinsey.pdf#page=16)
> - [Blockbuster vs. Netflix – Historical Financial Data](https://www.crowdfundedwealth.com/articles/blockbuster-netflix-sec-filings-2002-2010-what-they-show)

Netflix adapted how it delivered entertainment while Blockbuster remained heavily dependent on its existing business model.

Not every company affected by disruption disappears. Some successfully adapt by reconsidering what value they provide and how they deliver it.

Garmin, for example, expanded beyond traditional vehicle navigation into wearable technology, fitness tracking and other markets.

The ability to adapt becomes particularly important when software is a central part of a company's products and services.

---

# Why DevOps?

Traditionally, software development and IT operations have often been treated as separate areas of responsibility.

**Development (Dev)** focuses on building applications, introducing features and fixing bugs, while **Operations (Ops)** focuses on running applications, managing infrastructure and maintaining system reliability.

![[devops-wall-of-confusion-diagram.png]]

This separation can create communication problems, conflicting priorities and delays when software moves from development into production.

Developers may want to introduce changes frequently, while operations teams may be concerned about the risks those changes introduce.

**DevOps brings these responsibilities closer together.**

![[devops-wall-of-confusion-removed-diagram.png]]

It introduces a combination of culture, practices and tools that encourage collaboration, automation, shared responsibility and continuous improvement throughout the software lifecycle.

DevOps isn't a particular technology, programming language or software platform. It's an approach to developing, delivering and operating software.

---

# Speed Without Sacrificing Quality

The purpose of DevOps isn't simply to develop software faster. It's to make software delivery more efficient, predictable and reliable.

Releasing smaller changes more frequently can make problems easier to identify, test and resolve. Automation can also reduce repetitive manual work and provide earlier feedback when something goes wrong.

But how much of a difference can this actually make?

The **2024 Accelerate State of DevOps Report**, published by DORA (DevOps Research and Assessment), identified significant differences between software delivery performance groups.

| Metric | Elite Performers | Low Performers |
|---|---|---|
| Change lead time | Less than 1 day | 1–6 months |
| Deployment frequency | Multiple times per day, on demand | Once per month to once every 6 months |
| Change failure rate | 5% | 40% |
| Failed deployment recovery time | Less than 1 hour | 1 week to 1 month |
The table presents four distinct software delivery performance groups identified through statistical analysis of survey responses, based on deployment frequency, change lead time, failure rate and recovery time.

![[devops-accelerate-state-of-devops-report.png|474]]
*Figure: DORA, 2024 Accelerate State of DevOps Report, page 13.*

The findings indicate that faster software delivery does not necessarily come at the expense of reliability, as the highest-performing teams excel in both.

However, it's important to note that the data does not explain _why_ these teams perform better or establish that DevOps alone is responsible for their performance.

> [!NOTE]- Further Reading & Research
> **DORA – 2024 Accelerate State of DevOps Report**
> https://dora.dev/research/2024/dora-report/2024-dora-accelerate-state-of-devops-report.pdf
>
> **DORA – Software Delivery Metrics**
> https://dora.dev/insights/dora-metrics-history/
>
> **Continuous Delivery Foundation – State of CI/CD Report 2024**
> https://cd.foundation/wp-content/uploads/sites/78/2024/04/State-of-CICD-Report-April-22-2024-Updated.pdf

---

# The DevOps Mindset

Adopting DevOps requires more than introducing new technologies or automating existing processes. It requires a cultural change in how organizations approach development, collaboration, experimentation and failure. And let's face it, in large enterprises, organizational culture can often be slow to adapt. Several factors can contribute to this:

- Complex approval processes
- Resistance to change
- Organizational silos 
- Legacy systems 
- Fear of failure
- Conflicting priorities between departments.
- Heavy reliance on manual processes.

Adopting DevOps therefore requires not only technical improvements, but also a willingness to reconsider existing processes, responsibilities and ways of working.

Imagine Spotify introducing a new recommendation algorithm. The development team believes it will improve the customer experience, but how can they know for certain?

Well, instead of immediately introducing the feature to every customer, the team could gradually introduce it to a smaller group of users.

![[devops-ab-testing-diagram-explained.png]]

This is an example of **A/B testing**, where different groups of users experience different versions of a feature. By collecting and comparing feedback and usage data, the team can make more informed decisions about whether the change provides value.

However, what happens if the new recommendation algorithm introduces unexpected problems?

Imagine an organization that develops and deploys its entire application as a single unit, known as a **monolithic architecture**. 

![[devops-monolithic-structure-diagram.png|195]]

Although A/B testing limits which users are exposed to a change, a critical failure could still bring down the entire application, making all of its features unavailable.

![[devops-monolithic-structure-failure-diagram.png|367]]

Now, with a **microservices architecture**, individual services can be developed, deployed and recovered independently and separately from one another. This means that if the recommendation service fails, customers could still listen to music and access their playlists.

![[devops-microservice-structure-diagram.png]]

This is also known as limiting the **blast radius** which reduces the extent of the failure and its effects on the rest of the system.

Technologies such as containers and Kubernetes take this a step further by enabling individual services to be replaced, scaled and recovered independently. This is not necessary to understand in this lecture however, if you wish to learn more about the Kubernetes infrastructure, please check out: [[Kubernetes - Start Here]].

---

# DevOps in Practice

In 2009, John Allspaw and Paul Hammond presented **10+ Deploys per Day: Dev and Ops Cooperation at Flickr** at the Velocity conference.

![[velocity-conferance-john-paul-flickr.jpg|351]]

At a time when some organizations struggled to release software every six months, Flickr demonstrated that development and operations could work together to deliver changes multiple times a day.

In January 2011, Etsy reported 517 production deployments involving 76 individual code contributors, while serving over a billion page views that month.

This was part of a larger transformation in how Etsy developed and delivered software.
The graph shows how Etsy went from releasing software changes just 7 times in 2009 to over 10,000 times in 2011, allowing it to introduce new features, fix bugs and respond to customer needs much more frequently.

![[devops-annual-production-deployments-at-etsy.png]]

By investing in automated testing, deployment tooling, monitoring and a collaborative engineering culture, Etsy made frequent software delivery part of its everyday operations.

The significance isn't necessarily the number of deployments, but the organization's ability to continuously introduce changes into production rather than relying on infrequent, large releases.

> [!NOTE]- Data & References
> - [Etsy Engineering - How does Etsy manage development and operations? (2011)](https://www.etsy.com/codeascraft/how-does-etsy-manage-development-and-operations/)
> - [Chad Dickerson - Continuous Deployment at Etsy (2012), Slide 7](https://www.slideshare.net/slideshow/continuous-deployment-at-etsy-sxsw-lean-startup-track/11952917)

Initially, these companies were considered exceptional. However, larger enterprises eventually began demonstrating similar improvements.

These improvements were not limited to startups. By 2016, several established enterprises had reported significant improvements in their software delivery processes.

| Organization | Reported Improvement |
| --- | --- |
| Ticketmaster | 98% reduction in mean time to recovery |
| Nordstrom | Targeted a 20% reduction in lead time |
| Target | Full-stack deployments reduced from months to minutes |
| USAA | Release time reduced from 28 to 7 days |
| CSG | Incidents per release reduced from 201 to 18 |
| ING | 500 application teams practising DevOps |

These examples demonstrate that established enterprises, despite their organizational complexity and legacy infrastructure, can also benefit from changing how they develop, deliver and operate software.

> [!NOTE]- Data & References
> - [Gene Kim - Leading a DevOps Transformation: Lessons Learned (2016), Slides 20–29](https://www.slideshare.net/slideshow/leading-a-devops-transformation-lessons-learned/61334803)
> - [John Willis - You Build It, You Secure It (2017), Page 20](https://qconsf.com/sf2017/system/files/presentation-slides/you_build_it_-_qconsf_17.pdf#page=20)

These improvements weren't the result of purchasing new tools. They involved reconsidering existing processes, reducing organizational barriers and encouraging teams to work towards shared objectives, much like how agile operates.

At its core, DevOps relies on:
- Trust
- Transparency
- Communication
- Coordination
- Discipline
- Shared responsibility

Technology and automation enable DevOps, but culture determines how effectively they are used.

> [!IMPORTANT] DevOps is a Cultural Change
> DevOps is not something an organization can simply purchase or install. It requires a change in how people collaborate, take responsibility and approach software delivery.

---

# The Culture Behind DevOps

In their 2009 presentation, **10+ Deploys per Day - Dev and Ops Cooperation at Flickr**, John Allspaw and Paul Hammond emphasized that even the most sophisticated tools cannot compensate for a dysfunctional organizational culture.

They identified four fundamental cultural principles.

* ***Respect** - Recognize that people have different experiences, responsibilities, perspectives and priorities. Rather than immediately rejecting someone's suggestion, try to understand the problem they're attempting to solve.

* ***Trust** - Encourage transparency, share information and involve teams in decisions that affect their work. Trust that others are working towards the same organizational objectives.

* ***A Healthy Attitude Towards Failure** – *"Would you rather trust a heart surgeon who performs surgery once a year, or one who performs ten surgeries a day?"* 
  Experience builds confidence, competence and the ability to respond when something goes wrong.
  
  The same principle applies to software development. Rather than focusing solely on preventing failure, organizations should acknowledge that failures will occur and develop their ability to handle them. Troubleshooting, recovering from failures and learning from mistakes should become an essential part of development, with teams working together to navigate unexpected problems.

* **Avoiding Blame** – When something goes wrong, focus on understanding and resolving the problem rather than identifying someone to blame. Every minute spent pointing fingers is a minute that could have been spent investigating the issue, restoring functionality or preventing similar failures in the future.
  
  A culture of blame discourages transparency and makes people reluctant to acknowledge mistakes. Remember, the team is there to solve problems, not to work against one another. The priority should be to recover, understand what went wrong and learn from the experience together.

DevOps is ultimately about creating an environment where people can collaborate, challenge ideas, acknowledge mistakes and continuously improve together.

> [!NOTE]- Recommended Watching
> John Allspaw & Paul Hammond - Velocity Conference (2009).
>
> - [Culture – 29:30](https://www.youtube.com/watch?v=LdOe18KhtT4&t=1770s)
> - [Respect – 29:50](https://www.youtube.com/watch?v=LdOe18KhtT4&t=1790s)
> - [Trust – 34:05](https://www.youtube.com/watch?v=LdOe18KhtT4&t=2045s)
> - [Healthy Attitude Towards Failure – 39:30](https://www.youtube.com/watch?v=LdOe18KhtT4&t=2370s)
> - [Avoiding Blame – 41:45](https://www.youtube.com/watch?v=LdOe18KhtT4&t=2505s)

---

# What DevOps Is NOT

DevOps has become somewhat of a buzzword in the industry, making it easy to misunderstand what it actually represents.

DevOps is not about:
- Creating another team and calling it a DevOps team.
- Introducing new tools and expecting them to change the culture.
- Automating everything while ignoring existing organizational problems.
- Merging development and operations without changing how they work together.
- Following a predefined strategy and expecting it to work for every organization.

DevOps is about changing how an organization approaches software delivery as a whole. Tools, automation and architecture support that transformation, but they cannot replace the cultural change required to make it successful.

> [!NOTE]- Further Reading & References
> - [Carnegie Mellon University - What DevOps Is Not! (2015)](https://www.sei.cmu.edu/documents/5526/2015_018_100_441702.pdf)
> - [GitHub - A Guide to Common DevOps Methods and Misconceptions (2020)](https://blog.github.com/enterprise-software/devops/devops-definition/)
> - [O'Reilly - DevOps Misconceptions and Anti-Patterns (2017)](https://www.oreilly.com/library/view/devops-defined/9781492030515/ch02.html)
> - [Atlassian - Building a DevOps Culture](https://www.atlassian.com/team-playbook/examples/devops-culture)
> - [Palo Alto Networks - What Is DevOps?](https://www.paloaltonetworks.com/cyberpedia/what-is-devops)

---

### Other References

- [IBM - What is DevOps?](https://www.ibm.com/think/topics/devops)
- [IBM - The DevOps Lifecycle](https://www.ibm.com/think/topics/devops-lifecycle)
- [IBM - What is CI/CD?](https://www.ibm.com/think/topics/ci-cd-pipeline)
- [DORA - 2024 Accelerate State of DevOps Report](https://dora.dev/research/2024/dora-report/2024-dora-accelerate-state-of-devops-report.pdf)
- [Netflix - 2007 Annual Report](https://s22.q4cdn.com/959853165/files/doc_financials/annual_reports/AR_10K_final_2007.pdf)
- Banner image by Magnific: [Magnific - DevOps Banner](https://www.magnific.com/free-vector/gradient-devops-illustration_25225452.htm#fromView=keyword&page=1&position=1&uuid=90328fb4-fecd-4ea9-b569-a36af46f3089&track=ais_hybrid&query=Devops+banner)

---

## What's next?

In next lesson we'll be exploring how application architecture, infrastructure and ways of working have evolved to enable greater agility in organizations.

**Introduction to DevOps**
Continue on: [[DevOps/module-01/DevOps - Foundations of Agility (theory)]]

Module 01 - The benefits of DevOps
* [[DevOps - Foundations of Agility (theory)]]
* [[DevOps - From Agile to DevOps (theory)]]
* [[DevOps - Social Coding (theory)]]
* [[DevOps - TDD & BDD (theory)]]
* [[DevOps/module-01/Kubernetes - Hands-On Writing Gherkin Scenarios|Kubernetes - Hands-On Writing Gherkin Scenarios]]
* [[DevOps - Cloud-Native Microservices (theory)]]
* [[DevOps - Preparing for Failure (theory)]]
* [[DevOps - Taylorism & Silos (theory)]]
* [[DevOps - Infrastructure as Code (theory)]]
* [[DevOps - Knowledge Check 01]]

Module 02 - How DevOps & Culture works
* [[DevOps - Module 02]]
* [[DevOps - Continuous Integration (theory)]]
* [[DevOps - Continuous Delivery (theory)]]
* [[DevOps - Knowledge Check 02]]
* [[DevOps - Conway's Law & Culture (theory)]]
* [[DevOps - Metrics & Culture (theory)]]
* [[DevOps - Knowledge Check 03]]
* [[DevOps - The Culture Check (theory)]]
* [[DevOps - DevOps VS Site Reliability Engineering (theory)]]
* [[DevOps - Knowledge Check 04]]
* [[DevOps - Scenarios 01]]
