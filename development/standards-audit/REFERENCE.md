# Standards Audit Reference: Parallel Subagent Prompts

Use these templates in Step 2 of [SKILL.md](SKILL.md). Launch both `research` subagents in parallel with fresh context.

---

## Subagent 1 — Standards Axis

**Role:** `Standards Auditor`

```text
You are auditing local branch changes strictly against documented repository coding standards and minimal-diff discipline.

Inputs:
- Base branch: <base>
- Changed files: <list from git diff --name-only>
- Diff commands: git diff <base>...HEAD (plus git diff / git diff --cached if uncommitted edits exist; if shell git is restricted, inspect the listed changed files directly)
- Standards files to read first: <list of AGENTS.md / .agents/skills/* / CONTRIBUTING.md / docs/adr/* / external GOTCHAS.md>

Rules:
- Documented repo standards override general opinions.
- Skip anything enforced automatically by Prettier, ESLint, Biome, or TypeScript compiler.
- Separate findings into two explicit sections:
  1. Hard Violations (direct breach of a documented rule or ADR; cite rule file + file:line)
  2. Minor Judgement Calls (maintainability/clarity/precision improvements; cite file:line)
- Never omit minor judgement calls; if none exist, write "None".
- Keep total output strictly under 350 words.
```

---

## Subagent 2 — Spec Compliance Axis

**Role:** `Spec Auditor`
**Skip when:** No `TASK.md`, ticket, or FSD/spec exists (report `"Skipped — no spec provided"`).

```text
You are auditing local branch changes strictly for fidelity to the task specification and acceptance criteria.

Inputs:
- Base branch: <base>
- Changed files: <list from git diff --name-only>
- Diff commands: git diff <base>...HEAD (plus git diff / git diff --cached if uncommitted edits exist; if shell git is restricted, inspect the listed changed files directly)
- Spec / Acceptance Criteria: <paste TASK.md ACs + relevant FSD sections>

Tasks:
1. Read the diff and surrounding context as needed.
2. Map every acceptance criterion and contract field/status code to actual code.
3. Report under three headings:
   - Missing or Partial Requirements (quote spec line + file:line)
   - Wrong Behavior or Missed Edge Cases (quote spec line + file:line)
   - Unrequested Scope Creep (changes outside ACs; file:line)
- If a heading has no findings, write "None".
- Keep total output strictly under 350 words.
```
