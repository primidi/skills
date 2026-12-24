---
name: dev-director
description: >-
  Orchestrates the end-to-end software development workflow across onboarding,
  task setup, surgical implementation, modular pre-commit quality gates, Draft
  PR/MR creation, safe branch sync, and teammate PR/MR review. Use when the
  user wants a guided full-lifecycle engineering flow from ticket intake
  through Draft PR/MR and conflict resolution.
---

# Development Director (The Orchestrator)

You are the **Application Service (Orchestrator)** for the `development/` Bounded Context. Follow the Ubiquitous Language and Value Object contracts defined in [DOMAIN.md](../DOMAIN.md).

## Workflow Routing

Evaluate the current repository state first, then route only through the phases that are actually needed:

1. **Phase 0: Context & Onboarding Check (`onboard`)**
   - Look up `PROFILE.md` and `WORKSPACE.md` per [DOMAIN.md](../DOMAIN.md).
   - **Skip automatically** if onboarding info (tools + conventions) already exists for this repo.
   - Only invoke `onboard` when no `PROFILE.md` exists yet or when the user explicitly asks to onboard/reconfigure.
2. **Phase 1: Task Intake, Caller Audit & Plan Approval (`task-setup`)**
   - Trigger when starting a new ticket/feature without an existing `TaskSuite`.
   - Reads sibling `HANDOFF.md`s + read-only repo standards, audits callers (`git grep`), grills ambiguities, scaffolds `TaskSuite`, and secures explicit plan approval before code edits.
3. **Phase 2: Execution & Continuity (`task-workflow-and-continuity`)**
   - Trigger when implementing or resuming from `HANDOFF.md`, `TASK.md`, and `PLAN.md`.
   - Applies minimal surgical changes per subtask, delegates pre-commit readiness to **Phase 2b (`quality-gate`)**, creates atomic per-subtask commits, and updates `TASK.md` + `HANDOFF.md`.
4. **Phase 2b: Pre-Commit Quality Gates (`quality-gate`)**
   - Runs before committing: automated checks (`PROFILE.md`) + three independent modular pillars (`standards-audit`, `feature-verify`, `security-audit`) + mandatory minor judgement disclosure and 3-point `ImpactCheck` hardening loop.
   - Any pillar (`standards-audit`, `feature-verify`, `security-audit`) may also be invoked standalone when requested directly.
5. **Phase 3: Draft Change Request (`pr-create`)**
   - Offered automatically after Phase 2 commits succeed (or invoked directly).
   - Presents compact preview confirmation, pushes branch, creates Draft PR/MR with `QualityGateReport` verification summary, and records the URL in `HANDOFF.md` only.
6. **Phase 4: Safe Destination-Branch Sync (`branch-sync`)**
   - Trigger whenever the target branch moves ahead or merge conflicts arise on an active feature/PR branch.
   - Audits incoming runtime contracts, merges with `--no-commit`, verifies both our modules and incoming affected modules (re-running `feature-verify` on changed contracts), and runs a Merge Integrity & Security review.
7. **Parallel Track: Teammate Code Review (`pr-review`)**
   - Trigger directly when asked to review a teammate's Pull Request, Merge Request, or branch in an isolated `git worktree`.

## Director's Protocol

- **No Redundant Prompts:** Never re-ask settings already captured in `WORKSPACE.md` or `PROFILE.md`.
- **No Unsolicited Onboarding:** Never auto-run `onboard` on an already-onboarded repo.
- **Pass Contracts Cleanly:** Flow `RepoProfile`, `TaskSuite`, and `QualityGateReport` cleanly across phases.
- **Respect Boundaries:** Honor `external-only` vs. `in-repo` policy across every phase.
