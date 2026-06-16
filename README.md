# plan-mode

A Claude Code skill that forces planning before any non-trivial implementation. It catches the work that should be planned before it gets built, so you stop shipping working code that bakes in avoidable debt.

The failure it prevents is **task-shift momentum**: you finish a heads-down execute task, a new request lands, and the same heads-down mode carries straight into a build that needed a plan first.

## What it does

When a task trips a simple self-check (new migration, a state-mutating endpoint, two or more systems touched, 3+ steps, a schema or contract change), the skill stops you before you write implementation code and walks you through:

1. A **simplification pass** (where am I duplicating, over-modeling, building three things when one will do).
2. A **security / threat pass** (threat model first, then only the checks that match the deployment context).
3. Refinement into a **phased vertical plan**, where each phase ships an end-to-end working slice, smallest or riskiest first, instead of a horizontal layer-by-layer task list.

It also covers when *not* to plan (single-file edits, read-only tasks, reversible local actions) and a self-correcting note for when you realize mid-build that you skipped the step.

## Install

Drop the skill into your skills directory:

```bash
# User-level (available in every project)
cp -R plan-mode ~/.claude/skills/plan-mode

# Or project-level (available only in that repo)
cp -R plan-mode /path/to/your/repo/.claude/skills/plan-mode
```

Claude Code picks it up automatically. The only required file is `SKILL.md`.

## Use

The skill triggers on its own when a task matches the self-check. You can also invoke it directly with `/plan-mode` at the start of a feature build, schema change, or any task with 3+ steps, especially right after finishing an execute-mode grind.

## License

MIT. See [LICENSE](LICENSE).
