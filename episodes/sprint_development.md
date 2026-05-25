---
title: "Sprint Development Work"
teaching: 20
exercises: 10
---


:::::::::::::::::::::::::::::::::::::: questions 

- What steps do we follow while doing our project work in a sprint?
- How do we update our tasks so the rest of the team can see our progress?
- How do we review each other's work easily without using complicated coding commands?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Learn how to manage your project work and updates completely inside the GitHub website.
- Understand how your project files grow step-by-step across multiple sprints using the exact same simple workflow.

::::::::::::::::::::::::::::::::::::::::::::::::


## Introduction
During Sprint Development time, you and your team will work on the specific tasks you selected during your planning session to fulfill your Sprint Goal. 

This page is your team's everyday step-by-step guide. Whether your team is just creating blank files in Sprint 1, or adding deep details and polishing the text in Sprints 2 and 3, you will follow these exact same steps every single time.

::::::::::::::::::::::::::::::::::::: callout
## Scrum Masters
As you can imagine, the team will be really busy during development time! Your main job right now is to keep an eye on the project board. Make sure your team members are moving their cards correctly, leaving clear update notes, and not taking on too much work at the same time.
:::::::::::::::::::::::::::::::::::::

## Step 1: Selecting and Tracking Your Tasks

Before making changes to any project files, you must claim your work on the project board so nobody else accidentally works on the same thing.

As soon as you pick an **Issue** (a task) to work on, you must assign your name to it on your team's **GitHub Project board** and mark its status as **"In Progress"**. 

::::::::::::::::::::::::::::::::::::: callout
## How many tasks can I put into "In Progress"?
In Agile and Scrum, limiting the number of tasks you are working on at the exact same time is called a **WIP (Work in Progress) Limit**. To keep your workload manageable, try to have a maximum of **two active cards** in your "In Progress" column at once. 

If you get stuck because you are waiting on a teammate, update the card's status to **"Blocked"** so you can pick up a different task. Always leave a quick comment on the card explaining *why* it is blocked, and tag your teammate by typing the `@` symbol followed by their username.
::::::::::::::::::::::::::::::::::::: 


::::::::::::::::::::::::::::::::::::: challenge 
## Challenge 1: Pick your first task
- Look at your team's GitHub Kanban board.
- Select a task card that hasn't been claimed yet, assign it to yourself, and drag it over to **In Progress**.
- Only one person should be assigned to a card so ownership is completely clear. If a task feels too big for one person, break it down into smaller, individual cards.

::::::::::::::::::::::::::::::::::::


## Step 2: Writing and Editing Files Online

Now that your task card is safely in "In Progress," it is time to write or update your project document. To keep things simple, all of our file work happens entirely inside your web browser—no downloading or unzipping required!

Depending on which Sprint your team is currently running, your files will grow iteratively, but your basic steps on GitHub remain exactly the same:

| Sprint | What You Are Doing | What "Done" Looks Like for a File |
| :--- | :--- | :--- |
| **Sprint 1** | **Structure Setup** | The file is created in the right folder, named properly with `.md` at the end, and contains the raw layout copied from the template file. |
| **Sprint 2** | **Adding Main Headers** | The file is updated to include the main section headings, key bullet points, and basic outlines. |
| **Sprint 3** | **Deep Details & Polishing** | The file is completely filled out with rich text, full descriptions, tables, and helpful links to other team files. |

### The No-Download Workflow

* **If you are creating a file for the first time (Sprint 1):**
  1. Open your repository on GitHub, click on the **`template.md`** file, and highlight and **Copy** its text.
  2. Go back to your project folder, click **Add file** $\rightarrow$ **Create new file**.

![Clicking Add File and selecting Create New File in the GitHub interface](./fig/github_create_new_file.png){alt='GitHub interface showing Add File dropdown menu'}

  3. Name your file clearly (e.g., `team-analysis.md`). **Always remember to type `.md` at the end of the filename!**
  4. Paste the template text into the big blank editor box, type your initial notes, and click the green **Commit changes...** button at the top right to save.

![Naming the file with an md extension and pasting template text into the editor](./fig/github_name_and_paste_file.png){alt='GitHub browser text editor window with a file name box and a text entry area'}

* **If you are updating a file that already exists (Sprints 2 & 3):**
  1. Click on the file you want to update inside your GitHub repository.
  2. Click the **Pencil Icon** ✏️ in the top right corner to open the online text editor.

