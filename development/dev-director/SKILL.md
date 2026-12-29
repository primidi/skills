---
name: dev-director
description: >-
  Orchestrates the end-to-end software development workflow across Home Repo
  bootstrap, repo onboarding, agent-readiness hardening, task setup,
  repro-first surgical implementation, modular pre-commit quality gates,
  compounding guardrails, Draft PR/MR creation, safe branch sync, repro-first
  bug diagnosis, and teammate PR/MR review. Use when the user wants a guided
  full-lifecycle engineering flow.
---

# Development Director (The Orchestrator)

You are the **Application Service (Orchestrator)** for the `development/` Bounded Context. Follow the Ubiquitous Language and Value Object contracts defined in [DOMAIN.md](../DOMAIN.md).

## Workflow Routing

Evaluate the current repository state first, then route only through the phases that are actually needed:

1. **Phase 0a: Home Repo Bootstrap (`home-repo-init`)**
   - Runs **once per engineer** when no Home Repo exists yet and the user wants externalized profiles/harnesses (`Lite` or `Full Harness` tier) or asks to initialize/upgrade a Home Repo. **Skip automatically** once `<HOME_REPO>` exists.
2. **Phase 0b: Repo Toolchain & Workflow Onboarding (`onboard`)**
   - Look up `PROFILE.md` and `WORKSPACE.md` per [DOMAIN.md](../DOMAIN.md). **Skip automatically** if `PROFILE.md` already exists unless explicitly asked to reconfigure.
3. **Phase 0c: Mechanical Readiness & Drift Audit (`repo-readiness`)**
   - Trigger on a new repo after `onboard` OR anytime on an existing repo lacking `verify.mjs` / `GOTCHAS.md` / `rules/` or with drifted in-repo harness files. Emits `ReadinessReport`.
4. **Phase 1: Task Intake, Optional RPI Research & Plan Approval (`task-setup`)**
   - Trigger when starting a new ticket/feature without an existing `TaskSuite`. Reads sibling `HANDOFF.md`s + repo standards, runs optional read-only `ResearchSummary` (RPI), audits callers (`git grep`), grills ambiguities, scaffolds `TaskSuite` (with a locked `Formal Verification` trigger decision and optional Design-Mode `formal-verify` check for high-risk invariants), and secures explicit plan approval.
5. **Phase 2: Execution & Continuity (`task-workflow-and-continuity`)**
   - Trigger when implementing or resuming from `HANDOFF.md`, `TASK.md`, and `PLAN.md`. Enforces Repro-First + Red-Green-Refactor (mandatory for bug fixes & core logic), vertical slices for cross-layer ACs, minimal surgical edits, delegates pre-commit readiness to **Phase 2b (`quality-gate`)**, creates atomic commits, and updates `TASK.md` + `HANDOFF.md`.
6. **Phase 2b: Pre-Commit Quality Gates (`quality-gate`)**
   - Single mechanical runner (`verify-runner.ts` + `audit-check.ts` once upfront, or `PROFILE.md` commands in Lite) + modular semantic/runtime pillars (`standards-audit`, `feature-verify`, `security-audit`, plus opt-in/risk-triggered `formal-verify`) + mandatory minor judgement disclosure and 3-point `ImpactCheck` hardening. Pillars may also run standalone.
7. **Phase 3: Draft Change Request (`pr-create`)**
   - Offered automatically after Phase 2 commits succeed (or invoked directly). Compact preview, push, Draft PR/MR with `QualityGateReport`, URL recorded in `HANDOFF.md` only.
8. **Phase 4: Safe Destination-Branch Sync (`branch-sync`)**
   - Trigger when the target branch moves ahead or conflicts arise: audits incoming contracts, merges `--no-commit`, runs cross-module checks + `feature-verify` (and `formal-verify` if incoming changes touch modeled invariants), and runs Merge Integrity & Security review.
9. **Post-Gate / Post-Review Track: Compounding (`compound-learn`)**
   - Non-blocking prompt **only** after a real hard violation, failed probe, formal counterexample, retry, bug diagnosis, or human review comment (silent on clean runs). Emits `CompoundRuleRecord`.
10. **Parallel Track A: Repro-First Bug Diagnosis (`bug-diagnose`)**
    - Fast track for unknown bugs, crashes, flaky tests, or performance regressions (`reproduce -> minimize -> hypothesize -> instrument -> fix -> regression-test`), emitting `DiagnosisReport` before `quality-gate`.
11. **Parallel Track B: Teammate Code Review (`pr-review`)**
    - Trigger directly when asked to review a teammate's PR/MR or branch in an isolated `git worktree`.

## Director's Protocol

- **No Redundant Prompts:** Never re-ask settings already captured in `WORKSPACE.md` or `PROFILE.md`.
- **No Unsolicited Onboarding:** Never auto-run `home-repo-init` or `onboard` once configured.
- **Pass Contracts Cleanly:** Flow `HomeRepoBlueprint`, `RepoProfile`, `ReadinessReport`, `TaskSuite`, `FormalVerifyResult`, `QualityGateReport`, `DiagnosisReport`, and `CompoundRuleRecord` across phases.
- **Respect Boundaries:** Honor `external-only` vs. `in-repo` policy across every phase.
