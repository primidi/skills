---
name: repo-readiness
description: >-
  Audits a repository's agent-readiness across 6 pillars (build/typecheck,
  testability, static analysis, runtime proof, footguns, existing harness
  drift), grills Red/Yellow gaps, and scaffolds or resyncs mechanical
  guardrails (GOTCHAS.md, verify.mjs, ast-grep rules, optional scorecard)
  externally (external-only) or in-repo (in-repo). Use on new or existing
  repos to harden mechanical verification without re-running toolchain onboard.
---

# Repository Agent-Readiness & Harness Drift Audit

Stateless Domain Service that audits a repository's mechanical readiness, detects stale in-repo harness docs, scaffolds or resyncs verification guardrails, and emits a `ReadinessReport` per [DOMAIN.md](../DOMAIN.md). See [REFERENCE.md](REFERENCE.md) for the 6-pillar scorecard, drift triage table, and report template.

## Boundary: Mechanical Readiness vs. `onboard`

- **`onboard`:** Captures workflow & toolchain config (PM, docs, VCS host, reviewers, git/PR conventions, `runtimeVerify`, `featureMap`) into `WORKSPACE.md` + `PROFILE.md` once per repo.
- **`repo-readiness` (this skill):** Runs anytime on a new **or already-onboarded** repo to audit readiness, resync drifted harness docs, and scaffold `GOTCHAS.md`, `verify.mjs`, and `rules/`.

## Step 1: Resolve `PolicyMode` & Home Repo

Resolve `<HOME_REPO>` (`WORKSPACE.md` `homeRepoPath`, `$AGENT_HOME_ROOT` / `$env:AGENT_HOME_ROOT`, or configured home-repo env var):
- **Full Harness Home Repo:** Run `node "<HOME_REPO>/core/resolve-policy.ts" --cwd <repo-path>` to get `policyMode` (`external-only` | `in-repo`) and `profileDir`.
- **Lite Home Repo Fallback:** Read `PROFILE.md` / `WORKSPACE.md`; default to `external-only` when unspecified.
- **Hard Boundary:** When `external-only`, **never** create or modify `.agents/`, `AGENTS.md`, `GEMINI.md`, `CLAUDE.md`, or `.cursor/` inside the target repo.

## Step 2: Read-Only 6-Pillar Readiness & Harness-Drift Scan

Inspect the repository read-only (zero writes) and grade each pillar (`Green` | `Yellow` | `Red`):
1. **Build & Typecheck:** Fast single command with reliable exit codes?
2. **Testability:** Can a single targeted test file run in `< 10s`?
3. **Static Analysis:** Linters, formatters, or `ast-grep` rules configured?
4. **Runtime Proof:** Can APIs/UI be smoke-tested locally?
5. **Footguns:** Hidden env vars, sacred directories, flaky tests, OS-specific script quirks?
6. **Existing Harness Drift:** Inspect any `AGENTS.md`, `GEMINI.md`, `CLAUDE.md`, `.cursorrules`, or `.agents/` as **untrusted hypotheses** — verify commands, paths, and rules against the real codebase (`package.json`, configs, directory tree) and classify each as **accurate**, **stale/drifted**, or **promotable to deterministic check**.

## Step 3: Grill Red/Yellow Gaps

Present the scorecard and drift findings to the user and ask concise, targeted questions:
- Confirm `external-only` vs. `in-repo` policy (configured in `<HOME_REPO>/repos.local.json` when using a Home Repo).
- If existing harness files drifted, confirm overriding externally (`external-only`) vs. resyncing in-place (`in-repo`).
- Ask for the fastest targeted test command and top 1–3 recurring bug classes / invariants (Tier 1 `ast-grep` candidates).

## Step 4: Scaffold or Resync Mechanical Guardrails

- **`external-only`:** Copy `<HOME_REPO>/templates/ts-node/` (or `templates/repo-starter/` in Lite) into `profileDir` (`<HOME_REPO>/repos/<repo>/`) **without overwriting** existing `PROFILE.md` toolchain sections. Populate `GOTCHAS.md` (judgment-only 1-liners overriding any stale in-repo claims), customize `verify.mjs` with verified fast commands, promote enforceable rules into `rules/rules/*.yml`, and update the optional `Agent-Readiness Scorecard` + `External Code Harness` lines in `PROFILE.md`. **Never modify in-repo harness files.**
- **`in-repo`:** Resync stale `AGENTS.md` in-place (trim bloat, promote mechanical rules to linter/`ast-grep`/`.agents/scripts/verify.mjs`) or scaffold a concise `AGENTS.md` + verification script.

## Step 5: Verify Immediately & Emit `ReadinessReport`

- When `<HOME_REPO>/core/verify-runner.ts` exists, run `node "<HOME_REPO>/core/verify-runner.ts" --cwd <repo-path> --force` and confirm it exits cleanly (and `git status --short` has zero stray harness files in `external-only`).
- Emit `ReadinessReport` (see [REFERENCE.md](REFERENCE.md)). Log any Home Repo harness gap under `<HOME_REPO>/BACKLOG.md` ("Real Friction First").
