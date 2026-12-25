---
name: standards-audit
description: >-
  Audits local working-tree and branch changes along two independent axes —
  repository coding standards and specification compliance — separating hard
  violations from minor judgement calls. Use before committing your own branch
  or when asked to self-review local changes against repo conventions and ACs
  (do not use for reviewing a teammate's remote PR/MR; use pr-review instead).
---

# Local Standards & Spec Audit

Stateless Domain Service that audits your own local changes (`<base>...HEAD` + unstaged/staged diff) and emits a `StandardsAuditResult` per [DOMAIN.md](../DOMAIN.md). See [REFERENCE.md](REFERENCE.md) for exact subagent prompts.

## 1. Pin Diff & Gather Sources

1. Load `PROFILE.md` (`readOnlyStandards`, default target branch) and active `HANDOFF.md` / `TASK.md`.
2. Pin the base branch (`HANDOFF.md` base branch → `PROFILE.md` default target → repo default). Capture:
   - Committed diff: `git diff <base>...HEAD`
   - Uncommitted diff (if any): `git diff` + `git diff --cached`
   - Commit log: `git log <base>..HEAD --oneline`
3. Collect read-only standards files (`AGENTS.md`, `CLAUDE.md`, `.agents/skills/*`, `CONTRIBUTING.md`, `docs/adr/*`, external `GOTCHAS.md`).
4. Collect spec sources (`TASK.md` ACs, linked `FSD.md` / ticket description). If none exist, note `"No spec available"` and skip the Spec axis honestly.

## 2. Mechanical Boundary & Two Parallel Semantic Axes

- **Single Mechanical Runner Boundary:**
  - **Under `quality-gate`:** **Reuse** Step 1's verified mechanical output (`verify-runner.ts` / `ast-grep` / linters / typecheck) — do **not** re-run mechanical checks; focus 100% on semantic rules, ADRs, `GOTCHAS.md`, and Spec fidelity.
  - **Standalone invocation only:** Run `<HOME_REPO>/core/verify-runner.ts`, `ast-grep`, or `PROFILE.md` lint/typecheck first (Lite fallback) so LLM tokens stay reserved for semantic checks tools cannot enforce.

Launch two fresh read-only (`research`) subagents in parallel so neither axis pollutes the other (see prompts in [REFERENCE.md](REFERENCE.md)):
1. **Standards Axis (`Standards Auditor`):** Checks documented repo rules, ADRs, external `GOTCHAS.md`, minimal-diff discipline, and high-signal maintainability smells. Skips anything already enforced by linter, `ast-grep`, formatter, or compiler.
2. **Spec Compliance Axis (`Spec Auditor`):** Maps every Acceptance Criterion and FSD contract line to the diff. Reports missing/partial requirements, wrong behavior/edge cases, and unrequested scope creep.

> **Token Guardrail:** Hard-cap each subagent reply to **≤ 350 words** with exact `file:line` citations only.

## 3. Emit `StandardsAuditResult` (Zero Silent Suppression)

Present the two axes side by side without merging them:
- **Standards — Hard Violations** (rule citation + `file:line`)
- **Standards — Minor Judgement Calls** (MUST be listed explicitly even when Hard Violations = 0)
- **Spec — Missing / Wrong / Edge-Case Gaps** (quote spec line + `file:line`)
- **Spec — Scope Creep** (unrequested changes outside ACs)
