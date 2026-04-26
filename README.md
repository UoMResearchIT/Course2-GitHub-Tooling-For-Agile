# Agile Methods for RSEs
This lesson is a template lesson that uses [The Carpentries Workbench][workbench].

## Lesson Description
### Purpose
This training lesson is a hackathon for one or more groups of RSEs to put Agile and Scrum methods into practice with hands-on exercises. These exercises involve working collaboratively in development teams, each with a Scrum Master, to create and improve the front-end of a pet show event planning web application. The emphasis is not on the software produced but the process which is followed and how participants work together. 

### 📚 Learning Objectives

For detailed learning objectives of this course, please refer to [Learning Objectives](learning_objectives.md).

### 🧠 Learning Outcomes

1.	Understand the agile workflow and its constituent steps and inputs and outputs.
2.	Know the divisions of responsibility and ownership of the elements of the process.
3.	Work confidently with Git and GitHub as part of the Agile process in a consistent manner.
4.	Gain familiarity and confidence in agile activities and the key components of iterations.

### Target Audience
A typical learner for this course is a Research Software Engineer (RSEs), or anyone similar, who develops software for academic research projects. The course is for both software developers (e.g. RSEs) and software Project Managers (e.g. RSE Leaders).
For each 2-day course event, the participants divide into one or more teams, each consisting of a project manager and 1-4 software developers. Developer and PM roles can be swapped over after day 1.

## Contributing Information
We welcome all contributions to improve the lesson! Maintainers will do their best to help you if you have any
questions, concerns, or experience any difficulties along the way.

We'd like to ask you to familiarise yourself with our [Contribution Guide](CONTRIBUTING.md) and have a look at
the [more detailed guidelines][lesson-example] on proper formatting, instructions on compiling and rendering the lesson locally, and 
making any changes and adding new content or episodes.

Please see the current list of [issues][issues] for ideas for contributing to this
repository. For making your contribution, we use the GitHub flow, which is
nicely explained in the chapter [Contributing to a Project](http://git-scm.com/book/en/v2/GitHub-Contributing-to-a-Project) in Pro Git
by Scott Chacon.
Look for tags ![good_first_issue](https://img.shields.io/badge/-good%20first%20issue-blueviolet.svg) or
![help_wanted](https://img.shields.io/badge/-help%20wanted-green.svg). 
This indicates that the maintainers will welcome pull requests fixing such issues.

## Agile-Fundamentals-Training Subtree

This repository includes the full **[Agile-Fundamentals-Training](https://github.com/UoMResearchIT/Agile-Fundamentals-Training)** repository as a subtree under:

```
external/Agile-Fundamentals-Training
```

This allows us to reference content from **Agile-Fundamentals-Training** (a prerequisite for this course) directly using relative links. The goal is to eliminate duplicate text in this course and instead point to the relevant sections in **Agile-Fundamentals-Training**, keeping things simple. This approach avoids going over all the details again during this course, which would take more time and risk participants missing the content unique to this course.

### Updating the Subtree

If the original **Agile-Fundamentals-Training** repository receives updates, you can pull the latest changes into this repository with the following commands:

``` bash
# Fetch the latest commits from the remote
git fetch Agile-Fundamentals-Training

# Pull updates from the main branch into the subtree
git subtree pull --prefix=external/Agile-Fundamentals-Training Agile-Fundamentals-Training main --squash
```

- `--prefix` : folder where the subtree is located in this repo
- `Agile-Fundamentals-Training` : remote name pointing to the original repo
- `main` : branch of the source repo
- `--squash` : optional; compresses the subtree changes into a single commit

The subtree is included for documentation purposes, so contributors do not need to clone the external repo separately. All files under `external/Agile-Fundamentals-Training` can be referenced with relative paths in Markdown.

## 🧩 Course Design & Development

This course is adapted from “Agile Methods for RSE”([see ref](#references)), which was originally designed for Research Software Engineers (RSEs) within a specific institutional context.

It has been reshaped by [👤 Adina Rahim](https://github.com/Adina-Rahim) to suit non-technical professionals, with a focus on transferable Scrum practices. Institution-specific and coding-based elements have been replaced with a non-technical project to support broader applicability.

The course aligns with the “Agile Fundamentals Course”([see ref](#references)), which serves as a recommended prerequisite.

This adaptation and development were led by [Adina Rahim](https://github.com/Adina-Rahim), with support from multiple contributors. See the [Contributors](#contributors) section for details.

## 👨‍👩‍👧 Contributors

The following individuals contributed to this course:

- [Chandima Samarakoon Mudiyanselage](https://github.com/chandima131)
- [Andrew Gait](https://github.com/andrewgait) 
- [Ann Gledson](https://github.com/AnnAnnFryingPan)
- Aman Goel
- Sarah Jaffa

## Maintainers

Maintainer of this lesson is:

1. [Adina Rahim](https://github.com/Adina-Rahim)

## Contact

If you have any questions, contact current course maintainer [@Adina-Rahim](https://github.com/Adina-Rahim)

## License
Instructional material from this lesson is made available under the
[Creative Commons Attribution][cc-by-human] ([CC BY 4.0][cc-by-legal]) licence. Except where
otherwise noted, example programs and software included as part of this lesson are made available
under the [MIT licence][mit-license]. For more information, see [LICENSE.md](LICENSE.md).

[workbench]: https://carpentries.github.io/sandpaper-docs/

## References
[1] "Agile Methods for RSEs" designed and developed by _Ann Gledson_ and _Adrian Harwood_ (private course material, RSE Department, RIT, University of Manchester)

[2] "Agile Fundamentals" designed and developed by _Adina Rahim_ 
