# GitHub Tooling for Agile

## Lesson Description
### Purpose

This training lesson provides a structured, hands-on introduction to applying Agile and Scrum practices using GitHub. Participants are expected to have completed the one-day prerequisite course "*[Agile Fundamentals](https://uomresearchit.github.io/Agile-Fundamentals-Training/)*"([see references section](#references)) before attending.

Participants work through the full project lifecycle—from repository setup and backlog creation to sprint planning, development, review, and refinement—using GitHub Issues, Projects, and pull requests to manage work collaboratively.

The focus is not on building a specific software product, but on learning how Agile teams organise, plan, and deliver work effectively using industry-standard tooling and workflows.

> [!NOTE]
> No prior knowledge of GitHub is required to attend this course. 

### 📚 Learning Objectives

For detailed learning objectives of this course, please refer to [Learning Objectives](learning_objectives.md).

### 🧠 Learning Outcomes

Use GitHub as a tool for Agile project management.

## 🧩 Course Design & Development

This course is adapted from “Agile Methods for RSE”([see references section](#references)), which was originally designed for Research Software Engineers (RSEs) at University of Manchetser.

It has been extensively reshaped by [👤 Adina Rahim](https://github.com/Adina-Rahim) to suit non-technical professionals, with a focus on transferable Scrum practices. Institution-specific and coding-based elements have been replaced with a non-technical project to support broader applicability.

The course aligns with the “[Agile Fundamentals Course](https://uomresearchit.github.io/Agile-Fundamentals-Training/)”([see references section](#references)), which serves as a recommended prerequisite.

This adaptation and development were led by [Adina Rahim](https://github.com/Adina-Rahim), with support from multiple contributors. See the [Contributors](#contributors) section for details.

### Target Audience
This 1-day course is designed for both technical and non-technical professionals involved in collaborative project delivery using Agile methods. It is suitable for learners who already use GitHub or are planning to adopt it as a project management and collaboration tool within their work environment, across a range of organisational contexts.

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

## "Agile Fundamentals Course" Subtree

This repository includes the full [Agile-Fundamentals-Training](https://github.com/UoMResearchIT/Agile-Fundamentals-Training) repository as a subtree under:

```
external/Agile-Fundamentals-Training
```

This allows us to reference content from **Agile Fundamentals**(a prerequisite for this course)([see references section](#references))  directly using relative links. The goal is to eliminate duplicate text in this course and instead point to the relevant sections in **Agile Fundamentals Course**, keeping things simple. This approach avoids going over all the details again during this course, which would take more time and risk participants missing the content unique to this course.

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

## 👨‍👩‍👧 Contributors

The following individuals contributed to this course at various stages through review and implementation support. Their input helped improve and refine the course.

- [Chandima Samarakoon Mudiyanselage](https://github.com/chandima131)
- [Andrew Gait](https://github.com/andrewgait) 
- [Ann Gledson](https://github.com/AnnAnnFryingPan)
- [Aman Goel](https://github.com/amangoel185)

## Contact

If you have any questions, contact current course maintainer [@Adina-Rahim](https://github.com/Adina-Rahim)

## License
Instructional material from this training course is made available under the
[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-nc-sa/4.0/) licence.

For more information, see [LICENSE.md](LICENSE.md).

## References

[1] *[Agile Fundamentals](https://uomresearchit.github.io/Agile-Fundamentals-Training/)*, designed and developed by [Adina Rahim](https://github.com/Adina-Rahim). RSE Department, RIT, University of Manchester.

[2] *Agile Methods for RSE*, designed and developed by [Ann Gledson](https://github.com/AnnAnnFryingPan) and [Adrian Harwood](https://github.com/aharwood2) (private course material, RSE Department, RIT, University of Manchester).

