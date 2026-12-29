---
name: branch-sync
description: >-
  Safely synchronizes an active feature or PR/MR branch with an updated
  destination branch by auditing incoming runtime contracts, merging with
  --no-commit, resolving conflicts without dropping either branch's intent,
  verifying both our modules and incoming affected modules (including
  feature-verify on changed contracts), and running a Merge Integrity and
  Security review before committing and pushing. Use when the target branch has
  moved ahead or when resolving merge conflicts on a PR/MR branch.
---

# Safe Destination-Branch Sync & Conflict Resolution

Stateless Domain Service that merges an updated target branch safely and emits a `MergeSyncReport` per [DOMAIN.md](../DOMAIN.md). See [REFERENCE.md](REFERENCE.md) for the Merge Integrity & Security subagent prompt and checklist.

## 1. Fetch & Audit Incoming Runtime Contracts (Before Merging)

1. Load `PROFILE.md`, `HANDOFF.md` (target branch), and confirm the working tree is clean (`git status -sb`).
2. Fetch remote target: `git fetch origin <target>`.
3. Inspect incoming commits and diffs (`git log HEAD..origin/<target> --oneline`, `git diff HEAD...origin/<target> --stat`).
4. **Cross-Branch Contract Audit:** Check whether incoming commits changed shared runtime contracts—even in **non-conflicting** files (e.g., changed URL/storage path formats like leading slashes, DTO fields, repository return shapes, error codes, or shared constants) that interact with our feature.

## 2. Merge Safely (`--no-commit`)

1. Run `git merge --no-commit --no-ff origin/<target>`.
2. Resolve any conflicts preserving **100% of both branches' intent**—never silently drop incoming logic or overwrite our feature code.
3. If the Cross-Branch Contract Audit found a compatibility gap in non-conflicting files, apply the minimal surgical adaptation and test for it.

## 3. Cross-Boundary Verification

Before committing the merge:
1. **Single Mechanical Pass on Merged Tree:** Because the merge introduces incoming code that has not passed `quality-gate` Step 1 yet, run mechanical verification **once** across the merged tree — `node "<HOME_REPO>/core/verify-runner.ts" --cwd <repo-path>` + checking `git status --short` entries via `node "<HOME_REPO>/core/audit-check.ts" --cwd <repo-path> --target <path>` in Full Harness repos, or `PROFILE.md` targeted + service tests, typecheck, and lint across **both** our modified modules **and** the incoming affected modules/services in Lite repos.
2. Run **`feature-verify`** on our affected endpoints/routes, explicitly probing any **incoming contract shape** discovered in Step 1. If incoming commits modify a `PROFILE.md` `criticalPaths` module or a formally modeled contract/state machine, re-run **`formal-verify`** as well.
3. Run a **Merge Integrity & Security Review** subagent (`research`, ≤ 350 words) over `git diff --cached` using [REFERENCE.md](REFERENCE.md) to verify zero dropped hunks, zero conflict markers, and intact security controls.

## 4. Commit, Push & Update Continuity

1. Commit the verified merge (`git commit`), honoring repo pre-commit hooks.
2. Confirm with user (or push if already requested for conflict resolution on an open PR/MR): `git push origin <source>`.
3. Record `MergeSyncReport` (incoming commits, resolved conflicts, contract adaptations, verification counts, merge commit SHA) in `HANDOFF.md`.
