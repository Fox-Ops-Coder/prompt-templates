# sprint-orchestrator

Executes an implementation plan one approved work item at a time through a **Plan → Route and Execute → Review → Commit** loop with explicit approval gates.

## Prerequisites

1. A **project description** file (e.g. `MyApp-Description.md`) covering architecture, responsibilities, constraints, target files, and expected behavior.
2. A **generated implementation plan** (e.g. `MyApp-Implementation-Plan.md`) with atomic tasks identified as `P<phase>-T<task>` (such as `P1-T1`).

## Usage

Invoke the skill with optional arguments:

```
/sprint-orchestrator [project-description] [implementation-plan] [initial-task-ids...]
```

- `$1` — path to the project description. If omitted, the skill asks or looks for `*-Description.md`.
- `$2` — path to the implementation plan. If omitted, the skill asks or looks for `*-Implementation-Plan.md`.
- Remaining arguments — the initial work item task IDs. Defaults to `P1-T1 P1-T2 P1-T3`; these are split into smaller work items if they are not a cohesive, independently reviewable unit.

### Example

```
/sprint-orchestrator @MyApp-Description.md @MyApp-Implementation-Plan.md P1-T1 P1-T2
```

This starts Stage 1 for tasks `P1-T1` and `P1-T2`: the skill inspects the codebase, builds an execution checklist with acceptance criteria and verification steps, and stops for your approval before any code is written.

## Approval gates

1. **Plan approval** — required after Stage 1, before implementation or delegation.
2. **Change review** — required after Stage 3 verification, before staging or committing.
3. **Change approval** — required before the commit is created (Conventional Commits, no push unless requested).

## What to expect

- Work items stay bounded and independently reviewable; unrelated changes are preserved.
- Implementation runs directly or via subagents when a bounded handoff helps; the lead verifies the actual diff and runs feasible checks.
- Each completed work item loops back to planning for the next one.
