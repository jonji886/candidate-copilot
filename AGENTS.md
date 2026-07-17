# Repository Guidelines

## Project Structure & Module Organization
This repository is a Skill workspace, not a plain application repo. Keep the top-level files focused:

- `SKILL.md` is the skill entry point.
- `SPEC.md` defines the implementation target and workspace shape.
- `CONTEXT.md` is the glossary and source of truth for shared terms.
- `PROJECT_DESIGN.md` records the product/workflow decisions.
- `docs/adr/` stores numbered architecture decisions.
- `skills/` contains small workflow docs that the skill can load on demand.
- `templates/workspace/` holds blank templates only.
- `runtime/reports/` holds runtime reports and sync issues.

## Editing Rules

- Prefer short, direct Markdown.
- Keep terminology aligned with `CONTEXT.md`.
- Update `SPEC.md` first when a workflow changes, then adjust the skill docs.
- Do not add real or de-identified job samples to the public repo.

## Validation

Before finishing a change, verify that:

- `SKILL.md` still describes the repository as a skill workspace.
- Any workflow change is reflected in the relevant `skills/*.md` file.
- The glossary and ADRs still match the implementation intent.
