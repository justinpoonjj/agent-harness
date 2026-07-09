# AGENTS.md

## Repository Role

This is a standalone agent harness for coordinating work across multiple repositories.

Use this repository to:

- Track project tasks.
- Route work to the correct target repository.
- Run research and compare implementation options.
- Produce implementation plans.
- Maintain cross-project status and handoff notes.

Do not treat this repository as the target application unless the user explicitly says the harness itself is being modified.

## Operating Model

The harness has three responsibilities:

1. **Intake** - capture the request, target project, constraints, and expected deliverable.
2. **Research and planning** - gather source-backed findings and produce a practical implementation plan.
3. **Handoff and tracking** - record what changed, where it changed, and what remains blocked.

Implementation work happens in the target project repository listed in `project-registry.yml`.

Some optional workflow folders (`tasks/`, `research/`, `templates/`, `workflows/`) may be initialized only when a task/run needs them; do not treat an absent folder as a deletion instruction.

## Project Registry

`project-registry.yml` is the source of truth for known projects.

Before starting a task:

- Match the task to a project key.
- Read the target project's local `AGENTS.md` or `CLAUDE.md`.
- Confirm the repo path and docs path.
- Use the project's own test and lint commands.

If a project is missing from the registry, add it before creating workflow artifacts for it.

## Task Tracking

Tasks live in:

```text
tasks/backlog/
tasks/active/
tasks/blocked/
tasks/done/
```

Use one Markdown file per task. Preserve frontmatter.

Only move a task when its state actually changes. If blocked, keep a concrete blocker in the task body.

## Research Runs

Research runs live in:

```text
research/YYYY-MM-DD-topic-slug/
```

Each run should contain:

- `brief.md`
- `sources.md`
- `findings.md`
- `implementation-plan.md`
- `log.md`

Prefer primary sources: target repository code, official documentation, maintained examples, release notes, and maintainer discussions.

## Handoff Rules

Every implementation handoff should include:

- Target project key.
- Target repo path.
- Relevant project-local instruction file.
- Files likely to change.
- Validation commands.
- Risks and open questions.
- Links to research artifacts when applicable.

## Safety Rules

- Do not delete tasks, research runs, or project records without explicit user approval.
- Do not move or rewrite project repositories from this harness unless explicitly requested.
- Preserve unrelated local changes in every target repo.
- Do not edit `.env` files unless explicitly requested.
- Do not put secrets in tasks, research files, or logs.
- Keep generated caches and dependency directories out of this repository.
