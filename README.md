# claude-skills

Personal Claude Code skills, shared across projects.

| Skill | Version | What it does |
| --- | --- | --- |
| [`docs-work`](skills/docs-work/SKILL.md) | 1.1.0 | Task-folder workflow: `docs/work/<date>-<slug>/` with plan, walkthrough, result, and a handoff for the next session |

## Install

### From the marketplace (recommended)

In Claude Code:

```text
/plugin install docs-work --marketplace mushonnif/docs-work
```

On Claude Code older than 2.1.275, add the marketplace first, then install:

```text
/plugin marketplace add mushonnif/docs-work
/plugin install docs-work@docs-work
```

As a plugin, the skill is named `docs-work:docs-work`, so call it manually with `/docs-work:docs-work`. It still loads on its own when a task fits. Update later with `/plugin marketplace update docs-work`.

### Manual (symlink)

Link the skill into the user skills folder so every project sees it:

```sh
git clone git@github.com:mushonnif/docs-work.git ~/claude-skills
ln -s ~/claude-skills/skills/docs-work ~/.claude/skills/docs-work
```

Edits in the repo take effect right away through the link. To pin a release instead, check out its tag: `git -C ~/claude-skills checkout v1.1.0`. To use it in one project only, link it into that project's `.claude/skills/` instead.

Use one method, not both, or Claude sees the skill twice.

Check it loaded: start Claude Code and run `/docs-work` (or `/docs-work:docs-work` for the plugin), or ask "what skills do you have?".

---

## docs-work

Every non-trivial task gets its own folder of documents, so the work can be reviewed before it starts, followed while it runs, and picked up by a fresh session afterwards.

```text
docs/work/
├── _template/                      # optional: project's own templates
├── 2026-11-26-login-page/
│   ├── plan.md                     # goal, scope, approach, done criteria, approval
│   ├── walkthrough.md              # ordered steps, ticked as they finish
│   ├── walkthrough-builder.md      # per-subagent files, when agents change files
│   ├── result-builder.md
│   └── result.md                   # what changed, real check results, leftovers
└── 2026-11-27-login-page-e2/
    └── handoff-e2.md               # written at the end of the previous session
```

### When it runs

Claude loads it on its own when a task changes code, content, assets, docs or config in a project that has a `docs/work/` folder, or whose `CLAUDE.md` asks for plan/walkthrough/result. It also loads on requests like "write a plan", "tulis result", "buat folder kerja", or `/docs-work`.

It skips the folder for questions, reading or explaining code, running tests or audits, and one-line fixes.

### The steps

| # | Step | Output |
| --- | --- | --- |
| 0 | Read the project's rules (`CLAUDE.md`, `AGENTS.md`, `docs/rules.md`, `docs/work/_template/`). They win over the skill's defaults. | |
| 1 | Open the folder `docs/work/<YYYY-MM-DD>-<slug>/`, or reuse the one the user pointed to. | folder |
| 2 | Write the plan before touching any other file. Every done criterion must be checkable. | `plan.md` |
| 3 | Write ordered steps, each with its file/command and how to check it. | `walkthrough.md` |
| — | **Big task: stop and wait for owner approval.** | |
| 4 | Do the work, ticking steps. Subagents get the folder path and write their own `walkthrough-<agent>.md` / `result-<agent>.md`. | ticks |
| 5 | Record what changed and the real check results. A check that didn't run is written as "not run", never as passed. | `result.md` |
| 6 | Commit the folder with the change (only when asked). If the session ends, write the handoff in the next task's folder and give a one-line prompt for the fresh session. | `handoff-<id>.md` |

### Big tasks need approval

Unless the project defines its own list, Claude stops after the walkthrough and waits for you when the task is:

- a new phase, feature or module
- deploy or infrastructure
- a change to user-facing behaviour or the spec
- a new dependency
- a data or storage migration
- more than about 10 files touched

Every open question comes with a recommended option. Once you approve, the plan records `approved <date>`.

### Handoffs between sessions

At the end of a session, Claude writes `handoff-<id>.md` in the **next** task's folder: the task, what was learned (paths, commands, known issues), and done criteria. The last criterion always says to write the following handoff, so a long series chains on its own. You get one line to paste into a new session, e.g.:

```text
read docs/work/2026-11-27-login-page-e2/handoff-e2.md to start the task
```

### Customising per project

| To change | Put it in |
| --- | --- |
| Template layout or headings | `docs/work/_template/plan.md`, `walkthrough.md`, `result.md` |
| Which tasks need approval, commit style, check commands | `CLAUDE.md` or `docs/rules.md` |
| Document language | Say it in `CLAUDE.md`. Otherwise Claude uses the language you write in. |

The bundled defaults are in [skills/docs-work/templates/](skills/docs-work/templates/).

---

## Versioning

Releases follow [Semantic Versioning](https://semver.org): major for changes that break how projects use a skill (folder layout, file names, required steps), minor for new behaviour, patch for wording fixes. The current version is in [VERSION](VERSION) and changes are listed in [CHANGELOG.md](CHANGELOG.md).

To cut a release:

```sh
# bump VERSION, both files in .claude-plugin/, the table above and CHANGELOG.md, then
git commit -am "chore: release vX.Y.Z"
git tag -a vX.Y.Z -m "vX.Y.Z"
git push origin main --follow-tags
gh release create vX.Y.Z --title vX.Y.Z --notes-from-tag
```
