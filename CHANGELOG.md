# Changelog

All notable changes to this repo. Format follows [Keep a Changelog](https://keepachangelog.com), versions follow [Semantic Versioning](https://semver.org).

## [1.1.0] - 2026-11-26

### Added

- Plugin marketplace support: `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`. Install with `/plugin install docs-work --marketplace mushonnif/docs-work`.
- README: marketplace install steps, plugin skill name, update command.

## [1.0.0] - 2026-11-26

### Added

- `docs-work` skill: task folders under `docs/work/<date>-<slug>/` with `plan.md`, `walkthrough.md` and `result.md`; owner approval stop for big tasks; per-subagent walkthrough/result files; handoff to the next session.
- Default templates: `plan.md`, `walkthrough.md`, `result.md`, `handoff.md`.
- README with install, usage, customisation and release steps.

[1.1.0]: https://github.com/mushonnif/docs-work/releases/tag/v1.1.0
[1.0.0]: https://github.com/mushonnif/docs-work/releases/tag/v1.0.0
