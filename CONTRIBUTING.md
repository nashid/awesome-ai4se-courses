# Contribution guidelines

Additions, corrections and reports of dead links are welcome. A course can be proposed through the [course suggestion form](https://github.com/nashid/awesome-ai4se-courses/issues/new?template=add-course.yml) or through a pull request that edits `README.md`.

## Inclusion criteria

A university course is listed when it meets all of the following:

- It is taught by a university for credit, at undergraduate or graduate level.
- A substantial part of it teaches the use of AI, large language models or coding agents for a software engineering task, or teaches the engineering of AI-based software systems. A single lecture on AI tools inside an otherwise unrelated course is not enough.
- A public page names the course and describes its content, such as a syllabus, a schedule or a catalog entry.

An online course is listed when it comes from a university, a recognized training provider or a known instructor, focuses on software engineering with AI, and has a public page. Courses whose materials are openly available are preferred. Paid courses are accepted, but a list of many similar paid courses is not the goal, so a new one should add a topic or an approach the list does not yet cover.

Instructors are welcome to submit their own courses.

## Entry format

Edit `README.md` directly. A university entry goes in alphabetical order of institution under its country, and an online entry goes at the end of its group. Each university entry gives the course title as the link text, then the institution and course code, the instructors, and the level with the year of the most recent offering:

```
- [Neural Code Generation](https://cmu-codegen.github.io/f2025/) - Carnegie Mellon University, LTI 11891. Daniel Fried. Graduate, 2025.
```

Leave out any part the course page does not state rather than inferring it. A course whose page announces it before any offering has finished ends with `first offering announced`, or `first offering announced for 2027` when the page gives the year. An online entry gives the provider only:

```
- [Machine Learning in Production](https://www.deeplearning.ai/courses/machine-learning-in-production) - DeepLearning.AI.
```

The link should point to the syllabus or course website where one exists, and to a catalog entry otherwise. Names follow the course page, without titles such as Dr. or Prof.

## Checks

Every pull request runs [awesome-lint](https://github.com/sindresorhus/awesome-lint). Links are checked weekly, and a dead link opens an issue.
