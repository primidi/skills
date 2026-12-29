# Development Domain: Ubiquitous Language & Contracts

This document defines the shared terminology and data contracts (Value Objects) for the `development/` Bounded Context. All skills in `development/` are tool- and host-agnostic: they read environment specifics from `WorkspaceConfig` (`WORKSPACE.md`) and `RepoProfile` (`PROFILE.md`) rather than hardcoding paths, trackers, doc platforms, or git hosts.

---

## 1. Ubiquitous Language

| Term | Definition |
| :--- | :--- |
| **WorkspaceConfig (`WORKSPACE.md`)** | Global user/organization configuration stored in the user's Home Repo or Global Context Folder. Holds shared defaults: context hub path, home repo path, Project Management (PM) platform, Documentation tool + access status, and default git/PR conventions. |
| **RepoProfile (`PROFILE.md`)** | Per-repository configuration inheriting from `WORKSPACE.md`. Stores VCS host, CLI/plugin availability, `PolicyMode`, verification commands, `runtimeVerify` config, `preCommitGates`, `readOnlyStandards`, target branch rule, convention overrides, and default reviewer(s). |
| **Context Hub** | External shared directory (or folder inside a Home Repo) where cross-repo task suites and manually exported specs/FSDs (plus `.misc/` assets) live so Backend, Frontend, and Mobile repos share one source of truth. |
| **Home Repo** | Dedicated personal, vendor-neutral repository (bootstrapped once via `home-repo-init`, located via `WORKSPACE.md` or `$AGENT_HOME_ROOT` / configured home-repo env var) storing external profiles, gotchas, rules, templates, and optional mechanical verification harnesses (`Lite` or `Full Harness` tier) without modifying audited work repositories. |
| **HomeRepoBlueprint** | Configuration blueprint produced by `home-repo-init` defining tier (`lite` \| `full-harness`), path, env var name (default `AGENT_HOME_ROOT`), default policy, adapters (`antigravity`, `claude-code`, `manual`), OS installers, and optional external Playwright tool directory. |
| **PolicyMode** | Storage boundary for a repository: `external-only` (never write agent config/docs inside the target repo) or `in-repo` (team-shareable agent docs may live inside the repo). |
| **FeatureMap** | Optional living table in `PROFILE.md` mapping core features/domains to routes or endpoints, source files, and verification probes so `feature-verify` and `bug-diagnose` skip rediscovery. |
| **TaskSuite** | Standardized 3-document bundle (`TASK.md`, `PLAN.md`, `HANDOFF.md`) scoped to a feature or ticket, produced by `task-setup` (optionally preceded by a read-only `ResearchSummary`) and maintained by `task-workflow-and-continuity`. |
| **ResearchSummary** | Optional compact (≤ 300-word) read-only codebase map produced before `PLAN.md` during `task-setup` on complex or unfamiliar tickets (RPI: Research → Plan → Implement). |
| **QualityGateReport** | Pre-commit readiness summary produced by `quality-gate` aggregating automated checks, `StandardsAuditResult`, `FunctionalVerifyResult`, `SecurityAuditResult`, optional `FormalVerifyResult`, disclosed minor judgement calls, `ImpactCheck` hardening decisions, and conditional `compoundCandidates[]`. |
| **FormalVerifyResult** | Risk-triggered formal verification summary produced by `formal-verify` (`PROVED` \| `BOUNDED_PASS` \| `COUNTEREXAMPLE` \| `SKIPPED`), recording trigger reason, mode/engine (`quint` \| `z3` \| `fast-check`), invariants checked, minimized counterexamples, and external spec artifact paths. |
| **CompoundRuleRecord** | Output of `compound-learn` recording how a real bug catch, violation, retry, or review comment was pushed down the 4-tier Inverted Trust Pyramid (`1-static-ast` → `2-regression-test` → `3-workflow-hook` → `4-gotcha-prose` / `harness-backlog`) with `fail-on-bad-pass-on-good` proof. |
| **DiagnosisReport** | Output of `bug-diagnose` capturing `reproductionCommand`, `minimalRepro`, ranked `hypotheses[]`, `rootCause`, `minimalFix`, verified failing-then-passing `regressionTest`, and optional `compoundCandidate`. |
| **ImpactCheck** | Mandatory 3-point breaking-change matrix evaluated before acting on any review judgement call: (a) Task Acceptance Criteria, (b) Spec/FSD contract, and (c) Repo-wide callers (`git grep`). |
| **ChangeRequest** | Vendor-agnostic term for a Pull Request (GitHub / Bitbucket) or Merge Request (GitLab), created by `pr-create` and audited by `pr-review`. |
| **MergeSyncReport** | Audit summary produced by `branch-sync` covering incoming runtime contract inspection, conflict resolution, cross-module verification, and Merge Integrity & Security review. |
| **ReviewReport** | Structured multi-axis review output (Mental Walkthrough, Verification Results, Findings separated into Hard Violations vs. Judgement Calls, Verdict) produced by `pr-review`. |
| **ReadinessReport** | Output of `repo-readiness` scoring a repo across 6 agent-readiness pillars (including existing-harness drift triage) and verifying scaffolded `GOTCHAS.md`, `verify.mjs`, and `ast-grep` rules. |
| **ToolProbe** | Pre-flight check executed by `onboard` to verify whether a PM, Doc, or VCS plugin/MCP/CLI is installed, authenticated, and has sufficient access. |

