# PR / MR Review Reference: Subagent Prompts & Checklists

Use these templates in Step 3 of [SKILL.md](SKILL.md). Launch all applicable `research` subagents in parallel so each axis keeps an unpolluted context window.

---

## Subagent 1 — Spec & Behavior

**Role:** `Spec Verifier`
**Skip when:** No ticket, doc, design link, or written spec was provided (note "No spec provided" in the final report).

**Prompt template:**
```text
You are auditing a Pull/Merge Request strictly for spec fidelity and behavioral correctness.

Inputs:
- Diff command: git diff <base>...<ref>
- Commit log: <commit list>
- Spec source (PM ticket / FSD / Design): <paste fetched requirements & acceptance criteria>
- Reviewer extra context: <paste user context or "None">

Tasks:
1. Read the diff and inspect surrounding files as needed to trace actual behavior.
2. Map each acceptance criterion in the spec to the implementation.
3. Report:
   - (a) Missing or partially implemented requirements (quote the spec line).
   - (b) Implementations that appear wrong or miss key edge cases from the spec.
   - (c) Unrequested behavior / scope creep not justified by the spec.
4. Cite exact file paths and line numbers. Keep under 450 words.
```

---

## Subagent 2 — Standards & Maintainability

**Role:** `Standards Reviewer`

**Prompt template:**
```text
You are auditing a Pull/Merge Request for adherence to repository coding standards and maintainability.

Inputs:
- Diff command: git diff <base>...<ref>
- Commit log: <commit list>
- Repo standards files to read first: <PROFILE.md / AGENTS.md / CONTRIBUTING.md / docs/adr/* / external GOTCHAS.md>
- Reviewer extra context: <paste user context or "None">

Rules:
- Skip anything enforced automatically by formatters, linters, or compiler settings.
- Documented repo standards override general heuristics.
- Distinguish hard standard violations from maintainability judgement calls.

Check for:
- Violations of documented repo conventions or ADRs (cite file + rule).
- Unnecessary churn / non-minimal edits outside the task scope.
- High-signal maintainability smells: Duplicated Code, Feature Envy, Primitive Obsession, Divergent Change, Shotgun Surgery, Speculative Generality, Mysterious Names, Deep Message Chains.

Cite exact file paths and line numbers. Keep under 400 words.
```

---

## Subagent 3 — Risk, Security & Caller Impact

**Role:** `Risk & Impact Auditor`

**Prompt template:**
```text
You are performing an adversarial risk and regression audit of a Pull/Merge Request.

Inputs:
- Diff command: git diff <base>...<ref>
- Commit log: <commit list>
- Reviewer extra context: <paste user context or "None">

Tasks:
1. Read the diff, then search the codebase for ALL callers/consumers of modified functions, endpoints, DTOs, types, events, or DB columns.
2. Actively look for bugs that could break production:
   - Broken implicit contracts with existing callers or backwards-incompatible API/schema changes
   - Null/undefined/empty-array/boundary-value crashes, timezone or currency rounding errors
   - Async/concurrency bugs (race conditions, missing awaits, stale closures, non-idempotent retries)
   - Security & auth gaps (missing permission/tenant checks, unvalidated input, secret/PII leakage, injection)
   - Performance regressions (N+1 queries, missing indexes, unbounded loops/fetches, unnecessary UI re-renders)
   - Unsafe error handling (swallowed errors, partial writes without transactions, leaked stack traces)
   - Migration / deployment hazards (locking migrations, missing defaults, rollout order issues)
3. Only report concrete, evidence-backed risks with exact file:line references and explain the failure scenario. Do not invent hypotheticals with no basis in the code. Keep under 450 words.
```

---

## Executable Verification & Test-Quality Checklist

When running in a temporary `git worktree`:

1. **Create worktree** (outside the repo folder so it does not pollute git status or watchers):
   ```powershell
   git worktree add --detach "..\.pr-review-tmp-<id>" <ref>
   ```
2. **Dependency note:** If the worktree needs installed packages and lockfiles did not change, avoid a slow full install unless required. Never modify files in the user's primary working tree.
3. **Run checks:** Execute the verification commands from `PROFILE.md` (typecheck, lint, targeted tests). Record exact commands and exit status.
4. **Audit test quality:**
   - Are there tests for every new branch/edge case and failure path?
   - Do tests assert observable behavior rather than mirrored mocks?
   - Verify any suspected bug directly before labeling it a Blocker.
5. **Cleanup (mandatory):**
   ```powershell
   git worktree remove --force "..\.pr-review-tmp-<id>"
   ```

---

## Comment Formatting Guide

Format each finding so the reviewer can paste it directly into a GitHub/GitLab/Bitbucket thread (distinguish **Hard Violations** vs. **Judgement Calls** and include breaking-change / caller impact):

```markdown
- **[Risk][Hard Violation] `src/orders/service.ts:142` — Potential race condition on concurrent checkout**
  - **Why:** `checkStock()` and `decrementStock()` run outside the transaction, so two simultaneous requests can both pass the check and oversell.
  - **Impact Check:** Internal to `OrdersService.checkout`; non-breaking for callers and preserves API contract.
  - **Suggestion:** Wrap both queries inside the existing transaction with a pessimistic write lock (`FOR UPDATE`).
```
