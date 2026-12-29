# Formal Verification Reference: Rubric, Engine Playbooks & Templates

Use this reference during [SKILL.md](SKILL.md) to classify risk accurately, choose the right engine, keep `external-only` repos clean, and emit a compact `FormalVerifyResult`.

---

## 1. 5-Signal Risk Rubric & Auto-Skip Rules

Evaluate `TASK.md`, `PLAN.md`, and `git diff --name-only <base>...HEAD`. Any **1 "Yes"** triggers `formal-verify`; **0 "Yes"** auto-skips with zero overhead.

| # | Risk Signal | Concrete Trigger Examples | Recommended Engine(s) |
| :-: | :--- | :--- | :--- |
| **1** | **Money / Precision / Conservation Math** | Interest, penalties, fees, taxes, discounts, currency conversions, ledger debits/credits, integer-rupiah parsing where off-by-1 or float drift breaks invariants | `Z3` (formula bounds) + `fast-check` (implementation) |
| **2** | **Multi-Step State Machine (3+ States)** | Entity lifecycle with forbidden transitions or terminal states (e.g., `PENDING -> APPROVED -> DISBURSED / REJECTED / CANCELLED`) | `Quint` (design + transitions) |
| **3** | **Concurrency / Retries / Multi-DB Sync** | Duplicate webhooks, idempotency keys, queues, optimistic locks, crash recovery, dual-DB handoffs (e.g., `pending_notifications.db -> iome.db`) | `Quint` (interleaving / crash traces) |
| **4** | **Security / Tenant / Privacy Boundary** | RBAC/ACL permission matrices, multi-tenant isolation rules, hard privacy invariants (e.g., offline-only release permissions, zero raw bank text in persistent DB) | `Z3` (policy matrix) + `ast-grep` (structural) |
| **5** | **Untrusted Input Parser / Serializer** | Bank notification/SMS parsers, CSV/Excel importers, financial payload decoders needing crash-free or round-trip guarantees | `fast-check` (fuzz + round-trip properties) |

### Explicit Auto-Skip Exclusions (Always `SKIPPED` unless user explicitly asks)
- Pure UI layout, CSS/styling, copy/labels, icons, spacing, or dark-mode polish.
- Simple single-table CRUD with no state-machine guards or financial calculations.
- Pass-through DTO fields, adding a display column/filter to an existing table, logging, config, or docs.
- Non-behavioral refactors outside `PROFILE.md` `formalVerify.criticalPaths`.

### Drift Check Rule (Phase 2b `quality-gate`)
Even if `PLAN.md` locked `Formal Verification: SKIP`, `quality-gate` checks `git diff --name-only <base>...HEAD` against `criticalPaths` and the 5 signals. If implementation drifted into a high-risk area, trigger `formal-verify` and record `Drift-triggered` in `FormalVerifyResult`.

---

## 2. Engine Playbooks (Tailored to TS / Node / Mobile Stacks)

Always select the **lightest** engine that proves or falsifies the target invariant.

### Engine A: `fast-check` (Executable Property-Based Invariants in TypeScript)
- **Best for:** Pure domain functions, money/rounding helpers, parsers, validators, idempotency helpers in Vitest or `node:test`.
- **High-value invariant patterns:**
  - *Conservation:* `sum(before) === sum(after)` (no rupiah created/destroyed).
  - *Non-negativity & Bounds:* `0 <= fee <= principal`, `Number.isSafeInteger(amountIdr)`.
  - *Idempotency:* `applyEvent(applyEvent(state, e), e) === applyEvent(state, e)`.
  - *Round-Trip / Lossless:* `parse(format(x)) === x`.
  - *Oracle / Differential:* `optimizedFn(x) === naiveReferenceFn(x)`.
- **Execution:**
  - Repo has `fast-check`: run targeted spec via `PROFILE.md` test command (`npx vitest run <prop-spec>` or `node --experimental-strip-types --test <prop-spec>`).
  - External-only (no `fast-check` in target repo): run from `<HOME_REPO>/tools/formal/` importing pure target modules read-only, or via `<HOME_REPO>/repos/<repo>/verify.mjs`.
