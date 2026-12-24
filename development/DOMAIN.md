# Development Domain: Ubiquitous Language & Contracts

This document defines the shared terminology and data contracts (Value Objects) for the `development/` Bounded Context. All skills in `development/` are tool- and host-agnostic: they read environment specifics from `WorkspaceConfig` (`WORKSPACE.md`) and `RepoProfile` (`PROFILE.md`) rather than hardcoding paths, trackers, doc platforms, or git hosts.

---

## 1. Ubiquitous Language

| Term | Definition |
| :--- | :--- |
| **WorkspaceConfig (`WORKSPACE.md`)** | Global user/organization configuration stored in the user's Home Repo or Global Context Folder. Holds shared defaults: context hub path, home repo path, Project Management (PM) platform, Documentation tool + access status, and default git/PR conventions. |
| **RepoProfile (`PROFILE.md`)** | Per-repository configuration inheriting from `WORKSPACE.md`. Stores VCS host, CLI/plugin availability, `PolicyMode`, verification commands, `runtimeVerify` config, `preCommitGates`, `readOnlyStandards`, target branch rule, convention overrides, and default reviewer(s). |
| **Context Hub** | External shared directory (or folder inside a Home Repo) where cross-repo task suites and manually exported specs/FSDs (plus `.misc/` assets) live so Backend, Frontend, and Mobile repos share one source of truth. |
| **Home Repo** | Dedicated personal repository for storing external agent profiles, rules, verification harnesses, and cross-repo configs without modifying audited work repositories. |
| **PolicyMode** | Storage boundary for a repository: `external-only` (never write agent config/docs inside the target repo) or `in-repo` (team-shareable agent docs may live inside the repo). |
| **TaskSuite** | Standardized 3-document bundle (`TASK.md`, `PLAN.md`, `HANDOFF.md`) scoped to a feature or ticket, produced by `task-setup` and maintained by `task-workflow-and-continuity`. |
| **QualityGateReport** | Pre-commit readiness summary produced by `quality-gate` aggregating automated checks, `StandardsAuditResult`, `FunctionalVerifyResult`, `SecurityAuditResult`, disclosed minor judgement calls, and `ImpactCheck` hardening decisions. |
| **ImpactCheck** | Mandatory 3-point breaking-change matrix evaluated before acting on any review judgement call: (a) Task Acceptance Criteria, (b) Spec/FSD contract, and (c) Repo-wide callers (`git grep`). |
| **ChangeRequest** | Vendor-agnostic term for a Pull Request (GitHub / Bitbucket) or Merge Request (GitLab), created by `pr-create` and audited by `pr-review`. |
| **MergeSyncReport** | Audit summary produced by `branch-sync` covering incoming runtime contract inspection, conflict resolution, cross-module verification, and Merge Integrity & Security review. |
| **ReviewReport** | Structured multi-axis review output (Mental Walkthrough, Verification Results, Findings separated into Hard Violations vs. Judgement Calls, Verdict) produced by `pr-review`. |
| **ToolProbe** | Pre-flight check executed by `onboard` to verify whether a PM, Doc, or VCS plugin/MCP/CLI is installed, authenticated, and has sufficient access. |

---

## 2. Config Resolution Order

Every skill in `development/` resolves configuration using the same lookup order before falling back to interactive questions:

1. **Per-repo `PROFILE.md`**:
   - Home Repo: `<HOME_REPO>/repos/<repo_name>/PROFILE.md`
   - Global Context Hub: `<CONTEXT_HUB>/_repos/<repo_name>/PROFILE.md`
   - In-Repo: `<repo_root>/.agents/PROFILE.md` (only when `in-repo`)
2. **Global `WORKSPACE.md`**:
   - `<HOME_REPO>/WORKSPACE.md` or `<CONTEXT_HUB>/WORKSPACE.md`
3. **Fallback**:
   - If neither exists, suggest running `onboard` once (or collect only the minimal missing inputs for the current command).
   - **Guard:** Once `PROFILE.md` (with tools and conventions) already exists for the current repo, **never** auto-invoke `onboard` unless the user explicitly asks to re-onboard or update settings.

---

## 3. Data Contracts (Value Objects)

