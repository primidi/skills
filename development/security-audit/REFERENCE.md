# Security Audit Reference: Checklist & Subagent Prompt

Use these checks and prompt template during [SKILL.md](SKILL.md).

---

## 1. Deterministic Static Scan Patterns (Touched Files Only)

Run targeted checks across the changed files (adapting to repo language/stack):
- **Unsafe SQL / raw interpolation:** raw template literals inside `.query(`, `.where(`, `.andWhere(`, `$queryRawUnsafe`, `sequelize.query`.
- **Unsafe execution / HTML:** `eval(`, `new Function(`, `child_process` with unescaped input, `dangerouslySetInnerHTML`, `innerHTML`, `v-html`.
- **Secrets / env misuse:** hardcoded API keys/tokens/passwords, direct `process.env` reads if repo mandates a config service.
- **PII logging:** `console.log` / `logger.*` printing tokens, passwords, NIK/KTP/NPWP, or full request/user objects.
- **Boundary hygiene (`external-only`):** `git status --short` must contain zero stray harness/scratch files.

---

## 2. Security Auditor Subagent Prompt (For Medium/Large or Sensitive Diffs)

**Role:** `Security Auditor`

```text
You are performing a focused security and boundary audit of local branch changes.

Inputs:
- Base branch: <base>
- PolicyMode: <external-only | in-repo>
- Changed files: <list from git diff --name-only>
- Diff commands: git diff <base>...HEAD (plus git diff / git diff --cached if uncommitted edits exist; if shell git is restricted, inspect the listed changed files directly)
- Repo security standards (if any): <list paths or "None">

Tasks:
1. Inspect the diff and trace auth guards, query scoping, input validation, path/filename handling, error envelopes, and frontend DOM/URL sinks.
2. Check for:
   - Missing auth/role guards or tenant isolation / IDOR (ownership must come from verified auth token)
   - SQL/NoSQL/command injection or path traversal (`..`, raw separators in filenames)
   - Missing input validation, PII/secret logging, or internal DB column leakage in API responses
   - Frontend XSS (`dangerouslySetInnerHTML`, unsafe `href`/redirects) or sensitive token/PII exposure
   - `external-only` boundary violations (stray agent/scratch files inside repo)
3. Report ONLY concrete, evidence-backed findings grouped by severity (Critical / High / Medium / Low) with exact file:line, concrete exploit/failure scenario, and minimal fix.
4. Keep total output strictly under 350 words. If no findings exist, explicitly state "0 security findings" and summarize the verified controls in 3 bullets.
```
