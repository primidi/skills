# Onboarding Reference: Probes & Config Templates

Use these probe commands and templates during [SKILL.md](SKILL.md).

---

## 1. CLI & Member Lookup Commands

| Host | CLI Check | Auth Check | List Repo Members |
| :--- | :--- | :--- | :--- |
| **GitLab** | `glab --version` | `glab auth status` | `glab api "projects/:id/members/all?per_page=100"` |
| **GitHub** | `gh --version` | `gh auth status` | `gh api "repos/{owner}/{repo}/collaborators?per_page=100"` |
| **Bitbucket** | Check configured CLI / MCP | Check auth token | Query workspace/repo members via Bitbucket API or ask manually |

> **Tip (Windows PowerShell):** When probing CLIs or calling host APIs, check sandbox network/keyring errors honestly and ask permission before running outside the sandbox.

---

## 2. `WORKSPACE.md` Template (Global Tier)

Store in `<HOME_REPO>/WORKSPACE.md` or `<CONTEXT_HUB>/WORKSPACE.md`:

```markdown
# Workspace Configuration

## Storage & Policy
- **Context Hub:** `<path-to-shared-context-folder>`
- **Home Repo:** `<path-to-home-repo or none>`
- **Home Repo Env Var:** `AGENT_HOME_ROOT` *(or custom env var configured via `home-repo-init`)*
- **External Playwright Path:** `<path-to-external-playwright-dir e.g. <HOME_REPO>/tools/playwright or none>`
- **FFmpeg Available (GIF Proof):** `yes` | `no` *(optional — converts Playwright `.webm` -> `.gif`; falls back to `.webm` + `.png` when `no`)*
- **Default Policy Mode:** `external-only` | `in-repo`

## Tools
- **Project Management:** `<ClickUp | Jira | Linear | GitHub Issues | GitLab Issues | Local Markdown>`
  - **Interface:** `<MCP | Plugin | CLI | Manual>`
  - **Status:** `<connected | manual>`
- **Documentation:** `<Notion | Obsidian | Confluence | Local Markdown>`
  - **Interface:** `<MCP | Plugin | Local>`
  - **Access Status:** `<ok | manual-export-fallback>`
  - **Manual Export Path:** `<contextHub>/<feature>/FSD.md` (+ `.misc/` for images/assets)
- **API Client (Optional — Backend `feature-verify`):** `<bruno | insomnia | newman | none>`
  - **Interface:** `<mcp+cli | cli | none>`
  - **Skip Headers:** `Authorization, Cookie, Set-Cookie, X-API-Key`

## Default Conventions
- **Branching:** `feat/<parent_task_id>` (single-repo parent or multi-repo parent with multiple coupled subtasks in the same repo) | `feat/<subtask_id>` (multi-repo parent with a single subtask in this repo); no slug enrichment
- **Commits:** Atomic per-subtask conventional commits `<type>: <summary> #<task_id>`
- **Allowed Types:** `feat`, `fix`, `enhance`, `refactor`, `chore`, `perf`
- **PR/MR Default Status:** `draft` (while CI pipeline runs)
- **PR/MR Title:** `<type>: <clean_lowercase_summary> #<task_id>` (strip `[TAG]`, `BE:`, `FE:`, `Mobile:`; for multiple subtasks in the same repo, pick a general `<type>` and summary covering combined context)
- **PR/MR Assignee:** Logged-in VCS user
- **PR/MR Merge Flags:** Host project defaults
- **PR/MR Confirmation:** Always show compact preview before creating
- **Post-PR/MR Action:** Record PR/MR URL in `HANDOFF.md` only
```

---

## 3. `PROFILE.md` Template (Per-Repo Tier)

Store in `<HOME_REPO>/repos/<repo_name>/PROFILE.md`, `<CONTEXT_HUB>/_repos/<repo_name>/PROFILE.md`, or `<repo_root>/.agents/PROFILE.md` (only when `in-repo`):

```markdown
# <repo_name> — Repository Workflow Profile

