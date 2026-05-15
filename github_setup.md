---
title: "Setting Up Your GitHub Repo and Project"
teaching: 10
exercises: 0
---

## Outline

- For this activity to be more about the development process and not the product, the participants (hopefully) do not have to worry about learning a new or unfamiliar language or framework throughout the course as this would detract from achieving the learning outcomes.
- Hence, we will use the [departmental GitHub Repo Template](https://github.com/UoMResearchIT/RSE-Repository-Template) that will help us understand the agile process.
- There is also a [departmental GitHub Projects template](https://github.com/orgs/UoMResearchIT/projects/33) that already exists for the UoM RSE department, the link to which is also provided below.

::::::::::::::::::::::::::::::::::::: callout

If any screenshots are difficult to read in the dark mode, you can switch the course notes to light mode using the sun/moon icon in the top-right corner (next to "Learner View").

::::::::::::::::::::::::::::::::::::::::::::::::

## Template Repo

There is a departmental repo template that you will use for all the tasks during this course. It is also the template you should use as part of your day-to-day job:

- [RSE Repository Template](https://github.com/UoMResearchIT/RSE-Repository-Template)

New repositories should be created from the above template and named with capitalised words and dashes between words e.g. My-New-Repo as per the conventions established in the [Agile Methods for RSEs Handbook](../learners/handbook.md#departmental-repo-and-project-templates). Something like "Agile-Training-YEAR-Group-A" would be a suitable name.

::::::::::::::::::::::::::::::::::::: callout

Note that when setting the repository on GitHub, you need to select the template from the dropdown. Leave `Include all branches` unchecked. You will note that a `main` branch is not created. This is fine as this can be created when you first create a release as you will discover in a later lesson.

There are also associated rulesets to be imported to ensure GitFlow is enforced for all repository users. Be sure to follow the instructions in the README to turn this feature on.

::::::::::::::::::::::::::::::::::::::::::::::::

![GitHub repo creation screen](./fig/create_repo.png){alt='Screenshot of repo creation screen'}

## Template GitHub Project

New projects should be created from the [departmental project template](https://github.com/orgs/UoMResearchIT/projects/33) and named starting with the RTP reference followed by a capitalised name e.g. RTP-123 My Cool Project as per the conventions established in the [Agile Methods for RSEs Handbook](../learners/handbook.md#departmental-repo-and-project-templates). For the training course, we do not have an RTP reference so you can use a name such as "__[INTERNAL] Agile Training `<year>` Group A__" (make sure that __`<year>`__ is replaced with the current year).

## Have a Go

In the challenge below, you will use the repository and project templates to get your micro-project set up.

::::::::::::::::::::::::::::::::::::: challenge

## Challenge 1

__Scrum Masters__:

While completing this challenge, you should __screen share__ and talk your Development Team through each step. Point out where to find key elements in the GitHub interface and explain what you're doing as you go. This will help ensure your team understands the process and can follow it in future.

- Create your template repo in GitHub
  - Open the Template repo
  - Click on the green 'Use this template' button then 'Create a new repository'
  - Name your repo, using our repo naming guidelines (see above)
  - Leave the repo as Private
  - Ensure GitFlow is enforced for all repository users (see 'callout' above) by following the instructions in the README

- Create your GitHub Project
  - Open the [departmental project template](https://github.com/orgs/UoMResearchIT/projects/33)
  - Click on the green 'Use this template' button
  - Name your project, using our project naming guidelines (see above)
  - Click the green 'Use template' button

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: callout

Be sure to follow the handbook closely when setting up a new project from the template. You will want to ensure that you have configured and enabled the "Auto-Add to Project" workflow to ensure that Issues added to the repositories feeding the project are added automatically to the Backlog.

::::::::::::::::::::::::::::::::::::::::::::::::

### Example GitHub Project

Your team's new project won't contain any [Issues](../learners/reference.md#issue-github) yet, but here is an example of
one that is well populated. The top screenshot is the Backlog view and the bottom
one is a [Kanban](../learners/reference.md#kanban) view.

![Example GitHub Project: Backlog and Kanban views](./fig/example_github_project.png){alt='Example GitHub Project, from slides'}

In the challenge below, you can link your new GitHub Project and template repo, and get your
local repositories set up.

::::::::::::::::::::::::::::::::::::: challenge

## Challenge 2

__Scrum Masters__:

While completing this challenge, you should __screen share__ and talk your Development Team through each step. Point out where to find key elements in the GitHub interface and explain what you're doing as you go. This will help ensure your team understands the process and can follow it in future.

- Link the repo to the Project
  - Open the Template Repo
  - Go to the 'Projects' tab
  - Click on 'Link Project'
  - Find the new project by typing its name into the edit box and and then select it.

__Developers__:

- Set up your local environment
  - Clone your team's new repository to your local machine
  - Open your new local repo in the IDE (or follow README instructions if command line based)

__Everyone__:

- Open the new GitHub Project
  - Open up your team's new GitHub Project.
  - This is currently empty, but your team will soon be populating it with [Stories](../learners/reference.md#user-story), [Epics](../learners/reference.md#epic) and [Tasks](../learners/reference.md#task), during the upcoming exercises.
  - It is recommended to have the project open throughout the day as a developer and keep [Issues](../learners/reference.md#issue-github) up-to-date with regular comments.

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: callout

If you have any problems, remember that you can ask your team mates or the organisers at any time. Don't struggle alone!

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints

- There is a [departmental repository template](https://github.com/UoMResearchIT/RSE-Repository-Template) which should be used as the basis of all GitHub Repositories.
- There is a [departmental project template](https://github.com/orgs/UoMResearchIT/projects/33) which should be used as the basis of all GitHub Projects.
- Some additional setup is required to new repos and projects, specifically the importing of rulesets and the addition of workflows respectively.
- Your newly created project can be linked to your repos via their "Projects" tab.

::::::::::::::::::::::::::::::::::::::::::::::::
