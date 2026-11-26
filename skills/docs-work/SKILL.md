---
name: docs-work
description: Runs a task-folder workflow - create docs/work/<YYYY-MM-DD>-<slug>/ with plan.md, walkthrough.md and result.md, stop for owner approval on big tasks, pass the folder to subagents, and close with a handoff for the next task. Use at the start of any task that changes code, content, assets, docs or config in a project that keeps a docs/work/ folder or whose CLAUDE.md asks for plan/walkthrough/result, when resuming a task folder, when finishing a task, or when the user asks to write a plan, result or handoff ("buat folder kerja", "tulis plan", "tulis result", "tulis handoff").
---

# docs-work

A procedure for planned, reviewable work. The project's own rules come first; this skill supplies the steps and defaults.

## 0. Read the project's rules

Look, in this order, for the project's version of this workflow and follow it where it differs from the steps below:
- `CLAUDE.md` / `AGENTS.md`;
- `docs/rules.md` or a similar conventions doc (search for "walkthrough" or "docs/work");
- `docs/work/_template/`.

Write the documents in the project's documentation language. If the project has no such language set, use the language the user writes in.

Skip the folder for questions, reading or explaining code, running tests or audits, and trivial fixes (typo, one line), unless the project says otherwise.

## 1. Open the folder

- If the user pointed you at an existing folder or handoff, work in that folder. Do not create a second one.
- Otherwise: date from `date +%F`, slug in short kebab-case. Follow-up steps of a series reuse the series slug with a suffix (`feature-x-e2`, `feature-x-e2b`).
- `mkdir -p docs/work/<date>-<slug>`.
- Templates come from `docs/work/_template/` when the project has one. Otherwise use `templates/` next to this file, translating the headings to the doc language. Write each file when you reach its step, not all at once.

## 2. plan.md (before touching any other file)

Fill every template section. Context links to docs, commits and earlier results; do not copy them. Each done criterion must be checkable: a command that passes, an audit that is clean, a flow that can be completed.

Decide whether the owner must approve, using the project's list of big tasks. Without such a list, these are big tasks:
- a new phase, feature or module;
- deploy or infrastructure;
- a change to user-facing behaviour or the spec;
- a new dependency;
- a data or storage migration;
- more than about 10 files touched.

Every open question for the owner gets a recommended option.

## 3. walkthrough.md

Concrete ordered steps, each with its file or command and how to check it. The last step is the final check: the project's lint, typecheck, test, e2e and build commands, as the scope needs.

**Big task: stop here.** Summarize the plan for the owner, give the recommended option for every open decision, and wait. On approval, record "approved <date>" in the plan's approval section. Small task: record "not needed" and continue.

## 4. Do the work

- Tick `[x]` in `walkthrough.md` as each step finishes.
- Every subagent dispatch names the folder path and the files the agent owns. Agents that change files write `walkthrough-<agent>.md` and `result-<agent>.md` in the folder. An agent dispatched twice in one task adds a suffix: `result-builder-auth.md`.
- Read-only agents (reviewers, test runners) write nothing. Put their findings in your `result.md`.

## 5. result.md

Summary, changed files, check results with real numbers, deviations from the plan with reasons, and leftovers. Never mark a check as passed that did not run. Write "not run" and the reason.

## 6. Handoff and commit

- Commit the folder together with the change it documents, in the project's commit style. Commit only when the user asked or the plan includes it.
- When the task closes a session, write the handoff in the **next** task's folder: `docs/work/<date>-<next-slug>/handoff-<id>.md`. Copy the format of the latest `handoff-*.md` in the project, or else `templates/handoff.md`. The last done criterion says when and where to write the following handoff.
- Commit the handoff, then give the user one line to paste into a fresh session, e.g. `read <path> to start the task` (in the doc language).