- **Verdict mapping:** Passes N generated cases (default `numRuns: 500`–`2000`) -> **`BOUNDED_PASS`** (record `numRuns` and `seed`). Failure -> **`COUNTEREXAMPLE`** (record shrunk minimal input + seed).

### Engine B: `Z3` (SMT Solver via `z3-solver` JS/TS or Python)
- **Best for:** Proving mathematical inequalities, fee/interest tier continuity (no gaps/overlaps/negative net payout), and RBAC/tenant authorization rules across **all** possible inputs.
- **How a Z3 proof works:**
  1. Model the formula or policy rule as symbolic constraints.
  2. Assert the **negation** of the invariant (`NOT invariant`, i.e., "can any input break this rule?").
  3. Ask Z3 to solve:
     - **`unsat`** -> No breaking input exists anywhere in the domain -> **`PROVED`**.
     - **`sat`** -> Z3 outputs a concrete model (exact inputs that violate the rule) -> **`COUNTEREXAMPLE`**.
- **Storage (`external-only`):** Save script as `<HOME_REPO>/repos/<repo>/formal/<invariant>.z3.mjs` (or `.py`) for reusable rules, or `<contextHub>/<feature>/<task_id>/formal/<invariant>.z3.mjs` for one-off ticket checks.

### Engine C: `Quint` (Modern TLA+ State-Machine & Concurrency Model Checker)
- **Best for:** Multi-step business lifecycles (deposit origination -> approval -> disbursement -> maturity), duplicate/out-of-order webhooks, retry storms, and dual-DB crash recovery.
- **Typical commands:**
  - Typecheck spec: `quint typecheck <spec.qnt>`
  - Randomized trace simulation: `quint run <spec.qnt> --invariant=<inv> --max-samples=5000 --max-steps=20`
  - Bounded symbolic model check (Apalache backend, when installed): `quint verify <spec.qnt> --invariant=<inv> --max-steps=10`
- **Verdict mapping:**
  - `quint verify` completes with zero violations up to bound -> **`BOUNDED_PASS`** (or **`PROVED`** only if inductive/complete).
  - `quint run` completes `--max-samples` with zero violations -> **`BOUNDED_PASS`** (state exact samples & steps).
  - Trace violating invariant found -> **`COUNTEREXAMPLE`** (capture minimal step-by-step state trace).

---

## 3. External Tooling & Honest Fallback Policy

For `external-only` repos, keep formal engines installed **outside** work repositories (e.g., `<HOME_REPO>/tools/formal/` with `fast-check`, `z3-solver`, and `@informalsystems/quint`, or global CLI).

If a selected engine is not installed:
1. Check whether an installed lighter engine still meaningfully checks the invariant (e.g., `fast-check` fuzzing a state machine when `quint` is absent). If yes, run it and explicitly disclose the downgrade in `FormalVerifyResult`.
2. If no suitable engine is available, **do not** fake a pass—emit `SKIPPED (tooling unavailable: <engine>)` with the exact external install command (e.g., `npm i -D fast-check z3-solver @informalsystems/quint` inside `<HOME_REPO>/tools/formal/`) and ask the user whether to install or waive.

---

## 4. `FormalVerifyResult` Output Template

Keep compact (`≤ 250` words) so it embeds cleanly into `QualityGateReport` and `HANDOFF.md`:

```markdown
## Formal Verify Result
- **Trigger:** `<Layer 1 criticalPaths | Layer 2 Signal #1,#2 | PLAN.md lock | Drift-triggered | Manual | Auto-skipped (0/5 signals)>`
- **Mode & Engine:** `<design-model | code-property | smt-proof>` via `<quint | z3 | fast-check | none>`
- **Verdict:** `<PROVED | BOUNDED_PASS (<bounds/samples>) | COUNTEREXAMPLE | SKIPPED (<reason>)>`
- **Invariants Checked:**
  - `<Invariant 1 — e.g. netPayout >= 0 and conserves principal + interest - penalty>` — `<PROVED | BOUNDED_PASS | COUNTEREXAMPLE>`
- **Counterexamples:** `<none | exact minimized input / step trace + file:line>`
- **Spec Artifacts:** `<external path(s) or none>`
- **Compound Candidate:** `<none | minimized counterexample -> Tier 2 regression test / Tier 1 ast-grep>`
```
