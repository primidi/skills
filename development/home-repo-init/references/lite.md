# Home Repo Reference (1/4): Blueprint Contract & Lite Tier Templates

Use these copy-ready, zero-private-data templates when executing [SKILL.md](../SKILL.md). Lite users only need this file (plus `tools/playwright/` in [templates-and-tests.md](templates-and-tests.md) if external Playwright is enabled).

---

## 1. `HomeRepoBlueprint` Contract & Placeholders

Substitute these placeholders consistently during scaffolding:

| Placeholder | Default | Description |
| :--- | :--- | :--- |
| `<HOME_REPO_NAME>` | `agent-home` | Directory basename of the Home Repo (lowercase slug) |
| `<HOME_REPO_PATH>` | User-chosen path | Absolute path stored only in `WORKSPACE.md` (never in tracked source) |
| `<ENV_VAR>` | `AGENT_HOME_ROOT` | Environment variable pointing to `<HOME_REPO>` |
| `<ENV_PREFIX>` | `AGENT_HOME` | Prefix for companion vars (`<ENV_PREFIX>_CONFIG`, `<ENV_PREFIX>_REPOS_DIR`, etc.; derived from `<ENV_VAR>` without `_ROOT`) |
| `<DEFAULT_POLICY>` | `external-only` | `external-only` (fail-safe default) or `in-repo` |

> **Rule:** If the user keeps the default env var `AGENT_HOME_ROOT`, all templates across `references/*.md` work verbatim without modification (only `<HOME_REPO_NAME>` and `<HOME_REPO_PATH>` in `WORKSPACE.md` need replacement).

---

## 2. Lite Tier Templates (Markdown-Only, Zero Runtime Deps)

### File: `.gitignore` *(Lite)*

```gitignore
*.log
.DS_Store
repos/*
!repos/.gitkeep
repos.local.json
```

### File: `README.md` *(Lite)*

```markdown
# <HOME_REPO_NAME>

Personal, vendor-neutral Home Repo (Lite tier) for storing external agent profiles, gotchas, and shared workspace defaults without polluting audited repositories.

> See [VISION.md](./VISION.md) for invariants and [BACKLOG.md](./BACKLOG.md) for deferred friction items.

## Structure

- `VISION.md` — Core invariants and non-goals.
- `WORKSPACE.md` — Global `WorkspaceConfig` defaults shared across repositories.
- `BACKLOG.md` — Real-Friction-First deferred queue.
- `repos.local.example.json` — Example schema for your gitignored `repos.local.json` policy registry.
- `templates/repo-starter/` — Starter `PROFILE.md` and `GOTCHAS.md` copied per onboarded repo.
- `repos/<repo>/` — Gitignored per-repo external brains (`PROFILE.md`, `GOTCHAS.md`).

## Usage

1. Set `AGENT_HOME_ROOT` in your shell profile to point to this directory.
2. Copy `repos.local.example.json` to `repos.local.json` (gitignored) and adjust matchers.
3. Open any target repository and run `onboard` (workflow/toolchain `PROFILE.md`) and `repo-readiness` (readiness/drift scan and `GOTCHAS.md`) to populate `repos/<repo>/`.
4. Upgrade anytime to **Full Harness** (Node 22+ TS `core/`, `@ast-grep/cli`, hook adapters, tests) by re-running `home-repo-init`.
```

### File: `VISION.md`

