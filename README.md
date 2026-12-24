# AI Agent Skills

A collection of modular AI agent skills organized by category, designed to support various workflows from writing to development. This repository follows a **Pragmatic Domain-Driven Design (DDD)** architecture to ensure modularity and clear communication between skills.

These skills are built on the **Open Agent Skills Ecosystem** format, making them universally compatible with any modern AI agent (Claude Code, Gemini CLI, Cursor, Windsurf, Copilot, etc.).

## Repository Architecture: Pragmatic DDD

To support complex, orchestrated pipelines, the repository is structured into **Bounded Contexts** (categories):

-   **Bounded Contexts:** Each category (e.g., `writing/`) is a self-contained domain.
-   **Ubiquitous Language (`DOMAIN.md`):** Each context contains a glossary and data contracts to ensure all skills use the same terminology.
-   **Orchestrators (Application Services):** Each context has a "Director" skill that manages the sequential flow of data between specialized services.
-   **Domain Services:** Individual skills (e.g., `researcher`, `drafter`) that perform specific, stateless tasks.

## The Writing Domain (`writing/`)

A complete 10-phase human writing pipeline orchestrated by the **`writing-director`**.

1.  **`researcher`**: Gathers and synthesizes source material into a **Research Brief**.
2.  **`voice-vanguard`**: Defines the specific **Persona** and character traits of the narrator.
3.  **`outliner`**: Structures topics and thesis into a **Structural Outline**.
4.  **`drafter`**: Expands outlines into full **Drafts** matching the chosen Persona.
5.  **`humor-hacker`**: Injects specific humor styles (satire, sarcasm, etc.) into the content.
6.  **`prose-perfectionist`**: Refines grammar, clarity, and narrative **Pacing**.
7.  **`humanizer`**: Adjusts the writing to sound more natural and organic.
8.  **`seo-optimizer`**: Aligns the content with **SEO Signals** and keyword targets.
9.  **`social-promoter`**: Generates platform-specific **Social Snippets**.
10. **`writing-director`**: The **Orchestrator** that manages the entire end-to-end workflow.

## The Development Domain (`development/`)

A tool- and host-agnostic software engineering workflow orchestrated by **`dev-director`** and governed by **`development/DOMAIN.md`** (`WorkspaceConfig` + `RepoProfile` two-tier config).

1.  **`onboard`**: Probes installed plugins, MCP servers, and CLIs (PM tracker, docs with access checks + manual-export fallback, GitHub/GitLab/Bitbucket CLI), captures branching/commit/PR-MR conventions, runtime verification settings, pre-commit gates, and repo reviewers into `WORKSPACE.md` + `PROFILE.md`. Never auto-invokes once a repo is already onboarded.
2.  **`task-setup`**: Discovers sibling `HANDOFF.md` context and repo standards, runs `git grep` caller audits before design, grills ambiguities, scaffolds the 3-document `TaskSuite` (`TASK.md`, `PLAN.md`, `HANDOFF.md`), secures plan approval, and proposes a convention-compliant branch.
3.  **`task-workflow-and-continuity`**: Manages multi-session execution, minimal surgical edits, delegates pre-commit readiness to `quality-gate`, creates atomic per-subtask commits, updates `HANDOFF.md`, and automatically offers Draft PR/MR creation via `pr-create`.
4.  **`quality-gate`**: Coordinates pre-commit verification (automated tests/typecheck/lint + the three modular pillars below) with mandatory disclosure of minor judgement calls, a 3-point breaking-change impact matrix, and targeted hardening re-verification.
5.  **`standards-audit`**: Audits local working-tree and branch changes on two parallel axes (**Standards** + **Spec Compliance**), explicitly separating hard violations from minor judgement calls.
6.  **`feature-verify`**: Literally verifies changed features live—opening affected `localhost` routes in the browser for Frontend changes (following `PROFILE.md`) and sending real HTTP requests to changed/affected APIs for Backend changes (3-tier live/harness/ephemeral strategy with strict mocking boundaries and 3-state verdict).
7.  **`security-audit`**: Audits local changes for tenant isolation/IDOR, auth guards, injection and path safety, input validation, PII/secret leakage, frontend XSS/redirects, and `external-only` clean-tree compliance.
8.  **`pr-create`**: Creates a **Draft** Pull Request (GitHub / Bitbucket) or Merge Request (GitLab) with commit-style title derivation, multi-subtask aggregation, mapped repo reviewers, `QualityGateReport` verification summary, 1-step preview confirmation, and `HANDOFF.md` recording.
9.  **`branch-sync`**: Safely merges an updated destination branch (`git merge --no-commit`), audits incoming cross-branch runtime contracts, runs cross-module tests + `feature-verify` on incoming contract shapes, and runs a Merge Integrity & Security review before committing.
10. **`pr-review`**: Audits a teammate's PR/MR across Spec, Standards, Risk/Caller Impact (3 parallel read-only subagents), and isolated `git worktree` executable checks.
11. **`dev-director`**: The **Orchestrator** that routes through onboarding (only when needed), task setup, execution, modular pre-commit quality gates, Draft PR/MR creation, safe branch sync, or teammate code review.

## Universal Installation

### 1. Direct Gemini CLI Installation
Install skills directly from the GitHub repository into your user or workspace scope:

```bash
# Install the writing context orchestrator
gemini skills install https://github.com/primidi/skills.git --path writing/writing-director --scope workspace

# Install the development context orchestrator and modular skills
gemini skills install https://github.com/primidi/skills.git --path development/dev-director --scope workspace
gemini skills install https://github.com/primidi/skills.git --path development/onboard --scope workspace
gemini skills install https://github.com/primidi/skills.git --path development/task-setup --scope workspace
gemini skills install https://github.com/primidi/skills.git --path development/task-workflow-and-continuity --scope workspace
gemini skills install https://github.com/primidi/skills.git --path development/quality-gate --scope workspace
gemini skills install https://github.com/primidi/skills.git --path development/standards-audit --scope workspace
gemini skills install https://github.com/primidi/skills.git --path development/feature-verify --scope workspace
gemini skills install https://github.com/primidi/skills.git --path development/security-audit --scope workspace
gemini skills install https://github.com/primidi/skills.git --path development/pr-create --scope workspace
gemini skills install https://github.com/primidi/skills.git --path development/branch-sync --scope workspace
gemini skills install https://github.com/primidi/skills.git --path development/pr-review --scope workspace
```

### 2. Manual Context Injection (Cursor, Windsurf, Copilot)
Since each skill is a self-contained markdown file (`SKILL.md`), you can easily reference them:
- **Cursor / Windsurf**: Reference the path (e.g., `@writing/researcher/SKILL.md`).
- **Claude / ChatGPT**: Upload or paste the `DOMAIN.md` and `SKILL.md` files as system instructions.

## Development

1.  **Define the Domain:** Start by updating the `DOMAIN.md` in the category folder with new terms or contracts.
2.  **Create/Edit Skills:** Modify the `SKILL.md` files in each skill's respective directory.
3.  **Update the Orchestrator:** Ensure the "Director" skill is aware of any new steps or data contracts.
