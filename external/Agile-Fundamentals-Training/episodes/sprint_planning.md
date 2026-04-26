---
title: "Sprint Planning"
teaching: 5
exercises: 25
---


:::::::::::::::::::::::::::::::::::::: questions 

- How to prepare for Sprint Planning meetings?
- How to conduct Sprint Planning meetings?
- How is the Sprint Backlog created?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

By the end of this chapter, you will be able to:

- Understand the purpose and structure of a Sprint Planning meeting in [Scrum](../learners/reference.md#scrum).
- Understand and define clear [Definition of Done](../learners/reference.md#definition-of-done) (DoD).
- Define a clear and achievable [Sprint Goal](../learners/reference.md#sprint-goal) using the SMART criteria.
- Identify candidate backlog items that align with the Sprint Goal.
- Estimate [Story Points](../learners/reference.md#story-points) for each user story using Planning Poker.
- Validate the Sprint Goal and sprint scope based on effort estimates.
- Create a [Sprint Backlog](../learners/reference.md#sprint-backlog) and commit to the sprint, including Stroies and priorities.
- Collaborate effectively as a [Scrum Team](../learners/reference.md#scrum-team) to plan and commit to a realistic sprint.

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::: instructor

## INSTRUCTOR NOTE: BEFORE YOU BEGIN

- Please do not read the notes line by line or display all of the text during the course, as this may overwhelm participants.
Prepare thoroughly in advance and use the diagrams to explain concepts visually and guide discussion.
- Keep each challenge time boxed; remember too that the timings stated are only a guide. It is likely that the learners will take longer in this chapter in the first sprint, but less time in subsequent sprints as they become accustomed to the course material.

:::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::


## 3.1. Introduction

To recap from previous Chapters, you’ve learned how to move from [Product Discovery](../episodes/requirements.md#21defining-the-product) phase to defining and organising stakeholder needs through the [Product Backlog](../learners/reference.md#product-backlog). You worked with the[Product Owner](../learners/reference.md#product-owner) (P.O.) to translate these insights into clear, prioritised User Stories. Through [Backlog Refinement](../episodes/backlog_refinement.md), you developed these stories further by breaking down large Epics into smaller actionable items, adding descriptions and acceptance criteria, and ensuring each story aligns with business value.

Now, it’s time to move forward. In this next chapter, you’ll learn how to take that refined Product Backlog and plan your Sprint. In Scrum, a sprint is a short, time-boxed period during which the Scrum Team works to complete a set of [product backlog items](../learners/reference.md#product-backlog-item-pbi). Sprints typically last two to four weeks. 

Sprint planning is a Scrum event held at the beginning of a sprint to set expectations for upcoming work. The team collaborates to define sprint goals, determine what work can be accomplished within the sprint, and outline the steps for completing the necessary tasks. 

The key participants of the Sprint planning meetings are the P.O., the [Development Team](../learners/reference.md#development-team) and Scrum Master. 

- The P.O. defines the sprint goal (we will cover it in detail in the [section below](../episodes/sprint_planning.md#331define-the-sprint-goal)) based on the value that they seek and what backlog items contribute to that goal.
- The Development Team needs to understand how they can or can't deliver that goal.
- The Scrum Master chairs the meeting, ensuring that the planning process is followed and that everybody participates and understands.

Sprint planning should be constrained to no more than two hours for each week of the sprint. So, for example, the sprint planning meeting for a two-week sprint would be no longer than four hours.


Here is a reminder of the slide that visualises the [Sprint Planning](../learners/reference.md#sprint-planning) meeting. 
![The Sprint Planning meeting](./fig/sprint_planning_from_slide.png){alt='Sprint Planning visualisation from slides'}

::::::::::::::::::::::::::::::::::::: callout

**Input** to the Sprint Planning is the refined Product Backlog. 

**Outcome** to the Sprint Planning is Sprint Backlog, created after the team agrees on a clear Sprint Goal and understands how they will work toward it.

:::::::::::::::::::::::::::::::::::::


## **3.2. Prepare for the Sprint Planning Meeting**

> **Note:** _If you are about to plan your **first sprint**, you can skip Section 3.2 and head straight to Section 3.3._

Before you jump into Sprint Planning, take a moment to remember the lessons from your last sprint. The improvements your team identified during [Sprint Retrospective](../learners/reference.md#sprint-retrospective) Meeting should guide how you plan and work in the new sprint. This helps you avoid repeating old mistakes and encourages continuous improvement.


::::::::::::::::::::::::::::::::::::: challenge 

## **Challenge 1: Review Retrospective Actions (1 minute)**

1. Look at your _Retrospective Wall_ created at the end of the last sprint.
2. Review the action plan so you remember what the team agreed to start, stop, and continue doing.
3. Keep these actions in mind throughout the upcoming sprint and actively work on them as a team.
4. **Scrum Master:** It is your responsibility to remind the team of these commitments and help ensure improvements to team dynamics, processes, and tools are followed through.

:::::::::::::::::::::::::::::::::::::


## 3.3. Conduct the Sprint Planning Meeting 


In this section, we will take a closer look at the Sprint Planning process, how a Scrum team collaborates to plan a sprint, define what work will be done, and determine how it will be accomplished.

The main steps in the sprint planning meeting are:

1.	Define the Sprint Goal
2.	Identify candidate backlog items
3.	Estimate Effort / Story Points
4.	Create the Sprint Backlog & Commit for the Next Sprint
   
We will explore each of these activities in detail below, with hands-on exercises to practice and understand them. You will also see examples using the same "Rental Booking" product featured in [Chapter 1]((../episodes/requirements.md#1defining-the-product)) for demonstration purposes.

::::::::::::::::::::::::::::::::::::: callout

**It is worth noting that:**

- Steps 2, 3, and 4 in the Sprint Planning Process are iterative: after estimating effort, the team may need to adjust which backlog items are included.
- Sometimes iteration may loop back to Step 1 (Define the Sprint Goal) if major adjustments affect what can realistically be achieved.
- During the Sprint Planning session, the Sprint Goal is not fixed; it should be validated and updated if necessary, before the sprint begins.

::::::::::::::::::::::::::::::::::::: 

::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::: instructor

## Instrutors Guide: Section Planning Across Sprints

The entire DoD section 3.3.0., along with the associated Challenge 2, only needs to be addressed in Sprint 1. For the rest of the Sprints it would be covered in Sprint Retrospective Chapter.

:::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::

Before we can decide what to plan for the sprint, there is one critical question the team must align on:

**How will we know when work is truly finished?**

Without a shared understanding of what “done” means, teams risk planning work that cannot realistically be completed within the sprint, underestimating effort, or disagreeing later on whether a user story is complete. This often leads to unfinished work, rework, and frustration during the [Sprint Review](../learners/reference.md#sprint-review).

To avoid this, Scrum teams establish a shared agreement called the Definition of Done (DoD) before committing to sprint work.

### 3.3.0.	Definition of Done (DoD)

- The Definition of Done includes all of the characteristics and standards an [Increment](../learners/reference.md#increment) needs to meet in order to be released.
- The DoD should be inspected and adapted at the [Sprint Retrospective](../episodes/sprint_retro.md#62-sprint-retrospective-meeting). 

::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::: instructor
What are some best practices for creating a definition of done?

- **Define the criteria with your team:** Defining the DoD should be a collaborative effort that involves the whole team, including developers, testers, product owners, and relevant stakeholders. Creating a DoD ensures a shared understanding of what it means for a product increment to be complete.
- **Keep it visible:** The DoD should be available and visible during sprint planning or when there are discussions around estimating product backlog items. The team should be able to refer to it regularly. Print it out and hang it on the wall, or include it in a wiki or the project plan. 
- **Be practical and realistic:** The DoD should be achievable within the time frame and with available resources. More importantly, it should be relevant to what customers actually need.
::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::

**How do you start the Definition of Done?**

The DoD starts with organisational standards that all teams must follow as a minimum. That infers that teams can add to the organisational DoD but cannot omit items from it. If multiple teams work on one product, they comply with the same DoD, but each team might have additional items in their DoD.

![Example DoD based on an example provided by Don McGreal](./fig/example-of-DoD.png){alt='Example DoD based on an example provided by Don McGreal.'}

**Difference between DoD and Acceptance Criteria (AC)**

- The DoD is a set of high-level criteria for determining if a product increment is complete. It applies to all product increments and defines the overall quality of a product. 
- In contrast, acceptance criteria are low-level conditions that apply only to specific user stories or features. AC defines whether a user story is acceptable to a customer.
- Acceptance criteria are assigned to each [Product Backlog Item (PBI)](../learners/reference.md#product-backlog-item-pbi).
- **An example of DoD could be:** “All documentation is written and updated.”
- **An example of AC could be:** “The link to the user documentation is accessible from the navigation menu.”  

![The relationship between DoD and AC](./fig/DoD.png){alt='The relationship between DoD and AC'}

> **Note:** For further details on DoD you can watch this [Video](https://www.scrum.org/resources/crafting-definition-done)

::::::::::::::::::::::::::::::::::::: challenge
## Challenge 2: Create Your Team’s Definition of Done (5 minutes)

> **Note:** This Challenge only needs to be done in Sprint 1. For the rest of Sprints teams will be inspecting and adapting their DoD during the [Sprint Retrospective](../episodes/sprint_retro.md#62-sprint-retrospective-meeting). 

1. As a team, think about everything that must be completed for a product increment to be usable and valuable.
Write each activity or condition on a separate sticky note and place them on the board.
2. Group similar or duplicate items together.
3. Discuss and clarify any items that are unclear or ambiguous.
   - Ask: Is this required for every user story to be considered done?
4. Agree as a team on which items should be included in your Definition of Done.
   - Remove items that describe how work is done (tasks) rather than when it is done.
5. Take a team vote to confirm that everyone agrees with the Definition of Done.

::::::::::::::::::::::::::::::::::::: 


### 3.3.1.	Define the Sprint Goal

During sprint planning, teams can easily get stuck discussing small details, like which task to do first, who should do it, and how long it will take.
That’s where the sprint goal helps.

A sprint goal explains the purpose of the sprint. It gives the team a shared objective and reminds everyone why the sprint is worth doing.

So far in this course, your goal has been to work toward a [Minimum Viable Product](../learners/reference.md#minimum-viable-product) (MVP) or first release. Remember that:

- You don’t have to finish all the MVP user stories in one sprint.
- A release can include multiple sprints, depending on how much work is needed.

Creating the sprint goal is the P.O.’s responsibility, but it should be done together with the whole Scrum Team, including the Development Team, Scrum Master, and Product Owner.

The concept of SMART plays an important role in setting sprint goals. SMART stands for

- Specific
- Measurable
- Achievable
- Relevant
- Time-bound

Following SMART ensures that you set attainable goals that provide measurable results and contribute to your larger organizational objectives.

**You can see examples of sprint goals for the "Rental Booking" product in the image below:**

![Examples of Sprint Goals for Rental Booking product](./fig/USM-Just-Sprint-Goals.png){alt='Examples of Sprint Goals for Rental Booking product'}

### 3.3.2.	Identify Candidate Backlog Items

Once the Sprint Goal is clear, the next step is to identify the user stories that will help achieve it. The P.O. presents the high-priority items from the product backlog, and the team discusses which ones best support the Sprint Goal. 

**Examples of candidate backlog items for the Sprint Goals defined for the "Rental Booking" product are shown in the image below:**

![Candidate Backlog Items Supporting Rental Booking Sprint Goals](./fig/USM-Sprint-Goal-Identified-UserStories.png){alt='Candidate Backlog Items Supporting Rental Booking Sprint Goals'}

::::::::::::::::::::::::::::::::::::: challenge 

## Challenge 3: Define the Sprint Goal & Identify Candidate Backlog Items (5 minutes)

As a team, work with your P.O. to define a clear Sprint Goal.

**Decide:**

- What specific capability or outcome should be delivered by the end of this sprint?
- How will we measure whether the Sprint Goal has been achieved?
- Is the goal realistic given the sprint duration?

**Identify Candidate Backlog Items:**

- Review the product backlog and identify the user stories that will contribute to achieving the Sprint Goal.
- Discuss and agree on a shared Sprint Goal that everyone understands and supports.

**Further Instructions:**

- Scrum Masters: Ensure that all team members actively participate in the discussion.
- Make sure the Sprint Goal follows the SMART criteria described above in section 1.
- Online participants: Use the "sprint goal candidate" tag in the [Miro board](https://miro.com/app/board/uXjVGUAP40E=/) to mark the identified user stories.

::::::::::::::::::::::::::::::::::::

### 3.3.3.	Estimate Stories with relative Story Points
   
Sprint planning requires some level of [estimation](../learners/reference.md#estimation). A Story point is a number that represents:

- **Volume:** How much there is
- **Complexity:** How difficult it is
- **Knowledge:** What we know
- **Uncertainty:** What’s not known

Story points are relative, and are not connected to any specific unit of measure.

Planning Poker is a game used to obtain a consensus on how long each User Story will take to complete. Each team member has a set of poker cards with a time estimation written on the back (e.g., ‘don’t know’, ‘infinity’, 0, ½, 1, 3, 5, 10, 13, 20, 50, 100’). In this scale, smaller numbers (e.g., 1) indicate that the story will take less time, while larger numbers (e.g., 20 or 50) indicate that the story will take more time.


::::::::::::::::::::::::::::::::::::callout:

A team can only make estimations based on what they have learnt so far. As more sprints are completed, the team's ability to predict and reach a consensus on how long tasks will take will improve.

::::::::::::::::::::::::::::::::::::



![A Typical set of Planning Poker cards](fig/poker.jpg){alt='Planning Poker cards.'}

To play Planning Poker, the following steps are repeated for each priority Issue:

1.	Each player estimates the relative time that the User Story will take and plays the respective card face-down, so nobody can see.
2.	When every player has played a card, they are all turned over simultaneously and the answers compared. Team members are invited to explain why they chose their estimates, particularly those with very different answers to the rest of the team.
3.	Steps 1 and 2 are repeated until a consensus is reached amongst the whole team.
4.	The agreed time estimate (in days or story points) is added to the User Story. 

::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::: instructor

**When Consensus Cannot Be Reached**

If it is likely that a consensus is not going to be reached after a few rounds, then the User Story can be shelved as the uncertainty around it is just too high for it to be planned at that time. It is likely that a secondary task will need to be generated on the product backlog to explore options that may bring greater clarity to the estimate.

:::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: callout

**Important things about Story Points**

- Story points measure volume, complexity, knowledge, and uncertainty, not exact hours or days.
- Estimates are relative — compare all stories to the smallest story in the list, not to a fixed time.
- **Example:** If Story B is roughly twice as complex as Story A, it gets about twice the points.
- Story points help teams plan, address uncertainty or risk, and commit to achievable work, without bias or emotional attachment.
- Story points reward team members for solving problems based on difficulty, not time spent. 

::::::::::::::::::::::::::::::::::::: 


::::::::::::::::::::::::::::::::::::: challenge 

## Challenge 4: Estimate Stories with relative Story Points (10 minutes)

As a team, estimate the effort required for the selected candidate user stories in relation to your Sprint Goal from [Challenge 1](../episodes/sprint_planning.md#challenge-1-define-the-sprint-goal-7-minutes) above.

**Decide**

- Evaluate each story for how much work there is (volume), how difficult it is (complexity), how familiar the team is with the work (knowledge), and what is unknown or risky (uncertainty).
- Use Planning Poker to estimate story points **relatively**, by comparing each story to the smallest or simplest story.
- Reach a team consensus on each story’s estimate.
- Estimates should assume that each story meets the agreed Definition of Done (DoD).

Follow the steps of the Planning Poker game outlined above (1–4).

**Further Instructions:**

- Online participants: Use the Planning Poker tool on the [Miro board](https://miro.com/app/board/uXjVGUAP40E=/) to do this (instructions for how to play are on the board itself).
- If a consensus cannot be reached after a few rounds, set the story aside and create a secondary task to clarify it later.
- **Scrum Masters:** Ensure all team members participate, explain their reasoning, identify any risks that could make the story complex, and work toward a collaborative decision after listening to everyone.

::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge 

## Challenge 5: Validate Sprint Goal & Sprint Scope (5 minutes)

As a team, review the Sprint Goal and the identified backlog items against the Sprint Goal in light of your effort estimates.

**Decide:**

- Based on your estimates, can all the identified items/User Stories realistically be completed within the sprint duration?
- Can all selected stories realistically meet the Definition of Done (DoD) within this sprint?
- If the sprint seems overloaded, discuss and negotiate with the P.O. to:
  - Remove or defer some backlog items
  - Adjust the Sprint Goal if necessary

**Further Instructions:**

- **Scrum Masters:** Facilitate the discussion to ensure everyone participates.
- Focus on achieving a realistic, committed plan rather than trying to fit everything in.

::::::::::::::::::::::::::::::::::::


### 3.3.4. Create Sprint Backlog & Commit for the Next Sprint

The Sprint Backlog is the set of user stories that the team commits to completing in the upcoming sprint and it includes:

- The user stories or product backlog items selected to achieve the Sprint Goal.
- The effort estimates and priorities agreed on by the team.

The process so far defining the Sprint Goal, selecting candidate backlog items, estimating effort, and validating scope has laid the foundation for creating a realistic, actionable sprint backlog.

Referring back to the introductory presentation, we can see that we now have the information required to create the kanban style sprint backlog, as shown below:

![The Sprint Backlog Kanban Board](./fig/sprint_backlog_kanban.png){alt='Kanban Style Sprint Backlog visualisation from slides'}


::::::::::::::::::::::::::::::::::::: challenge 

## Challenge 6: Create the Sprint Backlog & Commit for the Next Sprint (5 minutes)

Now that the Sprint Goal is validated and effort estimates are known, it’s time to create your Kanban-style Sprint Backlog.

1.	On a whiteboard or Flip chart (physical or digital), create four columns: _To Do, In Progress, Blocked, Done_.
2.	Move all user stories and tasks that were selected to go into the Sprint Backlog, into the To Do column.
3.	As the sprint progresses (in the following episode), team members will move tasks from _To Do → In Progress → Done_ or _Blocked_ if required.
   
**Further Instructions:**

- Scrum Masters: Ensure all team members agree on the stories in the Sprint Backlog and understand each one.
- Online participants: Use the relevant Kanban board in the [Miro board](https://miro.com/app/board/uXjVGUAP40E=/) for the current Sprint; remember that (1) you can duplicate elements from the User Story Map into the Kanban board (but not vice versa), and (2) you need to sync any changes following the duplication manually between the Kanban board and the User Story Map.

::::::::::::::::::::::::::::::::::::


![The Sprint Backlog](./fig/sprint_backlog.png){alt='Sprint Backlog visualisation from slides'}

::::::::::::::::::::::::::::::::::::: keypoints 

- At the start of each sprint, there is a [Sprint Planning](../learners/reference.md#sprint-planning) Meeting
- The Sprint Planning Meeting is attended by the [Scrum Team](../learners/reference.md#scrum-team): The [Product Owner](../learners/reference.md#product-owner), [Scrum Master](../learners/reference.md#scrum-master) and [Development Team](../learners/reference.md#development-team)
- The [Product Owner](../learners/reference.md#product-owner) ensures that the highest priority User Stories are highlighted.
- The [definition of done](../learners/reference.md#definition-of-done) (DoD) is a shared set of criteria that determines when a product increment is complete and ready for release.
- A clear DoD ensures quality, minimizes rework, and aligns team members on expectations for completion.
- DoD should be collaboratively defined, visible, and regularly updated as the team learns and evolves.
- The Development Team add a story point estimate for each User Story. One way to do this is by playing Planning Poker.
- The Development Team collectively decide on which User Stories will go into the upcoming Sprint and agree to a [Sprint Goal](../learners/reference.md#sprint-goal).

::::::::::::::::::::::::::::::::::::::::::::::::
