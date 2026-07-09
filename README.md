# Agent Harness

This repository is the control plane for coordinating agent work across multiple projects.

It is intentionally separate from the Obsidian vault and from application repositories:

- The vault stores memory: notes, decisions, bugs, learning logs, and project documentation.
- This harness coordinates work: intake, routing, task state, research, and implementation plans.
- Each project repository owns its own code, tests, local `AGENTS.md`, and project-specific rules.

## Core Files

- `AGENTS.md` - operating rules for agents working inside this harness.
- `project-registry.yml` - known projects, repo paths, docs paths, and validation commands.
- `tasks/` - task source of truth.
- `research/` - research runs and implementation-planning artifacts.
- `templates/` - reusable task and research templates.
- `workflows/` - documented workflows for intake, research, planning, and handoff.

These workflow folders may be initialized only when needed. If a folder is absent, create it for the specific task/run instead of deleting project records or changing registry entries.

## First Workflow

1. Create a task from `templates/task.md` under `tasks/backlog/`.
2. Identify the target project in `project-registry.yml`.
3. If the task needs external or cross-repo investigation, create a research run from `templates/research-run/`.
4. Produce an implementation plan before modifying a target project.
5. Make code changes in the target project repository, not in this harness.

## Boundary

This harness should not contain application code. It may contain scripts later, but only scripts that support orchestration, validation, reporting, or project indexing.
