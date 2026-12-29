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

## 2. Execution Paradigm: Repro-First, Vertical Slices & Minimal Diffs

- **Branch Naming:** Follow `PROFILE.md` / `WORKSPACE.md` strictly (no slug enrichment).
- **Repro-First & Red-Green-Refactor:**
  - **Mandatory** for bug fixes and non-trivial domain/business logic: prove the failure or missing behavior first (failing test or `feature-verify` repro probe; invoke `bug-diagnose` for hard/unclear bugs), implement the minimal fix to go green, then refactor minimally while green.
  - **Optional** for pure UI styling, boilerplate wiring, config, or documentation.
- **Vertical Tracer-Bullet Slices:** When ACs span layers (schema/repo -> service -> API -> UI), prefer thin end-to-end vertical slices over large unverified horizontal batches; keep foundational contracts bottom-up within each slice.
- **Minimum Lines of Code:** Change only what is strictly necessary to satisfy acceptance criteria—zero gratuitous refactoring or unrelated reformatting.

## 3. Pre-Commit Quality Gate & Atomic Commits

Before running `git commit`:

1. **Run `quality-gate`:** Invoke `quality-gate` to execute automated checks (delegating mechanical checks to `<HOME_REPO>/core/verify-runner.ts`, `audit-check.ts`, and `ast-grep` when a Full Harness Home Repo is present, or `PROFILE.md` commands in Lite repos), the enabled modular pillars (`standards-audit`, `feature-verify`, `security-audit`, plus risk-triggered `formal-verify`), and transparent judgement triage. Do **not** commit until `QualityGateReport` is green (or any blocked item is explicitly accepted by the user).
2. **Atomic Commits & Hook Discipline:**
   - Split commits cleanly per subtask (`<type>: <summary> #<subtask_id>`), plus an optional dedicated hardening commit (`#<parent_task_id>`) when hardening spans subtasks.
   - Always let repo pre-commit hooks (`husky` / `lint-staged`) execute—never bypass them (`--no-verify` prohibited).
   - Confirm `git status` contains zero untracked harness files in `external-only` repos.
3. **Update Continuity Docs (Mandatory Final Step):**
   - Check off completed Acceptance Criteria in `TASK.md`.
   - Update `HANDOFF.md` with exact commit SHA(s), `QualityGateReport` summary, confirmed decisions, and immediate next action.
4. **Proactively Offer Push + Draft PR/MR (`pr-create`):**
   - Once commits and verification are clean, offer to push the branch and open a **Draft PR/MR** via `pr-create`. Wait for user confirmation before pushing or creating the PR/MR.

## 4. Incremental Compounding Loop

Only when a real hard violation, bug catch, verification retry, or PR/MR review comment surfaced (stay silent on clean runs):
- Invoke **`compound-learn`** (4-tier Inverted Trust Pyramid: static/AST rule -> regression test -> workflow/hook guardrail -> 1-line `GOTCHAS.md` / `BACKLOG.md`).
- **`external-only` repos:** Never write `.agents/` or `AGENTS.md` inside the repo; store rules and `GOTCHAS.md` in the Home Repo.
- **`in-repo` repos / global skills:** Propose concise updates only with explicit user approval.