```markdown
# <HOME_REPO_NAME> Vision & Charter

## Core Purpose
A small, vendor-neutral, auditor-safe Home Repo that manages per-repository policy (`external-only` vs. `in-repo`), externalized context loading, and deterministic verification without polluting audited repositories.

## Design Invariants (Must Always Hold)
1. **Fail-safe audit boundary:** `external-only` is always the default. Never write AI harness files inside `external-only` repos, and keep private repo metadata (`repos/*`, `repos.local.json`) gitignored out of Git history.
2. **Vendor-neutral `core/`:** `core/*.ts` are plain TypeScript CLIs with JSON and exit-code contracts. They never import from `adapters/` or encode harness-specific protocol fields.
3. **Thin `adapters/`:** Harness adapters (`antigravity`, `claude-code`, or custom) only translate stdin/stdout hook schemas into `core/` calls — zero business logic.
4. **Zero-build, minimal runtime:** Full Harness runs directly on Node 22+ (`noEmit: true`, `erasableSyntaxOnly: true`) with strictly allowlisted runtime dependencies (`@ast-grep/cli` only).
5. **Cross-platform & portable:** Tracked source, docs, and templates contain zero hardcoded machine paths (`AGENT_HOME_ROOT` env var + `path.join`).
6. **Real Friction First:** Never add new modules, flags, or subsystems unless triggered by concrete friction observed on a real repository or an audit breach. Deferred ideas go into [BACKLOG.md](./BACKLOG.md).

## Explicit Non-Goals
- **Not** an agent framework, multi-agent orchestrator, or LLM SDK.
- **Not** a CI/CD platform, telemetry service, or analytics dashboard.
- **Not** a replacement for a repository's native build, typecheck, or test suite.
```

### File: `WORKSPACE.md`

```markdown
# Workspace Configuration

## Storage & Policy
- **Context Hub:** `<path-to-shared-context-folder or <HOME_REPO_PATH>/context>`
- **Home Repo:** `<HOME_REPO_PATH>`
- **Home Repo Env Var:** `AGENT_HOME_ROOT`
- **Home Repo Tier:** `lite` | `full-harness`
- **External Playwright Path:** `<HOME_REPO_PATH>/tools/playwright or none>`
- **FFmpeg Available (GIF Proof):** `yes` | `no`
- **Default Policy Mode:** `external-only`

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
- **PR/MR Title:** `<type>: <clean_lowercase_summary> #<task_id>`
- **PR/MR Assignee:** Logged-in VCS user
- **PR/MR Merge Flags:** Host project defaults
- **PR/MR Confirmation:** Always show compact preview before creating
- **Post-PR/MR Action:** Record PR/MR URL in `HANDOFF.md` only
```

### File: `BACKLOG.md`

```markdown
# Evidence-Gated Backlog

> **Real Friction First:** Only promote or implement items here after concrete friction is observed on a real repository or an audit/reliability breach occurs. Every new entry **must** include `Observed On`, `Concrete Friction`, and `Proposed Minimal Fix`.

## Active Friction Queue (Evidence-Backed)

_None yet — populate as real repositories are onboarded._

<!-- Entry template:
### <Short Title>
- **Observed On:** `<repo or workflow>` (`YYYY-MM-DD`)
- **Concrete Friction:** `<Exact failure, repeated manual step, or audit gap>`
- **Proposed Minimal Fix:** `<Smallest Tier 1-3 change that resolves it>`
-->

---

## Deferred Candidates (Unverified — Do Not Build Until Real Friction Triggers)

| Candidate | Why Deferred | Trigger to Promote |
| :--- | :--- | :--- |
| `core/doctor.ts` health checker | No onboarded repo drift observed yet | Repeated broken links, stale `.worktrees/`, or profile bloat across 2+ repos |
| Non-Node templates (`templates/python/`, `templates/go/`) | TS/Node-first starter | Onboarding the first non-TS/Node repository |
| Additional harness adapters (Cursor / Codex / Windsurf) | Antigravity & Claude Code covered first | Actively using another coding harness day-to-day |
```

### File: `repos.local.example.json`

```json
{
  "defaultMode": "external-only",
  "maxVerifyRetries": 3,
  "matchers": [
    {
      "remotePattern": "github\\.com[:/]your-company-org/.*",
      "mode": "external-only"
    },
    {
      "remotePattern": "github\\.com[:/]your-personal-handle/.*",
      "mode": "in-repo"
    },
    {
      "pathPattern": "/personal-sandbox/",
      "mode": "in-repo"
    }
  ],
  "overrides": {
    "example-audited-repo": {
      "mode": "external-only",
      "maxVerifyRetries": 2
    },
    "example-open-repo": {
      "mode": "in-repo"
    }
  }
}
```

### File: `repos/.gitkeep`

*(Empty file so `repos/` exists in Git while `repos/*` stays ignored.)*

### File: `templates/repo-starter/PROFILE.md`

```markdown
# <repo_name> — Repository Workflow Profile

## Inherits
- **Workspace Config:** `<HOME_REPO>/WORKSPACE.md`
- **Policy Mode:** `external-only` | `in-repo`
- **External Code Harness:** `none`
- **Read-Only Repo Standards:** `<e.g. AGENTS.md, docs/adr/* or none>`

## Version Control
- **Host:** `github` | `gitlab` | `bitbucket`
- **CLI / Plugin:** `gh` | `glab` | `<plugin>`
- **Default Target Branch:** `<e.g. main | develop>`
- **Default Assignee:** `<vcs-username>`
- **Default Reviewer(s):** `<username1>, <username2>`

## Verification Commands
- **Targeted Tests:** `<command>`
- **Full Service / Repo Tests:** `<command>`
- **Typecheck:** `<command>`
- **Lint:** `<command>`

## Runtime Verification (`feature-verify`)
- **Layer:** `frontend` | `backend` | `fullstack` | `library`
- **Dev / Start Command:** `<e.g. npm run dev | none>`
- **Base URL:** `<e.g. http://localhost:3000 | none>`
- **Healthcheck Path:** `<e.g. /health | / | none>`
- **Auth / Mock Note:** `<how local auth or mocking works>`
- **Backend Mutability:** `local-disposable` | `shared-staging` | `mocked`
- **Proof Capture:** `auto` | `screenshot` | `gif` | `video` | `off` (`maxSizeMb: 10`; `redactSelectors: none`)
- **API Client (Optional):** `bruno` (`mcp+cli`, collection: `<HOME_REPO>/repos/<repo_name>/bruno`, env: `local`) | `insomnia` | `newman` | `none`

## Pre-Commit Gates (`quality-gate`)
- **Standards Audit (`standards-audit`):** `enabled`
- **Feature Verify (`feature-verify`):** `enabled`
- **Security Audit (`security-audit`):** `enabled`

## Agent-Readiness Scorecard *(Optional)*
- **Build & Typecheck:** `Green` | `Yellow` | `Red` — `<note>`
- **Testability (`< 10s` targeted):** `Green` | `Yellow` | `Red` — `<note>`
- **Static Analysis:** `Green` | `Yellow` | `Red` — `<note>`
- **Runtime Proof:** `Green` | `Yellow` | `Red` — `<note>`
- **Footguns:** `<env vars, sacred dirs, flaky tests or none>`
- **Existing Harness Drift:** `<accurate / stale items overridden externally / rules promoted to ast-grep or none>`

## Feature Map (Optional — Consumed by `feature-verify`)
| Feature | Routes / Endpoints | Key Files | Verify Probe |
| :--- | :--- | :--- | :--- |
| `<feature>` | `<route or METHOD /path>` | `<src/...>` | `<curl / Playwright check>` |

## Repo-Specific Overrides
- *(Leave empty if inheriting all conventions from `WORKSPACE.md`.)*
```

### File: `templates/repo-starter/GOTCHAS.md`

```markdown
# <repo_name> — Gotchas (Judgment-Only)

> Keep this file short (1-line bullets). If a gotcha can be enforced by `ast-grep`, lint, types, or a regression test, promote it out of here into automated checks.

- `<Example: Never call service X inside transaction Y>`
```
