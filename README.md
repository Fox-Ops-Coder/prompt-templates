# AI Development Workflow Templates

Reusable AI skills and prompts for turning a project description into a detailed implementation plan, then executing that plan through explicit approval, verification, and commit gates.

These files are prompts/skills, not an application. There are no dependencies to install or build commands to run.

## Included templates

| File | Kind | Purpose | Main input | Main output |
| --- | --- | --- | --- | --- |
| `arch-to-plan/SKILL.md` | Skill | Generate a phased, task-level implementation plan without inventing missing requirements. | `<ProjectName>-Description.md` | `<ProjectName>-Implementation-Plan.md` |
| `sprint-orchestrator/SKILL.md` | Skill | Execute the implementation plan one approved work item at a time. | Project description and implementation plan | Approved code changes, verification results, and optionally a commit |
| `quick-fix/SKILL.md` | Skill | Diagnose and implement a localized, low-risk fix in a lightweight loop. | Fix request describing the issue or defect | Corrected code and focused verification |

## Before you start

The two planning/execution templates use `<ProjectName>-Description.md` for the project description. Replace `<ProjectName>` with a consistent project identifier throughout the relevant inputs. The `@` prefix in the workflow is the file-reference syntax used by the template. The `quick-fix` skill instead takes a single fix request and needs no project description.

## Skills

### `arch-to-plan`

Generates a phased, task-level implementation plan from a project description document, without inventing missing requirements (they become `[TODO / Needs Clarification]` entries). The project description file is passed as the skill argument. See `arch-to-plan/README.md` for usage.

Usage:

```
/arch-to-plan <project-description-file>
```

### `sprint-orchestrator`

Runs the full Plan → Route and Execute → Review → Commit loop, one approved work item at a time, with explicit approval gates before implementation, before staging, and before committing. The project description, implementation plan, and initial task IDs are passed as arguments (or discovered from `*-Description.md` / `*-Implementation-Plan.md`). See `sprint-orchestrator/README.md` for details.

### `quick-fix`

Diagnoses and implements a localized, low-risk fix — a defect, regression, small build/configuration correction, or focused test repair — through a Diagnose → Plan → Implement → Verify → Review → Commit loop with the same approval gates. The fix request is passed as the skill argument. See `quick-fix/README.md` for usage.

Usage:

```
/quick-fix <issue or defect description>
```

## Usage (prompts)

### 1. Prepare the project description

Create a project description that covers the architecture, responsibilities, constraints, target files or modules, and expected behavior. The planning prompt treats this document as its requirements source. Missing critical details should become `[TODO / Needs Clarification]` entries rather than invented requirements.

### 2. Generate the overall implementation plan

Run the `arch-to-plan` skill with the project description available. It should produce `<ProjectName>-Implementation-Plan.md` containing only the plan Markdown.

The generated plan includes:

- Purpose, scope, global constraints, and a clarification register.
- Sequential phases with goals and exit criteria.
- Atomic checkbox tasks, normally estimated at 2–6 hours each.
- Targets, requirements, edge cases, and dependencies for every task.
- Advisory execution hints, reasoning effort, delegation guidance, and reassessment triggers.
- Deferred work and observable completion criteria.

Task IDs use the form `P<phase-number>-T<task-number>`, such as `P1-T1`.

### 3. Configure the execution workflow

Invoke the `sprint-orchestrator` skill with the project-specific arguments:

- Set the project description path.
- Set the generated implementation plan path.
- Select the initial task IDs or feature scope.

The default starting point is `P1-T1`, `P1-T2`, and `P1-T3`. These tasks should be split if they do not form a cohesive, independently reviewable work item. Confirm that every referenced task ID exists in the generated plan.

### 4. Plan and approve the first work item

Start the workflow and allow it to perform **Stage 1** only. It inspects the source documents and relevant repository files, identifies blockers and dependencies, and creates an execution checklist with acceptance criteria and verification steps.

The workflow must stop for approval before implementation. Review the proposed scope, open clarifications, execution route, and plan reference or file path. Execution metadata is advisory; final routing depends on the approved plan, current repository state, available capabilities, coupling, and risk.

### 5. Execute and review

After explicit approval, the workflow executes only the approved, unblocked scope. Work can be performed directly or delegated when a bounded handoff provides a clear benefit. Parallel work requires independent ownership or suitable isolation.

After implementation, the lead inspects the actual diff, independently runs feasible critical checks, and repairs or replans deficient work. The workflow then stops again so the changes and verification results can be reviewed. No staging or commit occurs at this point.

### 6. Approve a commit or continue

Only explicit approval of the implemented changes permits staging and committing. The workflow stages only approved files, uses Conventional Commits, reports the commit hash, and does not push unless separately requested.

The next work item returns to Stage 1. Requested implementation changes return to review and repair; material scope or architecture changes require replanning and renewed approval.

### Quick fixes

For a localized, low-risk fix — a defect, regression, small build or configuration correction, or focused test repair — use the `quick-fix` skill instead of the full planning workflow. Pass the fix request as the skill argument. It follows the same approval, verification, and commit-gate principles, but skips the phased plan. If diagnosis shows the issue is not a minor fix, it stops and routes back to the full workflow.

## Approval gates

The workflow has three important boundaries:

1. **Plan approval:** required before implementation or implementation delegation.
2. **Change review:** required after implementation and verification, before staging or committing.
3. **Change approval:** required before the commit is created.

Material changes to scope, architecture, public behavior, or risk require renewed approval rather than silent deviation.

## Plan persistence

A work-item plan should use the harness's durable native planning artifact when available. Otherwise, it should be saved as a separate workspace-accessible Markdown file. When multiple representations are needed for executor handoff, one must be identified as authoritative; unresolved placeholders or inaccessible plan references are not valid handoffs.

## Operating principles

- Treat descriptions and plans as requirements sources, not proof that the current repository matches them.
- Preserve unrelated user changes and avoid unrequested scope expansion or refactoring.
- Keep each work item bounded and independently reviewable.
- Do not invent tools, agent types, permissions, or routing controls.
- Verify actual changes with real commands and report checks that were not run.
- Never claim that unrun verification passed.
- Do not push unless separately requested; do not reset or clean the working tree.
