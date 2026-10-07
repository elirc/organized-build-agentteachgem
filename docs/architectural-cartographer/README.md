# Architectural Cartographer Suite

> **Before you start (2026-10-06):** This repository is a snapshot of the baseline import of [elirc/3buildagentteachgem](https://github.com/elirc/3buildagentteachgem), taken before that repository's 19-story backlog shipped (PRs #1-#22). The `docs/` suites were written
> against this tree, but a few exercises describe schema fields or functions
> that do not exist. Checked against this snapshot:
>
> - `Enrollment.absences` (`user-story-build-path/01-stories.md`, Story 5)
>   does not exist. Absences are counted from the `Attendance` table, as the
>   dashboard does at `src/app/page.tsx:49`.
> - `InterventionPlan.advisorId` (Story 7) does not exist. The plan has
>   `createdById` (`prisma/schema.prisma:207`); the *student* has `advisorId`
>   (`:64`).
> - `completePlanAction` is not in `src/app/actions.ts`, as `docs/architecture.md`
>   Lab 3 says. It is an inline server action in
>   `src/app/interventions/page.tsx:15`.
> - Story 3 asks whether `NoteVisibility` is a Prisma enum. The schema has no
>   enums at all; every status is a `String`.
> - `tsconfig.json:32-33` maps `@/ui` to `src/packages/ui`, which does not
>   exist.
>
> When this suite and `prisma/schema.prisma` disagree, the schema wins.

Welcome to the Architectural Cartographer Suite for the Agentic Education Operations platform. This suite is designed to be your primary technical onboarding manual, written from the perspective of a senior engineer mentoring a developer they genuinely want to see succeed. 

## Purpose
The goal is not to list facts. The goal is to teach you *how this system thinks*. We will progressively drill down from high-level mental models into folder structures, data flows, routing mechanics, type contracts, and advanced feature architectures. 

## How to Use This Suite
This suite is designed to be read sequentially, mapping to your growing familiarity with the codebase. Do not skip around until you have completed the linear progression.

### Recommended Reading Order
1. **`00-reading-map.md`**: Start here. This provides the 10,000-foot view of the architecture and the exact sequence of the top 10 files you should read in the repository.
2. **`01-junior-engineer.md`**: Focuses on orientation, local setup, essential vocabulary, and foundational anatomies of frontend components and backend actions.
3. **`02-mid-level-engineer.md`**: Explores complex topics including state management, API contracts, full-stack data traces, and non-obvious architectural patterns.
4. **`03-senior-engineer.md`**: Focuses on ownership. Includes architectural critiques, security and performance audits, bug injection exercises, and refactor planning.
5. **`04-reference-suite.md`**: A permanent, consolidated reference document covering debugging playbooks, change management, and code review checklists.

## Socratic Checkpoints
Throughout `01`, `02`, and `03`, you will encounter "Socratic Checkpoints". These are not quizzes; they are active learning validation tools. 
When you reach a checkpoint:
1. Stop reading the guide.
2. Open the codebase and attempt to answer the questions out loud or on a whiteboard.
3. Immediately review the "How to self-grade" rubric provided directly below the questions to assess your understanding. 

Treat these checkpoints with rigor. They are the difference between passive reading and active comprehension.
