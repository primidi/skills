---
name: onboard
description: >-
  Onboards an individual repository's workflow and toolchain profile by probing
  plugins/MCPs/CLIs (PM, docs with access checks, VCS host) and capturing
  branching/commit/PR-MR conventions, verification commands, runtimeVerify,
  optional featureMap, pre-commit gates, and repo reviewers into WORKSPACE.md
  and repos/<repo>/PROFILE.md. Use ONLY when a repository has no onboarding
  profile yet or when explicitly asked to reconfigure; NEVER invoke
  automatically once onboarded.
---

# Repository & Toolchain Onboarding

Interactively onboard **one target repository's workflow & toolchain profile**, producing `WORKSPACE.md` (if new) and `<repo>/PROFILE.md` consumed by all `development/` skills.

See [REFERENCE.md](REFERENCE.md) for CLI probe commands and `WORKSPACE.md` / `PROFILE.md` templates.

## Boundary: Clean Split with `home-repo-init` & `repo-readiness`

- **`home-repo-init`:** Runs once per engineer to bootstrap `<HOME_REPO>` (`Lite` or `Full Harness`).
- **`onboard` (this skill):** Runs once per target repo to capture PM/Docs/VCS tools, conventions, reviewers, `runtimeVerify`, optional `featureMap`, and `preCommitGates` into `PROFILE.md`.
- **`repo-readiness`:** Runs anytime (right after `onboard` or on an existing repo) for 6-pillar agent-readiness scanning, existing-harness drift resync, and mechanical scaffolding (`GOTCHAS.md`, `verify.mjs`, `rules/`).

## Step 0: Guard — Do Not Re-Onboard Automatically

Check for an existing `PROFILE.md` (Home Repo `<HOME_REPO>/repos/<repo>/PROFILE.md`, Global Context Hub `<CONTEXT_HUB>/_repos/<repo>/PROFILE.md`, or in-repo `.agents/PROFILE.md`).
- If `PROFILE.md` already contains tools and conventions for this repo, **STOP immediately** unless the user explicitly asked to re-onboard or update fields. (If the user only wants readiness checks or `verify.mjs`/`rules/`, route to **`repo-readiness`** instead.)

## Step 1: Resolve Home Repo, Storage & `PolicyMode`

Inspect the environment (`git remote -v`, existing `WORKSPACE.md`, `$AGENT_HOME_ROOT` / `$env:AGENT_HOME_ROOT` or configured home-repo env var).
- If the user wants a Home Repo and none exists yet, **suggest running `home-repo-init` first** before onboarding individual repos; do not duplicate Home Repo scaffolding here.
- Confirm storage location (`Home Repo`, `Global Context Folder`, or `In-Repo`) and `PolicyMode` (`external-only` default vs. `in-repo`). If `WORKSPACE.md` exists, **inherit** its global defaults and skip re-asking global questions.
- Record any existing in-repo standards files (`AGENTS.md`, `CLAUDE.md`, `.agents/skills/*`, `docs/adr/*`) under `readOnlyStandards` (read-only when `external-only`).

## Step 2: Probe Toolchain (PM, Docs, VCS Host)

1. **PM Platform:** Probe installed MCPs, plugins, and CLIs (ClickUp, Jira, Linear, GitHub/GitLab Issues, Local Markdown) and confirm.
2. **Documentation Tools:** Probe doc tools (Notion, Obsidian, Confluence, Google Docs, Local Markdown) and verify read access; if restricted, set `accessStatus: manual-export-fallback` (`<contextHub>/<feature>/FSD.md` + `.misc/`).
3. **VCS Host & Optional API Client:** Detect host from `git remote -v`, probe CLI/plugin + auth (`gh auth status` / `glab auth status`), and offer install/auth steps if missing. Optionally probe local API client tooling (`bru --version` / `@usebruno/mcp`, `inso --version`, `ffmpeg -version`) if the repo has a Backend/Full-Stack layer.

## Step 3: Conventions, Verification, Runtime & Optional `featureMap`

Confirm (inheriting `WORKSPACE.md` defaults where present):
1. **Branching, Commits & PR/MR:** Branching (`feat/<parent_task_id>` or `feat/<subtask_id>`, no slug enrichment), conventional commits, Draft PR/MR default, title normalization, preview confirmation, and `HANDOFF.md`-only URL writeback.
2. **Verification Commands:** Targeted test, full service/repo test, typecheck, lint (or external harness path if already configured).
3. **Runtime Verification (`feature-verify`):** `layer`, `devCommand`, `baseUrl`, `healthcheck`, `authNote`, `backendMutability` (`local-disposable` | `shared-staging` | `mocked`), **`proofCapture`** (`auto` | `screenshot` | `gif` | `video` | `off`, `maxSizeMb`, optional `redactSelectors`), optional **`apiClient`** (`bruno` | `insomnia` | `newman` | `none`, `interface`, `collectionPath`, `defaultEnv`, `skipHeaders`), plus an optional starter **`featureMap`** (core routes/endpoints → source files → verification probes).
4. **Pre-Commit Gates (`quality-gate`):** Toggle `standardsAudit`, `featureVerify`, and `securityAudit` (all `enabled` by default).

## Step 4: Repository Reviewers, Persist & Optional Handoff

1. Query repo members via VCS CLI/API (see [REFERENCE.md](REFERENCE.md)) to select default reviewer(s), falling back to manual entry if unsupported.
2. Show a concise preview of `WORKSPACE.md` (if new/changed) and `<repo>/PROFILE.md`, get confirmation, and persist respecting `PolicyMode`.
3. **Optional Handoff:** If the repo lacks `verify.mjs` / `GOTCHAS.md` / `ast-grep` rules or has existing in-repo harness files to verify for drift, suggest running **`repo-readiness`** next.
