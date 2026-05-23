---
title: "Setting Up Your GitHub Repo and Project"
teaching: 10
exercises: 0
---

## Outline

- For this activity to be more about the development process and not the product, the participants (hopefully) do not have to worry about learning a new or unfamiliar language or framework throughout the course as this would detract from achieving the learning outcomes.
- Hence, we will use [a template repository](https://github.com/UoMResearchIT/Agile-Methods-Training-Template-Repository) that will help us understand the agile process.
- There is also a [GitHub Projects template](https://github.com/orgs/UoMResearchIT/projects/270/views/1) that we will use, the link to which is also provided below when you need to set up your project board for this training.

::::::::::::::::::::::::::::::::::::: callout

If any screenshots are difficult to read in dark mode, you can switch the course notes to light mode using the sun/moon icon in the top-right corner (next to "Learner View").

::::::::::::::::::::::::::::::::::::::::::::::::

## Template Repo

There is a repository template that has been specifically created for this course, based on the RSE Department at the University of Manchester’s official repository template. It has been prepared by the course authors and includes some pre-populated epics and user stories that you will use throughout the course.

_This template will be shared with each group during the course by their facilitator._

:::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::: instructor

**INSTRUCTOR NOTE: Creating a Repository from the Template**

New repositories should be created from this [template](https://github.com/UoMResearchIT/Agile-Methods-Training-Template-Repository).

Please read the README file in the template repository before creating the repository for your group. It explains how to correctly generate a new repository from the template, including ensuring that all pre-populated issues created by the course authors are copied into your new repository.

When naming the repository, please use capitalised words separated by dashes. For example:
`Agile-Training-External-YEAR-Group-A` is an appropriate naming format.

::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::


## Template GitHub Project

New projects should be created from the [training project template](https://github.com/orgs/UoMResearchIT/projects/270/views/1) provided by the course authors. Please ensure the project name follows this format: "__[EXTERNAL] Agile Training `<year>` Group A__" (make sure that __`<year>`__ is replaced with the current year).

## Have a Go

In the challenge below, you will use the repository and project templates to get your micro-project set up.

::::::::::::::::::::::::::::::::::::: challenge

## Challenge 1

__Scrum Masters__:

While completing this challenge, you should __screen share__ and talk your Development Team through each step. Point out where to find key elements in the GitHub interface and explain what you're doing as you go. This will help ensure your team understands the process and can follow it in future.

- Access your template repo in GitHub
  - Open the repo that has been provided to you by the facilitator.

- Create your GitHub Project
  - Open the [training project template](https://github.com/orgs/UoMResearchIT/projects/270/views/1)
  - Click on the green 'Use this template' button
  - Name your project, using our project naming guidelines ([see Template GitHub Project section](#template-github-project))
  - Click the green 'Use template' button

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: callout

You will want to ensure that you have configured and enabled the "Auto-Add to Project" workflow to ensure that Issues added to the repositories feeding the project are added automatically to the Backlog.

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

While completing this challenge, you should talk your Development Team through each step (__screen share__ if you are online). Point out where to find key elements in the GitHub interface and explain what you're doing as you go. This will help ensure your team understands the process and can follow it in future.

- Link the repo to the Project
  - Open the Template Repo
  - Go to the 'Projects' tab
  - Click on 'Link Project'
  - Find the new project by typing its name into the edit box and and then select it.

- Add your developers to the Project
  - Facilitators should already have added them to the linked repo
  - In the project, go to Settings (in the `...` menu), choose "Manage access" on the left and then Invite collaborators by searching via username in the search box
  - Reference: [Managing access to GitHub Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/managing-your-project/managing-access-to-your-projects)


**Developers:**

* Set up your working environment for the course.

* _If you are comfortable with Git and IDEs:_

  * Clone your team’s new repository to your local machine.
  * Open the repository in your preferred IDE.
  * Follow the instructions in the README if the project uses a command-line workflow.

* _If you are new to Git or development tools:_

  * You can download the repository as a **ZIP file** directly from GitHub. (see how to [download section](#how-to-download-a-repository-from-github-without-using-git-beginners) below)
  * Unzip it and open the folder in your file explorer.
  * Most of the work in this course involves editing **Markdown (.md) files**, which can be edited using simple text editors (no IDE required).

* To submit changes:

  * You can upload edited files directly back to GitHub using the **“Add files”** option in the browser (no Git commands required). (see how to [upload section](#how-to-upload-files-directly-on-github-without-using-git-beginners) below)

* Finally, enable notifications (“Watch” the repository) so you receive updates during the training.


__Everyone__:

- Open the new GitHub Project (you may need to accept an invite first, which may have come via email or )
  - Open up your team's new GitHub Project.
  - This is currently empty, but your team will soon be populating it with [Stories](../learners/reference.md#user-story), [Epics](../learners/reference.md#epic) and [Tasks](../learners/reference.md#task), during the upcoming exercises.
  - It is recommended to have the project open throughout the day as a developer and keep [Issues](../learners/reference.md#issue-github) up-to-date with regular comments.

::::::::::::::::::::::::::::::::::::::::::::::::

### How to download a repository from GitHub without using Git (beginners)

![How to download a repository without cloning](./fig/download_repo.png){alt='Downloading a GitHub repository as a ZIP file'}

### How to upload files directly on GitHub without using Git? (beginners)

1. Open your team’s GitHub repository in your web browser.

2. Navigate to the folder where you want to upload your updated file(s).

3. Select **Add file** near the top-right of the file list.

4. Choose **Upload files** from the dropdown menu.

5. Drag and drop your edited file(s) into the upload area, or select them manually from your computer.

6. Wait for GitHub to finish processing the uploaded files.

7. Scroll to the bottom of the page and add a short description of your changes in the **Commit changes** box.

8. Select **Commit changes** to upload the files to the repository.



![How to upload files directly on GitHub without using Git](./fig/upload_files.png){alt='Uploading files directly on GitHub without using Git'}

::::::::::::::::::::::::::::::::::::: callout

If you have any problems, remember that you can ask your team mates or the facilitators at any time. Don't struggle alone!

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints

- There is a [repository template](https://github.com/UoMResearchIT/Agile-Methods-Training-Template-Repository) which should be used as the basis of all GitHub Repositories during this course.
- There is a [project template](https://github.com/orgs/UoMResearchIT/projects/270/views/1) which should be used as the basis of all GitHub Projects.
- Some additional setup is required to new repos and projects, specifically the importing of rulesets and the addition of workflows respectively.
- Your newly created project can be linked to your repos via their "Projects" tab.

::::::::::::::::::::::::::::::::::::::::::::::::
