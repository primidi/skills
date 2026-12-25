---
name: pr-review
description: >-
  Structured Pull Request (GitHub / Bitbucket) and Merge Request (GitLab)
  verification workflow for reviewing a fellow engineer's work. Uses PROFILE.md
  and WORKSPACE.md to resolve VCS host, PM tracker, and doc sources, then audits
  the diff across Spec, Standards, Risk/Caller Impact, and isolated executable
  checks (tests, typecheck, lint). Use when asked to review a teammate's PR, MR,
  or branch (do not use for self-reviewing your own pre-commit diff; use
  quality-gate or standards-audit instead).
---

# Change Request Review (PR / MR)

End-to-end verification workflow for reviewing a teammate's Pull Request or Merge Request using the contracts in [DOMAIN.md](../DOMAIN.md).

## 1. Load Config & Interactive Intake (Always First)

Load `PROFILE.md` and `WORKSPACE.md` (if present) to know the repo's VCS host (`gh` / `glab` / Bitbucket), PM platform, doc tool, and verification commands.

Check what the user already provided and ask for any missing items in **one concise message**:
1. **PR / MR link** (GitHub PR URL, GitLab MR URL, Bitbucket PR URL, or `<source-branch>` -> `<target-branch>`)
2. **Ticket / Spec link or ID** *(optional — PM task link, doc/FSD link, local `TASK.md`, or "none")*
3. **Additional context** *(optional — focus areas, business rules, trade-offs, or whether to skip running tests)*

Do not start reviewing until you know the target diff and whether a spec exists.

## 2. Gather Context

### Resolve the PR / MR Diff
- **GitLab MR (`.../merge_requests/<iid>`):** Use `glab mr view <url>` (if available) or `git fetch origin merge-requests/<iid>/head`.
- **GitHub PR (`.../pull/<num>`):** Use `gh pr view <url>` (if available) and `git fetch origin pull/<num>/head`.
- **Bitbucket / Branch pair:** `git fetch origin <source> <target>` (or configured Bitbucket CLI/MCP).
- Pin the merge-base diff (`git diff <base>...<ref>`) and commit list (`git log <base>..<ref> --oneline`). Verify the diff is non-empty before spawning subagents.

### Resolve Spec & Standards
- **PM Platform:** Fetch ticket description, acceptance criteria, comments, and subtasks via the configured MCP/plugin/CLI (from `WORKSPACE.md`).
- **Docs / Design:** Fetch via configured doc/design tools if accessible; if `manual-export-fallback`, check `<contextHub>` for local `FSD.md` / `TASK.md` / `.misc/*`.
- **Standards:** Read `PROFILE.md`, repo `readOnlyStandards` (`AGENTS.md` / `CLAUDE.md` / `CONTRIBUTING.md` / `docs/adr/`), and any external home-repo `GOTCHAS.md` if present.

## 3. Verify Across 4 Layers

Read [REFERENCE.md](REFERENCE.md) for exact subagent prompts and checklists.

1. **Parallel Static Audits** — Launch 3 `research` subagents in parallel with fresh context:
   - **Spec & Behavior:** Missing/partial acceptance criteria, behavioral bugs, unrequested scope creep.
   - **Standards & Maintainability:** Repo conventions, ADRs, minimal-diff discipline, high-signal smells (explicitly separating **Hard Violations** vs. **Judgement Calls**).
   - **Risk, Security & Caller Impact:** Trace callers outside the diff (`git grep`), edge cases, concurrency, auth/IDOR, migrations, performance regressions.
2. **Executable Verification** *(unless skipped by user)*:
   - **Full Harness Home Repo (when present):** Delegate isolated worktree setup and mechanical checks to `<HOME_REPO>/core/pr-prepare.ts` (pass `--ref merge-requests/<iid>/head` for GitLab) and `core/verify-runner.ts` (`ast-grep`, typecheck, lint, tests).
   - **Lite Fallback:** Create an isolated temporary `git worktree` (e.g., `..\.pr-review-tmp-<id>`) checked out to `<ref>` so the user's working tree stays untouched, and run `PROFILE.md` verification commands.
   - Audit **test quality** and always clean up the worktree afterward (`git worktree remove --force <path>`).

## 4. Present the `ReviewReport`

Format for fast human review and easy pasting into GitHub/GitLab/Bitbucket:
1. **Mental Walkthrough** — 5–10 bullets summarizing intent, key files, and data/control flow.
2. **Verification Results** — Exact pass/fail outcomes for typecheck, lint, tests, and a brief test-quality note.
3. **Findings (Hard Violations vs. Judgement Calls)** — Group by severity (`Blocker`, `Should-fix`, `Question`, and high-value `Nit`), cite `file:line`, tag axis (`[Spec]`, `[Risk]`, `[Standards]`, `[Tests]`), explain *why*, note **breaking-change / caller impact** of the suggested change, and provide a minimal fix. Never omit minor judgement calls silently.
4. **Verdict** — `Approve`, `Approve with minor comments`, or `Request changes`, with a 1-sentence rationale.
5. **Conditional `compound-learn` Prompt (Non-Blocking):** **Only** when `Blocker`/`Should-fix` findings or real recurring review comments occurred, offer at the end to run **`compound-learn`** so the catch becomes a deterministic rule or check. **Stay silent on clean approvals.**
