# Development Domain (`development/`)

A self-contained, tool- and host-agnostic software engineering workflow following **Pragmatic Domain-Driven Design (DDD)**. All 16 skills share a single Ubiquitous Language and Value Object contract system defined in [DOMAIN.md](DOMAIN.md) and are coordinated by the **`dev-director`** orchestrator.

---

## Core Design Principles

1. **Tool- & Host-Agnostic:** No hardcoded git hosts, issue trackers, or paths. Every skill resolves environment specifics from `WORKSPACE.md` (global) and `PROFILE.md` (per-repo).
2. **`external-only` Boundary Discipline:** Supports strict zero-pollution work repositories (`external-only`) by storing profiles, `GOTCHAS.md`, verification scripts, `ast-grep` rules, formal specs, and visual proof outside the target repository (in a personal Home Repo + Context Hub), while also supporting team-shared `in-repo` setups.
3. **Single Mechanical Runner:** `quality-gate` Step 1 executes automated checks (`verify-runner.ts` + `audit-check.ts` in Full Harness, or `PROFILE.md` commands in Lite) **once upfront** so downstream pillars reuse the green mechanical summary and spend tokens only on semantic, live, and formal verification.
4. **Repro-First & Minimal Diffs:** Enforces failing reproduction before fixing bugs or implementing core logic, vertical tracer-bullet slices across layers, and minimum-lines-of-code changes.
5. **Risk-Triggered Formal Verification:** Applies `Quint`, `Z3`, or `fast-check` selectively on high-stakes logic (money math, 3+ state machines, concurrency/dual-DB sync, security/privacy invariants, untrusted parsers) via a 3-layer gate while auto-skipping routine UI and CRUD work.
6. **Compounding Guardrails (Inverted Trust Pyramid):** Real failures are pushed down into deterministic checks (`ast-grep`/lint → regression test → workflow/hook guardrail → 1-line `GOTCHAS.md`), staying completely silent on clean runs.

---

## End-to-End Workflow Architecture

```text
Phase 0: One-Time Bootstrap & Repo Setup
  home-repo-init (once per engineer: Lite or Full Harness)
        │
        ▼
  onboard (once per repo: PM/Docs/VCS probes -> WORKSPACE.md + PROFILE.md)
        │
        ▼
  repo-readiness (anytime: 6-pillar scan, drift triage -> GOTCHAS.md, verify.mjs, rules/)
        │
        ▼
Phase 1: Task Intake & Design (task-setup)
  Read FSD / PM Ticket -> Optional RPI ResearchSummary -> Caller Audit (git grep)
  -> Grill Ambiguities -> Scaffold TaskSuite (TASK.md, PLAN.md, HANDOFF.md)
        │
        ├── [IF high-risk invariants: money, state machine, concurrency, auth, parser]
        │         ▼
        │   formal-verify (Design Mode: Quint / Z3 check on PLAN.md pre-code)
        │
        ▼ (Explicit User Plan Approval + Branch Proposal)
Phase 2: Implementation & Continuity (task-workflow-and-continuity)
  Repro-First / Red-Green-Refactor -> Vertical Slices -> Minimal Surgical Edits
        │
        ▼
Phase 2b: Pre-Commit Quality Gate (quality-gate)
  Step 1: Single Mechanical Runner (verify-runner.ts / tests / tsc / lint / ast-grep)
        │
  Step 2: Modular Verification Pillars (reusing Step 1 output)
          ├── 1. standards-audit   (Parallel Standards + Spec Compliance diff audit)
          ├── 2. feature-verify    (Live localhost browser / Bruno+HTTP API + redacted proof)
          ├── 3. security-audit    (IDOR/tenant, auth, injection, XSS/PII, external-only tree)
          └── 4. formal-verify     (Code Mode: fast-check / Z3 / Quint — auto-skips UI/CRUD)
        │
  Step 3: Mandatory Minor Judgement Disclosure + 3-Point ImpactCheck Hardening Loop
        │
  Step 4: Emit QualityGateReport -> Atomic Commits + Update TASK.md & HANDOFF.md
        │
        ├───────────────────────────────┐
        ▼                               ▼
Phase 3: Delivery (pr-create)    Post-Gate Track: compound-learn (ONLY on real catches)
  Push -> Attach/Handoff Proof     Push catches down 4-tier Inverted Trust Pyramid
  -> Draft PR/MR -> HANDOFF.md     with mandatory fail-on-bad-pass-on-good proof
        │
        ▼
Phase 4: Safe Destination-Branch Sync (branch-sync)
  Audit incoming runtime contracts -> git merge --no-commit -> Cross-module checks
  + feature-verify (+ formal-verify if modeled contracts changed) -> Merge Integrity Review

Parallel Independent Tracks:
  • Track A: bug-diagnose (reproduce -> minimize -> hypothesize -> instrument -> fix -> test)
  • Track B: pr-review    (teammate PR/MR audit across Spec, Standards, Risk + isolated worktree)
```

