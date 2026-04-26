---
title: "Getting a Scrum Project Started"
teaching: 15
exercises: 45
---


:::::::::::::::::::::::::::::::::::::: questions 

- What is a Product Vision and how does it guide product development?
- How do we create the Product Backlog as a User Story Map?
- How do we prioritise User Stories and plan the Minimum Viable Product (MVP)?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

**Main Goal:**

- To get hands-on experience in planning and starting the Agile product development: from understanding the Product Vision to creating and prioritising a collaborative Product Backlog.

**Learning Objectives:**

- Understanding a Product Vision, including the product's purpose, value, and end users.

- Identify and prioritise user personas, in order to prioritise high value.

- Learn how to create the Product Backlog as a User Story Map by breaking down user activities into Epics and User Stories.

- Know how to write actionable User Stories with acceptance criteria using Gherkin syntax.

- Learn how to prioritise User Stories using MoSCoW labels and plan releases, including the Minimum Viable Product (MVP).

- Gain practical experience collaborating as a team to plan, structure, and start an Agile product incrementally.

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::: instructor

## INSTRUCTOR NOTE: BEFORE YOU BEGIN

**This chapter is intentionally detailed to support your preparation.**

- Please do not read it line by line or display all of it during the course, as this may overwhelm participants.
Instead, familiarise yourself with the user story map (USM) and supporting details in advance, and focus on presenting the main diagrams during the session. Use the diagrams to explain concepts visually and guide discussion.

- Keep Challenges time boxed but allow for discussion of concepts as appropriate.

::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::: 



## 2.1.	Defining the Product
### 2.1.1.	Product Visioning
In Agile, projects don’t start with long requirement documents. Instead, they begin with a Product Vision. The Product Vision explains the purpose of the product, the value it should deliver, and the people it is intended to serve.

