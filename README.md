# AI Development Workflow Templates

Reusable AI skills for turning a project description into a detailed implementation plan, then executing that plan through explicit approval, verification, and commit gates.

> **Note:** These files are AI skills, not a standalone application. There are no dependencies to install or build commands to run.

## Included templates

| File | Kind | Purpose | Main input | Main output |
| --- | --- | --- | --- | --- |
| `arch-to-plan/SKILL.md` | Skill | Generate a phased, task-level implementation plan without inventing missing requirements. | `<ProjectName>-Description.md` | `<ProjectName>-Implementation-Plan.md` |
| `sprint-orchestrator/SKILL.md` | Skill | Execute the implementation plan one approved work item at a time. | Project description and implementation plan | Approved code changes, verification results, and an optional commit |
| `quick-fix/SKILL.md` | Skill | Diagnose and implement a localized, low-risk fix in a lightweight loop. | Fix request describing the issue or defect | Corrected code and focused verification |

## Prerequisites

The planning and execution templates rely on `<ProjectName>-Description.md` as the source of truth. Before starting:
* Replace `<ProjectName>` with a consistent identifier across all relevant inputs.
* Note that the `@` prefix is used as the file-reference syntax within the templates.
* *(Optional)* Skip the project description entirely if you are only using the `quick-fix` skill.

## Skills

### `arch-to-plan`
Generates a phased, task-level implementation plan from a project description. Missing requirements are flagged as `[TODO / Needs Clarification]` entries rather than invented. See `arch-to-plan/README.md` for details.

```text
/arch-to-plan <project-description-file>
```

### `sprint-orchestrator`
Executes the full **Plan → Route and Execute → Review → Commit** loop one approved work item at a time, enforcing explicit approval gates before implementation, staging, and committing. Arguments can be passed explicitly or auto-discovered from `*-Description.md` and `*-Implementation-Plan.md`. See `sprint-orchestrator/README.md` for details.

```text
/sprint-orchestrator [project-description] [implementation-plan] [task-ids]
```

### `quick-fix`
Diagnoses and resolves a localized, low-risk issue (defect, regression, minor build/config fix, or focused test repair) using a **Diagnose → Plan → Implement → Verify → Review → Commit** loop with standard approval gates. See `quick-fix/README.md` for details.

```text
/quick-fix <issue or defect description>
```

## Standard Workflow

### 1. Prepare the project description
Draft a project description covering architecture, responsibilities, constraints, target files/modules, and expected behavior. Mark any missing critical details as `[TODO / Needs Clarification]` instead of guessing.

### 2. Generate the implementation plan
Run `arch-to-plan` against your project description to output `<ProjectName>-Implementation-Plan.md` (pure Markdown). The generated plan includes:
* Purpose, scope, global constraints, and a clarification register.
* Sequential phases with clear goals and exit criteria.
* Atomic checkbox tasks (typically 2–6 hours each) using `P<phase>-T<task>` IDs (e.g., `P1-T1`).
* Targets, requirements, edge cases, and dependencies per task.
* Advisory execution hints, reasoning effort, delegation guidance, and reassessment triggers.
* Deferred work and observable completion criteria.

### 3. Configure the execution workflow
Invoke `sprint-orchestrator` by specifying:
* Path to the project description.
* Path to the generated implementation plan.
* Initial task IDs or feature scope (defaults to `P1-T1`, `P1-T2`, and `P1-T3`).

*Tip: Ensure all referenced task IDs exist in the plan, and split the default starting tasks if they do not form a cohesive, independently reviewable unit.*

### 4. Plan and approve the first work item
Start the workflow and restrict it to **Stage 1** only. The orchestrator will inspect source documents and repository files, identify blockers, and output an execution checklist with acceptance criteria and verification steps.

Review the proposed scope, open clarifications, execution route, and plan paths. Execution metadata is advisory; final routing depends on repository state, coupling, and risk. **The workflow must pause for your explicit approval before writing any code.**

### 5. Execute and review
Once approved, the workflow executes only the unblocked scope—either directly or via bounded delegation (parallel work requires independent ownership or isolation). 

After implementation, the lead inspects the actual diff, independently runs critical checks, and fixes or replans any deficiencies. The workflow pauses again for you to review the changes and verification results. **No staging or committing happens yet.**

### 6. Commit or iterate
* **Approve:** Explicitly approve the changes to trigger staging and committing. Only approved files are staged using Conventional Commits. The workflow reports the commit hash and will not push unless requested.
* **Iterate:** Moving to the next work item returns the loop to Stage 1. Requesting tweaks returns it to review and repair. Material changes to scope or architecture require replanning and renewed approval.

### Alternative: Quick fixes
For minor, localized issues, bypass the full planning workflow and run `/quick-fix <issue description>`. It preserves all approval, verification, and commit gates without requiring a phased plan. If diagnosis reveals a complex issue, the skill halts and routes you back to the standard workflow.

## Approval gates

Three explicit checkpoints control the workflow:
1. **Plan approval:** Required before implementation or delegation begins.
2. **Change review:** Required after implementation and verification, prior to staging.
3. **Change approval:** Required before creating the commit.

*Note: Any material change to scope, architecture, public behavior, or risk invalidates prior approvals and requires a fresh sign-off.*

## Plan persistence

Work-item plans should use your harness's native durable planning artifact when available, or be saved as a workspace-accessible Markdown file. If multiple representations exist for executor handoff, designate one as authoritative. Unresolved placeholders or inaccessible paths are invalid handoffs.

## Operating principles

* **Verify reality:** Treat descriptions and plans as requirements, not proof of the current repository state.
* **Stay bounded:** Preserve unrelated user changes and avoid unrequested refactoring or scope creep. Keep work items small and independently reviewable.
* **No hallucinations:** Never invent tools, agent types, permissions, or routing controls.
* **Strict verification:** Verify changes with real commands, explicitly report skipped checks, and never claim unrun verification passed.
* **Git safety:** Never push unless separately requested, and never reset or clean the working tree.