---

## 2. Config Resolution Order

Every skill in `development/` resolves `<HOME_REPO>` (`WORKSPACE.md` `homeRepoPath`, `$AGENT_HOME_ROOT` / `$env:AGENT_HOME_ROOT`, or any configured home-repo env var injected at session start) and configuration in this lookup order before falling back to interactive questions:

1. **Per-repo `PROFILE.md`**:
   - Home Repo: `<HOME_REPO>/repos/<repo_name>/PROFILE.md`
   - Global Context Hub: `<CONTEXT_HUB>/_repos/<repo_name>/PROFILE.md`
   - In-Repo: `<repo_root>/.agents/PROFILE.md` (only when `in-repo`)
2. **Global `WORKSPACE.md`**:
   - `<HOME_REPO>/WORKSPACE.md` or `<CONTEXT_HUB>/WORKSPACE.md`
3. **Fallback**:
   - If no Home Repo exists yet and the user wants externalized profiles/harnesses, suggest running `home-repo-init` once per engineer.
   - If no `PROFILE.md` exists for the current repo, suggest running `onboard` once (or collect only the minimal missing inputs for the current command).
   - **Guard:** Once `PROFILE.md` (with tools and conventions) already exists for the current repo, **never** auto-invoke `onboard` unless the user explicitly asks to re-onboard or update settings.

---

## 3. Data Contracts (Value Objects)

### `HomeRepoBlueprint` (Output of `home-repo-init`)
- **Producer:** `home-repo-init`
- **Consumers:** `onboard`, `repo-readiness`, `compound-learn`, `quality-gate`, `dev-director`
- **Fields:** `tier` (`lite` | `full-harness`), `homeRepoPath`, `envVarName` (default `AGENT_HOME_ROOT`), `defaultPolicyMode` (`external-only` | `in-repo`), `adapters[]` (`antigravity` | `claude-code` | `manual`), `osTargets[]` (`windows` | `posix`), `externalPlaywrightEnabled` (bool).

### `ReadinessReport` (Output of `repo-readiness`)
- **Producer:** `repo-readiness`
- **Consumers:** `dev-director`, `quality-gate`, `compound-learn`
- **Fields:** `repoName`, `policyMode`, `profileDir`, `scorecard` (`buildTypecheck`, `testability`, `staticAnalysis`, `runtimeProof`, `footguns`, `harnessDrift`), `driftActions[]` (`accurate` | `overridden` | `promoted`), `artifactsUpdated[]` (`GOTCHAS.md`, `verify.mjs`, `rules/*`, `PROFILE.md`), `verifyRunnerPassed` (bool).

