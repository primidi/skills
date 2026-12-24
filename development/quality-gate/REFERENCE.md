# Quality Gate Reference: Impact Matrix & Report Template

Use these templates during Steps 3–4 of [SKILL.md](SKILL.md).

---

## 1. 3-Point Breaking-Change & Contract Impact Matrix

Evaluate every minor judgement call or optional hardening item before editing code:

| Finding (`file:line`) | (a) Task ACs Impact | (b) Spec / FSD Impact | (c) Caller Impact (`git grep`) | Decision |
| :--- | :--- | :--- | :--- | :--- |
| `<e.g. tax.service.ts:44 — use currency.js>` | Matches AC precision | Preserves numeric contract | Internal to `TaxService` | **Apply** |
| `<e.g. shared/utils.ts:12 — refactor helper>` | Outside AC scope | None | 42 repo-wide callers | **Skip** (high blast radius) |

Rules:
- Never silently omit minor judgement calls—even if every item is `Skipped`, list them with their 1-line rationale.
- If a hardening fix changes a public contract or error code, pause and confirm with the user first.

---

## 2. `QualityGateReport` Template

Keep compact so it pastes cleanly into `HANDOFF.md` and `pr-create`:

```markdown
## Quality Gate Report
- **Automated Checks:**
  - Targeted tests: `<cmd>` — `<X/X passed>`
  - Service/repo tests: `<cmd>` — `<X/X passed>`
  - Typecheck: `<cmd>` — `0 errors`
  - Lint: `<cmd>` — `0 errors`
- **Standards & Spec (`standards-audit`):** `<0 hard violations, N judgement calls, 0 spec gaps>`
- **Feature Verify (`feature-verify`):** `<PASS (Live) | PASS (Ephemeral / Mocked I/O) | BLOCKED / PARTIAL>` — `<X/X probes or flows passed; Live: [...]; Mocked: [...]>`
- **Security & Boundary (`security-audit`):** `<0 Critical/High findings; external-only clean tree: PASS>`
- **Judgement Triage:**
  - `<finding>` → `Applied` / `Skipped (<reason>)`
- **Re-verified After Hardening:** `Yes (<checks re-run>)` | `N/A (no hardening edits)`
```
