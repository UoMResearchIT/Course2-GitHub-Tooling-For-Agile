---
title: "Sprint Planning"
teaching: 20
exercises: 0
---


:::::::::::::::::::::::::::::::::::::: questions 

- How do we conduct Sprint Planning meetings?
- How is the Sprint Backlog created?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Learn how a new Sprint is created, using [GitHub Projects](..learners/reference.md#github-project)
- Use Planning Poker to estimate the size of tasks
- Learn to estimate how much work can be done in a sprint, as a team

::::::::::::::::::::::::::::::::::::::::::::::::



## Introduction
At the beginning of each sprint cycle, the [Development Team](../learners/reference.md#development-team), Project Manager ([Scrum Master](../learners/reference.md#scrum-master)) and [Product Owner](../learners/reference.md#product-owner) will attend a [Sprint Planning](../learners/reference.md#sprint-planning) meeting, to agree the scope of the upcoming [Sprint](../learners/reference.md#sprint). More detail on this event can be found in the [Sprint Planning section of the handbook](../learners/handbook.md#sprint-planning).

Where an RSE is working on a project at 40%, work must be planned in 4-week "Sprints" (equivelant to 8 days of 
effort for one RSE). This ensures that the customer ([Product Owner](../learners/reference.md#product-owner)) is regularly engaged and progress is kept under review by the Project Manager ([Scrum Master](../learners/reference.md#scrum-master)). 

- The [Scrum Master](../learners/reference.md#scrum-master) (Project Manager G7 RSE) chairs the meeting, ensures the procedure is followed and gets everyone to agree the sprint's start and end dates.
- The [Product Owner](../learners/reference.md#product-owner) will share the highest priority [Issues](../learners/reference.md#issue-github) (Stories and Tasks) and possibly [Epics](../learners/reference.md#epic) too. 
- Collectively, the [Scrum Team](../learners/reference.md#scrum-team) decide on a [Sprint Goal](../learners/reference.md#sprint-goal) that represents what is to be achieved during the sprint.
- The [Development Team](../learners/reference.md#development-team) selects candidate backlog items that align with the Sprint Goal.
- The [Development Team](../learners/reference.md#development-team) collectively assign story points (amount of effort required to complete) to each task.
- Using the combination of priority scores and story points, [Development Team](../learners/reference.md#development-team) evaluates whether the Sprint Goal matches the team’s capacity:
    - If the Sprint Goal is too large or too small, the Development Team negotiates adjustments with the Product Owner. Once updated, the tasks relevant to the new Sprint Goal are finalised for inclusion in the upcoming sprint.
    - If the Sprint Goal matches the team’s capacity, no update is needed, and the selected tasks are simply added to the upcoming sprint.
 

Here is a reminder of the slide that visualises the [Sprint Planning](../learners/reference.md#sprint-planning) meeting. 
![The Sprint Planning meeting](./fig/sprint_planning_from_slide.png){alt='Sprint Planning visualisation from slides'}
The following challenges will walk us through this process.

## Creating new Sprint Iterations in GitHub
Each new sprint [Iteration](../learners/reference.md#iteration) needs to be added to the [GitHub Project](../learners/reference.md#github-project) manually, with the sprint's start and end dates added. To do this, in your [GitHub Project](../learners/reference.md#github-project)'s web-page, click on the ellipse ("...") on the top right-hand side. Select 'Settings' and then select 'Sprints' on the left-hand column of the 'Settings' page. On the 'Sprint Field Settings' page, select 'Add Iteration' and set the start and end dates of the new sprint. 

It's easy to edit the dates of a sprint by clicking directly on the start and end dates, in the 'Sprint Field Settings' page.


::::::::::::::::::::::::::::::::::::: challenge 
## Challenge 1: Create a Sprint in your GitHub Project.

**Scrum Master:** In your [GitHub Project](../learners/reference.md#github-project), create a new Sprint/[Iteration](../learners/reference.md#iteration).

Although the workshop takes place in one day, we are using consecutive calendar dates to simulate separate sprints in GitHub. Because GitHub does not allow overlapping iteration dates, we will simulate three sprints across three consecutive calendar days:

When creating each sprint:

- Set Sprint 'Duration' to 'days'
- Set the 'Duration' to '1' day

Create the iterations as follows:

- **Sprint 1 (Morning):** Start date: Today ; End date: Today
- **Sprint 2 (Midday):** Start date: Tomorrow ; End date: Tomorrow
- **Sprint 3 (Afternoon):** Start date: The day after tomorrow ; End date: The day after tomorrow

Normally the sprint start and end dates would be 4 weeks apart starting on the day of the [Sprint Planning](../learners/reference.md#sprint-planning). 

::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge 
## Challenge 2: Define the Sprint Goal & Identify Candidate Backlog Items

- As a team, work with your P.O. to define a clear Sprint Goal.
- Review the product backlog and identify the candidate backlog items that will contribute to achieving the Sprint Goal.
- Label the identified candidate backlog items in your [GitHub Project](../learners/reference.md#github-project) by creating a new label called “sprint goal candidate”.
- If your project in this workshop is software-related, include a task in the first sprint to update or develop the architectural design using C4 so you know what you are building before you start. For non-software projects, this step can be skipped.
- **Scrum Masters:** Be sure to check that everyone on the [Development Team](../learners/reference.md#development-team) is involved in this process.

::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge 
## Challenge 3: Estimate Stories with relative Story Points
- Look for a field in your project backlog called "Effort Estimate". (It should already exist in the Project, but might not be visible on the default view.) 
You can have this field as a number, or modify it to use a "Single select" option to pre-define which values users can enter.
- Obtain a packet of Planning Poker cards for your team, and divide them out between each [Development Team](../learners/reference.md#development-team) member.
(Each [Developer](../learners/reference.md#developer) should have a full set of agreed numbers.)
- Then, for each [Issue](../learners/reference.md#issue-github) identified as a candidate for the Sprint Goal in Challenge 2 (starting with the highest priority ones), collaboratively decide on the required effort in story points using the Planning Poker steps covered in [3.3.3 Estimate Stories with Relative Story Points](../external/Agile-Fundamentals-Training/episodes/sprint_planning.md#333estimate-stories-with-relative-story-points) in Course 1 (Agile Fundamentals).
- Populate the "Effort Estimate" field with this value.
- You can stop once you have estimated all identified candidate items related to the Sprint Goal.
::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge 
## Challenge 4: Validate Sprint Goal and Commit for the Next Sprint

- As a team, review the [Sprint Goal](../learners/reference.md#sprint-goal) and the identified backlog items against the Sprint Goal in light of your effort estimates.
- If the sprint seems overloaded, discuss and negotiate with the P.O. to:
    - Remove or defer some backlog items
    - Adjust the Sprint Goal if necessary
- Remember, For software-related projects, the first sprint should include the creation of a design and a C4 diagram as part of the product design. For non-software projects, this step can be skipped.
- [Development Team](../learners/reference.md#development-team): decide together which [Issues](../learners/reference.md#issue-github) will be put into the next Sprint after finalising the Sprint Goal. It's better to overload the Sprint slightly, in case some Issues get blocked or they are completed quicker than expected. Any unfinished items can be moved into the following sprint at the next [Sprint Planning](../learners/reference.md#sprint-planning) session if they remain relevant.
- Update the "Sprint" field for each Issue, in your [GitHub Project](../learners/reference.md#github-project) and set it to the new upcoming Sprint number (that your team added previously in Challenge 1).

::::::::::::::::::::::::::::::::::::

We now have a current Sprint in the [GitHub Project](../learners/reference.md#github-project) with a populated [Sprint Backlog](../learners/reference.md#sprint-backlog) of stories and tasks. We have a [Sprint Goal](../learners/reference.md#sprint-goal) to aim for and the Sprint is now ready to begin.

![The Sprint Backlog](./fig/sprint_backlog.png){alt='Sprint Backlog visualisation from slides'}

::::::::::::::::::::::::::::::::::::: keypoints 

- At the start of each sprint, there is a [Sprint Planning](../learners/reference.md#sprint-planning) Meeting
- The Sprint Planning Meeting is attended by the [Scrum Team](../learners/reference.md#scrum-team): The [Product Owner](../learners/reference.md#product-owner), [Scrum Master](../learners/reference.md#scrum-master) and [Development Team](../learners/reference.md#development-team)
- The [Product Owner](../learners/reference.md#product-owner) ensures that the highest priority [Issues](../learners/reference.md#issue-github) are highlighted.
- Collectively, the [Scrum Team](../learners/reference.md#scrum-team) decide on a [Sprint Goal](../learners/reference.md#sprint-goal) that represents what is to be achieved during the sprint.
- The [Development Team](../learners/reference.md#development-team) selects candidate backlog items that align with the Sprint Goal.
- The Development Team add a story point estimate for each candidate backlog item. One way to do this is by playing Planning Poker.
- The Development Team, together with the P.O., agrees on a [Sprint Goal](../learners/reference.md#sprint-goal) and commits to the Sprint by creating the Sprint Backlog.
::::::::::::::::::::::::::::::::::::::::::::::::
