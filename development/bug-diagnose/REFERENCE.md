# Bug Diagnose Reference: Feedback Loops, Seams & Report Template

Use these playbooks and templates during [SKILL.md](SKILL.md). Place any throwaway repro scripts in `<artifactDir>/scratch/` (never inside an `external-only` repository).

---

## 1. Feedback-Loop Selection Ladder

Try the fastest deterministic loop first; iterate on it until it runs in seconds with a sharp pass/fail assertion:

| Priority | Loop Type | Best For |
| :--- | :--- | :--- |
| **1** | **Targeted Failing Test** (unit / integration / contract) | Pure logic, services, repositories, API handlers |
| **2** | **HTTP / `feature-verify` Repro Probe** | Routing, auth guards, middleware, DTO validation, serialization |
| **3** | **CLI Invocation + Fixture Diff** | Parsers, scripts, build tools, code generators |
| **4** | **Headless Browser Script** (external Playwright in `<artifactDir>/scratch/`) | UI state bugs, hydration errors, client network races |
| **5** | **Trace / Payload Replay** | Bugs triggered by real request payloads, webhooks, or event logs |
| **6** | **Automated `git bisect run`** | Regressions between a known-good commit and `HEAD` |
| **7** | **Minimal Scratch Harness** | Isolating one module with mocked external I/O when full boot is slow |

### If No Loop Can Be Built
Stop before editing code. List the loops attempted and ask the user for:
1. Access or instructions to reach the failing environment, **or**
2. A captured artifact (request/response payload, log excerpt, HAR, stack trace), **or**
3. Explicit approval to add scoped diagnostic instrumentation.

---

## 2. Flaky & Performance Branches

- **Flaky / Race Bugs:** Loop the trigger `50–100x`, run in parallel, pin timestamps/RNG seeds, or inject controlled delays at async boundaries until failure rate is high enough to falsify hypotheses reliably.
- **Performance Regressions:** Do not guess with console logs. Record a baseline (`N` runs median/p95, profiler flamegraph, or DB `EXPLAIN ANALYZE`), bisect or isolate the hot path, apply the fix, and compare before/after numbers under identical inputs.

---

## 3. Instrumentation & Deterministic Cleanup

Tag every temporary diagnostic line with a single session token, e.g. `[DEBUG-9c4a]`:
```ts
console.error('[DEBUG-9c4a]', { orderId, status, computedTotal });
```

Before emitting `DiagnosisReport`, verify zero tagged logs remain:
- **Git grep (cross-platform):** `git grep -n "DEBUG-9c4a"` (must return empty).
- **PowerShell:** `Select-String -Path .\src\* -Pattern "DEBUG-9c4a" -Recurse` (must return empty).

---

## 4. Evaluating a Real Test Seam

A **real seam** exercises the actual call contract that broke (e.g., HTTP request through middleware/validation/service, or repository query against real filter logic):
- **Good seam:** Calling the endpoint or service boundary with the minimal failing input and asserting the exact broken invariant.
- **Shallow seam (avoid false confidence):** Mocking out the very layer that contained the bug.
- **Missing seam:** If tight coupling prevents a reliable regression test without broad refactoring, keep the fix surgical, prove the Step 1 repro loop passes, and document the missing seam under `regressionTest` + `compoundCandidate`.

---

## 5. `DiagnosisReport` Output Template

```markdown
### Diagnosis Report (`bug-diagnose`)
- **Reproduction Command:** `<exact command or probe>`
- **Minimal Repro:** `<shortest input/steps triggering the exact symptom>`
- **Hypotheses Tested:**
  1. `<Hypothesis A>` — `Refuted` (`<observed evidence>`)
  2. `<Hypothesis B>` — `Confirmed` (`<observed evidence>`)
- **Root Cause:** `<file:line> — <concise causal explanation>`
- **Minimal Fix:** `<file:line — concise summary of surgical change>`
- **Regression Test:** `<test file / probe — verified FAIL before fix, PASS after fix>` (or `<no clean seam: reason>`)
- **Cleanup:** `<0 [DEBUG-*] logs remaining; original repro passes; 0 stray files>`
- **Compound Candidate (Optional):** `<Tier 1–4 idea for compound-learn, or None>`
```
