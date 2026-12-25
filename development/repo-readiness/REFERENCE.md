# Repository Readiness Reference: Scorecard, Drift Triage & Report Template

Use these checklists and templates alongside [SKILL.md](SKILL.md).

---

## 1. Six-Pillar Agent-Readiness Rubric

| Pillar | Green | Yellow | Red |
| :--- | :--- | :--- | :--- |
| **Build & Typecheck** | Single fast command (`< 15s`), deterministic exit code | Slow (`15–60s`) or requires per-package flags | Missing, broken, or relies on undocumented manual steps |
| **Testability** | Targeted single-file test runs in `< 10s` locally | Tests exist but require heavy setup, global state, or OS quirks | No automated tests or unusable locally |
| **Static Analysis** | Linter + formatter (and/or `ast-grep`) fail fast on bad code | Partial lint or warning-only rules | None configured |
| **Runtime Proof** | Local server/UI boots cleanly and supports automated probes | Needs mocked I/O or manual auth note | Cannot verify runtime behavior locally |
| **Footguns** | Documented env vars, predictable scripts | Minor platform/glob quirks (e.g., Windows script globbing) | Undocumented globals, sacred dirs, or silent destructive scripts |
| **Existing Harness Drift** | No in-repo harness, or 100% verified accurate | Minor stale commands/paths needing override or resync | Contradictory rules, bloated prose, or rules duplicating linters |

---

## 2. Existing Harness Drift Classification

When inspecting existing `AGENTS.md`, `GEMINI.md`, `CLAUDE.md`, `.cursorrules`, or `.agents/*`:

| Finding Class | Action (`external-only`) | Action (`in-repo`) |
| :--- | :--- | :--- |
| **Accurate** | Record path under `PROFILE.md` `Read-Only Repo Standards` | Keep concise in-place |
| **Stale / Drifted** | Override explicitly in `<profileDir>/PROFILE.md` or 1-line `<profileDir>/GOTCHAS.md` (do **not** edit in-repo file) | Fix command/path directly in `AGENTS.md` |
| **Promotable to Deterministic Check** | Encode as Tier 1 `ast-grep` rule under `<profileDir>/rules/rules/<rule-id>.yml` or assertion in `verify.mjs` | Promote to repo linter, `tsconfig`, `sgconfig.yml`, or test; remove redundant prose |

---

## 3. `ReadinessReport` Output Template

```markdown
## ReadinessReport — <repo_name>

- **Policy Mode:** `external-only` | `in-repo`
- **Profile / Harness Dir:** `<profileDir or repo-root>`

### 6-Pillar Scorecard
- **Build & Typecheck:** `Green | Yellow | Red` — <verified command / gap>
- **Testability:** `Green | Yellow | Red` — <verified fast command / gap>
- **Static Analysis:** `Green | Yellow | Red` — <linter / ast-grep status>
- **Runtime Proof:** `Green | Yellow | Red` — <local probe readiness>
- **Footguns:** <concise list or none>
- **Existing Harness Drift:** <accurate / overridden / promoted count or none>

### Artifacts Created / Updated
- `<path>` — <what changed>

### Verification
- `verify-runner.ts --force` (or Lite commands): `PASS | FAIL` (<exact summary>)
- `external-only` Clean Tree: `PASS` (`git status --short` clean of harness files)
```
