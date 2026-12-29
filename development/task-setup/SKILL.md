---
name: task-setup
description: >-
  Interactive task intake, pre-design caller audit, and workspace initialization
  skill. Reads WORKSPACE.md, PROFILE.md, sibling HANDOFF.md files, and repo
  standards, audits downstream callers via git grep, grills ambiguities,
  scaffolds the 3-document TaskSuite (TASK.md, PLAN.md, HANDOFF.md), secures
  explicit plan approval, and proposes a convention-compliant git branch. Use
  when starting a ticket or feature without an existing TASK.md.
---

# Task Setup & Initialization

Initialize a standardized `TaskSuite` (`TASK.md`, `PLAN.md`, `HANDOFF.md`) for any new feature or ticket using the contracts in [DOMAIN.md](../DOMAIN.md).

## 1. Load Config & Discover Sibling Context

1. Resolve `PROFILE.md` and `WORKSPACE.md` per [DOMAIN.md](../DOMAIN.md). If no `PROFILE.md` exists, briefly suggest running `onboard` once (or collect only minimal missing inputs). Never re-run `onboard` if `PROFILE.md` already exists.
2. Scan sibling `HANDOFF.md` files under `<contextHub>/<feature>/` (if any) to inherit active base branches, shared patterns, and cross-ticket contracts.
3. Read `PROFILE.md`'s `readOnlyStandards` (e.g., `AGENTS.md`, `.agents/skills/*`, `docs/adr/*`) and any external `GOTCHAS.md` without modifying repo harness files in `external-only` mode.

## 2. Optional Research Pass (RPI), Caller Audit & Grilling

1. **Source Requirements:** Gather ticket metadata/ACs from the configured PM platform, doc tool / local FSD (using `.misc/*` assets if `manual-export-fallback`), hybrid (recommended when both exist), or manual input.
2. **Optional Read-Only Research Pass (RPI — Complex/Unfamiliar Tickets Only):** When a ticket spans unfamiliar modules or subtle invariants, launch one read-only `research` subagent before drafting `PLAN.md` to emit a compact **`ResearchSummary`** (≤ 300 words: entry points, data/control flow, invariants, existing test seams, and downstream callers). Skip on small or familiar tasks to keep context lean.
3. **Caller Audit (`git grep`):** Before proposing changes to any existing function, repository, DTO, or shared module, run `git grep` to identify downstream callers and verify blast radius.
4. **Structured Intake Grilling:** Surface only genuine ambiguities not settled by `PROFILE.md` or the spec using concise multiple-choice options:
   - Task folder destination (`<contextHub>/<feature>/<task_id>/` recommended for cross-repo / `external-only`; repo-local only when `in-repo`).
   - Branching strategy when a multi-repo parent has multiple subtasks in this repo (`feat/<parent_task_id>` + atomic per-subtask commits vs. per-subtask branches).
   - Edge-case HTTP/UI behavior, validation strictness, or ambiguous contract rules.

## 3. Scaffold the 3-Document `TaskSuite`

Create three files in the confirmed task folder:

1. **`TASK.md`** — Canonical source of truth: ticket metadata & URL, description, Acceptance Criteria checkboxes, spec/FSD/asset links, API/schema summary, and layer-divided Subtask Registry (BE / FE / Mobile).
2. **`PLAN.md`** — Technical blueprint: goal & minimal-change strategy, optional `ResearchSummary`, `git grep` caller audit summary, vertical tracer-bullet slice roadmap (for cross-layer ACs), target files/diffs, a 1-line **`Formal Verification`** decision (`YES (<engine> — <reason>)` | `SKIP (<reason>)` using `formal-verify`'s 3-layer gate), and verification plan (`PROFILE.md` commands + `quality-gate` pillars).
3. **`HANDOFF.md`** — Live session tracker: active branch, base/target branch, subtask progress matrix (Status, Commit SHA, Verified), `QualityGateReport` / `MergeSyncReport` slots, PR/MR link slot, blockers, and immediate next action.

## 4. Plan Approval Gate & Branch Proposal

- If `PLAN.md` marks `Formal Verification: YES` for a multi-step state machine, concurrency/dual-DB sync, or critical financial/permission rule, offer a quick Design-Mode **`formal-verify`** pass (`Quint` / `Z3`) before finalizing `PLAN.md` so design flaws are fixed pre-code.
- Present `PLAN.md` and confirmed decisions for **explicit user approval** before editing production code; revise strictly on user comments.
- Propose a git branch following `PROFILE.md` / `WORKSPACE.md` (no slug enrichment).
- Once approved and scaffolded, hand off execution to `task-workflow-and-continuity`.
