---
name: home-repo-init
description: >-
  Bootstraps a personal, vendor-neutral Home Repo for storing external agent
  profiles, gotchas, rules, and optional mechanical verification harnesses
  without polluting audited repositories. Supports Lite (Markdown-only) and
  Full Harness (Node 22+ TypeScript, ast-grep, Antigravity and Claude Code
  adapters, tests) tiers. Use when initializing a new Home Repo for the first
  time, setting up external-only agent storage, or upgrading a Lite Home Repo
  to Full Harness.
---

# Home Repo Initialization

Bootstrap a personal Home Repo **once per engineer** to hold external agent profiles, rules, gotchas, and verification harnesses across all target repositories.

Load only the reference files needed for the chosen tier:
- **Lite tier:** [references/lite.md](references/lite.md) *(only file required; also load `tools/playwright/` in [references/templates-and-tests.md](references/templates-and-tests.md) if Playwright is enabled)*
- **Full Harness tier:** [references/lite.md](references/lite.md), [references/full-core.md](references/full-core.md), [references/adapters.md](references/adapters.md), and [references/templates-and-tests.md](references/templates-and-tests.md)

## Boundary: 1-to-Many Split with `onboard` & `repo-readiness`

- **`home-repo-init` (this skill):** Runs once per engineer to create `<HOME_REPO>`, `WORKSPACE.md`, policy defaults, and (in Full Harness) `core/`, `rules/`, `adapters/`, and `tests/`. Never probes individual work repositories.
- **`onboard`:** Runs once per target repository to produce its workflow/toolchain `PROFILE.md`.
- **`repo-readiness`:** Runs anytime on new or existing repos to audit 6-pillar readiness/harness drift and scaffold/resync `GOTCHAS.md`, `verify.mjs`, and `rules/`.

## Step 0: Guard — Check Existing Home Repo

Check configured env vars (`$AGENT_HOME_ROOT` / `$env:AGENT_HOME_ROOT`, or a user-provided path) and `WORKSPACE.md`.
- If a Home Repo already exists, **do not overwrite** `repos/*` or `repos.local.json`. Ask whether to stop, inspect status, or non-destructively upgrade `lite` → `full-harness`.

## Step 1: Interactive Grilling (`HomeRepoBlueprint`)

Ask concisely with safe defaults before creating any files:
1. **Tier:** `lite` (Markdown-only, zero runtime deps) vs. `full-harness` (Node 22+ TS `core/`, `@ast-grep/cli`, hook adapters, `node --test` suite).
2. **Target Directory:** Dedicated local path outside any audited work repo (e.g., `~/agent-home`).
3. **Env Var Name:** Default `AGENT_HOME_ROOT` (customizable; propagated into `WORKSPACE.md`, `core/`, adapters, and installers).
4. **Default Policy Mode:** `external-only` (fail-safe default; blocks `.agents/`/`AGENTS.md` in audited repos) vs. `in-repo`.
5. **Adapters & OS Installers** *(Full Harness only)*: Select `antigravity`, `claude-code`, and/or `manual` (custom harness contract), plus `windows` (`install.ps1`) and/or `posix` (`install.sh`).
6. **Optional External Playwright Dir:** Whether to scaffold `tools/playwright/` for zero-repo-pollution frontend `feature-verify`.

## Step 2: Preview & Confirm Blueprint

Display a compact summary of the resolved `HomeRepoBlueprint` (tier, path, env var, default policy, selected adapters, OS scripts, optional Playwright dir, and file tree) and obtain explicit user approval before writing.

## Step 3: Scaffold Files On Demand

1. Create `<HOME_REPO>` and initialize git (`git init`) if not already a git repository.
2. **Lite Tier:** Scaffold from [references/lite.md](references/lite.md) (`.gitignore`, `README.md`, `VISION.md`, `WORKSPACE.md`, `BACKLOG.md`, `repos.local.example.json`, `templates/repo-starter/{PROFILE.md,GOTCHAS.md}`, `repos/.gitkeep`), plus `tools/playwright/` from [references/templates-and-tests.md](references/templates-and-tests.md) if enabled.
3. **Full Harness Tier:** Scaffold all Lite files (using Full Harness `.gitignore` and `README.md`), plus [references/full-core.md](references/full-core.md) (`package.json`, `tsconfig.json`, `sgconfig.yml`, `rules/*.yml`, `core/*.ts`), selected adapters & installers from [references/adapters.md](references/adapters.md), and `templates/ts-node/` + `tests/` from [references/templates-and-tests.md](references/templates-and-tests.md).
4. Substitute `<ENV_VAR>` (default `AGENT_HOME_ROOT`), `<ENV_PREFIX>` (default `AGENT_HOME`), and `<HOME_REPO_NAME>` consistently across generated files. Never hardcode local machine paths or private repo names into tracked files.

## Step 4: Install & Self-Verify

- **Lite Tier:** Verify `.gitignore` ignores `repos/*` (except `.gitkeep`) and `repos.local.json`, and inspect `git status`.
- **Full Harness Tier:**
  1. Check Node version (`node -v`, requires `>= 22.6.0`).
  2. Install allowlisted dependencies (`npm install`) and run `npm run verify` (`typecheck` + `lint:ast` + `test`).
  3. Offer to run `adapters/install.ps1` (Windows) or `adapters/install.sh` (macOS/Linux) to set `<ENV_VAR>` and wire selected adapters.

## Step 5: Hand Off to `onboard` & `repo-readiness`

Report the created `<HOME_REPO>` path, env var, and verification summary. Instruct the user to open any target repository and run **`onboard`** (workflow/toolchain `PROFILE.md`) followed by **`repo-readiness`** (mechanical readiness/drift audit and `GOTCHAS.md`, `verify.mjs`, `rules/` scaffold).
