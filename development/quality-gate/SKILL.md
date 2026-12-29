---
name: quality-gate
description: >-
  Coordinates pre-commit verification on local branch changes by running
  automated checks, orchestrating modular verification pillars
  (standards-audit, feature-verify, security-audit, and opt-in risk-triggered
  formal-verify), disclosing all minor judgement calls,
  running a 3-point breaking-change impact matrix before hardening, and
  re-verifying affected checks. Use before committing local changes or when the
  user asks to verify readiness before commit or push.
---

# Pre-Commit Quality Gate (Coordinator)

Orchestrates pre-commit readiness on the current branch and produces a `QualityGateReport` per [DOMAIN.md](../DOMAIN.md). See [REFERENCE.md](REFERENCE.md) for the Impact Matrix and report format.

## 1. Automated Verification First (Single Mechanical Runner)

Step 1 is the **single mechanical execution point** for the entire pre-commit flow. Load `PROFILE.md` (`verificationCommands`, `preCommitGates`, `policyMode`) and resolve `<HOME_REPO>` (`WORKSPACE.md` `homeRepoPath` or `$AGENT_HOME_ROOT` / `$env:AGENT_HOME_ROOT`):
- **Full Harness Home Repo (when present):** Run `node "<HOME_REPO>/core/verify-runner.ts" --cwd <repo-path>` (per-repo `verify.mjs`, `ast-grep` rules, typecheck, lint) and check modified/untracked `git status --short` entries with `node "<HOME_REPO>/core/audit-check.ts" --cwd <repo-path> --target <path>` (`external-only` boundary compliance) **once** here.
- **Lite Fallback:** Run `PROFILE.md` targeted tests -> full affected service/module tests -> typecheck -> lint **once** upfront.
- Fix any red tests, AST rule violations, type errors, or lint errors before invoking the pillars. Pass this green mechanical summary to Step 2 so the pillars **reuse** it instead of re-running mechanical checks.

## 2. Run Enabled Verification Pillars

Invoke each enabled pillar from `PROFILE.md` (default: first three enabled, `formal-verify` set to `auto`; skip irrelevant layers cleanly), passing Step 1's verified mechanical output so pillars focus strictly on semantic/live verification:
1. **`standards-audit`** — Parallel semantic Standards + Spec Compliance diff audit (reuses Step 1 mechanical output; returns `StandardsAuditResult`).
2. **`feature-verify`** — Live feature verification: Browser on `localhost` for Frontend, real HTTP API requests for Backend (returns `FunctionalVerifyResult`).
3. **`security-audit`** — Semantic Security + `external-only` clean-tree audit (reuses Step 1 `audit-check.ts` / `ast-grep` output; returns `SecurityAuditResult`).
4. **`formal-verify` (Risk-Triggered / Opt-In)** — Runs only when `PROFILE.md` `criticalPaths`, `PLAN.md` lock, or the 5-signal risk rubric matches (money math, 3+ state machines, concurrency/dual-DB sync, security/privacy boundaries, untrusted parsers); auto-skips (`SKIPPED`) on routine UI/CRUD (returns `FormalVerifyResult`).

> **Token Guardrail:** Keep pillar outputs compact (`file:line` evidence, 1-line probe tables, ≤ 350 words per subagent). Skip browser/HTTP probes for layers untouched by the diff.

## 3. Transparent Judgement Triage & Hardening Loop

1. **Mandatory Disclosure:** Always list **every** hard violation AND **every** minor judgement call from `standards-audit` and `security-audit`. Never collapse a review to *"0 hard violations"*.
2. **3-Point Breaking-Change & Contract Impact Matrix:** Before applying *any* review or hardening suggestion, evaluate it against:
   - **(a) Task Acceptance Criteria** (`TASK.md`)
   - **(b) Spec / FSD Contract** (response shape, status codes, UI contract)
   - **(c) Repo-Wide Callers** (`git grep` downstream consumers)
3. **Selective Hardening:**
   - **Must fix:** All hard standard violations, spec bugs, failed functional probes, formal verification `COUNTEREXAMPLE`s, and Critical/High security findings.
   - **Apply only if safe & non-breaking:** Minor judgement calls that pass all 3 impact checks with low blast radius.
   - **Explicitly skip:** High-blast-radius shared refactors, spec-breaking changes, or `[Pre-existing / Out-of-Scope]` findings in untouched baseline files (record `Skipped + reason` as follow-up).
4. **Targeted Re-Verification:** If any code changed during hardening, re-run only the affected automated checks and affected pillars until clean.

## 4. Emit `QualityGateReport` & Conditional Compounding

1. Output exact command results, verbatim counts, the 3-state `feature-verify` verdict (with live vs. mocked collaborators), security summary, and the judgement triage table so `task-workflow-and-continuity` can unlock atomic commits and update `HANDOFF.md`.
2. **Conditional `compound-learn` Prompt (Non-Blocking):** Populate `compoundCandidates[]` and briefly offer to run **`compound-learn`** **ONLY** if a real hard violation, failed functional probe, formal `COUNTEREXAMPLE`, Critical/High security finding, or verification retry occurred during this run. **Stay completely silent on clean runs.**
