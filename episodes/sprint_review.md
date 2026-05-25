---
title: "Sprint Review"
teaching: 5
exercises: 10
---


:::::::::::::::::::::::::::::::::::::: questions 

- How do we conduct Sprint Review meetings?
- What do these meeting achieve?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Use Sprint Review meetings to demonstrate the Sprint [Increment](../learners/reference.md#increment) to the Stakeholders
- Have experience of and understand the task of [Backlog Refinement](../learners/reference.md#backlog-refinement).

::::::::::::::::::::::::::::::::::::::::::::::::



## Introduction
In this episode, you will prepare for and conduct a [Sprint Review Meeting](../learners/reference.md#sprint-review). This is a recap from the [Agile Fundamentals Course](https://fluffy-carnival-z2my5yg.pages.github.io/), where you learned that a typical sprint review includes:

1. Demonstration of completed work
2. Feedback collection
3. Alignment with the product vision
4. Celebration of achievements
5. Identification of improvements


## Sprint Review Meeting
At the end of every sprint the [Scrum Master](../learners/reference.md#scrum-master) and [Development Team](../learners/reference.md#development-team) will attend a [Sprint Review Meeting](../learners/reference.md#sprint-review-meeting) with the [Product Owner](../learners/reference.md#product-owner) (P.O.). The P.O. may wish to also bring [Stakeholders](../learners/reference.md#stakeholder) with them (e.g. members of their research team). This meeting is an opportunity for the [Development Team](../learners/reference.md#development-team) to demonstrate work, discuss developer output and deliverables and gather feedback from the Product Owner and Stakeholders. If a demonstration is presented, a release of the product should be prepared. Alternatively, the development branch can be demonstrated instead, and a tag must be added to the commit used to conduct the demonstration so there is traceability. It is essential to track what versions of the product have been shown to the Product Owners. For this training course, you may wish to demo your product to a course [Facilitator](../profiles/profiles.html#facilitator)!

![The Sprint Review meeting](./fig/sprint_review_meeting.png){alt='Sprint Review Meeting visualisation from slides'}


::::::::::::::::::::::::::::::::::::: callout

### Recap: Rlease Planning

In the Agile Fundamentals course under [Release Plan section](../external/Agile-Fundamentals-Training/episodes/requirements.md#3-plan-release), you learned how to plan a release and worked toward delivering your first release, also known as a Minimum Viable Product (MVP). In this course, we will not repeat the same release-planning process. Instead, we will focus on learning how to use GitHub features to create and manage releases.

::::::::::::::::::::::::::::::::::::::::::::::::

### Preparing the "Product [Increment](../learners/reference.md#increment)" for the Sprint Review on GitHub

#### Creating a Labelled Release
If you have a code-base that contains sufficient functionality to perform a demonstration for Stakeholders, at the [Sprint Review Meeting](../learners/reference.md#sprint-review), then you can produce a software release. There is a process for creating a software release using Git and GitHub as [detailed in the handbook](./handbook.md#release-management-and-tagging) under the "_Release Management and Tagging_" section and summarised below.

#### Version and Build Numbering
Version and build numbering conventions may be dictated by the software being developed. However, if no existing convention exists, it is recommended to use a 3-digit (major.minor.fix) [version number](https://semver.org/) (for labelling releases of the software) and a single integer build number (representing builds of the software, released or otherwise). Pre-production releases should use a major digit of 0. Build numbers must always increase from one build to the next. The first production release of a piece of software should always be 1.0.0. Release candidates may be suffixed appropriately, e.g. v1.0.0-rc. 

#### Release Management and Tagging 
When producing a release, the "draft release" feature of GitHub should be used to ensure releases are correctly recorded. Once the PR merging the "develop" branch into the "main" branch is merged, the merge commit can be tagged appropriately e.g. Demo_v0.2.0_build9, UAT_v1.0.2_build20, Prod_v1.0.2_build24 via the release drafting process with the release referencing the new tag, and release notes automatically generated.


::::::::::::::::::::::::::::::::::::: callout

## Reminder from the Agile Fundamentals Course:
Only work that has met the [“Definition of Done”](../learners/reference.md#definition-of-done) can be included in the sprint review.

:::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge 
## Challenge 1: Prepare for the Sprint Review

- Decide which stories/tasks meet the [“Definition of Done”](../learners/reference.md#definition-of-done).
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
- Remember from the [Sprint Review Challenge in the Agile Fundamentals Course](../external/Agile-Fundamentals-Training/episodes/sprint_review.md#feedback-collection): If an application is being demonstrated, add any bugs found as items in the [Product Backlog](../learners/reference.md#product-backlog-backlog). 
- In early sprints, a 'demo' might be more of a presentation of decisions made or designs, rather than working applications.

::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: callout
Relax: Don't forget, your team only had limited time to do the Sprint work. You are learning about the process rather than how to write an amazing application for pet show event planners.
::::::::::::::::::::::::::::::::::::: 


::::::::::::::::::::::::::::::::::::: keypoints 

- [Sprint Review Meetings](../learners/reference.md#sprint-review) give the [Scrum Team](../learners/reference.md#scrum-team) the chance to demonstrate the latest [Product Increment](../learners/reference.md#increment).
- They are useful for checking the product is meeting the current requirements and to assist with refining the Backlog.

::::::::::::::::::::::::::::::::::::::::::::::::
