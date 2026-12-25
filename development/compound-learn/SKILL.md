---
name: compound-learn
description: >-
  Turns a real bug catch, hard standard violation, verification retry, or PR/MR
  review comment into a permanent, deterministic check using the 4-tier
  Inverted Trust Pyramid (ast-grep/lint -> regression test -> workflow/hook
  guardrail -> 1-line GOTCHAS.md + BACKLOG.md). Use after a real catch,
  diagnosis, failed gate, or recurring review comment—never on clean runs.
---

# Compound Learn (Inverted Trust Pyramid)

Stateless Domain Service that converts real failures into durable checks and emits a `CompoundRuleRecord` per [DOMAIN.md](../DOMAIN.md). See [REFERENCE.md](REFERENCE.md) for tier templates, proof commands, and output format.

## 1. Resolve Home Repo & `PolicyMode`

Resolve `<HOME_REPO>` from `WORKSPACE.md` (`homeRepoPath`), `$AGENT_HOME_ROOT` / `$env:AGENT_HOME_ROOT`, or any configured home-repo env var:
- **Full Harness Home Repo:** Run `node "<HOME_REPO>/core/resolve-policy.ts" --cwd <repo-path>` to obtain `policyMode` (`external-only` | `in-repo`) and `profileDir`.
- **Lite Home Repo Fallback:** Read `PROFILE.md` (`policyMode`) and `WORKSPACE.md` directly; default to `external-only` when unspecified.
- **Boundary Rule:** In `external-only` repos, **never** write `.agents/`, `AGENTS.md`, `CLAUDE.md`, `sgconfig.yml`, or scratch files inside the target repository.

## 2. Classify on the 4-Tier Escalation Ladder

Always choose the **lowest (most deterministic) tier** that catches the failure class:

1. **Tier 1 (`1-static-ast` — Static / AST Rule, Best):** Catchable structurally or syntactically (banned API, unsafe cast, wrong import, missing guard/wrapper).
   - `external-only` (Full Harness): Add an `ast-grep` YAML rule under `<profileDir>/rules/rules/<rule-id>.yml`.
   - `in-repo`: Add a rule to the repo's linter, typechecker config, or `sgconfig.yml`.
   - *(Lite Home Repo without `ast-grep`: escalate to Tier 2 or log a `harness-backlog` entry if static tooling is missing.)*
2. **Tier 2 (`2-regression-test` — Behavioral Regression Check):** Requires runtime/business logic -> add a focused unit/integration regression test in the repo's test suite (or a smoke assertion in `<profileDir>/verify.mjs` for Full Harness `external-only`).
3. **Tier 3 (`3-workflow-hook` — Workflow / Safety Guardrail):** Unsafe command, forbidden file write, or boundary breach -> add a deterministic check to `<HOME_REPO>/core/audit-check.ts` (Full Harness) or the repo's hook config (`in-repo`).
4. **Tier 4 (`4-gotcha-prose` — Last Resort Prose):** Only when genuine judgment is required -> append **one concise line** to `<profileDir>/GOTCHAS.md` (or repo `AGENTS.md` if `in-repo`).
- **Harness Friction (`harness-backlog`):** If the gap belongs to the Home Repo harness itself rather than the target repo, append an entry (`Observed On`, `Concrete Friction`, `Proposed Minimal Fix`) to `<HOME_REPO>/BACKLOG.md`.

## 3. Prove `fail-on-bad-pass-on-good` (Mandatory)

Never declare a check complete without proving it fires on bad code and stays quiet on fixed code:
- **Tier 1:** Run `ast-grep scan --config <sgconfig.yml>` (or repo linter) against a minimal violating snippet (must exit **non-zero** / report match) and the fixed snippet (must exit **zero**), then scan the target repo.
- **Tier 2:** Confirm the regression test **fails** against unpatched behavior and **passes** with the fix.
- **Tier 3:** Execute `audit-check.ts` (or hook) with a violating payload (must block / non-zero) and a clean payload (must pass / zero).
- **Tier 4 / Backlog:** Confirm the rule is ≤ 1 actionable line with zero duplication of existing `GOTCHAS.md` / `BACKLOG.md` entries.
- **Full Harness Final Check:** When `<HOME_REPO>/core/verify-runner.ts` exists, run `node "<HOME_REPO>/core/verify-runner.ts" --cwd <repo-path> --force` and confirm `git status` has zero stray harness files in `external-only` repos.

## 4. Emit `CompoundRuleRecord`

Report `triggerSource`, `policyMode`, `tier`, `artifactPath`, and verified `proofResult` (`fail-on-bad-pass-on-good`) using the template in [REFERENCE.md](REFERENCE.md).
