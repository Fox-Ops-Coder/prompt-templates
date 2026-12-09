# quick-fix

Diagnoses and implements a **localized, low-risk fix** — a defect, regression, small build/configuration correction, or focused test repair — through a lightweight **Diagnose → Plan → Implement → Verify → Review → Commit** loop with explicit approval gates.

Not for new features, broad refactoring, architectural changes, or work with unresolved product requirements. If diagnosis shows the issue exceeds quick-fix scope, the skill stops and routes back to the full planning workflow (`sprint-orchestrator`).

## Usage

Pass the fix request as the argument:

```
/quick-fix <issue or defect description>
```

Arguments are passed whole as the fix request, so quoting is optional unless your shell requires it.

### Example

```
/quick-fix "Login returns 500 when the username contains unicode characters"
```

## What to expect

1. **Diagnosis** — inspects the relevant code, reproduces the problem when feasible, and identifies the root cause and smallest correct change. Stops if the issue turns out to be out of scope.
2. **Planning** — presents a concise plan (root cause, scope boundaries, expected file changes, focused verification). Stops for approval only when planning-mode approval is required.
3. **Implementation** — makes the smallest change matching project conventions, plus a focused regression test when practical.
4. **Verification and review** — runs focused checks, reports exact commands and outcomes, and **stops so you can review the diff**. No staging or commit at this point.
5. **Commit** — only on your explicit approval: stages only the approved files and commits with Conventional Commits (e.g. `fix(scope): resolve specific issue`). Never pushes unless requested.