The Product Vision is usually introduced by the [Product Owner](../learners/reference.md#product-owner) at the start of a project to give everyone a shared sense of direction. It is owned by the Product Owner, but shaped together with [stakeholders](../learners/reference.md#stakeholder), customers, and business goals. The vision then acts as a guiding “north star”, helping the team stay focused throughout development.

A good Product Vision is built incrementally, with plenty of opportunities for [inspection](../learners/reference.md#inspection) and adaptation as the product evolves. It is a stand-alone, transparent reference point that allows both stakeholders and the [Scrum Team](../learners/reference.md#scrum-team) to clearly understand the product’s overall intention.

::::::::::::::::::::::::::::::::::::: challenge 

## Challenge 1: Understanding the Product (15 minutes)

**Step 1: Facilitator/PO Briefing (5 minutes)**

- The Product Owner (PO) presents the **Product Vision** (using the product vision document provided by the organisers).

**Team Listening Task**
While the PO shares the vision, the rest of the team listens actively and notes down:

1. What they think the _purpose of the product_ is.
2. What they think the _core value_ the product will deliver is.
3. Who the _end users_ are (people the product is intended to serve). Identify user types (personas).

**Step 2: Reflection & Discussion (10 minutes)**

- Each team member shares their notes with the group and engages in a group discussion.
- The group discusses:
  - Whether the vision was clear.
  - Whether they can correctly identify the purpose, core value, and all user types/end users.
- At the end of the discussion, the team should commonly agree on what they understood from the PO’s briefing about:
  - Purpose of the product
  - Core value it will deliver
  - End users
- Team members can ask questions to the Facilitator or PO to clarify anything.

:::::::::::::::::::::::::::::::::::::


## 2.2. Product Backlog Creation as User Story Mapping 

At this point, the Product Vision is clear — the why and who of the product — the next step is to move towards the what. We need a structured way of capturing the key insights about:

-	the people who will use the product,
-	their needs,
-	the possible solutions to meet those needs, and
-	the [minimum viable product](../learners/reference.md#minimum-viable-product) (MVP).
  
To do this, we use User Story Mapping.

User Story Mapping is a visual representation of the steps a customer takes when interacting with a product, from start to finish. It captures all the tasks a user would typically complete as part of their journey. 

Through User Story Mapping, we translate our understanding of users and their journeys into tangible [backlog items](../learners/reference.md#backlog-item). Each step in the user journey becomes a potential user story that describes how the product should support the user’s goals. This forms the foundation of the [Product Backlog](../learners/reference.md#product-backlog) — a prioritised, value-focused collection of work items derived directly from the customer experience.

It also serves as a collaborative backlog creation tool, enabling the Scrum Team and stakeholders to jointly build the initial Product Backlog. In this way, rather than beginning with a long, disjointed list of tasks, the backlog starts as a shared visual map that illustrates how the product will deliver value, guide [release planning](../learners/reference.md#release-planning), and lead the team towards the first release or Minimum Viable Product (MVP).

In Agile, the responsibility for creating the Product Backlog and writing user stories primarily lies with the Product Owner (PO). It is not necessary for a PO to create the backlog personally – he or she may instruct the [development team](../learners/reference.md#development-team) and/or the [Scrum Master](../learners/reference.md#scrum-master) to help him/her in defining the backlog items and in estimating them. 

Here, we want to make backlog creation a joint effort. This approach ensures genuine collaboration between the business, domain experts, and engineering, allowing the team to leverage the knowledge and expertise of all parties involved.

Now that we’ve established the importance of a collaborative approach, it’s time to put it into action. In the next section, we’ll explore how a User Story Map is structured. Through practical exercises, you’ll identify user activities, map user stories, and see how these form the foundation of the Product Backlog.


### 2.2.1. Structure of User Story Map

A User Story Map consists of two main layers. The top layer (backbone) displays main user actions, while the bottom layer contains detailed breakdowns of these actions. 


![Structure of User Story Map](./fig/USM-Structure.png){alt='Structure of User Story Map.'}

**1. The Backbone**

The backbone forms the foundation with two key elements:

- **User Activities**: Main user actions.  
- **Steps (Epics)**: Major feature groups supporting activities.


**2. Release Slices**

Release Slices represent complete, usable features and make releases manageable:

- The first slice contains MVP features.  
- Later slices include additional features.  
- Each slice delivers user value.  

> Your first slice (MVP) should focus on solving the **user’s core problem**.


**3. Horizontal Organisation: Following the User’s Journey**

The horizontal layout ('width') maps the user flow:

- Activities: High-level goals in the user journey, arranged left to right to show the sequence of steps.
- Epics: Detailed steps within each activity, also arranged left to right beneath their corresponding activity to show the order of work.

**4. Vertical Organisation: Mapping Depth**

The vertical layout represents the depth of each epic:

- User Stories: Detailed work required to complete an epic, stacked vertically beneath the corresponding epic in priority order, with higher-priority items near the top and lower-priority items below.
- Swimlanes: Horizontal bands that slice the story map vertically, representing planned product releases or iterations (you can see an example in the [USM Structure Diagram](../episodes/fig/USM-Structure.png)). We will cover them in detail in the [2.2.1.1.5. Prioritisation of User Stories & Release Planning
](../episodes/requirements.md#22115-prioritisation-of-user-stories--release-planning) section later in this chapter.

  
::::::::::::::::::::::::::::::::::::: callout

Key Point: Width shows the sequence of the user journey on the User Story Map, while Depth shows the detailed work required at each step.

::::::::::::::::::::::::::::::::::::: 

### 2.2.1.1. Core Components of User Story Map Structure

The user story map is built on several key components that work together to create a comprehensive view of your product. 

-	User Personas
-	User Activities
-	Epics
-	User Stories 
-	Release Slices
  
We’re going to explore each part of the User Story Map and see how it helps us build a Product Backlog. To make things easier to follow, we’ll use a sample product — ‘The Rental Booking Product’ (similar to Booking.com or Airbnb) — just to show you how each step works. This is only for illustration. After each step, you’ll then practise by applying the same method to our real product. By the end, you’ll have created your own initial Product Backlog as a User Story Map.

#### 2.2.1.1.1. User Personas

User personas are fictional representations of your actual users. They help teams deeply understand who they are building for.

**Example:** Consider a 'Rental Booking' product, e.g. Booking.com/Airbnb:

The possible personas for Rental Booking product are listed below:

- Traveller/Guest  
- Host  
- Admin 

> The most important persona for The Rental Booking is usually the guest (the traveller) — because they are the primary driver of usage and revenue. Without guests, there will be no bookings and the platform won’t function.

Now that you have identified the different users of the product [(in Challenge 1)](../episodes/requirements.md#challenge-1-understanding-the-product-15-minutes), it’s time to make some tough decisions. In the real world, teams rarely have unlimited time, budget, or resources to satisfy everyone at once. Agile encourages us to focus on delivering the highest value first — which means deciding _whose needs matter most at the start._

::::::::::::::::::::::::::::::::::::: challenge 

## Challenge 2: Ranking the User Types / Personas for the required product (5 minutes)

As a team, **rank the identified users by importance**.

Decide:  

- Which user must we satisfy first for the product to deliver **real value**?  
- Consider trade-offs: If resources are limited, whose needs could reasonably be postponed until later without undermining the product’s **core purpose**?  
- Discuss and agree on a **shared ranking** in your team.

**Further Instructions**

- Scrum Masters: Ensure that all members of the team are involved.

:::::::::::::::::::::::::::::::::::::


#### 2.2.1.1.2. Define User Activities

As mentioned earlier, the backbone of the story map consists of the main things users do when interacting with the product. These high-level user activities form the structure. This is also called users’ Goals.

How to define effective user activities?

-	Focus on the user’s goals, not just features
-	Arrange activities horizontally in the order users would complete them
-	Group related activities together for better organisation

User activities create the “why” behind your development efforts, while the lower-level details fill in the “what” and “how.”

**Example:** User activities for the the 'Rental Booking' product are demonstrated in the picture below:

![User Activities for Rental Booking product](./fig/USM-Activities.png){alt='User Activities for Rental Booking product.'} 


#### 2.2.1.1.3. Identify Epics (Steps) from User Activities

Under each user activity, you’ll identify the specific features (epics) required to support that activity.

-	Epics are large bodies of work that take multiple sprints to complete. 
  
By identifying epics, you can:

-	Understand the full scope of work required
-	Prioritise development based on user value
-	Allocate resources more effectively

**Example:** Epics for the 'Rental Booking' product — see the row labeled "Epics" in diagram below

![Epics for the Rental Booking product](./fig/USM-ActivitiesAndEpics.png){alt='Epics for the Rental Booking product.'} 


#### 2.2.1.1.4. Break Down Epics into User Stories

User stories capture specific features or requirements from the user’s perspective. They describe the “who, what, and why” of each piece of functionality. Epics group related User Stories into higher-level feature areas. Breaking down an Epic into User Stories helps the team define smaller, actionable pieces of work that can be planned, developed, and delivered incrementally.

**Example:** Break down of Epics into User Stories for the 'Rental Booking' product

![Activities, Epics, and User Stories for Rental Booking product](./fig/USM-ActivitiesAndEpicsAndUserStories.png){alt='Activities, Epics, and User Stories for Rental Booking product.'} 

The relationship between activities, epics, and user stories is the heart of your story map.

**💡Tip:**

-	Activities: Usually _noun_ phrases describing phases.
-	Epics: Usually _verb + object_, describing a goal.
-	User Stories: Usually _verb + object_, describing an action.

::::::::::::::::::::::::::::::::::::: callout

The text in each User Story box in the diagram shown above is a short User Story title capturing the main action (2–3 words). We will look into adding in the full details, including Description, Acceptance Criteria, and best practices, as we proceed below.

::::::::::::::::::::::::::::::::::::: 

To ensure high-quality User Stories, it’s important to follow a few widely accepted rules:

- **Use a consistent format User story structure**
  
```text
As a <user role>,
I want <activity>
so that <business value>
```
see example given in figure below for the 'Rental Booking product'

- **Acceptance criteria** - Acceptance Criteria are conditions that a product must satisfy to be accepted by a user, customer or other stakeholder. These are best written using the Cucumber language and Gherkin syntax.

```text
Given <condition>
When <trigger>
Then <result/outcome>
```
see example of Acceptance Criteria given in figure below for the 'Rental Booking product'

- **INVEST** helps to remember a widely accepted set of criteria, or checklist, to assess the quality of a user story. 
  - I (Independent) 
  - N (Negotiable) 
  - V (Valuable) 
  - E (Estimable) 
  - S (Small) 
  - T (Testable)

**Example:** User Stroies with the Acceptance Criteria for a 'Rental Booking product'

![Detailed User Stories for Rental Booking product](./fig/USM-StoryTemplateAcceptanceCriteria.png){alt='Detailed User Stories for Rental Booking product.'} 
 
Connecting user stories to the higher-level activities and epics on your map provides critical context. 


::::::::::::::::::::::::::::::::::::: challenge 

## Challenge 3: Create User Story Map for the product (15 minutes)

In your teams, have a go at the P.O. role

**Step 1: Brainstorm User Activities**

- Focus on the _top-priority user persona_ (from [Challenge 2](#challenge-2-ranking-the-user-types--personas-for-the-required-product-5-minutes).  
- Identify the _big things_ this user needs to do (Activities).  
- Arrange Activities _left-to-right_ in chronological order , this creates the **“backbone”** of the story map.  

**Step 2: Break Activities into Epics**

- For each _Activity_, define _Epics_ (bigger goals within the Activity).
- Online participants: Add an identifier for _Epics_ (e.g. "E01"), and label any associated _User Stories_ or tasks accordingly (e.g. "E01-01").

**Step 3: Break Epics into User Stories**

- Write _User Stories_ (specific actions to achieve the epic) under each _Epic_.  
- At this point just write the title of the User Story as depicted in Figure (placeholder) and Avoid technical details and Acceptance Criteria at this stage, we will write the details after priositisation and release plan ([section 2.1.1.5.](#2115-prioritisation-of-user-stories--release-planning)). This builds the vertical dimension of the map (from abstract goals to concrete actions).

**Further Instructions**

- In-person participants: use Post-it notes on a wall/whiteboard.
- Online participants: The User Story Map you will be using can be found in the [Miro board "Agile Training for dRTPs"](https://miro.com/app/board/uXjVGUAP40E=/).
- Scrum Masters: Ensure that all members of the team are involved.

:::::::::::::::::::::::::::::::::::::


#### 2.2.1.1.5. Prioritisation of User Stories & Release Planning 

As so far we have created our User Story Map and identified our User Activities, Epics, and User Stories, in this section we will learn:

- how to prioritise our User Stories, 
- create a release plan, 
- and plan our first release, also known as the MVP.

To support this, we use **Swimlanes**.  Swimlanes are horizontal bands that represent planned product releases or iterations. They allow us to visually organise the backlog and decide what to build first. By slicing the story map into swimlanes, we can separate the MVP features from those that can be delivered in later releases.

**1.	Prioritise stories using MoSCoW**
   
In order to identify which stories are most important and should be worked on first, we will prioritise them using MoSCoW labels.

- **M (Must-have):** These are the requirements needed for the project's success.
- **S (Should-have):** These are important requirements for the project but not necessary.
- **C (Could-have):** These requirements are “nice to have.” But don’t have as much impact as the others. 
- **W (Won’t-have this time):** These requirements aren’t a priority for the project.

**Example:** User Stories with MoSCoW labels for 'Rental Booking product'

![Prioritised User Stories with MoSCoW labels for Rental Booking product](./fig/USM-MUSCOW-labelled.png){alt='Prioritised User Stories with MoSCoW labels for Rental Booking product.'} 


**2. Organise User Stories from Top to Bottom**

After prioritisng we will arrange the MoSCoW categories into swimlanes so each release delivers cohesive user value. The highest priority (Must-have labelled) stories will go into top lane.

- **M (Must-have)**: Essential stories go in top swimlane.
- **S (Should-have)**: Important stories go into next release.
- **C (Could-have)**: Nice-to-have stories for future iterations go into lower swimlanes.
- **W (Won’t-have this time)**: Out of scope for now, but may be revisited later 

**Example:** Organised User Stories with MoSCoW labels for 'Rental Booking product'

![Organised User Stories with MoSCoW labels for Rental Booking product](./fig/USM-MUSCOW-labelled-arranged.png){alt='Organised User Stories with MoSCoW labels for Rental Booking product.'} 


**3. Plan Release**

Now that we’ve prioritised our stories and organised them into swimlanes, the next step is to think about how we release value to our users. Release planning is not only about finding the MVP — it’s about shaping a roadmap of incremental deliveries that keep adding value over time.

We’ll start by defining the MVP, which is the smallest set of stories that deliver the most critical functionality for our users. From there, we can layer in additional releases, each building on the last.

When planning releases, keep in mind:  

- Focus on the minimum set of stories that deliver meaningful value early.  
- Balance ambitions with available resources — aim for the smallest amount of work that still feels like a real product.  
- Remember that later releases should expand the product in ways that deepen value for users and broaden adoption.  

In short, release planning helps us make tough choices about what to deliver first, what to deliver next, and what can wait — ensuring the product grows in a way that’s both sustainable and valuable.


**Example:** Release plan for 'Rental Booking' product

![Release plan for Rental Booking product](./fig/USM-Releases.png){alt='Release plan for Rental Booking product.'} 


By combining swimlanes with MoSCoW prioritisation, you can clearly see what to build first (MVP), what comes next, and what can be deferred and by structuring your story map into swimlanes, you can better align development to your product roadmap.


::::::::::::::::::::::::::::::::::::: challenge 


## Challenge 4: Prioritise User Stories and Plan First Release/MVP for Your Top-Priority Persona (10 minutes)

In your teams, take on the P.O. role and:

- Prioritise User Stories with MoSCoW labels
- Organise the MoSCoW-labelled stories into horizontal swimlanes 
- Plan the First Release / MVP
- Reprioritise as Needed (Adjust stories between swimlanes if necessary to ensure the first release delivers maximum user value)
- After planning the first release (MVP), take only the User Stories included in the MVP and add details to them:
  - Add **Description**, ensure each story clearly captures the **who, what, and why** from the user’s perspective.
  - Add **Acceptance Criteria** using Gherkin syntax, as demonstrated in [Section 2.1.1.4](#2114-break-down-epics-into-user-stories).

> **Note:** Remeber that at this stage, we are only detailing the User Stories included in the MVP, since these are the stories that will be worked on in the first sprint. Detailing all stories at once is unnecessary, as lower-priority stories will be refined later when they become relevant.

**Further Instructions**

- In-person participants: Use duct tape or markers on the wall/board to divide the sections to separate your releases.  
- Online participants: Use lists or labels on the [Miro board](https://miro.com/app/board/uXjVGUAP40E=/) to organise stories into releases.
- Scrum Masters: Ensure that all members of the team are involved.
 
:::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: callout

## Readiness for the First Sprint Planning

By the end of this session, your team has created a ready Product Backlog as a User Story Map for the first sprint — you have prioritised the top-priority stories, written them clearly, with a description and acceptance criteria, making them ready for the first Sprint Planning.

In Scrum, this preparation step is known as [Backlog Refinement](../learners/reference.md#backlog-refinement) — a collaborative activity where the team reviews and clarifies backlog items to ensure they’re ready for Sprint Planning. You’ll learn more about this ongoing practice in a later chapter, but for now, what you’ve done here in [Challenge 4](../episodes/requirements.md#challenge-4-prioritise-user-stories-and-plan-first-releasemvp-for-your-top-priority-persona-10-minutes) serves as your first [refinement](../learners/reference.md#refinement) session, ensuring the team can smoothly conduct Sprint Planning, where effort is estimated, the [sprint goal](../learners/reference.md#sprint-goal) is defined, and work for Sprint 1 is selected.

:::::::::::::::::::::::::::::::::::::



::::::::::::::::::::::::::::::::::::: callout

During this lesson, you focused on discovering user journeys, planning releases, and defining the MVP for the top-priority persona — the smallest set of features that delivers real, usable, end-to-end value to that key user. Focusing on one user at a time allows you to deliver core functionality quickly, test assumptions, and ensure the product works fully for that user before expanding to support additional users.

In real-world projects, teams rarely have unlimited time, budget, or resources to satisfy every user at once. By concentrating on the top-priority persona, you learn how to make strategic decisions under constraints, ensuring limited effort delivers the most value and insight.

In the upcoming lessons, you’ll extend value to the additional essential personas identified in [Challenge 2](#challenge-2-ranking-the-user-types--personas-for-the-required-product-5-minutes). This ensures the product evolves into a balanced, ecosystem-ready solution that supports all critical users.

In short, release planning helps you make tough choices about what to deliver first, what to deliver next, and what can wait — ensuring the product grows in a sustainable and valuable way.

::::::::::::::::::::::::::::::::::::: 


::::::::::::::::::::::::::::::::::::: keypoints 

- The Product Vision forms the basis for understanding the product’s purpose, value, and end users.
- User Story Mapping (USM) breaks down the product vision into User Activities, Epics, and User Stories, forming the basis of the Product Backlog.
- Epics are large bodies of work that take multiple sprints to complete. 
- User Stories capture features from the user’s perspective.
- MoSCoW prioritisation and Swimlanes guide backlog organisation and MVP planning.
- The Product Owner leads backlog creation with team collaboration to plan incremental releases.

::::::::::::::::::::::::::::::::::::::::::::::::
