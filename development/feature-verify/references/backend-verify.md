# Backend Verification Reference (Bruno MCP/CLI + 3-Tier HTTP Strategy)

Load this reference during [SKILL.md](../SKILL.md) when Backend files changed. Load [proof-media.md](proof-media.md) alongside it whenever `proofCapture.mode != off`.

---

## 1. Backend Tier 1a — Bruno (`@usebruno/mcp` + `bru` CLI) *(Recommended)*

When `PROFILE.md` / `WORKSPACE.md` configures `apiClient.provider: bruno`:

### Step A — Author or Update `.bru` Requests (Zero Target-Repo Pollution)
- Store collections externally in `<HOME_REPO>/repos/<repo>/bruno/` (or `<contextHub>/<feature>/bruno/`) when `policyMode == external-only`; use `<repo>/bruno/` only when the team already tracks it `in-repo`.
- Use **`@usebruno/mcp`** (if connected) or direct `.bru` file edits to:
  1. Reuse the repo's existing `environments/<defaultEnv>.bru` (inheriting base URLs, auth pre-request scripts, and tokens).
  2. Create or update `.bru` request files and `tests { ... }` assertions for every changed/adjacent endpoint covering the probe matrix in Section 3.

### Step B — Execute & Emit Official Redacted Reports via `bru run`
Run one deterministic CLI command targeting only the affected folder/request:
```powershell
bru run "<collection_path>\<target_folder>" `
  --env "<defaultEnv>" `
  --reporter-json "<proofDir>\bruno-report.json" `
  --reporter-html "<proofDir>\bruno-report.html" `
  --reporter-skip-headers "Authorization" "Cookie" "Set-Cookie" "X-API-Key"
```
- **Parse `bruno-report.json`** programmatically (1-line pass/fail table + exact assertion counts) so LLM tokens stay minimal.
- `bru run` automatically masks secret variables and omits every header listed in `--reporter-skip-headers`.

### Step C — Render Tangible Visual Proof (`.png` / `.webm` / `.gif`) via External Playwright
When `proofCapture.mode != off` and `externalPlaywrightPath` is configured, render `<proofDir>\bruno-report.html` headlessly in `<artifactDir>/scratch/render-bruno-proof.mjs`:
- **`screenshot` mode (`.png`):** Open `file:///<proofDir>/bruno-report.html` at `1280×900`, expand the tested request/response/assertion panels, and capture crisp screenshots (`01-bruno-summary.png`, per-request PNGs if needed, or full-page `bruno-proof.png`).
- **`video` / `gif` mode (`.webm` → optional `.gif`):** Launch Playwright with `recordVideo: { dir: proofDir, size: { width: 1280, height: 720 } }`, open `bruno-report.html`, smoothly click/scroll through each verified endpoint (Request → Response JSON → Assertions with ~1s pause per panel), save `<proofDir>\bruno-proof.webm`, and convert to `<proofDir>\bruno-proof.gif` via [proof-media.md](proof-media.md) (auto-falling back to `.webm` if `ffmpeg` is missing or GIF > `maxSizeMb`).
- **Lite Fallback (no external Playwright):** Keep `<proofDir>\bruno-report.html` and a redacted `<proofDir>\be-transcript.md` summary as the attached proof artifacts.

> **Other API Clients (`insomnia` / `newman`):**
> - **Insomnia:** Run `inso run collection "<name>" --env "<defaultEnv>" --workingDir "<collection_path>"` (or `inso run test ... --reporter spec`), capture + redact stdout into `<proofDir>\be-transcript.md`, and optionally render a clean HTML summary card → PNG/WebM/GIF via external Playwright.
> - **Postman / Newman:** Run `newman run ... --reporters json,htmlextra --reporter-htmlextra-export "<proofDir>\api-report.html"`, then render via external Playwright the same way.

---

## 2. Backend Tiers 1b, 2 & 3 (Fallback & Hybrid Split)

Use when no API client collection is configured, OR pair Tier 2 with Tier 1a as a **Hybrid Split** when the live local DB lacks seed data for IDOR/edge cases:
- **Tier 1b (Live Local Server):** Probe the running local server directly via async HTTP / `curl`; save redacted request/response transcript (`<proofDir>\be-transcript.md`) and optionally render a proof card PNG via external Playwright.
- **Tier 2 (Repo Native HTTP Harness):** Run in-process HTTP checks via the repo's own test runner (`supertest` / Vitest / Jest) so `tsconfig`, path aliases, and `node_modules` resolve cleanly.
- **Tier 3 (Ephemeral Scratch HTTP Server — Anti-Deadlock):** Place runner in `<artifactDir>/scratch/` (never inside `external-only` repos):
  1. Single command: boot on `127.0.0.1:0` → async probes (`fetch` or `promisify(execFile)` with 10s timeout — **never** sync `curl` inside the server process!) → `finally { await close() }`.
  2. Canonical path casing matching `process.cwd()` / `NODE_PATH` (prevents duplicate framework instances on Windows).
  3. Compact 1-line table stdout; dump full response body only on failure.

---

## 3. Required Backend Probe Matrix

Every changed endpoint should cover (where applicable):
1. **Unauthenticated (`401`/`403`)** — missing/invalid token rejected by real guard
2. **Invalid input (`400`)** — malformed param/query/body rejected by real validator/pipe
3. **Happy path (`200`/`201`)** — exact JSON envelope keys, computed values, sorting/pagination
4. **Cross-tenant / Not found (`404`)** — unknown ID or another tenant's ID returns `404` with zero data leakage
5. **Business-rule / edge errors** — invalid state, path traversal (`..`), empty list, missing storage object
6. **Adjacent route sanity** — verify sibling routes (e.g. `GET /:id` vs `GET /:id/download`) are not shadowed

---

## 4. `featureMap` Fast-Path & Repro-First Bug Mode

- **`featureMap` Lookup:** Map `git diff --name-only` entries directly to routes, endpoints, or Bruno folders defined in `PROFILE.md`:
  ```markdown
  | Feature | Routes / Endpoints | Key Files | Verify Probe |
  | :--- | :--- | :--- | :--- |
  | Billing Invoices | `/invoices`, `GET /api/v1/invoices/:id` | `src/invoices/*`, `web/pages/invoices/*` | `bruno/invoices` (`401/404/200`) |
  ```
- **Repro-First Bug Proof (`FAIL -> PASS`):**
  1. **Before fix:** Run the failing Bruno request / HTTP probe and save `<proofDir>\before-fix.png` (or record failing status/body).
  2. **After fix:** Re-run the identical probe and save `<proofDir>\after-fix.png` alongside sibling regression probes.
