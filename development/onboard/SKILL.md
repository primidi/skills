---
name: onboard
description: >-
  Onboards a workspace and repository by probing installed plugins, MCP servers,
  and CLIs (project management, documentation with access checks, VCS host),
  capturing branching/commit/PR-MR conventions, runtime verification settings,
  pre-commit gates, and repo reviewers into WORKSPACE.md and PROFILE.md. Use
  ONLY when a repository has no onboarding profile yet or when the user
  explicitly asks to onboard or reconfigure a repo; NEVER invoke automatically
  if onboarding information already exists for the current repo.
---

# Repository & Toolchain Onboarding

Interactively onboard a workspace and repository once, producing `WORKSPACE.md` + `<repo>/PROFILE.md` consumed by all `development/` skills.

See [REFERENCE.md](REFERENCE.md) for CLI probe commands and exact `WORKSPACE.md` / `PROFILE.md` templates.

## Step 0: Guard — Do Not Re-Onboard Automatically

Check for an existing `PROFILE.md` (Home Repo `<HOME_REPO>/repos/<repo>/PROFILE.md`, Global Context Hub `<CONTEXT_HUB>/_repos/<repo>/PROFILE.md`, or in-repo `.agents/PROFILE.md`).
- If `PROFILE.md` already contains tools and conventions for this repo, **STOP immediately** unless the user explicitly asked to re-onboard or update fields.

## Step 1: Context Storage & Home Repo

Inspect the environment (`git remote -v`, existing `WORKSPACE.md`, home repo such as `$env:GPHOME_ROOT`). Confirm storage location (`Home Repo`, `Global Context Folder`, or `In-Repo`) and `PolicyMode` (`external-only` vs. `in-repo`).
- If `WORKSPACE.md` already exists, **load and inherit** its global defaults and skip re-asking global questions unless overriding for this repo.
- Note any existing in-repo standards files (`AGENTS.md`, `CLAUDE.md`, `.agents/skills/*`, `docs/adr/*`) under `readOnlyStandards` (read-only when `external-only`).

## Step 2: Project Management Platform (Probe -> Confirm)

Probe available MCP servers, plugins, and CLIs (ClickUp, Jira, Linear, GitHub/GitLab Issues, Local Markdown). Report detected/authenticated vs. missing and confirm which platform tracks tasks.

## Step 3: Documentation Tools (Probe + Access Check -> Fallback)

Probe available doc tools (Notion, Obsidian, Confluence, Google Docs, Local Markdown) and verify read access.
- If missing or restricted, suggest manually exporting specs/FSDs (plus companion `.misc/` assets) into the Context Hub and record `accessStatus: manual-export-fallback`.

## Step 4: Version Control Host (Probe -> Offer Install/Auth)

Detect host from `git remote -v` (GitHub, GitLab, Bitbucket, custom). Probe CLI/plugin + auth status (`gh auth status` / `glab auth status`). Offer install/auth steps if missing.

## Step 5: Conventions, Verification & Runtime Settings

Confirm (inheriting `WORKSPACE.md` defaults where present):
1. **Branching:**
   - Single-repo parent → `feat/<parent_task_id>`
   - Multi-repo parent with 1 subtask in this repo → `feat/<subtask_id>`
   - Multi-repo parent with multiple coupled subtasks in this repo → `feat/<parent_task_id>` with atomic per-subtask commits (or confirm per-subtask branches); no slug enrichment.
2. **Commits & PR/MR:** Conventional commits (`<type>: <summary> #<task_id>`), Draft default, normalized title rules, target branch rule, assignee, host merge defaults, compact preview confirmation, and `HANDOFF.md`-only URL writeback.
3. **Verification Commands:** Targeted test, full service/repo test, typecheck, lint (or external harness).
4. **Runtime Verification (`feature-verify`):** Layer (`frontend` | `backend` | `fullstack` | `library`), `devCommand`, `baseUrl`, `healthcheck`, `authNote` (how local auth/mocking works), and `backendMutability` (`local-disposable` | `shared-staging` | `mocked`).
5. **Pre-Commit Gates (`quality-gate`):** Toggle `standardsAudit`, `featureVerify`, and `securityAudit` (all `enabled` by default).

## Step 6: Repository Reviewers (Dynamic Member Lookup)

Query repo members via VCS CLI/API (see [REFERENCE.md](REFERENCE.md)) and ask who should be the default reviewer(s). Fall back to manual entry if lookup is unsupported.

## Step 7: Confirm & Persist

Show a concise preview of `WORKSPACE.md` (if new/changed) and `<repo>/PROFILE.md`, get confirmation, and write them respecting `PolicyMode`.
