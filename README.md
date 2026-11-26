# claude-skills

Personal Claude Code skills, shared across projects.

| Skill | What it does |
| --- | --- |
| `docs-work` | Task-folder workflow: `docs/work/<date>-<slug>/` with plan, walkthrough, result, and a handoff for the next session |

## Install

Link each skill into the user skills folder so every project sees it:

```sh
ln -s "$PWD/skills/docs-work" ~/.claude/skills/docs-work
```

Edits in this repo take effect right away through the link.

A project can override the bundled templates with its own `docs/work/_template/` and its own rules in `CLAUDE.md` or `docs/rules.md`.