![Locating and clicking the Pencil icon on an existing file to edit it online](./fig/github_pencil_edit_icon.png){alt='GitHub file viewer panel focusing on the top-right toolbar with the pencil edit button'}

  3. Type your new text, section headers, or data directly onto the screen.
  4. When you are done, click the green **Commit changes...** button at the top right to save your updates.

![Clicking Commit Changes to save the text updates directly back to GitHub](./fig/github_commit_changes_button.png){alt='GitHub popup modal window showing the green Commit Changes action button'}

## Keeping Your Team Updated
Every task card has a comments box where you can type notes or assumptions. You can also mention or tag teammates to ask questions by using the `@` symbol followed by their username (like `@JohnDoe`). They will receive a notification so they can jump in and reply.

::::::::::::::::::::::::::::::::::::: callout

## Relax: We know you don't have very long...
This workshop is not about producing a flawless, perfect final product. This is about learning how to use GitHub as a simple tool to track a project and communicate as a team:

- Any mistakes or typos provide great examples of things you can add to the backlog to fix later.
- Any breakdown in team organization provides a perfect talking point for your next **Sprint Retrospective** meeting.
- Continuous improvement is the main goal!

::::::::::::::::::::::::::::::::::::: 

::::::::::::::::::::::::::::::::::::: challenge 

## Challenge 2: Work on your active task
* Go to your repository on GitHub and open the file you need to work on for this sprint. 
* Use the template text to create it if it's new, or click the **Pencil Icon** to add content if it already exists.
* Save your work by clicking the green **Commit changes...** button. This acts as a permanent "Save Point" so the team can see your progress.

::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge 
## Challenge 3: Leave a progress comment
- Open your active task card on the project board and type a quick update comment or design note. 
- **Scrum Masters** — check your board! You should see cards moving and team update comments popping up on your screen in real-time.

::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: callout

## Mid-Sprint Updates to Requirements

It's not common for project goals to change in the middle of a sprint since sprints are kept short, but it can happen. For example, if a stakeholder suddenly gives you an urgent new requirement, the team should pause the current sprint, update their task lists together, and then resume their work. 

:::::::::::::::::::::::::::::::::::::

## Step 3: Peer Reviews & Completing a Task

In a professional Scrum team, a developer should never move their own work directly to "Done." To make sure everything looks good, a teammate must review your work first. 

Follow this quick feedback loop for every single task card:

<Sequence>
  <Step subtitle="Your Action" title="Ask for a Review">
    When you finish editing your files for the current sprint, drag your task card into the **Awaiting Review** column and assign a teammate to check it.
  </Step>
  <Step subtitle="Teammate's Action" title="Check the File">
    Your reviewer opens the file on GitHub and clicks the **Preview** tab to read it nicely formatted on the screen.
  </Step>
  <Step subtitle="Teammate's Action" title="Give Feedback">
    If something is missing, your reviewer leaves a helpful note in your card's comments and drags it back to **In Progress**. If it looks great, they type **"Approved!"**
  </Step>
  <Step subtitle="Team Action" title="Move to Done">
    Once a teammate approves your work, the card can finally be moved into the **Done** column. It is now officially ready for the Sprint Review demo!
  </Step>
</Sequence>

::::::::::::::::::::::::::::::::::::: challenge 
## Challenge 4: Request a review
- If you are done updating your file for this sprint, move your task card to **Awaiting Review** and assign a teammate as the reviewer.
::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge 
## Challenge 5: Review a teammate's work
- Look at the **Awaiting Review** column on your board. If a teammate has assigned you, open their Markdown file, look at it in the **Preview** tab, and leave an encouraging comment or an **"Approved!"** message on their card.
::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge 
## Challenge 6: Finish the cycle
- If your reviewer approved your work, drag your card to **Done**!
- If they requested changes, move it back to **In Progress**, fix the file using the Pencil Icon, and ask them to look at it one more time.
::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints

- The GitHub Project board is our visual control center. If a task isn't updated on the board, the team won't know it happened!
- "Committing" is just the GitHub word for "Saving." Every save creates a clear history of your progress.
- Peer reviews keep quality high and help us catch simple mistakes early before we show our work to stakeholders.
- By using this exact same workflow loop in Sprint 1, 2, and 3, the process becomes easy and natural while our project files grow.

::::::::::::::::::::::::::::::::::::::::::::::::
