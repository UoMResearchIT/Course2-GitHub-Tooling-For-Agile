---
title: "Outline and Agenda"
teaching: 5
exercises: 0
---

::::::::::::::::::::::::::::::::::::::::::: instructor

Please read the section (callout: Important) below to set the stage before starting work to avoid confusion about why they are not using branches and PR etc

:::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::: callout
## Important

### This workshop focuses on GitHub as an Agile Project Management tool

NOT as a software engineering platform.


### During the workshop you will practice:

* Planning and tracking work using a Scrum-style Kanban board (GitHub Project Board)
* Creating and managing Product Backlog Items (Issues) on GtiHub
* Defining Epics and User Stories on GtiHub
* Organising work using labels, statuses, and workflow columns on GtiHub
* Collaborating through issue comments and @mentions on GtiHub
* Applying the Definition of Done (DoD) on GtiHub


### How you will use GitHub repositories:

You will use GitHub repositories to store recipe Markdown (.md) files, working directly in the GitHub browser interface.


### We will NOT be teaching:

* Repository cloning
* Branching strategies
* Pull Requests (PRs)
* Merge conflict resolution
* Git command line tools


### Why?

The focus is on Agile project management within a one-day course.

* Participants come from different backgrounds
* We want to minimise technical overhead
* The focus is Agile delivery and collaboration using GitHub
  — NOT software engineering workflows

### Peer reviews will still happen:

* Using comments and @mentions inside Issues
* Tracked visually through the Kanban board

### Additional awareness session:

A short facilitator-led demo of branching and PR workflows will be shown at the end of the course for awareness only.

:::::::::::::::::::::::::::::::::::::::::::




## 1.1. Outline

You’ll be working as part of a [Scrum Team](../learners/reference.md#scrum-team) for the duration of the course, completing a short [micro-project](../learners/rse_request_doc.md) together. The way roles are assigned is intentionally flexible so that you can reflect on how Scrum might be introduced and adapted in your own teams.

Roles will be guided as follows:

* **Scrum Master (rotation-based):**
  If you have a background in project management or coordination, you are encouraged to take on the [Scrum Master](../learners/reference.md#scrum-master) role. If more than one person fits this description, you can rotate this responsibility between sprints so everyone gets a chance to experience it.

* **Developers (default role):**
  All participants will primarily work as [Developer](../learners/reference.md#developer), focusing on delivering tasks, collaborating within the team, and contributing to the sprint goals.

* **Facilitator / Product Owner:**
In this course we include participants acting as a [Facilitator](../profiles/profiles.html#facilitator). This is not a formal [Scrum](../learners/reference.md#scrum) role, but for the purposes of the course, the facilitator will take on a [Product Owner](../learners/reference.md#product-owner) like responsibility, representing a research team (i.e., [Stakeholders](../learners/reference.md#stakeholder)), who are only "lightly engaged" with the process, and will help you clarify requirements as needed. There will also be an opportunity for you to step into a [Product Owner](../learners/reference.md#product-owner) role during selected challenges, reflecting situations where you may need to interpret or represent stakeholder needs in practice.



##  1.2. Agenda

| Time          | Item                                                      |
| ------------- | ----------------------------------------------------------|
| 9:30-10:15    | [GitHub Setup and Familiarisation](../episodes/github_setup.md) |
| 10:15-10:25   | Coffee & Questions |
| 10:25-11:15   | [Requirement Gathering/Product Discovery](../episodes/requirements.md) |
| 11:15-11:40   | Sprint 1: [Planning](../episodes/sprint_planning.md) |
| 11:40-12:05   | Sprint 1: [Development Work](../episodes/sprint_development.md)|
| 12:05-12:15   | Sprint 1: Review |
| 12:15-12:25   | Sprint 1: Retrospective |
| 12:25-13:05   | Lunch  |
| 13:05-13:15   | Backlog Refinement |
| 13:15-13:40   | Sprint 2: [Planning](../episodes/sprint_planning.md) |
| 13:40-14:00   | Sprint 2: [Development Work](../episodes/sprint_development.md)|
| 13:00-14:10   | Sprint 2: Review |
| 14:10-14:20   | Sprint 2: Retrospective |
| 14:20-14:30  | Coffee & Questions |
| 14:30-14:40   | Backlog Refinement |
| 14:40-15:00   | Sprint 3: [Planning](../episodes/sprint_planning.md) |
| 15:00-15:35   | Sprint 3: [Development Work](../episodes/sprint_development.md) & Introduce Mid Sprint Requirement Changes|
| 15:35-15:45   | Sprint 3: Review |
| 15:45-15:55   | Short break |
| 15:55-16:05   | Sprint 3: Retrospective |
| 16:05-16:20   | End to End Demo Facilitator (Branch → PR → Review → Merge) |
| 16:20-16:30   | Day Recap & Close |

## 1.3. Scrum Development Cycle Overview

As we explained in the _Agile Fundamentals_ Course, [Scrum](../learners/reference.md#scrum) encourages the mindset where change is the norm and enables teams to embrace and respond to change effectively in their work.
The Scrum methodology fulfils this philosophy by using Sprint Cycles. Each [Iteration](../learners/reference.md#iteration) (sprint) lasts 2-4 weeks, and gives the [Stakeholders](../learners/reference.md#stakeholder) and [Product Owner](../learners/reference.md#product-owner) a chance to update priorities for the following sprint.

![Scrum Development Cycle](./fig/scrum_development.png){alt='Scrum Development, from slides'}

## 1.4. Scrum Roles

The following slide from Agile Fundamentals – Introductions Part 1 highlights the key [Scrum Roles](../learners/reference.md#scrum-roles), but in practice we often adapt Scrum roles to reflect how research projects actually operate.

For example, in our RSE Department at the University of Manchester, we loosen the definition of [Scrum Roles](../learners/reference.md#scrum-roles) in our RSE version of [Scrum](../learners/reference.md#scrum). For example, our Grade 7 [Scrum Masters](../learners/reference.md#scrum-master) would assume a level of responsibility for delivery that would normally be held by the [Product Owner](../learners/reference.md#product-owner). Also, the [Product Owner](../learners/reference.md#product-owner) role might be done by the [Scrum Master](../learners/reference.md#scrum-master), [Developer](../learners/reference.md#developer)(s) and/or members of the academic team, depending upon the project size and level of engagement by the academics.

![Scrum Roles](./fig/scrum_roles.png){alt='Scrum Roles, from slides'}

::::::::::::::::::::::::::::::::::::: keypoints

* You will be working on a [Scrum Team](../learners/reference.md#scrum-team) of [Developers](../learners/reference.md#developer).
* All participants will fulfil the [Developer](../profiles/profiles.html#developer) role at some point.
* Participants with project management responsibilities will also take on the [Scrum Master](../profiles/profiles.html#scrum-master) role during the course.
* The [Facilitator](../profiles/profiles.html#facilitator) is a role specific to the training course and will assume the [Product Owner](../profiles/profiles.html#acting-as-product-owner) role throughout the workshop, although you will have the opportunity to temporarily act as a PO through specific challenges.

::::::::::::::::::::::::::::::::::::::::::::::::
