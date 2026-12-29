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

A complete 9-phase human writing pipeline orchestrated by the **`writing-director`** (see [writing/README.md](writing/README.md) for the full workflow guide and [writing/DOMAIN.md](writing/DOMAIN.md) for contracts).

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

A self-contained, tool- and host-agnostic trusted-code software engineering workflow orchestrated by **`dev-director`** and governed by **`development/DOMAIN.md`** (`HomeRepoBlueprint` + `WorkspaceConfig` + `RepoProfile`). See [development/README.md](development/README.md) for the complete architecture, skill reference, and workflow guide.

1.  **`home-repo-init`**: Bootstraps a personal, vendor-neutral Home Repo once per engineer (**Lite** Markdown-only tier or **Full Harness** Node 22+ TS `core/`, `@ast-grep/cli`, Antigravity & Claude Code thin adapters, cross-platform installers, and tests) using focused on-demand references (`references/*.md`) without polluting audited work repositories.
2.  **`onboard`**: Onboards an individual target repository's workflow & toolchain profile once—probing PM/doc/VCS tools and capturing conventions, verification commands, `runtimeVerify`, optional `featureMap`, pre-commit gates, and repo reviewers into `WORKSPACE.md` + `PROFILE.md`. Never auto-invokes once onboarded.
3.  **`repo-readiness`**: Audits any new or existing repository across 6 agent-readiness pillars (including existing-harness drift detection), grills Red/Yellow gaps, scaffolds/resyncs `GOTCHAS.md`, `verify.mjs`, and `ast-grep` rules (`external-only` or `in-repo`), and emits a `ReadinessReport`.
4.  **`task-setup`**: Discovers sibling `HANDOFF.md` context and repo standards, runs an optional read-only Research pass (RPI) on unfamiliar modules, audits callers via `git grep`, grills ambiguities, scaffolds the 3-document `TaskSuite` (`TASK.md`, `PLAN.md`, `HANDOFF.md`), secures plan approval, and proposes a convention-compliant branch.
5.  **`task-workflow-and-continuity`**: Manages multi-session execution, Repro-First + Red-Green-Refactor (mandatory for bug fixes & core logic; optional for styling/wiring/docs/config), vertical tracer-bullet slices, minimal surgical edits, delegates pre-commit readiness to `quality-gate`, creates atomic commits, updates `HANDOFF.md`, and offers Draft PR/MR creation via `pr-create`.
6.  **`quality-gate`**: Single owner of pre-commit mechanical verification (`verify-runner.ts` + `audit-check.ts` once upfront, or `PROFILE.md` commands in Lite), coordinating the modular semantic, runtime, security, and risk-triggered formal pillars below with mandatory disclosure of minor judgement calls, a 3-point breaking-change impact matrix, targeted hardening re-verification, and conditional `compound-learn` prompting only on real catches.
7.  **`standards-audit`**: Audits local working-tree and branch changes on two parallel axes (**Standards** + **Spec Compliance**), reusing `quality-gate` Step 1 mechanical checks (or running them standalone) and separating hard violations from minor judgement calls.
8.  **`feature-verify`**: Literally verifies changed features live and captures redacted tangible proof (screenshots, `.webm` recordings, or `ffmpeg` `.gif`s saved outside the repo)—supporting fail-before-fix repro probes, optional `PROFILE.md` `featureMap` routing, 3-tier `localhost` browser verification for Frontend, and Bruno (`@usebruno/mcp` + `bru run` HTML report rendered to `.png`/`.webm`/`.gif`) + 3-tier HTTP probes for Backend with strict mocking boundaries and an honest 3-state verdict.
9.  **`security-audit`**: Audits local changes for semantic security flaws (tenant isolation/IDOR, auth guards, injection and path safety, input validation, PII/secret leakage, frontend XSS/redirects) and `external-only` boundary hygiene (reusing `quality-gate` Step 1 / `PreToolUse` mechanical checks unless invoked standalone).
10. **`formal-verify`**: Applies pragmatic, risk-triggered formal verification (`Quint`/TLA+ state-machine & concurrency model checking, `Z3` SMT constraint proving, and `fast-check` property-based invariants) to high-stakes logic (financial math, 3+ state workflows, retries/dual-DB sync, security/privacy boundaries, untrusted parsers) via a 3-layer auto-trigger gate while auto-skipping routine UI and CRUD work.
11. **`compound-learn`**: Converts real bug catches, hard violations, verification retries, or PR/MR review comments into permanent checks down the 4-tier Inverted Trust Pyramid (`ast-grep`/lint → regression test → workflow/hook guardrail → 1-line `GOTCHAS.md` + `BACKLOG.md`) with mandatory `fail-on-bad-pass-on-good` proof.
12. **`bug-diagnose`**: Disciplined repro-first bug diagnosis and performance debugging loop (`reproduce → minimize → hypothesize → instrument → fix → regression-test`) that enforces a failing reproduction before editing production code and emits a `DiagnosisReport`.
13. **`pr-create`**: Creates a **Draft** Pull Request (GitHub / Bitbucket) or Merge Request (GitLab) with commit-style title derivation, multi-subtask aggregation, mapped repo reviewers, `QualityGateReport` verification summary, `Visual Proof` attachment (auto-upload via GitLab Uploads API; Draft local-path handoff on GitHub/Bitbucket), 1-step preview confirmation, and `HANDOFF.md` recording.
14. **`branch-sync`**: Safely merges an updated destination branch (`git merge --no-commit`), audits incoming cross-branch runtime contracts, runs cross-module checks + `feature-verify` once on the merged tree, and runs a Merge Integrity & Security review before committing.
15. **`pr-review`**: Audits a teammate's PR/MR across Spec, Standards, Risk/Caller Impact (3 parallel read-only subagents), and isolated `git worktree` executable checks (using `core/pr-prepare.ts` when present), with conditional `compound-learn` prompting on real findings.
16. **`dev-director`**: The **Orchestrator** that routes across Home Repo bootstrap, repo onboarding, agent-readiness hardening, task setup, execution, modular pre-commit quality gates, compounding guardrails, Draft PR/MR creation, safe branch sync, repro-first bug diagnosis, and teammate code review.

## Universal Installation

### 1. Direct Gemini CLI Installation
Install skills directly from the GitHub repository into your user or workspace scope:

```bash
# Install the writing context orchestrator
gemini skills install https://github.com/primidi/skills.git --path writing/writing-director --scope workspace

# Install the development context orchestrator and modular skills
gemini skills install https://github.com/primidi/skills.git --path development/dev-director --scope workspace
gemini skills install https://github.com/primidi/skills.git --path development/home-repo-init --scope workspace
gemini skills install https://github.com/primidi/skills.git --path development/onboard --scope workspace
gemini skills install https://github.com/primidi/skills.git --path development/repo-readiness --scope workspace
gemini skills install https://github.com/primidi/skills.git --path development/task-setup --scope workspace
gemini skills install https://github.com/primidi/skills.git --path development/task-workflow-and-continuity --scope workspace
gemini skills install https://github.com/primidi/skills.git --path development/quality-gate --scope workspace
gemini skills install https://github.com/primidi/skills.git --path development/standards-audit --scope workspace
gemini skills install https://github.com/primidi/skills.git --path development/feature-verify --scope workspace
gemini skills install https://github.com/primidi/skills.git --path development/security-audit --scope workspace
gemini skills install https://github.com/primidi/skills.git --path development/formal-verify --scope workspace
gemini skills install https://github.com/primidi/skills.git --path development/compound-learn --scope workspace
gemini skills install https://github.com/primidi/skills.git --path development/bug-diagnose --scope workspace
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