## Inherits
- **Workspace Config:** `<path-to-WORKSPACE.md>`
- **Policy Mode:** `external-only` | `in-repo`
- **External Code Harness:** `<optional path to home-repo harness / verify.mjs or none>`
- **Read-Only Repo Standards:** `<e.g. AGENTS.md, .agents/skills/*, docs/adr/* or none>`

## Version Control
- **Host:** `gitlab` | `github` | `bitbucket`
- **CLI / Plugin:** `glab` | `gh` | `<plugin>`
- **Default Target Branch:** `<e.g. main, develop, staging, or active base branch from HANDOFF.md>`
- **Default Assignee:** `<vcs-username>`
- **Default Reviewer(s):** `<username1>, <username2>`

## Verification Commands
- **Targeted Tests:** `<command>`
- **Full Service / Repo Tests:** `<command>`
- **Typecheck:** `<command>`
- **Lint:** `<command>`

## Runtime Verification (`feature-verify`)
- **Layer:** `frontend` | `backend` | `fullstack` | `library`
- **Dev / Start Command:** `<e.g. npm run dev | npm run start:dev | none>`
- **Base URL:** `<e.g. http://localhost:3000 | none>`
- **Healthcheck Path:** `<e.g. /health or / or none>`
- **Auth / Mock Note:** `<e.g. local mock mode, test login route, dev JWT helper, or interactive login>`
- **Backend Mutability:** `local-disposable` | `shared-staging` | `mocked`
- **Proof Capture (`proofCapture`):** `auto` *(recommended: `.png` for simple checks, `.gif` for multi-step flows)* | `screenshot` | `gif` | `video` | `off` (`maxSizeMb: 10`; optional `redactSelectors: none`)
- **API Client (Optional, Backend):** `bruno` (`mcp+cli`, collection: `<HOME_REPO>/repos/<repo_name>/bruno`, env: `local`) | `insomnia` | `newman` | `none`

## Pre-Commit Gates (`quality-gate`)
- **Standards Audit (`standards-audit`):** `enabled` | `disabled`
- **Feature Verify (`feature-verify`):** `enabled` | `disabled`
- **Security Audit (`security-audit`):** `enabled` | `disabled`
- **Formal Verify (`formal-verify`):** `auto` *(recommended: risk-triggered only)* | `enabled` | `disabled`

## Formal Verification (`formal-verify`, Optional)
- **Preferred Engines:** `<fast-check, z3, quint or none>`
- **Critical Paths:** `<globs e.g. **/interest/**, **/ledger/**, src/core/parser/** or none>`
- **Spec Directory:** `<e.g. <HOME_REPO>/repos/<repo_name>/formal (external-only) or specs/formal (in-repo)>`

## Agent-Readiness Scorecard *(Optional — Populated by `repo-readiness`)*
- **Build & Typecheck:** `Green` | `Yellow` | `Red` — `<note>`
- **Testability (`< 10s` targeted):** `Green` | `Yellow` | `Red` — `<note>`
- **Static Analysis:** `Green` | `Yellow` | `Red` — `<note>`
- **Runtime Proof:** `Green` | `Yellow` | `Red` — `<note>`
- **Footguns:** `<env vars, sacred dirs, flaky tests or none>`
- **Existing Harness Drift:** `<accurate / stale items overridden externally / rules promoted to ast-grep or none>`

## Feature Map *(Optional — Speeds up `feature-verify` & `bug-diagnose`)*
| Feature / Domain | Route(s) / Endpoint(s) | Key Source Files | Verify Probe |
| :--- | :--- | :--- | :--- |
| `<feature-name>` | `<e.g. GET /api/v1/items or /items>` | `<src/...>` | `<e.g. 200 list + 401 unauth>` |

## Repo-Specific Overrides
- *(Leave empty if inheriting all conventions from `WORKSPACE.md`, or list overrides here.)*
```
