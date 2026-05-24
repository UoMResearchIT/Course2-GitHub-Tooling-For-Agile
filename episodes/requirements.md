---
title: "Requirements Gathering"
teaching: 10
exercises: 0
---


:::::::::::::::::::::::::::::::::::::: questions 

- How do we capture requirements?
- How do we prioritise requirements?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Get hands-on experience of breaking down an RSE Request document into requirements.
- Learn how to state requirements as Stories and Tasks and add these to a [GitHub Project](../learners/reference.md#github-project).
- Know how to prioritise a list of requirements using [GitHub Project](../learners/reference.md#github-project) labels and fields.
- Learn about how we use [Epics](../learners/reference.md#epic) to represent larger bodies of work.

::::::::::::::::::::::::::::::::::::::::::::::::


## Introduction

As covered in the [Agile Fundamentals course](https://fluffy-carnival-z2my5yg.pages.github.io/) in the [Product Discovery chapter](../../external/Agile-Fundamentals-Training/episodes/requirements.md), 

> “In Agile, projects don’t start with long requirement documents. Instead, they begin with a Product Vision. The Product Vision explains the purpose of the product, the value it should deliver, and the people it is intended to serve.”

Building on that knowledge from basic Agile, in our research environments where Agile is not yet an established practice in research teams and academia, requests from our customers/academics may arrive in various forms. For example, in our RSE department at the University of Manchester, the initial scope of a project, along with high-level stakeholder needs, is captured in an RSE Request Document completed at the beginning of the demand process. This document is used by us to communicate a likely scope for the project to researchers and includes the initial costing for the service. After a project kicks off, this scoping document forms the basis of the initial population of the backlog with more granular [Issues](../learners/reference.md#issue-github). 

**You may follow different strategies for gathering requirements from your customers depending on your department’s existing workflows and organisational context.**

For this course, we have created a request document that mimics the less formally structured requirements often seen in research environments where Agile practices are not yet well established. Rather than providing a formal Agile Product Vision, customers may instead supply requirements in a simple document format. During this course, you will use this document to extract and interpret the customer requirements.

Also, as we learned in the [Agile Fundamentals course](https://fluffy-carnival-z2my5yg.pages.github.io/), the [Product Owner](../learners/reference.md#product-owner) (P.O.) represents the needs of stakeholders and is responsible for defining and owning end-user requirements. The P.O. then breaks these requirements down into a set of high-level, prioritised [User Stories](../learners/reference.md#user-story) and [Tasks](../learners/reference.md#task), which we will see in this chapter how to enter as new items in the [GitHub Project](../learners/reference.md#github-project).

These items (known as [Issues](../learners/reference.md#issue-github) in GitHub terminology) can also be linked to larger bodies of work called [Epics](../learners/reference.md#epic), which may span multiple repositories. The [GitHub Project template](https://github.com/orgs/UoMResearchIT/projects/33) that you will be using during this course provides custom fields for assigning [Issues](../learners/reference.md#issue-github) to [Epics](../learners/reference.md#epic).

As part of [Sprint Planning](../learners/sprint_planning.md), the [Development Team](../learners/reference.md#development-team) will use the [Issues](../learners/reference.md#issue-github) developed by the [Product Owner](../learners/reference.md#product-owner) to generate more granular tasks for them to complete during a Sprint.

## Types of Requirements

### Functional Requirements
[Functional Requirements](../learners/reference.md#functional-requirements) are based on the functionality that the user wants to see, in order for the product to fulfil their specific needs. 

### Non-Functional Requirements
[Non-Functional Requirements](../learners/reference.md#non-functional-requirements) are based on expectations of the system, rather than specific tasks that the user wants to perform. They related to things like usability, scalability and performance. They are usually defined by the developers, rather than by the user.

The following table shows the main differences between the two types of requirements:
![Functional vs Non-Functional Requirements](./fig/Requirements_func_nonfunc.png){alt='Table of functional vs non-functional requirements.'}
[Figure source: www.altexsoft.com/blog/functional-and-non-functional-requirements-specification-and-types/](https://www.altexsoft.com/blog/functional-and-non-functional-requirements-specification-and-types/)

## Requirements Prioritisation using MuSCoW
A list of requirements (both [Functional](../learners/reference.md#functional-requirements) and [Non-Functional](../learners/reference.md#non-functional-requirements)) can be ellicited from the stakeholder needs by the [Product Owner](../learners/reference.md#product-owner) (the [Scrum Master](../learners/reference.md#scrum-master) and [Development Team](../learners/reference.md#development-team) in today's set-up). These can 
each be assigned one of the following categories: 

- **Mu**st have
- **S**hould have
- **Co**uld have
- **W**on't have

When the time comes to translate these into GitHub [Issues](../learners/reference.md#issue-github), the template project you have been given provides a custom field for categorising the Issues by MuSCoW.

::::::::::::::::::::::::::::::::::::: challenge 

## Challenge 1: Can you do it?


1. **Identify Requirements:**

   * Your facilitator will act in the **P.O.** role.
   * They will have drawn up a list of requirements. You need to separate them into:

     * [Functional Requirements](../learners/reference.md#functional-requirements)
     * [Non-Functional Requirements](../learners/reference.md#non-functional-requirements)
   * Use the [RSE Request Document](../learners/rse_request_doc.md#rse-request-document-for-micro-project) as a guide.
   * You can do this on a shared whiteboard online or a sheet of paper in-person.

2. **Assign Priorities:**

   * Assign MuSCoW categories to each requirement based on your interpretation of stakeholder needs.
   * Present the MuSCoW priorities to the Facilitator acting as stakeholder.

3. **Further Instructions:**

   * **Scrum Masters:** Ensure that all members of the team are involved.

:::::::::::::::::::::::: solution 

## Output
A document or whiteboard with identified high-level requirements:

```output
 E.g. functional requirement: 
 'Each recipe should be stored in the correct cuisine folder, with the file named using underscores instead of spaces.' 
 [Should Have]
 
 E.g. [Non-Functional Requirement](../learners/reference.md#non-functional-requirements): 
 'All recipes should follow a consistent format with sections for Ingredients, Method, and Serving Suggestions.' [Must Have]
```

::::::::::::::::::::::::
:::::::::::::::::::::::::::::::::::::

## Breaking Requirements Down into User Stories and Tasks
![Epics, Stories and Tasks](./fig/epics_stories_tasks.png){alt='Epics, stories and Tasks hierarchy.'}

Figure source: [https://www.atlassian.com/agile/project-management/epics-stories-themes](https://www.atlassian.com/agile/project-management/epics-stories-themes)

Next we can begin to consider how these high-level requirements can be translated into [Issues](../learners/reference.md#issue-github) residing in our [GitHub Project](../learners/reference.md#github-project). In [Scrum](../learners/reference.md#scrum), [Functional Requirements](../learners/reference.md#functional-requirements) are expressed as [User Stories](../learners/reference.md#user-story), requirements written from the perspective of an end-user.

#### A User Story Template and Some Examples
What defines a user story is how it is expressed. It uses a sentence template:

_"As a [persona], I [want to], [so that]."_

- As a postgrad, I want to collaborate with fellow students on the system to run analyses on the data.
- As a researcher, I want to calibrate our model by uploading existing data sets as text files. 
- As a manager, I want to be able to view my colleagues progress graphically, so I can better report our success and failures.

 Where possible, [Functional Requirements](../learners/reference.md#functional-requirements) must be written as user stories and recorded in the [Issue](../learners/reference.md#issue-github) tracker of the relevant repository. These should be marked as a user story using the label provided in the [department repo template](https://github.com/UoMResearchIT/RSE-Repository-Template). As well as user stories, all tasks (things that need to be done that cannot be expressed as a user story) must be recorded on [Backlog](../learners/reference.md#product-backlog-backlog) on the GitHub [Issue](../learners/reference.md#issue-github) tracker associated with the project. Issues must have clear titles and enough detail in their descriptions to make it clear what the [Definition of Done](../learners/reference.md#definition-of-done) looks like.

[Non-Functional Requirements](../learners/reference.md#non-functional-requirements) can be simply stated without any particular syntax.  
 
## Epics
Epics are large bodies of work that take multiple sprints to complete (e.g. the application needs to have a low memory footprint, or it needs to run fast). They could be considered "meta-issues" but should not be represented as [Issues](../learners/reference.md#issue-github) at all as they can span multiple repositories. (See the [Issue Hierarchies](../learners/handbook.md#issue-hierarchies) section of the handbook for more details on Managing Epics.) The departmental [GitHub project template](https://github.com/orgs/UoMResearchIT/projects/33) provides custom fields for assigning [Issues](../learners/reference.md#issue-github) to [Epics](../learners/reference.md#epic).

## Adding Stories, Tasks and Epics to our GitHub Project
The new [GitHub Project](../learners/reference.md#github-project) that you created during the [Set-Up](../episodes/github_setup.md) does not yet contain any [Issues](../learners/reference.md#issue-github). The next step is to add the high-level [User Stories](../learners/reference.md#user-story) and [Tasks](../learners/reference.md#task) that the [Product Owner](../learners/reference.md#product-owner) has created, to the [Product Backlog](../learners/reference.md#product-backlog-backlog). In practice, they are added as [Issues](../learners/reference.md#issue-github) to the new [GitHub Project](../learners/reference.md#github-project). These can also be assigned to larger [Epics](../learners/reference.md#epic) if required using the custom field.

::::::::::::::::::::::::::::::::::::: callout

An [Issue](../learners/reference.md#issue-github) in GitHub Projects is a generic term for [User Stories](../learners/reference.md#user-story) and [Tasks](../learners/reference.md#task) in the [Product Backlog](../learners/reference.md#product-backlog-backlog). In other words, a [Tasks](../learners/reference.md#task) and a [User Story](../learners/reference.md#user-story) are types of [Issues](../learners/reference.md#issue-github).

:::::::::::::::::::::::::::::::::::::

![The Product Backlog](./fig/product_backlog.png){alt='Product Backlog visualisation from slides'}

To add a new Issue, go to your [GitHub Project](../learners/reference.md#github-project), find the [Product Backlog](../learners/reference.md#product-backlog-backlog) view and then click on the '+' symbol next to "Add Item" text and click on "Create a New Issue". If adding an Issue directly in the project view like this you will see that it is created as a "draft" or note to begin with. You must convert these drafts into Issues as soon as possible. In the side panel displayed when the Issue is clicked you can select "Convert to Issue" to assign the Issue to a repository and enabled all the options. It may be necessary to create an [Issue-Only Repository](../learners/handbook.md#issue-only-repositories) to hold issues that wouldn't make sense living alongside code. You can aggregate Issues from multiple repositories in the same project and even ducplicate the auto-add workflow to automatically add issues from multiple repositories.

### Examples of User Stories for the Micro Project
Below is an example of some [User Stories](../learners/reference.md#user-story) that have been generated from the request document. These are written in the User Story style and map directly onto one of the stakeholder needs in the request document. They may all be considered to be part of an [Epic](../learners/reference.md#epic) called "Project Setup & Content Standards".

| Req. # (from request doc) | Task Detail         |
| ------------- | ----------------------------------------------------------|
| 1             | As a contributor, I want a standard Markdown recipe template, so that all recipes are consistent and easy to edit and publish |
| 1             | As a project editor, I want a defined folder and filename structure, so that recipes are easy to organise and locate by cuisine. |
| 1             | As a community contributor, I want clear submission guidelines, so that I know how to format and submit my recipe correctly. |


It is important to write clear titles and descriptions for all [Issues](../learners/reference.md#issue-github) being added. If you need to add an Issue quickly, you can begin with just a title, but other details should be added as early as possible. For example, a good description that makes it clear what the Issue is about and what its [Definition of Done](../learners/reference.md#definition-of-done) is.

::::::::::::::::::::::::::::::::::::: challenge

## Challenge 2: 

1. The facilitator, acting as **P.O.**, has interpreted the requirements from the previous challenge as user stories and put them into the repository that has been provided for you.  You need to add them to your [GitHub Project](../learners/reference.md#github-project) for the Collaborative Multicultural Recipe Book project.

2. **Add Stories and Tasks to GitHub Project:**

   -  Open your [GitHub Project](../learners/reference.md#github-project) for the **Collaborative Multicultural Recipe Book**.
   -  Use the **“ + Add Item”** button to add **Stories** and **Tasks** to the [Product Backlog](../learners/reference.md#product-backlog-backlog).
   -  As in this instance, the **P.O.** has already created some issues, you can add these directly to your project

       -  After clicking on the **+**, select **Add item from repository**
       -  This will open a window giving you the pre-populated user stories which you can now add
       -  You are free to edit any of these issues if your conversation with the **P.O.** leads to a change in requirements
   -  These **Stories** and **Tasks** include:

       -  Clear **titles**
       -  **Descriptions** with sufficient detail
       -  A clear **[Definition of Done](../learners/reference.md#definition-of-done)** for each story/task

3. **Assign MuSCoW Priorities:**

   - Each **[Issue](../learners/reference.md#issue-github)** has a **MuSCoW field**: "Must have", "Should have", "Could have", "Won’t have".
   - Assign the appropriate **MuSCoW value** to each Issue.
   - Feel free to ask the Stakeholders (represented by the Facilitators) their thoughts about the level of priority for each Issue if you are unsure.

4. **Adding or Updating Requirements:**

   - You can add new requirements if they come up during discussion with the Stakeholders (represented by the Facilitators), in addition to re-evaluating and MuSCoWing the existing ones.
  
**Further Instructions:**

- **Scrum Masters:** Ensure that all members of the team are involved.
     
::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: callout

It may be necessary to create an [Issue-Only Repository](../learners/handbook.md#issue-only-repositories) and aggregate [Issues](../learners/reference.md#issue-github) onto a single project backlog from multiple repositories to ensure the full scope of the project is visible. The [GitHub Project](../learners/reference.md#github-project) must be created at the organisation level from the department template (see [Setup](../episodes/setup.md)) and linked to all relevant repositories. Auto-add workflows for each member repository can be configured by duplicating the default workflow provided in the project template.

::::::::::::::::::::::::::::::::::::: 

## Further Prioritisation and Categorisation of Issues
It is up to the [Scrum Team](../learners/reference.md#scrum-team) how items in the [Product Backlog](../learners/reference.md#product-backlog-backlog) are prioritised and what system is used, and the [Product Owner](../learners/reference.md#product-owner) has the final say. Each [Issue](../learners/reference.md#issue-github) could be assigned a "priority", which shows its level of urgency and which can be a number, or text categories. The template project already has a "Priority" field with "High", "Medium" and "Low" values included. To further categorise Issues, descriptors could also be added as new labels, to the "Labels" field. 

- __To add further labels to the labels field__: 
Visit the repository connected to your [GitHub Project](../learners/reference.md#github-project), and select either "Pull Requests" or "Issues". In the top right-hand corner, select "Labels" to see a list of all existing labels, and then select "New Label". Note that labels live in a repository and are not syncrhonised across repositories in a project.

- __To view a list of all available fields__: 
Click on the "+" symbol at the right-hand end of the column headers, (in the "Product Backlog" view). This will show a drop-down menu of all "Visible fields" and "Hidden fields" and these can be toggled to change visibility. 

- __To add a new field__: 
The option to add a new field ("+ New Field") is also included in the drop-down menu of available fields, described above.

- __To edit or delete fields__: 
Click on the ellipse ("...") symbol next to the field's title, in the column header.

### How can we add Epics into our GitHub Project?
An [Epic](../learners/reference.md#epic) field already exists in the template project, but each [Scrum Team](../learners/reference.md#scrum-team) must replace the placeholder values with the relevant titles and descriptions for that project. When editing the Epic field's options in the [GitHub Project](../learners/reference.md#github-project) settings, each individual option should be given a short title but the description of the option can be used to express the Epic (using a user story sentence structure if necessary) or simply to add detail to what the Epic is about e.g. Title: "Implement UI"; Description: "As a user, I would like to interact with a graphic user interface, so non-technical people can use the software"

::::::::::::::::::::::::::::::::::::: challenge

## Challenge 3: 
- Try adding more labels to the "Labels" field to group [Issues](../learners/reference.md#issue-github). For example, your team could add labels like: "Italian Cuisine", "Recipe Formatting", or "Translation", using the above instructions. 
- Have a go at editing the "Epic" field and replacing the placeholder values by naming the Epics appropriately for your project.
- Mark each new Issue with the relevant options in the "Label" and "Priority" fields. (Feel free to ask the Stakeholders (represented by the course Facilitators) their thoughts about the level of priority for each Issue.)
- If any Issues belong to [Epics](../learners/reference.md#epic), have a go at assigning that Epic to the Issue.

::::::::::::::::::::::::::::::::::::::::::::::::

Our [Product Backlog](../learners/reference.md#product-backlog-backlog) is now up to date with the latest set of requirements from the users broken down into "User Stories" and "Tasks" (and represented as [Issues](../learners/reference.md#issue-github) in GitHub). The first sprint is almost ready to begin, but first we need a [Sprint Planning](../learners/reference.md#sprint-planning) Meeting, to select a subset of these Issues to go into the [Sprint Backlog](../learners/reference.md#sprint-backlog), the set of items that will be worked on during this sprint. 

::::::::::::::::::::::::::::::::::::: keypoints 

- The RSE Request document forms the basis for gathering [Functional](../learners/reference.md#functional-requirements) and [Non-Functional](../learners/reference.md#non-functional-requirements) requirements.
- We can use the MuSCoW strategy to help Stakeholders to prioritise the list of requirements.
- Requirements are broken down into [User Stories](../learners/reference.md#user-story) and [Tasks](../learners/reference.md#task) which are added to the [GitHub Project](../learners/reference.md#github-project) as [Issues](../learners/reference.md#issue-github).
- The new Issues added to the [Product Backlog](../learners/reference.md#product-backlog-backlog) must to be prioritised, led by the [Product Owner](../learners/reference.md#product-owner).
- Issues can be categorised further by using a variety of fields, for example the "Labels" field.
- [Epics](../learners/reference.md#epic) are larger bodies of work, spanning multiple sprints (possibly multiple projects). A custom "Epic" field exists to allow Issues to be assigned to an owning Epic.

::::::::::::::::::::::::::::::::::::::::::::::::
