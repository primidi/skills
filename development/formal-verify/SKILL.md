---
name: formal-verify
description: >-
  Applies pragmatic, risk-triggered formal verification (Quint/TLA+ state-machine
  and concurrency model checking, Z3 SMT constraint proving, and fast-check
  property-based invariants) to high-stakes logic such as financial math,
  multi-step status machines, retries/dual-DB sync, security/privacy boundaries,
  and untrusted parsers, while auto-skipping routine UI and CRUD work. Use
  during task-setup design checks, as an optional quality-gate pillar, or when
  asked to formally verify invariants or edge cases.
---

# Pragmatic Formal Verification

Stateless Domain Service that proves or stress-tests critical invariants and emits a `FormalVerifyResult` per [DOMAIN.md](../DOMAIN.md). See [REFERENCE.md](REFERENCE.md) for the 5-signal rubric, engine playbooks (`fast-check`, `Z3`, `Quint`), fallback policy, and report template.

## 1. 3-Layer Trigger & Auto-Skip Gate

Evaluate in order before running any engine—**never** waste time modeling routine UI or CRUD:

1. **Layer 1 — `PROFILE.md` Policy & `criticalPaths` (Deterministic):**
   - Load `PROFILE.md` (`preCommitGates.formalVerify`, `formalVerify.criticalPaths`, `policyMode`) and resolve `<HOME_REPO>`.
   - If `formalVerify` is `disabled` -> emit `SKIPPED (disabled in PROFILE.md)` unless explicitly requested by the user.
   - If any target file in `PLAN.md` (Design Mode) or `git diff --name-only <base>...HEAD` (Code Mode) matches `criticalPaths` -> **Trigger**.
2. **Layer 2 — 5-Signal Risk Rubric (`auto` fallback):**
   - Trigger if **≥ 1** applies: **(1)** money/precision/conservation math, **(2)** 3+ state workflow with forbidden transitions, **(3)** concurrency/webhooks/retries/multi-DB sync, **(4)** RBAC/tenant/privacy invariant, **(5)** untrusted input parser/serializer.
   - Auto-skip (`SKIPPED — no high-risk invariants`) for pure UI/styling/copy, simple single-table CRUD, pass-through DTO/column wiring, logging, or docs.
3. **Layer 3 — `PLAN.md` Decision Lock & Drift Check:**
   - Reuse the approved `Formal Verification` decision from `PLAN.md`.
   - In `quality-gate`, if `PLAN.md` marked `SKIP` but the actual `git diff` touched a `criticalPath` or triggered a Layer 2 signal, trigger automatically and note the scope drift.

## 2. Select Mode & Lightest Sufficient Engine

Pick the lightest engine that matches the risk class (never attempt full-codebase theorem proving like Coq/Lean on app glue):
- **Design Mode (Phase 1 `task-setup`, pre-code):** Run **`Quint`** (multi-step state machines, webhooks, dual-DB crash recovery) or **`Z3`** (financial formulas, tier bounds, RBAC/tenant matrices) against `PLAN.md` invariants. Fix `PLAN.md` if a counterexample appears *before* editing code.
- **Code / Invariant Mode (Phase 2b `quality-gate` or standalone):** Run **`fast-check`** property tests (Vitest / `node:test`) on pure TypeScript logic, **`Z3`** proofs on extracted formulas/rules, or **`Quint`** checks on updated state-machine specs.
- **Honest Tooling Fallback:** If the preferred engine is missing locally or under `<HOME_REPO>/tools/formal/`, downgrade only if a lighter installed engine still covers the invariant (disclose it), or report `SKIPPED (tooling unavailable)` with the exact install command. Never fabricate proof results.

## 3. Storage Boundaries (`external-only` Compliance)

- **`external-only` repos:** Store persistent repo-wide models (`*.qnt`, `*.z3.mjs`) in `<HOME_REPO>/repos/<repo>/formal/` and ticket-scoped specs/logs in `<contextHub>/<feature>/<task_id>/formal/` (or `<artifactDir>/scratch/formal/`). Never leave untracked formal specs or scratch files inside the target repo.
- **`fast-check` tests:** Place in the repo's test suite only when `fast-check` is already a repo dependency or approved in `PLAN.md`; otherwise execute externally via `<HOME_REPO>/tools/formal/` or `verify.mjs`.
- **`in-repo` repos:** Specs may live in the repo's configured spec/test directory.

## 4. Counterexamples & Emit `FormalVerifyResult`

1. Report an honest 4-state verdict using [REFERENCE.md](REFERENCE.md):
   - **`PROVED`** — exhaustive check (`Z3` `unsat` / complete state-space check) found zero invariant violations.
   - **`BOUNDED_PASS`** — bounded check (`fast-check` N runs / `Quint` bounded steps & traces) found zero violations; state exact bounds/samples.
   - **`COUNTEREXAMPLE`** — concrete failing input or trace found (**blocks commit** until fixed and re-verified).
   - **`SKIPPED`** — auto-skipped (0/5 signals) or tooling unavailable (state exact reason).
2. **Compound Loop:** Every real `COUNTEREXAMPLE` caught on production logic is a `compound-learn` candidate—convert the minimized counterexample into a permanent Tier 2 regression test (or Tier 1 `ast-grep` rule when structural).
