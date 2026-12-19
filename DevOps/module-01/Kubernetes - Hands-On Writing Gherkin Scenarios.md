---
icon: LiTestTubeDiagonal
---
# Overview

![[lab-image.jpg]]

In this hands-on, we'll take on the role of a developer who has received the outcome of an internal Discovery meeting. Our task is to translate the agreed requirements into Gherkin scenarios.

---

# 1.  Introduction

You work as a software developer for a hotel chain that is introducing an online booking system. The company wants customers to be able to reserve hotel rooms without having to contact reception.

During an internal Discovery meeting, the Product Owner, hotel manager, developers and testers discussed how the booking system should behave.

The following requirements were agreed upon:
- Customers can book available hotel rooms.
- A successful booking must display a booking confirmation.
- Booked rooms must become unavailable for the reserved dates.
- Customers cannot book rooms that are already reserved for the requested dates.
- Customers must be at least 18 years old to make a booking.

These requirements will serve as the acceptance criteria. The task is to translate them into concrete Gherkin scenarios.

---

# 2. Feature File Creation

Create a directory named `features`. 
Inside this directory, create a file named `room_booking.feature`.

The `.feature` file extension is commonly used for files containing Gherkin syntax.

Begin by defining the feature using the `Feature` keyword. Give it a descriptive name that reflects the functionality we're working with.

> [!success]- Answer
> ``` Gherkin
> Feature: Hotel room booking
> ```

---

# 3. The User Story

Before writing the scenarios, we want to communicate why this feature exists and what value it provides to the customer.

Write a user story using the following structure:
- As a...
- I want...
- So that...

read more: [[User Stories vs Technical User Stories]]

> [!success]- Answer
> ```gherkin
> Feature: Hotel room booking
>
>   As a hotel guest
>   I want to reserve a room online
>   So that I have a room when i physically arrive at the hotel
> ```

The user story provides context for our feature but is not executed as a test.

---

# 4. The First Scenario

Let's begin with a successful hotel booking.

Imagine that a 25-year-old customer wants to reserve room 204 from the 10th to the 12th of July. The room is available for the requested dates.

Write a scenario describing this behaviour using the Gherkin syntax.

Remember:
- `Given` describes the initial conditions.
- `When` describes the action.
- `Then` describes the expected outcome.
- `And` introduces additional conditions, actions or outcomes.

> [!tip]- Stuck?
> Consider what must be true before the customer can make a reservation and what should happen once the booking is successful.

> [!success]- Answer
> ```gherkin
> Scenario: Booking an available room
>   Given I am 25 years old
>   And room 204 is available from July 10 to July 12
>   When I book room 204 for those dates
>   Then I should receive a booking confirmation
>   And room 204 should become unavailable for those dates
> ```

This is commonly referred to as the **happy path**, where everything works as expected.

---

# 5. Handling Unavailable Rooms

During Discovery, the hotel manager explained that two customers must not be able to reserve the same room for overlapping dates.

Imagine that another customer has already reserved room 204 from the 10th to the 12th of July.

Write a scenario describing what should happen when a customer attempts to book this room for the same dates.

> [!success]- Answer
> ```gherkin
> Scenario: Booking an unavailable room
>   Given I am 25 years old
>   And room 204 is already booked from July 10 to July 12
>   When I attempt to book room 204 for those dates
>   Then my booking should be rejected
>   And no new reservation should be created
> ```

This is an example of a **negative scenario**, where it is described how the system should behave when an action cannot be completed successfully.

---

# 6. Handling Age Restrictions

Imagine that a 17-year-old customer attempts to book an available room.

Write a scenario describing this situation.

> [!success]- Answer
> ```gherkin
> Scenario: Booking a room as an underage customer
>   Given I am 17 years old
>   And room 204 is available from July 10 to July 12
>   When I attempt to book room 204 for those dates
>   Then my booking should be rejected
>   And no reservation should be created
> ```

Notice that we are describing what the system should do, rather than how the developer should implement the age verification.

---

# 7. Verify

Review your `room_booking.feature` file. It should contain one feature, a user story and three scenarios describing the agreed behaviour.

> [!success]- Complete Feature File
> ```gherkin
> Feature: Hotel room booking
>
>   As a hotel guest
>   I want to reserve a room online
>   So that I can secure accommodation before my arrival
>
>   Scenario: Booking an available room
>     Given I am 25 years old
>     And room 204 is available from July 10 to July 12
>     When I book room 204 for those dates
>     Then I should receive a booking confirmation
>     And room 204 should become unavailable for those dates
>
>   Scenario: Booking an unavailable room
>     Given I am 25 years old
>     And room 204 is already booked from July 10 to July 12
>     When I attempt to book room 204 for those dates
>     Then my booking should be rejected
>     And no new reservation should be created
>
>   Scenario: Booking a room as an underage customer
>     Given I am 17 years old
>     And room 204 is available from July 10 to July 12
>     When I attempt to book room 204 for those dates
>     Then my booking should be rejected
>     And no reservation should be created
> ```

Each scenario describes a different situation within the same feature. Together, they provide concrete examples of our acceptance criteria.

---

# 8. Review

Before moving on to Automation, our scenarios should be reviewed with the people involved in Discovery.

While reviewing scenarios, we might discover additional questions that were not answered during the original meeting.
- What happens if a customer cancels a reservation?
- Can a customer reserve multiple rooms?
- What happens if two customers attempt to book the same room simultaneously?
- Can a customer book a room on their 18th birthday?

These questions demonstrate why Discovery and Formulation are not necessarily one-time activities. As we formulate our scenarios, we may discover requirements that need further clarification.

Rather than making assumptions, we should discuss these questions with the relevant stakeholders before introducing additional scenarios.

> [!note] Are These Automated Tests?
> Not yet and not on this stage. 
> The feature file describes the expected behaviour. During Automation, tools such as Cucumber can connect these Gherkin steps to executable test code.

---

# What's Next?

We've now practised translating business requirements into structured Gherkin scenarios. The feature file provides a shared specification that both technical and non-technical stakeholders can understand.

However, to fully benefit from DevOps, it is important to consider how applications are designed. Therefore, in the next lesson, we'll explore cloud-native applications, the differences between monolithic and microservices architectures, and how independent services enable greater scalability and flexibility.

Continue on: [[DevOps - Cloud-Native Microservices (theory)]]