# arch-to-plan

Analyzes a project description document and generates a detailed, phased, task-level **implementation plan** saved as `<ProjectName>-Implementation-Plan.md`.

The generated plan is the input for the `sprint-orchestrator` skill, which executes it one approved work item at a time.

## Usage

Pass the project description file as the argument:

```
/arch-to-plan <project-description-file>
```

### Example

```
/arch-to-plan @MyApp-Description.md
```

This produces `MyApp-Implementation-Plan.md` (only plan Markdown, no commentary) and returns the file path.

## What the plan contains

- Purpose, scope, global constraints, and a clarification register (`[TODO / Needs Clarification]` entries instead of invented requirements).
- Sequential phases with goals and exit criteria.
- Atomic checkbox tasks (`P<phase>-T<task>`, e.g. `P1-T1`), each estimated at roughly 2–6 hours, with target files, requirements, edge cases, and dependencies.
- Advisory execution metadata per task: **Execution hint**, **Reasoning effort**, **Delegation**, and **Reassess if**.
- Deferred work and observable completion criteria.

## Tips

- Write the project description first: architecture, responsibilities, constraints, target files/modules, and expected behavior. Missing critical details become clarification entries, not assumptions.
- Use a consistent `<ProjectName>` identifier so the generated plan path matches what `sprint-orchestrator` expects.
