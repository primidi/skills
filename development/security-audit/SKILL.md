---
name: security-audit
description: >-
  Performs a focused security and workspace-boundary audit on local branch
  changes covering tenant isolation/IDOR, authentication guards, injection and
  path safety, input validation, PII/secret leakage, frontend XSS/redirect
  risks, and external-only clean-tree compliance. Use before committing or when
  asked to security-scan local changes.
---

# Local Security & Boundary Audit

Stateless Domain Service that audits local changes (`<base>...HEAD` + working tree) and emits a `SecurityAuditResult` per [DOMAIN.md](../DOMAIN.md). See [REFERENCE.md](REFERENCE.md) for the full checklist and subagent prompt.

## 1. Scope & Adaptive Execution

1. Load `PROFILE.md` (`policyMode`, `runtimeVerify.layer`) and inspect `git diff --name-only <base>...HEAD` + `git status -sb`.
2. **Adaptive Token Strategy:**
   - **Small/surgical diff (≤ 5 changed code files):** Execute deterministic static checks (`git grep` for unsafe patterns on touched files) + direct diff review inline.
   - **Medium/large diff (> 5 changed code files or auth/crypto/payment/SQL changes):** Launch a fresh read-only `Security Auditor` subagent (`research`, ≤ 350 words) using [REFERENCE.md](REFERENCE.md) alongside deterministic static checks.

## 2. Audit Checks (By Layer)

1. **Backend / API Changes:**
   - **Tenant Isolation & IDOR:** Resource ownership (`bpr_id`, `org_id`, `user_id`) filtered in queries using verified auth context—never trusted from client body/query/params.
   - **Auth & Authorization Guards:** Every new/modified route carries the required auth/role guard; verify route ordering does not shadow protected paths.
   - **Injection & Path Safety:** Parameterized SQL/ORM bindings only (zero string interpolation); reject `..` path traversal and sanitize download filenames / `Content-Disposition`.
   - **Input Validation & Error Hygiene:** Strict DTO/schema validation; user-facing errors use safe messages (no raw stack traces, SQL errors, or internal columns leaked).
   - **Secrets & PII Hygiene:** No hardcoded secrets, no raw PII/tokens/credentials logged or returned in unrelated responses.
2. **Frontend Changes:**
   - **XSS & Injection:** Flag `dangerouslySetInnerHTML`, `v-html`, unescaped HTML, or `javascript:` URLs.
   - **Open Redirects & Storage:** Flag unvalidated redirect targets and sensitive secrets/PII stored in `localStorage` or logged to `console`.
3. **Workspace Boundary Check (`external-only`):**
   - Inspect `git status --short`: when `PolicyMode` is `external-only`, confirm **zero** untracked or modified `.agents/`, `AGENTS.md`, `CLAUDE.md`, `PROFILE.md`, or scratch files inside the repository.

## 3. Emit `SecurityAuditResult`

Report only concrete, evidence-backed findings grouped by severity (`Critical` / `High` / `Medium` / `Low`) with `file:line`, failure/exploit scenario, and minimal fix, plus `externalOnlyBoundaryClean: PASS | FAIL`. Scope findings to the diff and directly affected surfaces—if you notice an issue in an untouched baseline file, tag it `[Pre-existing / Out-of-Scope]` so it does not bloat a surgical PR. Never invent hypotheticals with no basis in the diff.
