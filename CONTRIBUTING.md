# Contribution guidelines

Additions, corrections and reports of dead links are welcome. The quickest way to propose a course is the [course suggestion form](https://github.com/nashid/awesome-ai4se-courses/issues/new?template=add-course.yml). A pull request is also welcome if you prefer to edit the files yourself.

## Inclusion criteria

A university course is listed when it meets all of the following:

- It is taught by a university for credit, at undergraduate or graduate level.
- A substantial part of it teaches the use of AI, large language models or coding agents for a software engineering task, or teaches the engineering of AI-based software systems. A single lecture on AI tools inside an otherwise unrelated course is not enough.
- A public page names the course and describes its content, such as a syllabus, a schedule or a catalog entry.

An online course is listed when it comes from a university, a recognized training provider or a known instructor, focuses on software engineering with AI, and has a public page. Courses whose materials are openly available are preferred. Paid courses are accepted, but a list of many similar paid courses is not the goal, so a new one should add a topic or an approach the list does not yet cover.

Instructors are welcome to submit their own courses.

## Editing the files

The README is generated. Do not edit it by hand.

1. Add or change the record in `data/university-courses.json` or `data/online-courses.json`.
2. Run `python3 scripts/build_readme.py`. It needs Python 3.9 or later and no packages.
3. Commit both the data file and `README.md` in the same pull request.

A university record has these fields:

| Field | Content |
| --- | --- |
| `institution` | Full name of the university, without department or campus details unless the campus is a separate institution |
| `country` | Country of the institution |
| `region` | One of North America, Europe, Asia, Oceania, Africa, Multinational |
| `code` | Course code as the page gives it, or `null` |
| `title` | Course title as the page gives it, without the code |
| `url` | The public page the entry rests on, preferably the syllabus or course website |
| `instructors` | Names as the page gives them; an empty list if the page names nobody |
| `level` | `undergraduate`, `graduate`, `undergraduate and graduate`, or `null` |
| `year` | Year of the most recent offering the page shows, or `null` |
| `announced` | `true` if the page announces the course but no offering has finished yet |

An online record has `group`, `title`, `provider` and `url`.

Records follow what the course page states. A field the page does not state stays `null` rather than being inferred.

## Checks

Every pull request runs the README check and [awesome-lint](https://github.com/sindresorhus/awesome-lint). Links are checked weekly, and a dead link opens an issue.