---

## Configuration Resolution & Storage Layout

Every skill resolves configuration in this deterministic order before asking interactive questions:

1. **Per-Repo `PROFILE.md`:** `<HOME_REPO>/repos/<repo>/PROFILE.md` → `<CONTEXT_HUB>/_repos/<repo>/PROFILE.md` → `<repo>/.agents/PROFILE.md` (`in-repo` only).
2. **Global `WORKSPACE.md`:** `<HOME_REPO>/WORKSPACE.md` → `<CONTEXT_HUB>/WORKSPACE.md`.
3. **Fallback Guard:** Never auto-invoke `home-repo-init` or `onboard` once configured unless explicitly asked to reconfigure.

### Storage Boundaries (`external-only` Default)

| Artifact Type | `external-only` Location | `in-repo` Location |
| :--- | :--- | :--- |
| **Repo Profile, Gotchas, Harness & AST Rules** | `<HOME_REPO>/repos/<repo>/` (`PROFILE.md`, `GOTCHAS.md`, `verify.mjs`, `rules/`) | `<repo>/.agents/` & `AGENTS.md` |
| **TaskSuite (`TASK.md`, `PLAN.md`, `HANDOFF.md`)** | `<CONTEXT_HUB>/<feature>/<task_id>/` | `<repo>/.dev-files/<task_id>/` |
| **Visual / API Verification Proof (`proofDir`)** | `<CONTEXT_HUB>/<feature>/<task_id>/proof/` (or `<artifactDir>/scratch/proof/`) | Same (never committed to repo) |
| **Formal Models & Proofs (`*.qnt`, `*.z3.mjs`)** | `<HOME_REPO>/repos/<repo>/formal/` (persistent) or `<CONTEXT_HUB>/<feature>/<task_id>/formal/` | Repo-configured spec/test dir |

---

## Complete Skills Reference (16 Skills)

### Orchestrator (Application Service)

| Skill | Purpose & Routing | Inputs → Outputs |
| :--- | :--- | :--- |
| **[`dev-director`](dev-director/SKILL.md)** | Single entry point for guided full-lifecycle engineering. Evaluates repo state and routes only through needed phases (Phases 0a–4 + Parallel Tracks A/B) without redundant prompts. | User goal + repo state → End-to-end orchestration across all `DOMAIN.md` contracts |

### Phase 0: Bootstrap, Onboarding & Readiness

| Skill | When to Use | What It Does | Output Contract |
| :--- | :--- | :--- | :--- |
| **[`home-repo-init`](home-repo-init/SKILL.md)** | Once per engineer to initialize (or upgrade `Lite` → `Full Harness`) a personal external Home Repo. | Scaffolds `<HOME_REPO>`, `WORKSPACE.md`, policy defaults, and (in Full Harness) Node 22+ TS `core/`, `@ast-grep/cli`, Antigravity/Claude Code adapters, OS installers, optional Playwright dir, and tests. | `HomeRepoBlueprint`, `WorkspaceConfig` |
| **[`onboard`](onboard/SKILL.md)** | Once per target repo with no `PROFILE.md`, or when explicitly reconfiguring tools/conventions. | Probes PM, Docs (with `manual-export-fallback` check), VCS CLI/auth, and optional API clients (Bruno/Insomnia/Newman). Captures conventions, verification commands, `runtimeVerify`, `featureMap`, `preCommitGates`, `formalVerify`, and repo reviewers. | `WorkspaceConfig`, `RepoProfile` (`PROFILE.md`) |
| **[`repo-readiness`](repo-readiness/SKILL.md)** | After `onboard` or anytime on an existing repo to harden mechanical verification or audit harness drift. | Runs a read-only 6-pillar scan (Build/Typecheck, Testability `< 10s`, Static Analysis, Runtime Proof, Footguns, Existing Harness Drift), grills Red/Yellow gaps, and scaffolds/resyncs `GOTCHAS.md`, `verify.mjs`, and `ast-grep` rules. | `ReadinessReport` |

### Phases 1–2: Task Setup & Continuous Execution

