---
name: quality-gate
description: >-
  Coordinates pre-commit verification on local branch changes by running
  automated checks, orchestrating three modular pillars (standards-audit,
  feature-verify, security-audit), disclosing all minor judgement calls,
  running a 3-point breaking-change impact matrix before hardening, and
  re-verifying affected checks. Use before committing local changes or when the
  user asks to verify readiness before commit or push.
---

# Pre-Commit Quality Gate (Coordinator)

Orchestrates pre-commit readiness on the current branch and produces a `QualityGateReport` per [DOMAIN.md](../DOMAIN.md). See [REFERENCE.md](REFERENCE.md) for the Impact Matrix and report format.

## 1. Automated Verification First (Single Run)

Load `PROFILE.md` (`verificationCommands`, `preCommitGates`, `policyMode`).
- Run targeted tests → full affected service/module tests → typecheck → lint **once** upfront.
- Fix any red tests, type errors, or lint errors before invoking the verification pillars (avoids wasted review/probe tokens on broken code).

## 2. Run Enabled Verification Pillars

Invoke each enabled pillar from `PROFILE.md` (default: all three enabled; skip irrelevant layers cleanly):
1. **`standards-audit`** — Parallel Standards + Spec Compliance diff audit (returns `StandardsAuditResult`).
2. **`feature-verify`** — Live feature verification: Browser on `localhost` for Frontend, real HTTP API requests for Backend (returns `FunctionalVerifyResult`).
3. **`security-audit`** — Security + `external-only` clean-tree audit (returns `SecurityAuditResult`).

> **Token Guardrail:** Keep pillar outputs compact (`file:line` evidence, 1-line probe tables, ≤ 350 words per subagent). Skip browser/HTTP probes for layers untouched by the diff.

## 3. Transparent Judgement Triage & Hardening Loop

1. **Mandatory Disclosure:** Always list **every** hard violation AND **every** minor judgement call from `standards-audit` and `security-audit`. Never collapse a review to *"0 hard violations"*.
2. **3-Point Breaking-Change & Contract Impact Matrix:** Before applying *any* review or hardening suggestion, evaluate it against:
   - **(a) Task Acceptance Criteria** (`TASK.md`)
   - **(b) Spec / FSD Contract** (response shape, status codes, UI contract)
   - **(c) Repo-Wide Callers** (`git grep` downstream consumers)
3. **Selective Hardening:**
   - **Must fix:** All hard standard violations, spec bugs, failed functional probes, and Critical/High security findings.
   - **Apply only if safe & non-breaking:** Minor judgement calls that pass all 3 impact checks with low blast radius.
   - **Explicitly skip:** High-blast-radius shared refactors, spec-breaking changes, or `[Pre-existing / Out-of-Scope]` findings in untouched baseline files (record `Skipped + reason` as follow-up).
4. **Targeted Re-Verification:** If any code changed during hardening, re-run only the affected automated checks and affected pillars until clean.

## 4. Emit `QualityGateReport`

Output exact command results, verbatim counts, the 3-state `feature-verify` verdict (with live vs. mocked collaborators), security summary, and the judgement triage table so `task-workflow-and-continuity` can unlock atomic commits and update `HANDOFF.md`.
