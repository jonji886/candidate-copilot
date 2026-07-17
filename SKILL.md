---
name: candidate-copilot
description: Use when working on the Candidate Copilot repository as a Skill workspace for JD analysis, candidate facts, greeting generation, resume tailoring, ledger rules, and low-sensitivity sync.
---

# Candidate Copilot

Candidate Copilot is a Skill workspace for technical job hunting. It is designed to be reused by Codex as a structured workflow, not as a plain codebase.

## Read First

Before changing behavior, read:

1. `SPEC.md`
2. `PROJECT_DESIGN.md`
3. `CONTEXT.md`
4. `docs/adr/`
5. the relevant file in `skills/`

## Core Rules

- Keep the workspace local-first.
- Never persist raw or unmasked client data.
- Do not add sample job data to the public repo.
- Stop the MVP at `面试已约定`.
- Use `boss-agent-cli` only as an optional JD input source.
- Use `lark-cli` only for low-sensitivity status sync.
- Prefer deterministic parsing, matching, state transitions, and validation.

## Skill Loading

Use the smallest workflow doc that fits the task:

- `skills/common.md` for shared terms and guardrails.
- `skills/init-workspace.md` for candidate onboarding.
- `skills/jd-analysis.md` for JD parsing and fit judgment.
- `skills/greeting.md` for first-message drafting.
- `skills/resume.md` for job-specific Markdown resumes.
- `skills/ledger.md` for application records and state changes.
- `skills/sync.md` for CSV and Feishu Base sync rules.

## Output Style

- Prefer Chinese unless the user explicitly asks for English.
- Be concise, concrete, and execution-focused.
- Keep Markdown outputs clean and easy to review.