| Skill | When to Use | What It Does | Output Contract |
| :--- | :--- | :--- | :--- |
| **[`task-setup`](task-setup/SKILL.md)** | Starting any new ticket or feature without an existing `TaskSuite`. | Reads sibling `HANDOFF.md`s & read-only repo standards, optionally runs a compact `ResearchSummary` (RPI), audits callers (`git grep`), grills genuine ambiguities, locks the `Formal Verification` decision (offering Design-Mode `formal-verify` when triggered), scaffolds `TASK.md`/`PLAN.md`/`HANDOFF.md`, secures plan approval, and proposes a compliant branch. | `TaskSuite` (+ optional `ResearchSummary`) |
| **[`task-workflow-and-continuity`](task-workflow-and-continuity/SKILL.md)** | Implementing or resuming any planned feature, ticket, or subtask across sessions. | Loads `HANDOFF.md` → `TASK.md` → `PLAN.md`, enforces Repro-First + Red-Green-Refactor, vertical tracer-bullet slices, and minimum diffs; delegates pre-commit checks to `quality-gate`; creates atomic per-subtask commits (honoring hooks); updates `TASK.md`/`HANDOFF.md`; and offers Draft PR/MR creation via `pr-create`. | Atomic commits + updated `TaskSuite` |

### Phase 2b: Pre-Commit Quality Gate & 4 Verification Pillars

| Skill | When to Use | What It Does | Output Contract |
| :--- | :--- | :--- | :--- |
| **[`quality-gate`](quality-gate/SKILL.md)** | Before every commit (or standalone readiness check). | Runs mechanical verification **once upfront** (Step 1), orchestrates enabled pillars (Step 2), discloses **every** hard violation and minor judgement call, evaluates hardening through the 3-point **`ImpactCheck`** matrix (Task ACs, Spec/FSD, Repo-Wide Callers), re-verifies after hardening, and conditionally offers `compound-learn` only on real catches. | `QualityGateReport` |
| **[`standards-audit`](standards-audit/SKILL.md)** | Inside `quality-gate` or standalone self-review of local changes. | Runs two fresh parallel read-only subagents—**Standards Axis** (ADRs, `GOTCHAS.md`, minimal diffs) and **Spec Compliance Axis** (ACs, FSD contracts, scope creep)—without suppressing minor judgement calls. | `StandardsAuditResult` |
| **[`feature-verify`](feature-verify/SKILL.md)** | Inside `quality-gate`, after `branch-sync`, or for bug repro proofs. | Exercises live code and captures redacted tangible proof (`.png`, `.webm`, or `.gif` saved outside the repo). Supports 3-tier Frontend browser checks (`localhost`), Bruno (`@usebruno/mcp` + `bru run` HTML report rendered to media) + 3-tier Backend HTTP probes, strict mocking boundaries, and an honest 3-state verdict (`PASS (Live)`, `PASS (Ephemeral / Mocked I/O)`, `BLOCKED / PARTIAL`). | `FunctionalVerifyResult` |
| **[`security-audit`](security-audit/SKILL.md)** | Inside `quality-gate` or standalone local security scan. | Audits changed backend/frontend surfaces for tenant isolation/IDOR, auth guards, SQL/command/path injection, input validation, PII/secret leakage, XSS/open redirects, and `external-only` clean-tree compliance. | `SecurityAuditResult` |
| **[`formal-verify`](formal-verify/SKILL.md)** | Phase 1 design check, Phase 2b `quality-gate` Pillar 4 (default `auto`), Phase 4 `branch-sync`, or standalone invariant proof. | Uses a **3-layer gate** (`PROFILE.md` `criticalPaths` → 5-signal risk rubric + UI/CRUD auto-skip → `PLAN.md` lock + drift check) to run the lightest engine needed: **`fast-check`** (property-based TS tests), **`Z3`** (SMT math/policy proofs), or **`Quint`** (TLA+ state-machine & concurrency checking). Emits `PROVED` / `BOUNDED_PASS` / `COUNTEREXAMPLE` / `SKIPPED`. | `FormalVerifyResult` |

### Phases 3–4: Delivery & Branch Synchronization

| Skill | When to Use | What It Does | Output Contract |
| :--- | :--- | :--- | :--- |
| **[`pr-create`](pr-create/SKILL.md)** | After clean commits to push and open a PR/MR. | Derives normalized conventional PR/MR titles (including multi-subtask aggregation), resolves mapped reviewers, shows a mandatory compact preview, pushes upstream, attaches redacted `Visual Proof` (auto-uploaded on GitLab; Draft handoff paths on GitHub/Bitbucket), opens a **Draft** PR/MR, and records the URL in `HANDOFF.md`. | `ChangeRequestDraft` |
| **[`branch-sync`](branch-sync/SKILL.md)** | When the target branch moves ahead or merge conflicts appear. | Audits incoming cross-branch runtime contracts (even in non-conflicting files), merges with `git merge --no-commit`, preserves 100% of both branches' intent, runs single-pass cross-module mechanical checks + `feature-verify` (+ `formal-verify` if modeled invariants changed) + Merge Integrity & Security review before committing. | `MergeSyncReport` |

