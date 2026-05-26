---
title: "Sprint Retrospective"
teaching: 4
exercises: 6
---


:::::::::::::::::::::::::::::::::::::: questions 

- How do we conduct Sprint Retrospective meetings?
- What does this meeting achieve for the team and the Scrum process?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Demonstrate how positive and negative retrospective feedback can be used to improve the Scrum process.
- Learn how to review previous action items and create actionable plans for continuous improvement.

::::::::::::::::::::::::::::::::::::::::::::::::



## Introduction

A recap from the [Agile Fundamentals](https://fluffy-carnival-z2my5yg.pages.github.io/) course, where you learned in the [Sprint Retrospective](../external/Agile-Fundamentals-Training/episodes/sprint_retro.md) chapter that:

- Sprint retrospectives are regular meetings that take place at the end of every sprint.

- Their purpose is to help the team reflect, learn, and continuously improve.

They are often chaired by the [Scrum Master](../learners/reference.md#scrum-master), but can also be organised by the [Development Team](../learners/reference.md#development-team). They should provide a safe space for the [Development Team](../learners/reference.md#development-team) to reflect on the most recent sprint by considering:

- What went well?

- What didn't go well?

- What changes can we make? (Actions)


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

![Insights](./fig/insights.png){alt='Insights'}

::::::::::::::::::::::::::::::::::::::::::::: instructor

If the person acting as Scrum Master is not proficient in GitHub and does not know where sprint velocity metrics are located, please show them.

You can visit the ‘Insights’ section in the repo as shown below:

![Insights](./fig/insights.png){alt='Insights'}

**How This Information is Helpful (The "Why")**

To make this practical for participants, explain how a Scrum Master, Product Owner, or Developer would use this data:

- **Sprint Retrospectives:** The team can look at this dashboard during a retrospective. For example, if the team feels a sprint was "bloated," they might look here and realize they took on 11 active issues but only closed 9.

- **Identifying Bottlenecks:** Look at the "Open Pull Requests" metric. If this number is high while "Merged" is low, it means code is getting stuck in code review. The team needs to stop taking on new work and help review open PRs.

- **Tracking Team Velocity:** By filtering the period to match a Sprint, the team can see if their commit frequency and PR merges are consistent, or if everyone is rushing to merge code on the very last day of the sprint.

- **Workload Distribution:** The "Top Committers" chart helps ensure work is balanced. If one person has 100 commits and everyone else has 2, the project has a high "bus factor" (siloed knowledge), and tasks need to be shared more evenly.

:::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::: callout

### Smaller Projects
In research environments and smaller projects, these meetings can be relatively short and can be scheduled just prior to the [Sprint Planning](../learners/reference.md#sprint-planning) meetings. They can also be conducted as individual project check-ins depending on your teams ways of working.

:::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge 
## Challenge 1: Conduct a Sprint Retrospective (6 minutes)
- As a team, get together and devise a list of what went well and what didn't go well.
- **Scrum Masters:** make sure everyone is involved and gets a say and use metrics where appropriate.
- Convert this into a list of actions to be done in the next sprint.
- If you want to, possibly add improvement processes as [Issues](../learners/reference.md#issue-github) to the Backlog.
- **Facilitator:** Show the team the “Insights” page and explain how it is helpful to them at least once during the course (or at least in one sprint).
::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: keypoints 

- [Sprint Retrospective](../learners/reference.md#sprint-retrospective) meetings are a safe space for [Developers](../learners/reference.md#developer) to provide feedback on ways of working and improve the process.
- Reviewing past action items ensures continuity, accountability, and progress before planning the next sprint.
- Effective retrospectives rely on facilitation, collaboration, prioritisation, and psychological safety to encourage honest reflection.

::::::::::::::::::::::::::::::::::::::::::::::::
