# Feature Verify Reference: External Playwright, Browser Prompt & Backend Templates

Use these templates during [SKILL.md](SKILL.md).

---

## 1. Frontend Tier 2 — External Playwright Harness (Zero Repo Pollution)

One-time external setup outside all work repos (e.g., `<HOME_REPO>/tools/playwright`, recorded in `WORKSPACE.md` as `External Playwright Path`):
```powershell
New-Item -ItemType Directory -Force "<HOME_REPO>\tools\playwright"
Set-Location "<HOME_REPO>\tools\playwright"
pnpm init
pnpm add playwright
pnpm exec playwright install chromium
```

Ephemeral runner placed in `<artifactDir>/scratch/verify-fe.mjs` (never inside an `external-only` repo):
```js
import { createRequire } from 'node:module';
import { spawn } from 'node:child_process';

// Resolve Playwright strictly from the external harness — target repo stays untouched
const require = createRequire('<EXTERNAL_PLAYWRIGHT_PATH>/package.json');
const { chromium } = require('playwright');

// Rules enforced by this runner:
// 1. Reuse already-running baseUrl OR spawn devCommand with a 45s readiness poll (fail fast with stderr tail).
// 2. Launch isolated headless Chromium: chromium.launch({ headless: true }) -> browser.newContext().
// 3. Attach listeners BEFORE navigation:
//    - page.on('console', m => m.type() === 'error' && consoleErrors.push(m.text()))
//    - page.on('pageerror', err => pageErrors.push(err.message))
//    - page.on('response', r => r.status() >= 400 && !allowedError(r) && networkErrors.push(`${r.status()} ${r.url()}`))
// 4. Execute AC flows, print 1-line-per-flow table (`PASS|FAIL | <flow>`), capture screenshot ONLY on failure.
// 5. In finally { await browser?.close(); spawnedProc?.kill(); } — zero orphan processes, zero repo files.
```

---

## 2. Frontend Tier 3 — Single-Pass Browser Delegation Prompt (Chrome DevTools)

Send **one** tightly scoped prompt to the `browser` subagent (avoid multi-turn click chatter):

```text
Verify the changed Frontend feature on <baseUrl> in a single focused pass.

Routes to visit:
- <route 1>
- <route 2>

Auth / Mock guidance (from PROFILE.md):
- <paste authNote and backendMutability>

AC Flows to execute:
1. <Happy path interaction + expected rendered text/state>
2. <Validation / empty / error state check>
3. (If backendMutability == shared-staging: DO NOT click destructive/persistent write buttons; verify UI & validation only.)

Check on every visited route:
- DOM/visual state matches expected AC (not stuck loading)
- Browser console error count (must be 0 new errors)
- Network requests (must have 0 unexpected 4xx/5xx responses)

Token rules:
- Take screenshots ONLY on the final verified state or if a failure occurs.
- If login is required and cannot proceed automatically, pause and ask the user to sign in on this tab.
- Return a structured summary under 250 words: Route | Flow | DOM State | Console Errors | Network Status | Backend Mode (Live / Staging / Mocked).
```

---

## 3. Backend Tier 3 — Ephemeral Single-Command Pattern (Anti-Deadlock)

When Tier 1 (live server) and Tier 2 (repo test runner) are unavailable, place the runner in `<artifactDir>/scratch/` (never inside an `external-only` repo):

```ts
// Rules enforced by this pattern:
// 1. Single command: boot on 127.0.0.1:0 -> async probes -> finally { await close() }
// 2. Async probing ONLY (fetch or promisify(execFile) with timeout) — NEVER sync curl inside the server process!
// 3. Canonical path casing matching process.cwd() / NODE_PATH (prevents duplicate framework instances on Windows).
// 4. Compact 1-line table stdout; print full response body ONLY when a probe fails.
```

Probe matrix every changed endpoint should cover (where applicable):
1. **Unauthenticated (`401`/`403`)** — missing/invalid token rejected by real guard
2. **Invalid input (`400`)** — malformed param/query/body rejected by real validator/pipe
3. **Happy path (`200`/`201`)** — exact JSON envelope keys, computed values, sorting/pagination
4. **Cross-tenant / Not found (`404`)** — unknown ID or another tenant's ID returns `404` with zero data leakage
5. **Business-rule / edge errors** — invalid state, path traversal (`..`), empty list, missing storage object
6. **Adjacent route sanity** — verify sibling routes (e.g. `GET /:id` vs `GET /:id/download`) are not shadowed

---

## 4. Optional `featureMap` Lookup & Repro-First Bug Probe

### Consuming `PROFILE.md` `featureMap`
When `PROFILE.md` includes a `featureMap` table, map `git diff --name-only` entries directly to affected routes/endpoints before searching the codebase:
```markdown
| Feature | Routes / Endpoints | Key Files | Verify Probe |
| :--- | :--- | :--- | :--- |
| Billing Invoices | `/invoices`, `GET /api/v1/invoices/:id` | `src/invoices/*`, `web/pages/invoices/*` | `GET /api/v1/invoices/:id` (401/404/200) |
```
If a changed file is not listed in `featureMap`, fall back to standard route/controller discovery and optionally suggest adding the entry during `onboard` refresh.

### Repro-First (Fail-Before-Fix) Bug Probe
For bug fixes where runtime behavior is the failure seam:
1. **Before fix:** Run the targeted HTTP or Playwright probe and record the failing status/DOM signal (e.g., `500 Internal Server Error` or missing validation state).
2. **After fix:** Re-run the identical probe and record the passing signal alongside sibling regression probes.

---

## 5. `FunctionalVerifyResult` Output Format

```markdown
### Functional Verification (`feature-verify`)
- **Verdict:** `PASS (Live)` | `PASS (Ephemeral / Mocked I/O)` | `BLOCKED / PARTIAL`
- **Layer / Mode:** `<Frontend Tier 1/2/3 | Backend Tier 1/2/3 | Full-Stack>`
- **Collaborators:** `Live: [...]` | `Mocked: [...]`
- **Repro Baseline (Optional, Bugs):** `<FAIL before fix (<signal>) -> PASS after fix>`
- **Results (`<X>/<X>` passed):**
  - `<METHOD /path or /route>` — `<concise observed statuses / states>`
- **Console / Network Errors:** `<0 / details>` (Frontend) | **Cleanup:** `<server/browser stopped, 0 untracked files>`
```