### Post-Gate Compounding & Parallel Tracks

| Skill | When to Use | What It Does | Output Contract |
| :--- | :--- | :--- | :--- |
| **[`compound-learn`](compound-learn/SKILL.md)** | **Only** after a real bug catch, hard violation, formal counterexample, verification retry, or recurring PR/MR comment. | Converts failures into permanent deterministic checks down the 4-tier Inverted Trust Pyramid (`1-static-ast` → `2-regression-test` → `3-workflow-hook` → `4-gotcha-prose` / `harness-backlog`) with mandatory `fail-on-bad-pass-on-good` proof. | `CompoundRuleRecord` |
| **[`bug-diagnose`](bug-diagnose/SKILL.md)** | Unknown bugs, crashes, wrong outputs, flaky tests, or performance regressions. | Enforces a strict `reproduce → minimize → hypothesize → instrument → fix → regression-test` loop—blocking production edits until a deterministic failing reproduction exists—then hands off to `quality-gate`. | `DiagnosisReport` |
| **[`pr-review`](pr-review/SKILL.md)** | Reviewing a fellow engineer's remote PR/MR or branch. | Fetches the merge-base diff + PM/FSD specs, runs 3 parallel read-only audits (Spec, Standards, Risk/Caller Impact), runs isolated executable checks in a temporary `git worktree` (via `core/pr-prepare.ts` when available), and outputs a paste-ready review separating Hard Violations from Judgement Calls. | `ReviewReport` |

---

## Value Object Contracts Summary

All inter-skill data contracts are canonically defined in [DOMAIN.md](DOMAIN.md):

| Value Object | Producer | Primary Consumers |
| :--- | :--- | :--- |
| `HomeRepoBlueprint` | `home-repo-init` | `onboard`, `repo-readiness`, `compound-learn`, `quality-gate`, `dev-director` |
| `WorkspaceConfig` (`WORKSPACE.md`) | `home-repo-init`, `onboard` | All `development/` skills |
| `RepoProfile` (`PROFILE.md`) | `onboard` *(updated by `repo-readiness`)* | All `development/` skills |
| `ReadinessReport` | `repo-readiness` | `dev-director`, `quality-gate`, `compound-learn` |
| `TaskSuite` (`TASK.md`, `PLAN.md`, `HANDOFF.md`) | `task-setup` | `task-workflow-and-continuity`, `quality-gate`, `pr-create`, `branch-sync` |
| `StandardsAuditResult` | `standards-audit` | `quality-gate` |
| `FunctionalVerifyResult` | `feature-verify` | `quality-gate`, `branch-sync`, `pr-create` |
| `SecurityAuditResult` | `security-audit` | `quality-gate` |
| `FormalVerifyResult` | `formal-verify` | `task-setup`, `quality-gate`, `branch-sync`, `pr-create`, `compound-learn` |
| `QualityGateReport` | `quality-gate` | `task-workflow-and-continuity`, `pr-create`, `compound-learn` |
| `CompoundRuleRecord` | `compound-learn` | `dev-director`, Home Repo (`rules/`, `GOTCHAS.md`, `BACKLOG.md`) |
| `DiagnosisReport` | `bug-diagnose` | `quality-gate`, `compound-learn` |
| `ChangeRequestDraft` | `pr-create` | `HANDOFF.md`, VCS Host (GitHub / GitLab / Bitbucket) |
| `MergeSyncReport` | `branch-sync` | `HANDOFF.md` |
| `ReviewReport` | `pr-review` | Human reviewer / VCS PR-MR comments, `compound-learn` |

---

## Common Entry Points

- **First time setting up your machine:** Start with `home-repo-init` → open a repo → run `onboard` → run `repo-readiness`.
- **Starting a new ticket / feature:** Invoke `dev-director` or `task-setup` directly.
- **Resuming work from yesterday:** Invoke `task-workflow-and-continuity` (reads `HANDOFF.md` first).
- **Ready to commit local changes:** Run `quality-gate` (or invoke individual pillars `standards-audit`, `feature-verify`, `security-audit`, `formal-verify`).
- **Debugging a tricky bug or perf regression:** Run `bug-diagnose` → `quality-gate`.
- **Target branch moved ahead:** Run `branch-sync`.
- **Reviewing a teammate's PR/MR:** Run `pr-review`.

---

## Installation

### Gemini CLI (Workspace Scope)

```bash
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

### Manual Context Injection (Cursor, Windsurf, Claude, ChatGPT)
Reference `development/DOMAIN.md` alongside any needed `development/<skill>/SKILL.md` (and its `REFERENCE.md` or `references/` files when required).
