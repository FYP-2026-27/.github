# FYP 2026/27 · Computer Science, University of Dodoma

We are a final year project team building **CodeT**, a platform for setting, sitting and marking programming tests in Java and PHP.

## What CodeT does

A test-only grader gives zero to an answer that does not compile, even when the only mistake is a missing semicolon. A lecturer reading the same answer would take off a little for the slip and credit the rest. CodeT marks the way the lecturer does:

- **Line-by-line marking through repair.** The grading engine repairs minor slips (a misspelt name, a missing semicolon, a missing import), runs the repaired code against the tests, and deducts a small mark set by the lecturer for each repair. The student sees each repaired line and what it cost.
- **A code metrics report.** Loops, conditionals, methods and recursion are counted from the syntax tree, so a lecturer can see whether the student used the technique the question was teaching.
- **A built-in coding environment.** Students write, run and test in the browser. Nothing is installed.
- **Test controls.** A timer owned by the server, autosave and recovery, a paste block, a locked question, a desktop application that locks the computer, and an optional webcam check that never sends an image off the student's computer.

Student code runs only in a sandbox on the server, and hidden tests never leave it.

The project is in development: some of these parts are built and some are in progress.

## Repositories

| Repository | What it is for | Visibility |
|---|---|---|
| [`codet`](https://github.com/FYP-2026-27/codet) | The product. One repository for everything that ships: the web application (React), the API server and grading engine (Spring Boot, PostgreSQL), the code runner (Piston), the desktop application (Tauri), the mobile application (Kotlin Multiplatform), infrastructure and project documents. | Private |
| [`learning_to_build_the_project`](https://github.com/FYP-2026-27/learning_to_build_the_project) | The lesson code for our team learning roadmap. Fifteen sessions that follow one submission through the system, each with a short guide and small code to run, so every member can explain every part. | Private |
| [`.github`](https://github.com/FYP-2026-27/.github) | This page. | Public |

## Where to start

- **New to the team?** Start with session 1 in `learning_to_build_the_project`, then set up `codet` using its `AGENTS.md`.
- **Changing CodeT?** Branch from the working branch as `yourname/what-you-are-doing`, open a pull request, and get a review from the owner of every area you touched. API changes start in the OpenAPI contract.

## How we work

- Conventional Commits with a module scope, for example `feat(grading): …`.
- Nothing is committed straight to a main branch.
- Secrets never go in a repository.
