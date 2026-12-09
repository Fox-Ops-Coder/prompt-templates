---
name: arch-to-plan
description: Analyze a project description document and generate a detailed, phased, task-level implementation plan saved as <ProjectName>-Implementation-Plan.md. Use when the user wants to turn an architecture/requirements document into a developer-ready implementation plan with atomic tasks, dependencies, and advisory execution metadata.
---

### Project-specific input

- **Project description:** `$1` — path to the project description file (e.g. `@MyApp-Description.md`), or a document attached directly in the conversation context.

If neither a file path nor an attached document is provided, ask for it. Everything below is project-independent.

---

Analyze the project description and architecture in the given file.

Based strictly on this document, create a detailed, step-by-step implementation plan.
Save the plan as `<ProjectName>-Implementation-Plan.md`. The file must contain only the implementation-plan Markdown, without surrounding commentary.
After saving the file, return its path. If file creation is unavailable, output only the implementation-plan Markdown.

### Requirements for the Plan:
1. **Phased Approach:** Group tasks into logical milestones (e.g., Phase 1: Core Infrastructure, Phase 2: Data & Strategy, Phase 3: Execution & Risk Management, Phase 4: Testing & Deployment).
2. **Granular Tasks:** Break each phase down into actionable, atomic tasks (formatted as Markdown checkboxes `- [ ]`). Each task should take roughly 2–6 hours of development time.
3. **Task Details:** For every task, briefly specify:
   - Target files/modules to create or modify (referencing the structure from the file).
   - Key technical requirements, edge cases to handle, and minimal verification criteria (e.g., unit test, type check, or observable behavior) to confirm completion.
   - Dependencies (if a task relies on another task being completed first).
4. **Preliminary Execution Metadata:** For every task, also include:
   - **Execution hint:** A concise recommendation for how the task should be executed, such as `main agent preferred`, `delegation optional`, `specialist candidate`, or `main implementation plus independent review`. Include a brief rationale based on task complexity, architectural coupling, risk, specialization, and potential parallelism.
   - **Reasoning effort:** `Low`, `Medium`, or `High`, assuming the task's blocking clarifications have been resolved. Base this on the judgment and ambiguity involved, not merely on the estimated implementation duration. Low reasoning effort does not imply that a subagent is needed.
   - **Delegation:** Specify `none expected`, `optional`, `recommended`, or `required`. Mark delegation as `required` only when an explicit tool, permission, isolation, or other harness constraint demands it. When a subagent is optional or recommended, identify the bounded assignment, required inputs/context, and expected deliverable. Do not delegate unresolved architectural decisions or tightly coupled shared invariants merely to parallelize work.
   - **Reassess if:** List concrete conditions that should trigger reassessment of the execution approach, reasoning effort, or delegation decision—for example, expanded scope, newly discovered coupling, unresolved clarifications, shared-file conflicts, excessive context requirements, or failed verification.

   Treat all four fields as **advisory preliminary hints**, not binding runtime instructions. The final executor and reasoning effort should be selected after the task-specific execution strategy has been developed and the current repository state has been inspected, but before implementation begins. Where possible, include that selection in the strategy presented for confirmation.
5. **No Assumptions:** If the source file lacks critical details for a specific component, highlight this as a `[TODO / Needs Clarification]` note instead of inventing features. Do not invent harness capabilities, available agent types, tools, permissions, or model-routing controls when specifying execution metadata.

Keep the tone technical, concise, and ready to use as a developer checklist.

### Output Structure

Use the following structure.
Except for replacing placeholders and repeating phase and task blocks as needed, keep section headings and task-field names unchanged.
Number phases sequentially. Number tasks sequentially within each phase using `P<phase-number>-T<task-number>`, starting with `P1-T1`.
Derive phase names and task content from the source document. Do not reuse placeholder text as project content.

# <Project Name> Implementation Plan

## Purpose and scope

<State the implemented component, responsibilities, and plan boundaries.>

## Global constraints and invariants

<List source-supported cross-cutting constraints, or `None identified`.>

## Clarification register

<For each required clarification, add `- **C<number> — [TODO / Needs Clarification]** <Missing information and affected decisions.>`. Number clarifications sequentially. If none are required, write `None identified`.>

## Phase 1 — <Derived phase name>

**Goal:** <Phase objective.>

**Exit criteria:** <Observable conditions required to complete the phase.>

- [ ] **P1-T1 — <Action-oriented task title> (<estimated effort>)**
  - **Target:** <Files/modules to create or modify; state unknowns explicitly.>
  - **Requirements:** <Required behavior, technical constraints, and minimal verification criteria.>
  - **Edge cases / clarification:** <Relevant edge cases and clarification IDs, or `None`.>
  - **Dependencies:** <Task IDs and blocking clarification IDs, or `None`.>
  - **Execution hint:** <Preliminary recommendation and concise rationale.>
  - **Reasoning effort:** <Low | Medium | High>
  - **Delegation:** <None expected | Optional | Recommended | Required> — <rationale and bounded handoff, where applicable>
  - **Reassess if:** <Concrete conditions triggering routing or plan reassessment.>

<Repeat tasks and phases as required by the project.>

## Deferred until separately specified

<List explicitly deferred items, or `None identified`.>

## Completion criteria

1. <Observable, verifiable completion condition.>

### Structural Rules

1. Use the same task fields in the same order for every task.
2. Write `None` or `None identified` where applicable instead of silently omitting required fields.
3. Define every referenced task or clarification ID. Avoid circular dependencies.
4. Keep execution metadata preliminary and advisory.
5. Do not copy phases, features, technologies, or assumptions from any illustrative example.
6. Do not include explanatory commentary inside the generated implementation plan.
