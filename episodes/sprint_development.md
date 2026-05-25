---
title: "Sprint Development Work"
teaching: 20
exercises: 0
---


:::::::::::::::::::::::::::::::::::::: questions 

- What procedures to we need to follow during the sprint development work?
- How do we create new branches?
- How do we commit changes to our GitHub repo and request/perform code reviews?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Learn about some GitHub conventions that you can use.

::::::::::::::::::::::::::::::::::::::::::::::::


## Introduction
During the Sprint Development time, you will be doing the work required to complete the [Sprint Backlog](../learners/reference.md#sprint-backlog) Issues that you selected for the current Sprint, to fulfil the [Sprint Goal](../learners/reference.md#sprint-goal). Most of this current episode will guide you through the required processes. The remaining sections (after the challenges) are provided as reference materials.

::::::::::::::::::::::::::::::::::::: callout
## Scrum Masters
As you can imagine, the [Scrum Team](../learners/reference.md#scrum-team) will be really busy in the limited time for development work. Perhaps you can be in charge of reading the notes and checking that all of the challenges below are attempted. You can also contribute to development work if necessary but your main job is to ensure the Development Team are using the tools correctly and following the Scrum process.
:::::::::::::::::::::::::::::::::::::

## Selecting Issues

During the Sprint, those working in Development roles (this could also include the [Scrum Master](../learners/reference.md#scrum-master) and/or [Product Owner](../learners/reference.md#product-owner) in this course) select [Issues](../learners/reference.md#issue-github) from the [Sprint Backlog](../learners/reference.md#sprint-backlog) that they will work on. As soon as an Issue is selected to be worked on, the [Developer](../learners/reference.md#developer) must assign the [Task](../learners/reference.md#task) to themselves in the [GitHub Project](../learners/reference.md#github-project) and also mark its Status as "In Progress". 

::::::::::::::::::::::::::::::::::::: callout
## How many tasks can I put into "In Progress"?
In the world of [Scrum](../learners/reference.md#scrum), limiting the number of tasks owned by one member of the technical team that are in the "In Progress" column is called a WIP (Work in Progress) Limit. It is usual for this to be set at two per [Developer](../learners/reference.md#developer) and will help to keep your workload manageable. If a [Task](../learners/reference.md#task) is blocked because the owner is waiting on something, then it's Status should be updated to "Blocked", as it is not being worked on actively. This then frees up a Developer to work on another [Issue](../learners/reference.md#issue-github) instead. It is also useful to comment on the Issue stating why it is blocked and link any other Issues to it by typing the number of Issue preceded by the `#` symbol.
::::::::::::::::::::::::::::::::::::: 


::::::::::::::::::::::::::::::::::::: challenge 
## Challenge 1: Select a task to work on

- Each participant working in the [Developer](../learners/reference.md#developer) role, select a [Task](../learners/reference.md#task) from the [Sprint Backlog](../learners/reference.md#sprint-backlog), assign it to yourself and mark its status as "In Progress".
- Only one developer ought to be assigned to each [Issue](../learners/reference.md#issue-github) so ownership of the Issue is clear. If an issue is large enough that it requires more than one developer to complete, it should be broken down into smaller issues or tasks, with each developer taking responsibility for an individual task.
- As you update the status, check the "Current Sprint" view in your team's [GitHub Project](../learners/reference.md#github-project). What happens to the location of the Issue on the [Kanban](../learners/reference.md#kanban) board, as its status is updated? You can also update an Issue's status by dragging it between columns on the Kanban board.

::::::::::::::::::::::::::::::::::::


## Issue Status Updates
Each [Issue](../learners/reference.md#issue-github) in the project has a comments field, where any progress updates, assumptions and any other notes relevant to the  [Task](../learners/reference.md#task) can be recorded. The first comment is the Issue Description and can contain Task lists and other meta data. Comments can also be used to link to other Issues in the Project (or related repos), for example if they are blocking progress. To link to other Issues, type a `#` symbol and select from the drop-down list. They can be used to mention/tag other GitHub users in your team (they will receive a notification) and to notify them of anything important or to ask a question. They can add another comment to reply. To tag people, use the `@` symbol and select the user from the drop-down list.

::::::::::::::::::::::::::::::::::::: callout

## Relax: We know you don't have very long...
This exercise is not about producing perfect product and we don't expect to see a flawless product at the end of the sprint (or even the whole workshop). 

Remember, this is about learning how to use GitHub as a tool for Agile project management rather than the final product:

- Any bugs will provide great examples of Issues that can be added to the [Product Backlog](../learners/reference.md#product-backlog) later!
- Any breakdown in organisation will provide great examples of things to be raised in the [Sprint Retrospective](../learners/reference.md#sprint-retrospective-meeting) later.
- Continuous improvement is a key part of [Scrum](../learners/reference.md#scrum) and you're only just starting out!

::::::::::::::::::::::::::::::::::::: 

## Working with Branches and Issues

It is now time to pick a GitHub [Issue](../learners/reference.md#issue-github) and create a branch to link the two together. The repository template you are using during this course includes some pre-defined conventions that are enforced by GitHub workflows, and you will need to follow them in order to proceed successfully.
Branches should be named in lower case with hyphens used as spaces between words and a link to a relevant Issue if applicable e.g. _6-my-feature_ would link to Issue 6. Issues can be created from the branch directly by choosing the option from the sidebar on the Issue page on GitHub. The development of features or bug fixes should be done on branches that stem from the "development" branch. You can automatically meet the naming convention and associate the brnach with the Issue by selecting an Issue and choosing the "Create a Branch" hyperlink in the "Development" section of the right-hand side bar (see image below). This will create a remote branch which you can pull onto your local machine by checking it out.

![Create a branch from within an issue.](./fig/create_branch.png){alt='Create a branch from within an issue.'}

**💡 Tip for Beginers**

If you are a beginner to GitHub and are not familiar with Git, that is okay. You can work directly on GitHub by switching to your created branch and making changes there. Since your work mainly involves uploading and editing Markdown files by writing recipes, this approach is sufficient and has already been demonstrated in the [GitHub Setup Chapter](../episodes/github_setup.md) under the section ([How to upload files directly on GitHub without using Git? (beginners)](../episodes/github_setup.md#how-to-upload-files-directly-on-github-without-using-git-beginners)). See image below how you can switch to your branch:

![Switching to your personally created branch](./fig/switch_branch.png){alt='Switching to your personally created branch'}


::::::::::::::::::::::::::::::::::::: challenge 

## Challenge 2: Create a new branch from your teams Repo.
* If you are working on a task, create a new feature branch from within the issue you have been assigned. In GitHub, use the **“Create a branch”** option on the issue page (see fig above) to create the branch from the **development** branch.
- **For people familiar with Git and GtiHub:** Pull the new remote branch to your local repo (if you created it via GitHub on the remote first). Begin the development work and don't forget to commit regularly to your new feature branch
* **For Beginners:** You switch branches directly on GitHub and then upload your Markdown files to your branch. You can also edit them directly on GitHub without needing to work locally after you upload them for the first time. Begin the development work and don’t forget to commit regularly to your feature branch by making changes directly on GitHub (for example, by editing the file directly on GitHub—see image below for how to edit files directly on GitHub).

![How to edit file directly on the GitHub once uploaded (Select File)](./fig/select_file_want_to_edit.png){alt='Switching to your personally created branch (Select File)'}
![How to edit file directly on the GitHub once uploaded (Edit File)](./fig/edit_file_on_github.png){alt='Switching to your personally created branch (Edit File)'}

::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge 
## Challenge 3: Keep your Issue updated using the comments.
- As you are working on your Task, use the comments field within the [Issue](../learners/reference.md#issue-github) to update on progress, record any assumptions and/or make any other notes relevant to the Task.
- **Scrum Masters** -- keeping scanning over the [Kanban](../learners/reference.md#kanban) board and monitor progress updates when reported by developers so you have a holistic view of how the project is progressing and what is blocking progress. If your development team are following the process, you shouldn't have to hassle them for updates!

(We know you don't have long, but have a go at adding at least one comment!)
::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: callout

## Mid-Sprint Updates to Requirements

It's not common for requirements to need updating mid-sprint as sprint duration should be adapted to match the rate of change of [Stakeholder](../learners/reference.md#stakeholder) needs, but it can happen. For example if there was an urgent update to tackle a security breach or risk. If this does occur, the current active sprint should be stopped and the [Scrum Team](../learners/reference.md#scrum-team) need to follow the [Backlog Refinement](../learners/reference.md#backlog-refinement) process, before starting a new sprint. 

(If an urgent change in requirements is announced, see [Backlog Refinement Episode: Mid-Sprint Changes](../episodes/backlog_refinement.md#handling-mid-sprint-requirement-changes))

:::::::::::::::::::::::::::::::::::::

### Completing an Issue
Once a [Developer](../learners/reference.md#developer) has finished work on an [Issue](../learners/reference.md#issue-github), if it involves a code change, a pull request (PR) must be raised and linked to it. A review of the PR must be performed by another member of your team, before its status can be updated to "Done". All Issue types, when completed, should be updated to "Awaiting Review" for this period and a reviewer must be assigned to check the work.

#### Pull Requests (PRs) and Reviews
For software development [Issues](../learners/reference.md#issue-github), a PR on GitHub must be raised. This is a request to merge the feature back into the development branch. Any conflicts must be resolved first by pulling the remote development branch into the feature branch locally. Branch protection rules are set up in the code repository templates, to protect named branches `main`, `master`, `dev` and `development` from merges without prior review and approval and the resolution of all outstanding conversations on the PR.

#### Who is responsible for merging the PRs?
The [Developer](../learners/reference.md#developer) who raised the PR is responsible for merging that branch into the development branch once conflicts have been resolved on the feature branch and the appropriate approvals have been received. They should assign ownership of the PR to themselves on its creation. It should also be added to the appropriate sprint on the project.

#### Who is responsible for reviewing PRs?
Any member of the [Development Team](../learners/reference.md#development-team) can review a PR request, except for the [Developer](../learners/reference.md#developer) who raised it. Reviews should be requested by the raiser of the PR when it is created. If changes are requested, the Developer should click the "Reqeuest Re-Review" button next to the reviewer's name in the right-hand side bar after making changes to notify the reviewer that they are required to check the PR again.


::::::::::::::::::::::::::::::::::::: challenge 
## Challenge 4: Raise a Review Request
- If you have finished working on an Issue, update its status to "Awaiting Review".
- If you are working on a coding type Issue, create a PR, assign yourself as owner, and assign another member of your team as the reviewer.
- As a team, try to share the PR reviewing between as many members as possible.
::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: callout

## I didn't follow the naming convention and now the checks are failing!

If you made the mistake of creating a repo that violates the naming convention, thankfully this is an easy fix. If you head to the repository settings, you can simply change the name of the repo to something that matches the convention. GitHub will maintain permanent redirects to any URLs referencing the old name so nothing will break.

If you created and pushed a branch which doesn't follow the branch naming convention, then maybe try to create the branch from the GitHub issue page (as instructed in Challenge 2 above) using the link in the sidebar next time, as this will name the branch as per the convention and link it to the issue automatically. The way to fix this is to branch from your current feature branch with a new branch that follows the naming convention. You will then need to push this and raise a new PR from that branch. Close the old PR and delete the old branch both locally and from the remote. It is as if it never happened! Let's hope no-one checked that wonky branch out in the meantime!

:::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge 
## Challenge 5: Perform a Review
- If you have been assigned to review a PR, check the work carried out according to the [handbook process](../learners/handbook.md#pull-request-reviews) and choose to Approve, Request Changes or Comment on the PR. 
- For non-coding tasks with no PR, the work can be reviewed and commented on in the comments section of the [Issue](../learners/reference.md#issue-github).
- If you are reviewing a PR request, use the GitHub PR page to add comments, suggest improvements and approve the PR if appropriate.
::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge 
## Challenge 6: Post Review
- If your Reviewer has approved your work, you can finally mark the project Issue's status as "Done".
- If it is a coding type  [Task](../learners/reference.md#task), in the GitHub code repos PR page, merge the PR in to the "development" branch and delete the feature branch. You can automatically configure your repository to delete "head branches" when a PR is merged to save a button click!
- If changes have been requested on a PR, move the [Issue](../learners/reference.md#issue-github) back to "In Progress".
- Go back to you branch and work through the changes. Don't forget to reply to conversations on the PR page on GitHub and mark conversations as "resolved" when you have addressed the issue.
- Remember to re-request a review from your reviewer in GitHub to ensure they are notified you have completed changes.
::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints

- We follow a set of conventions for the setting up of GitHub Code Repos and Projects.
- Templates exist for Code Repos and [GitHub Projects](../learners/reference.md#github-project) that have much of the set-up already done, such as branch protection rules.
- We follow the "GitFlow" paradigm for creating feature branches and merging back to the `development` and `main` branches.
- We also follow conventions for the naming of feature branches and release versions.
- Each completed [Task](../learners/reference.md#task) must be reviewed and accepted by another team member, before it can have its status updated to "Done"
- GitHub provides lots of tools to allow status updates and reviews of [Issues](../learners/reference.md#issue-github) and PRs to be well-documented and transparent -- so use them continuously!

::::::::::::::::::::::::::::::::::::::::::::::::