### `WorkspaceConfig` (`WORKSPACE.md`)
- **Producer:** `home-repo-init` / `onboard`
- **Consumers:** All `development/` skills
- **Fields:** `contextHubPath`, `homeRepoPath` (optional), `envVarName` (optional, default `AGENT_HOME_ROOT`), `externalPlaywrightPath` (optional external Playwright dir for zero-repo-pollution FE & Bruno-report proof verification), `ffmpegAvailable` (optional bool for `.webm` -> `.gif` conversion), `defaultPolicyMode`, `pmPlatform` (`provider`, `interface`), `docTool` (`provider`, `interface`, `accessStatus`: `ok` | `manual-export-fallback`), `apiClient` (optional: `provider`: `bruno` | `insomnia` | `newman` | `none`, `interface`: `mcp+cli` | `cli` | `none`, `skipHeaders[]`), `defaultConventions` (`branching`, `commits`, `changeRequest`).

### `RepoProfile` (`PROFILE.md`)
- **Producer:** `onboard` *(optional `readinessScorecard` and `externalHarness` updated by `repo-readiness`)*
- **Consumers:** All `development/` skills
- **Fields:** `repoName`, `policyMode`, `vcsHost` (`github` | `gitlab` | `bitbucket` | `other`, `cli`, `authenticated`), `defaultTargetBranch`, `verificationCommands` (`targetedTest`, `fullTest`, `typecheck`, `lint`, optional `externalHarness`), `runtimeVerify` (`layer`: `frontend` | `backend` | `fullstack` | `library`, `devCommand`, `baseUrl`, `healthcheck`, `authNote`, `backendMutability`: `local-disposable` | `shared-staging` | `mocked`, `proofCapture`: `{ mode: 'auto' | 'screenshot' | 'gif' | 'video' | 'off', maxSizeMb, redactSelectors[] }`, optional `apiClient`: `{ provider, interface, collectionPath, defaultEnv, skipHeaders[] }`), `preCommitGates` (`standardsAudit`, `featureVerify`, `securityAudit`, optional `formalVerify`: `'auto' | 'enabled' | 'disabled'`), optional `formalVerify` (`engines[]`: `'fast-check' | 'z3' | 'quint'`, `criticalPaths[]`, `specDir`), `readOnlyStandards[]`, `readinessScorecard` (optional: Build/Tests/Lint/Runtime/Footguns/HarnessDrift), `featureMap[]` (optional: `feature` → `routes/endpoints` → `files` → `verifyProbe`), `conventionOverrides`, `reviewers[]`, `defaultAssignee`.

### `TaskSuite` (`TASK.md`, `PLAN.md`, `HANDOFF.md`)
- **Producer:** `task-setup` (updated continuously by `task-workflow-and-continuity`, `pr-create`, and `branch-sync`)
- **Contents:**
  - `TASK.md`: Ticket metadata, URL, description, Acceptance Criteria checkboxes, spec/FSD/asset links, and layer-divided Subtask Registry.
  - `PLAN.md`: Surgical execution roadmap, optional read-only `ResearchSummary` (RPI), caller audit (`git grep`) results, vertical tracer-bullet slices (for cross-layer ACs), target files/diffs, and verification plan (approved before code edits).
  - `HANDOFF.md`: Active branch, target branch, subtask progress matrix (Status, Commit SHA, Verified), `QualityGateReport` / `MergeSyncReport` summaries, PR/MR URL, blockers, and immediate next action.

### `StandardsAuditResult` (Output of `standards-audit`)
- **Fields:** `standardsHardViolations[]`, `standardsJudgementCalls[]`, `specMissingOrWrong[]`, `specScopeCreep[]` (each with `file:line` and rule/spec citation).

### `FunctionalVerifyResult` (Output of `feature-verify`)
- **Fields:** `verdict` (`PASS (Live)` | `PASS (Ephemeral / Mocked I/O)` | `BLOCKED / PARTIAL`), `mode` (`frontend` | `backend` | `fullstack` | `cli`), `liveCollaborators[]`, `mockedCollaborators[]`, `probeTable[]` (route/endpoint, expected vs actual status/state, envelope/DOM check), `evidenceArtifacts[]` (optional: `{ label, type: 'screenshot' | 'video' | 'gif' | 'html' | 'transcript', localPath, hostedUrl?, flow }`, stored outside repo in `<contextHub>/<feature>/<task_id>/proof/` or `<artifactDir>/scratch/proof/`), `consoleErrors`, `unexpectedNetworkErrors`.

