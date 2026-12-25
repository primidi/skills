# Compound Learn Reference: Escalation Matrix, Templates & Proof Commands

Use these templates during [SKILL.md](SKILL.md). All paths use `<HOME_REPO>` (resolved via `WORKSPACE.md` `homeRepoPath` or `$AGENT_HOME_ROOT` / `$env:AGENT_HOME_ROOT`) and `<profileDir>` (typically `<HOME_REPO>/repos/<repo_name>`).

---

## 1. Inverted Trust Pyramid Decision Matrix

Prefer deterministic automation over prose. Stop at the **first** tier that reliably prevents recurrence:

| Tier | `CompoundRuleRecord.tier` | Target in `external-only` (Full Harness) | Target in `external-only` (Lite) | Target in `in-repo` |
| :--- | :--- | :--- | :--- | :--- |
| **1 — Static / AST** | `1-static-ast` | `<profileDir>/rules/rules/<rule-id>.yml` | Use Tier 2 or log `harness-backlog` | Repo linter / `tsconfig` / `sgconfig.yml` |
| **2 — Regression Test** | `2-regression-test` | Repo test suite (or `<profileDir>/verify.mjs`) | Repo test suite | Repo test suite |
| **3 — Workflow Hook** | `3-workflow-hook` | `<HOME_REPO>/core/audit-check.ts` | Log `harness-backlog` + Tier 4 | Repo pre-commit / hook script |
| **4 — Prose (Last Resort)** | `4-gotcha-prose` | 1 line in `<profileDir>/GOTCHAS.md` | 1 line in `<profileDir>/GOTCHAS.md` | 1 line in repo `AGENTS.md` |
| **Harness Gap** | `harness-backlog` | `<HOME_REPO>/BACKLOG.md` | `<HOME_REPO>/BACKLOG.md` | `<HOME_REPO>/BACKLOG.md` |

---

## 2. Tier 1 (`1-static-ast`) — `ast-grep` Rule Starter & Proof

### Rule File (`<profileDir>/rules/rules/<rule-id>.yml`)
```yaml
id: no-unsafe-raw-query
language: TypeScript
severity: error
message: Use parameterized queries instead of string interpolation in raw SQL calls.
rule:
  pattern: $DB.query(`$$$`)
```

### Minimal `sgconfig.yml` (`<profileDir>/rules/sgconfig.yml`)
```yaml
ruleDirs:
  - ./rules
```

### Mandatory `fail-on-bad-pass-on-good` Proof (Scratch Snippet)
Run in a temporary scratch directory (never leave throwaway files inside an `external-only` repo):

**PowerShell:**
```powershell
$scratch = Join-Path $env:TEMP "compound-proof"
New-Item -ItemType Directory -Force $scratch | Out-Null
Set-Content (Join-Path $scratch "bad.ts") 'db.query(`SELECT * FROM users WHERE id = ${userId}`);'
Set-Content (Join-Path $scratch "good.ts") 'db.query("SELECT * FROM users WHERE id = $1", [userId]);'

# 1. Must FAIL (non-zero exit) on bad snippet
npx --prefix "$env:AGENT_HOME_ROOT" ast-grep scan --config "<profileDir>\rules\sgconfig.yml" (Join-Path $scratch "bad.ts")
# Expected: $LASTEXITCODE -ne 0

# 2. Must PASS (exit 0) on fixed snippet
npx --prefix "$env:AGENT_HOME_ROOT" ast-grep scan --config "<profileDir>\rules\sgconfig.yml" (Join-Path $scratch "good.ts")
# Expected: $LASTEXITCODE -eq 0

Remove-Item -Recurse -Force $scratch
```

**POSIX (`bash`/`zsh`):**
```sh
scratch="$(mktemp -d)"
printf '%s\n' 'db.query(`SELECT * FROM users WHERE id = ${userId}`);' > "$scratch/bad.ts"
printf '%s\n' 'db.query("SELECT * FROM users WHERE id = $1", [userId]);' > "$scratch/good.ts"

# 1. Must FAIL (non-zero) on bad.ts; 2. Must PASS (0) on good.ts
npx --prefix "$AGENT_HOME_ROOT" ast-grep scan --config "<profileDir>/rules/sgconfig.yml" "$scratch/bad.ts"
npx --prefix "$AGENT_HOME_ROOT" ast-grep scan --config "<profileDir>/rules/sgconfig.yml" "$scratch/good.ts"

rm -rf "$scratch"
```

---

## 3. Tier 2 (`2-regression-test`) & Tier 3 (`3-workflow-hook`) Proof Patterns

- **Tier 2 Proof:**
  1. Write the test asserting the exact bug contract at the real call seam.
  2. Verify it fails on unpatched logic (or inspect the failure trace from `bug-diagnose` / red-phase TDD) and passes after the fix.
  3. If placing an external smoke check in `<profileDir>/verify.mjs`, run `node "<HOME_REPO>/core/verify-runner.ts" --cwd <repo-path> --force`.
- **Tier 3 Proof (`audit-check.ts`):**
  1. Add a focused test case in `<HOME_REPO>/tests/harness.test.ts` (or invoke `node "<HOME_REPO>/core/audit-check.ts"` directly) with a violating tool payload -> verify exit non-zero + clear block reason.
  2. Re-run with an allowed payload -> verify exit zero.
  3. Run `<HOME_REPO>` test suite (`npm test` / `node --test`) to ensure zero regressions.

---

## 4. Tier 4 (`4-gotcha-prose`) & `BACKLOG.md` Hygiene

### `GOTCHAS.md` Line Standard
- **Good (1 line, crisp trigger + action):**
  `- Always pass explicit tenantId from auth context to InvoiceRepo.findById; never trust route params.`
- **Bad (bloated essay):**
  Multi-paragraph explanation repeating code style rules already enforced by ESLint/TypeScript.

### `BACKLOG.md` Active Friction Queue Entry (`harness-backlog`)
```markdown
- **[YYYY-MM-DD] <Short friction title>**
  - **Observed On:** `<repo_name or workflow step>`
  - **Concrete Friction:** `<1-sentence failure or manual workaround>`
  - **Proposed Minimal Fix:** `<smallest deterministic script/rule/adapter change>`
```

---

## 5. `CompoundRuleRecord` Output Template

```markdown
### Compound Rule Record (`compound-learn`)
- **Trigger Source:** `quality-gate` | `pr-review` | `bug-diagnose` | `manual`
- **Policy Mode:** `external-only` | `in-repo`
- **Tier:** `1-static-ast` | `2-regression-test` | `3-workflow-hook` | `4-gotcha-prose` | `harness-backlog`
- **Artifact Path:** `<exact file path created or updated>`
- **Proof Result:** `PASS (fail-on-bad-pass-on-good verified: <concise command + exit codes>)`
- **Repo Verify:** `<verify-runner / linter / test status; 0 stray files in external-only>`
```
