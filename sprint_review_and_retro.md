---
title: "Sprint Review and Retrospective"
teaching: 20
exercises: 0
---


:::::::::::::::::::::::::::::::::::::: questions 

- How do we conduct Sprint Review meetings?
- How do we conduct Sprint Retrospective meetings?
- What do these meetings achieve?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Use Sprint Review meetings to demonstrate the Sprint [Increment](../learners/reference.md#increment) to the Stakeholders
- Have experience of and understand the task of [Backlog Refinement](../learners/reference.md#backlog-refinement).
- Demonstrate how positive and negative retrospective feedback can be used to improve the Scrum process.

::::::::::::::::::::::::::::::::::::::::::::::::



## Introduction
In this episode, you will learn how to prepare for and conduct a [Sprint Review Meeting](../learners/reference.md#sprint-review), and then how to conduct a [Sprint Retrospective Meeting](../learners/reference.md#sprint-retrospective) meeting, in order to improve the process for future Sprints.


## Sprint Review Meetings
As stated in the [handbook](../learners/handbook.md#sprint-review) under the "_Sprint Review_" section, at the end of every sprint the [Scrum Master](../learners/reference.md#scrum-master) and [Development Team](../learners/reference.md#development-team) will attend a [Sprint Review Meeting](../learners/reference.md#sprint-review-meeting) with the [Product Owner](../learners/reference.md#product-owner) (P.O.). The P.O. may wish to also bring [Stakeholders](../learners/reference.md#stakeholder) with them (e.g. members of their research team). This meeting is an opportunity for the [Development Team](../learners/reference.md#development-team) to demonstrate software, discuss developer output and deliverables and gather feedback from the Product Owner and Stakeholders. If a demonstration is presented, a release of the software should be prepared in accordance with the release process defined in [the section on Release Management and Tagging in the handbook](../learners/handbook.md#release-management-and-tagging). Alternatively, the development branch can be demonstrated instead, and a tag must be added to the commit used to conduct the demonstration so there is traceability. It is essential to track what versions of the software have been shown to the Product Owners as part of our terms of engagement. For this training course, you may wish to demo your software to a course [Facilitator](../profiles/profiles.html#facilitator)!

![The Sprint Review meeting](./fig/sprint_review_meeting.png){alt='Sprint Review Meeting visualisation from slides'}


### Preparing the "Product [Increment](../learners/reference.md#increment)" for the Sprint Review

#### Creating a Labelled Software Release
If you have a code-base that contains sufficient functionality to perform a demonstration for Stakeholders, at the [Sprint Review Meeting](../learners/reference.md#sprint-review), then you can produce a software release. There is a process for creating a software release using Git and GitHub as [detailed in the handbook](./handbook.md#release-management-and-tagging) under the "_Release Management and Tagging_" section and summarised below.

#### Version and Build Numbering
Version and build numbering conventions may be dictated by the software being developed. However, if no existing convention exists, it is recommended to use a 3-digit (major.minor.fix) [version number](https://semver.org/) (for labelling releases of the software) and a single integer build number (representing builds of the software, released or otherwise). Pre-production releases should use a major digit of 0. Build numbers must always increase from one build to the next. The first production release of a piece of software should always be 1.0.0. Release candidates may be suffixed appropriately, e.g. v1.0.0-rc. 

#### Release Management and Tagging 
When producing a release, the "draft release" feature of GitHub should be used to ensure releases are correctly recorded. Once the PR merging the "develop" branch into the "main" branch is merged, the merge commit can be tagged appropriately e.g. Demo_v0.2.0_build9, UAT_v1.0.2_build20, Prod_v1.0.2_build24 via the release drafting process with the release referencing the new tag, and release notes automatically generated. 

::::::::::::::::::::::::::::::::::::: challenge 
## Challenge 1: Prepare for the Sprint Review

- As a team, decide upon whether the code-base provides sufficient functionality to produce a demonstration for Stakeholders.
- If you are producing a demo, create a software release following the instructions above.
 The outcome of this should be an identifiable release, with auto-generated release notes and an associated tag appropriately formatted. See [this example](https://github.com/UoMResearchIT/DisasterPlan/releases/tag/Prod_v1.0.0.3).
- If not, prepare any other work that is demonstrable to Stakeholders. For example, C4 diagrams, other design work and/or and decisions taken with the process followed that helped you decide.

::::::::::::::::::::::::::::::::::::


### Conducting the "Sprint Review" Meeting

The key question at this meeting is whether the latest Product [Increment](../learners/reference.md#increment) meets the current requirements? It also gives the P.O. a chance to capture any feedback so they can use it to enhance the [Product Backlog](../learners/reference.md#product-backlog-backlog) and keep the requirements up-to-date. (We will do more work on [Backlog Refinement](../learners/reference.md#backlog-refinement) in the next episode.)


::::::::::::::::::::::::::::::::::::: challenge 
## Challenge 2: Conduct a "Sprint Review" meeting

- Demonstrate the Product [Increment](../learners/reference.md#increment) to the Stakeholders (course [Facilitator](../profiles/profiles.html#facilitator)) and ask for feedback.
- If an application is being demonstrated, add any bugs found as items in the [Product Backlog](../learners/reference.md#product-backlog-backlog).
- In early sprints, a 'demo' might be more of a presentation of decisions made or designs, rather than working applications.

::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: callout
Relax: Don't forget, your team only had limited time to do the Sprint work. You are learning about the process rather than how to write an amazing application for pet show event planners.
::::::::::::::::::::::::::::::::::::: 

## "Sprint Retrospective" Meeting
[Sprint Retrospective](../learners/reference.md#sprint-retrospective) meetings (described in [the handbook](../learners/handbook.md#sprint-retrospective) under the "_Sprint Retrospective_" section) are the last meeting of each sprint cycle. They are often chaired by the [Scrum Master](../learners/reference.md#scrum-master), but can also be organised by the [Development Team](../learners/reference.md#development-team). They should provide a safe space for the [Development Team](../learners/reference.md#development-team) to reflect on the most recent sprint by considering:
- What went well?
- What didn't go well?
- What could be improved?

To encourage open and honest feedback, a degree of **anonymity** is recommended. If physical post-it notes have not been provided by the organisers, you may use [Microsoft Whiteboard](https://www.microsoft.com/en-gb/microsoft-365/microsoft-whiteboard/digital-whiteboard-app) for this purpose.

### Instructions for the Scrum Master:
1. Log in to [Microsoft Whiteboard](https://whiteboard.cloud.microsoft/) using your **university account**
2. Create a new whiteboard by selecting the **"Quick Retrospective"** template
3. Share the whiteboard link with the team
4. Enable anonymity:
 - Click on **Settings** in the top-right corner, then select **Authors**
 - Toggle off **"Show note authors"** to enable anonymity

> **Note:** It should be an assessment of the process and NOT of individuals. The output should be agreed recommendations to improve ways of working and could even result in related Tasks being added to the next Sprint.

![The Sprint Retrospective meeting](./fig/sprint_retro_meeting.png){alt='Sprint Retrospective Meeting visualisation from slides'}


### Sprint Velocity and Insights
During [Sprint Retrospective](../learners/reference.md#sprint-retrospective-meeting) or stand-up / check-in meetings, the [Scrum Master](../learners/reference.md#scrum-master) may wish to discuss various quantitative Scrum metrics. [GitHub Projects](../learners/reference.md#github-project) provides an "insights" page accessed via the project which can be used to create custom charts to quantify burn-up and sprint velocity. This can be useful to provide an indication to the [Development Team](../learners/reference.md#development-team) how much work they are able to complete in a given sprint and whether their estimation process is valid.

### Smaller Projects
On smaller projects, these meetings can be relatively short and placed just prior to the [Sprint Planning](../learners/reference.md#sprint-planning) meetings. These are often done via "project check-ins" with individuals too.

::::::::::::::::::::::::::::::::::::: challenge 
## Challenge 3: Conduct a Sprint Retrospective
- As a team, get together and devise a list of what went well and what didn't go well.
- Scrum Masters: make sure everyone is involved and gets a say and use metrics where appropriate.
- Convert this into a list of actions to be done in the next sprint.
- If you want to, possibly add improvement processes as [Issues](../learners/reference.md#issue-github) to the Backlog.
::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: keypoints 

- [Sprint Review Meetings](../learners/reference.md#sprint-review) give the [Scrum Team](../learners/reference.md#scrum-team) the chance to demonstrate the latest [Product Increment](../learners/reference.md#increment).
- They are useful for checking the product is meeting the current requirements and to assist with refining the Backlog.
- [Sprint Retrospective](../learners/reference.md#sprint-retrospective) meetings are a safe space for [Developers](../learners/reference.md#developer) to provide feedback on ways of working and improve the process.

::::::::::::::::::::::::::::::::::::::::::::::::
