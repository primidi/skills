---
name: task-workflow-and-continuity
description: >-
  Standardized multi-session engineering workflow enforcing session continuity
  (TASK.md, PLAN.md, HANDOFF.md), intuitive grilling on ambiguities, minimal
  surgical edits, pre-commit quality-gate verification, atomic per-subtask
  commits, and an automatic offer to push and open a Draft PR/MR via pr-create.
  Use for every planned feature, ticket, or subtask implementation.
---

# Task Workflow & Multi-Session Continuity

Governs multi-session implementation, pre-commit gating, atomic commits, and clean handoff using the contracts in [DOMAIN.md](../DOMAIN.md).

## 1. Session Kickoff

1. **Load Config:** Read `PROFILE.md` and `WORKSPACE.md` for verification commands, `preCommitGates`, git/PR conventions, `readOnlyStandards`, and `PolicyMode` (`external-only` vs. `in-repo`). Never auto-invoke `onboard` if `PROFILE.md` already exists.
2. **Load `TaskSuite`:** Read `HANDOFF.md` first (active branch, base/target branch, current subtask, next action), then `TASK.md` and `PLAN.md`. If no `TaskSuite` exists for a new ticket, invoke `task-setup` first.
3. **Intuitive Grilling Check:** Inspect requirements for underspecified rules, breaking schema/API changes, or edge cases. Never assume—clarify with concise options before editing code.

## 2. Execution Paradigm: Minimal Surgical Changes

- **Branch Naming:** Follow `PROFILE.md` / `WORKSPACE.md` strictly (no slug enrichment).
- **Bottom-Up Implementation:** Implement foundational types/repositories/schemas + specs before service/controller/UI layers + specs.
- **Minimum Lines of Code:** Change only what is strictly necessary to satisfy acceptance criteria.
- **Zero Gratuitous Refactoring:** Never reformat or touch unrelated code.

## 3. Pre-Commit Quality Gate & Atomic Commits

Before running `git commit`:

1. **Run `quality-gate`:** Invoke `quality-gate` to execute `PROFILE.md` automated checks (targeted → full suite, typecheck, lint), the enabled modular pillars (`standards-audit`, `feature-verify`, `security-audit`), and the transparent judgement triage & hardening loop. Do **not** commit until `QualityGateReport` is green (or any blocked item is explicitly accepted by the user).
2. **Atomic Commits & Hook Discipline:**
   - Split commits cleanly per subtask (`<type>: <summary> #<subtask_id>`), plus an optional dedicated hardening commit (`#<parent_task_id>`) when hardening spans subtasks.
   - Always let repo pre-commit hooks (`husky` / `lint-staged`) execute—never bypass them (`--no-verify` prohibited).
   - Confirm `git status` contains zero untracked harness files in `external-only` repos.
3. **Update Continuity Docs (Mandatory Final Step):**
   - Check off completed Acceptance Criteria in `TASK.md`.
   - Update `HANDOFF.md` with exact commit SHA(s), `QualityGateReport` summary, confirmed decisions, and immediate next action.
4. **Proactively Offer Push + Draft PR/MR (`pr-create`):**
   - Once commits and verification are clean, offer to push the branch and open a **Draft PR/MR** via `pr-create`. Wait for user confirmation before pushing or creating the PR/MR.

## 4. Incremental Self-Learning Loop

If a recurring pitfall or reusable pattern surfaced:
- **`external-only` repos:** Never write `.agents/` or `AGENTS.md` inside the repo; encode lessons externally in the Home Repo (`GOTCHAS.md`, static rules, or verify scripts).
- **`in-repo` repos / global skills:** Propose concise updates only with explicit user approval.