### `WorkspaceConfig` (`WORKSPACE.md`)
- **Producer:** `onboard`
- **Consumers:** All `development/` skills
- **Fields:** `contextHubPath`, `homeRepoPath` (optional), `externalPlaywrightPath` (optional external Playwright dir for zero-repo-pollution FE verification), `defaultPolicyMode`, `pmPlatform` (`provider`, `interface`), `docTool` (`provider`, `interface`, `accessStatus`: `ok` | `manual-export-fallback`), `defaultConventions` (`branching`, `commits`, `changeRequest`).

### `RepoProfile` (`PROFILE.md`)
- **Producer:** `onboard`
- **Consumers:** All `development/` skills
- **Fields:** `repoName`, `policyMode`, `vcsHost` (`github` | `gitlab` | `bitbucket` | `other`, `cli`, `authenticated`), `defaultTargetBranch`, `verificationCommands` (`targetedTest`, `fullTest`, `typecheck`, `lint`, optional `externalHarness`), `runtimeVerify` (`layer`: `frontend` | `backend` | `fullstack` | `library`, `devCommand`, `baseUrl`, `healthcheck`, `authNote`, `backendMutability`: `local-disposable` | `shared-staging` | `mocked`), `preCommitGates` (`standardsAudit`, `featureVerify`, `securityAudit`), `readOnlyStandards[]`, `conventionOverrides`, `reviewers[]`, `defaultAssignee`.

### `TaskSuite` (`TASK.md`, `PLAN.md`, `HANDOFF.md`)
- **Producer:** `task-setup` (updated continuously by `task-workflow-and-continuity`, `pr-create`, and `branch-sync`)
- **Contents:**
  - `TASK.md`: Ticket metadata, URL, description, Acceptance Criteria checkboxes, spec/FSD/asset links, and layer-divided Subtask Registry.
  - `PLAN.md`: Surgical execution roadmap, caller audit (`git grep`) results, target files/diffs, and verification plan (approved before code edits).
  - `HANDOFF.md`: Active branch, target branch, subtask progress matrix (Status, Commit SHA, Verified), `QualityGateReport` / `MergeSyncReport` summaries, PR/MR URL, blockers, and immediate next action.

### `StandardsAuditResult` (Output of `standards-audit`)
- **Fields:** `standardsHardViolations[]`, `standardsJudgementCalls[]`, `specMissingOrWrong[]`, `specScopeCreep[]` (each with `file:line` and rule/spec citation).

### `FunctionalVerifyResult` (Output of `feature-verify`)
- **Fields:** `verdict` (`PASS (Live)` | `PASS (Ephemeral / Mocked I/O)` | `BLOCKED / PARTIAL`), `mode` (`frontend` | `backend` | `fullstack` | `cli`), `liveCollaborators[]`, `mockedCollaborators[]`, `probeTable[]` (route/endpoint, expected vs actual status/state, envelope/DOM check), `consoleErrors`, `unexpectedNetworkErrors`.

### `SecurityAuditResult` (Output of `security-audit`)
- **Fields:** `findingsBySeverity` (`Critical` | `High` | `Medium` | `Low` with `file:line`, failure scenario, minimal fix), `externalOnlyBoundaryClean` (`pass` | `fail`).

### `QualityGateReport` (Output of `quality-gate`)
- **Fields:** `automatedChecks` (commands + exact pass/fail counts), `standardsAudit`, `featureVerify`, `securityAudit`, `judgementTriage[]` (each minor call + 3-point `ImpactCheck` + `Applied` | `Skipped` + reason), `reverifiedAfterHardening` (bool).

### `ChangeRequestDraft` (Output of `pr-create`)
- **Fields:** `status` (`draft` by default), `title` (`<development_type>: <summary> #<task_id>`), `sourceBranch`, `targetBranch`, `assignee`, `reviewers[]`, `description` (`Summary`, `Changes`, `Verification` incl. `QualityGateReport`), `url` (persisted back into `HANDOFF.md`).

### `MergeSyncReport` (Output of `branch-sync`)
- **Fields:** `targetBranch`, `incomingCommits[]`, `runtimeContractImpacts[]`, `conflictsResolved[]`, `crossModuleVerification`, `mergeIntegrityReview`, `mergeCommitSha`.

### `ReviewReport` (Output of `pr-review`)
- **Fields:** `mentalWalkthrough`, `verificationResults`, `hardViolations[]`, `judgementCalls[]` (tagged `[Spec]`, `[Risk]`, `[Standards]`, `[Tests]` with breaking-change/caller impact notes), `verdict`.
