---
name: pr-create
description: >-
  Creates a Draft Pull Request (GitHub / Bitbucket) or Draft Merge Request
  (GitLab) from completed task work using PROFILE.md and WORKSPACE.md
  conventions: commit-style title derivation, multi-subtask aggregation,
  per-repo reviewer lookup, 1-step preview confirmation, and HANDOFF.md
  recording. Use when pushing a finished branch, opening a PR/MR, or right after
  task-workflow-and-continuity finishes.
---

# Create Change Request (PR / MR)

Create a host-agnostic **Draft** Pull Request or Merge Request following [DOMAIN.md](../DOMAIN.md). See [REFERENCE.md](REFERENCE.md) for host CLI commands, title examples, and description template.

## 1. Gather Context

1. Load `PROFILE.md` and `WORKSPACE.md` (host, CLI, default target branch, assignee, reviewers, title/flag conventions).
2. Read the active `TaskSuite` (`TASK.md`, `HANDOFF.md`, including the latest `QualityGateReport` and any `evidenceArtifacts[]` paths) if present, plus `git status -sb`, current branch, and `git log <target>..HEAD --oneline`.
3. Verify the working tree is clean (`git status -sb`) and commits exist ahead of the target branch. **Reuse** the verified `QualityGateReport` and clean-tree boundary status from `HANDOFF.md` rather than re-running mechanical checks or re-dumping verbose logs; check `git status --short` entries via `node "<HOME_REPO>/core/audit-check.ts" --cwd <repo-path> --target <path>` **only** when invoked standalone without a fresh `QualityGateReport` (Lite fallback: `git status -sb`).

## 2. Derive Change Request Fields

1. **Status:** Default to **Draft** (`--draft`) because CI pipelines are still running (unless `PROFILE.md` or user explicitly asks for Ready).
2. **Title (`<development_type>: <clean_summary> #<task_id>`):**
   - Allowed `<development_type>` values from `WORKSPACE.md` / `PROFILE.md` (default: `feat`, `fix`, `enhance`, `refactor`, `chore`, `perf`).
   - Normalize title to a concise lowercase summary: strip bracket tags (`[PROJ]`, `[BE]`, `[FE]`) and layer prefixes (`BE:`, `FE:`, `Mobile:`).
   - **Single-repo parent task:** Use parent task title + `#<parent_task_id>`.
   - **Multi-repo parent task (1 subtask in this repo):** Use the repo's subtask title + `#<subtask_id>`.
   - **Multiple coupled subtasks in the SAME repo:** Determine one general `<development_type>` and concise summary covering the combined context (using `#<parent_task_id>` when all belong to one parent, or listing relevant subtask IDs when mixed).
3. **Target Branch:** Base branch recorded in `HANDOFF.md` / `TASK.md` -> fallback `PROFILE.md` default target -> fallback repository default branch.
4. **Assignee:** Logged-in VCS CLI user (`glab auth status` / `gh auth status`) or `PROFILE.md` `defaultAssignee`.
5. **Reviewer(s):** Read from `PROFILE.md`. If missing, fetch repo members via VCS CLI/API (or ask the user) and offer to save the chosen reviewer(s) into `PROFILE.md`.
6. **Merge Flags:** Leave unset (respect host project defaults) unless `PROFILE.md` or the user specifies otherwise.

## 3. Preview & Confirm (Mandatory)

Write the `Summary / Changes / Verification` description (including the compact `QualityGateReport` summary) to a scratch markdown file (avoids shell quoting bugs), then present a **compact preview** before running any push/create command:

- **Host & Status:** `<GitLab MR | GitHub PR | Bitbucket PR>` (`Draft`)
- **Title:** `<derived title>`
- **Branches:** `<source>` -> `<target>`
- **Assignee:** `@<user>` | **Reviewer(s):** `@<reviewer(s)>`
- **Description summary:** 1–2 line overview
- **Visual Proof (`evidenceArtifacts[]`):** List artifact labels + files to be uploaded (**GitLab**) or handed off for Draft drag-and-drop (**GitHub / Bitbucket**), or `none`

Wait for user approval (or title/field tweaks).

## 4. Push, Attach Proof, Create & Record

1. Push branch upstream if not yet pushed or behind local `HEAD` (`git push -u origin <source>`).
2. **Attach Tangible Proof (Host-Specific, Zero Repo Pollution):**
   - **GitLab (`glab`):** Upload each verified artifact in `evidenceArtifacts[]` via GitLab's native Project Uploads API (`POST /api/v4/projects/:id/uploads`, see [REFERENCE.md](REFERENCE.md)), collect the returned Markdown links (`![label](/uploads/...)`), and embed them under `### Visual Proof` in the temporary description file before creating the MR.
   - **GitHub / Bitbucket (Draft Handoff):** Include a `### Visual Proof` checklist/placeholder in the Draft PR body and print the exact local `<proofDir>` file paths in your reply so the user can drag-and-drop them into the Draft PR before marking it Ready. Never commit verification media into the repository branch.
3. Execute the host CLI command from [REFERENCE.md](REFERENCE.md) (`glab mr create --draft ...` or `gh pr create --draft ...`).
4. **Post-Creation:** Automatically record the returned PR/MR URL (and any uploaded `hostedUrl`s) in `HANDOFF.md` (do **not** modify the PM tracker unless explicitly requested) and return the URL (plus `<proofDir>` paths for GitHub/Bitbucket handoff) to the user.