### `SecurityAuditResult` (Output of `security-audit`)
- **Fields:** `findingsBySeverity` (`Critical` | `High` | `Medium` | `Low` with `file:line`, failure scenario, minimal fix), `externalOnlyBoundaryClean` (`pass` | `fail`).

### `FormalVerifyResult` (Output of `formal-verify`)
- **Producer:** `formal-verify`
- **Consumers:** `task-setup`, `quality-gate`, `branch-sync`, `pr-create`, `compound-learn`
- **Fields:** `trigger` (`criticalPaths` | `riskRubric` | `planLock` | `drift` | `manual` | `autoSkipped`), `mode` (`design-model` | `code-property` | `smt-proof`), `engine` (`quint` | `z3` | `fast-check` | `none`), `verdict` (`PROVED` | `BOUNDED_PASS` | `COUNTEREXAMPLE` | `SKIPPED`), `boundsNote` (optional: sample count / step depth / skip reason), `invariantsChecked[]`, `counterexamples[]`, `specArtifacts[]` (stored outside repo in `<HOME_REPO>/repos/<repo>/formal/` or `<contextHub>/<feature>/<task_id>/formal/` when `external-only`).

### `QualityGateReport` (Output of `quality-gate`)
- **Fields:** `automatedChecks` (commands + exact pass/fail counts), `standardsAudit`, `featureVerify`, `securityAudit`, `formalVerify` (optional `FormalVerifyResult` when triggered or explicitly skipped), `judgementTriage[]` (each minor call + 3-point `ImpactCheck` + `Applied` | `Skipped` + reason), `reverifiedAfterHardening` (bool), `compoundCandidates[]` (optional; populated **only** when hard violations, failed probes, Critical/High security findings, formal counterexamples, or real retries occurred).

### `CompoundRuleRecord` (Output of `compound-learn`)
- **Fields:** `triggerSource` (`quality-gate` | `formal-verify` | `pr-review` | `bug-diagnose` | `manual`), `policyMode`, `tier` (`1-static-ast` | `2-regression-test` | `3-workflow-hook` | `4-gotcha-prose` | `harness-backlog`), `artifactPath`, `proofResult` (`fail-on-bad-pass-on-good` verified).

### `DiagnosisReport` (Output of `bug-diagnose`)
- **Fields:** `reproductionCommand`, `minimalRepro`, `hypotheses[]`, `rootCause` (`file:line`), `minimalFix`, `regressionTest` (proved failing before fix, passing after), `compoundCandidate` (optional).

### `ChangeRequestDraft` (Output of `pr-create`)
- **Fields:** `status` (`draft` by default), `title` (`<development_type>: <summary> #<task_id>`), `sourceBranch`, `targetBranch`, `assignee`, `reviewers[]`, `description` (`Summary`, `Changes`, `Verification` incl. `QualityGateReport` and `Visual Proof` embeds/handoff), `evidenceAttachments[]` (optional: uploaded GitLab URLs or GitHub/Bitbucket Draft local-path handoff), `url` (persisted back into `HANDOFF.md`).

### `MergeSyncReport` (Output of `branch-sync`)
- **Fields:** `targetBranch`, `incomingCommits[]`, `runtimeContractImpacts[]`, `conflictsResolved[]`, `crossModuleVerification`, `mergeIntegrityReview`, `mergeCommitSha`.

### `ReviewReport` (Output of `pr-review`)
- **Fields:** `mentalWalkthrough`, `verificationResults`, `hardViolations[]`, `judgementCalls[]` (tagged `[Spec]`, `[Risk]`, `[Standards]`, `[Tests]` with breaking-change/caller impact notes), `verdict`.
