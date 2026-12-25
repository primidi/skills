# Frontend Verification Reference (`localhost` Browser + Visual Proof)

Load this reference during [SKILL.md](../SKILL.md) when Frontend files changed. Load [proof-media.md](proof-media.md) alongside it whenever `proofCapture.mode != off`.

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
import { mkdirSync } from 'node:fs';
import path from 'node:path';

// Resolve Playwright strictly from the external harness — target repo stays untouched
const require = createRequire('<EXTERNAL_PLAYWRIGHT_PATH>/package.json');
const { chromium } = require('playwright');

// Inputs passed via env or constants:
// - BASE_URL, PROOF_DIR (<contextHub>/<feature>/<task_id>/proof or <artifactDir>/scratch/proof)
// - PROOF_MODE: 'off' | 'screenshot' | 'video' | 'gif' | 'auto'
// - REDACT_SELECTORS: optional CSS selectors from PROFILE.md (passed to page.screenshot({ mask }))

// Rules enforced by this runner:
// 1. Reuse already-running BASE_URL (verify app identity first) OR spawn devCommand with a 45s readiness poll (fail fast with stderr tail).
// 2. Ensure PROOF_DIR exists outside target repo: mkdirSync(proofDir, { recursive: true }).
// 3. Launch isolated headless Chromium:
//    const contextOpts = (captureVideoOrGif)
//      ? { viewport: { width: 1280, height: 720 }, recordVideo: { dir: proofDir, size: { width: 1280, height: 720 } } }
//      : { viewport: { width: 1280, height: 720 } };
//    const context = await browser.newContext(contextOpts);
//    const page = await context.newPage();
// 4. Attach listeners BEFORE navigation:
//    - page.on('console', m => m.type() === 'error' && consoleErrors.push(m.text()))
//    - page.on('pageerror', err => pageErrors.push(err.message))
//    - page.on('response', r => r.status() >= 400 && !allowedError(r) && networkErrors.push(`${r.status()} ${r.url()}`))
// 5. Execute AC flows and print 1-line-per-flow table (`PASS|FAIL | <flow>`):
//    - When PROOF_MODE captures screenshots (or on failure):
//      await page.screenshot({ path: path.join(proofDir, '01-happy-path.png'), mask: redactLocators });
//    - When capturing video/gif, insert brief deterministic pauses (~600-800ms) on key verified states so playback is readable.
// 6. Finalize video cleanly BEFORE closing browser:
//    const video = page.video();
//    await context.close(); // flushes video file
//    if (video) await video.saveAs(path.join(proofDir, 'fe-flow.webm'));
// 7. If PROOF_MODE requires GIF, convert fe-flow.webm -> fe-flow.gif via proof-media.md (auto-fallback to .webm if ffmpeg absent or oversized).
// 8. In finally { await browser?.close(); spawnedProc?.kill(); } — zero orphan processes, zero repo files.
```

> **Token Guardrail:** Do **not** call `read_file` on passing screenshots/videos/GIFs. Only inspect a failure screenshot if an assertion failed and the DOM/error text isn't sufficient.

---

## 2. Frontend Tier 1 — Repo Native E2E

When the repo already includes Playwright or Cypress:
- Run the targeted spec covering affected routes.
- When `policyMode == external-only`, place any temporary verification spec in `<artifactDir>/scratch/` and copy final proof artifacts (`.png` / `.webm`) into `<proofDir>`, ensuring zero untracked files remain inside the repo.

---

## 3. Frontend Tier 3 — Single-Pass Browser Delegation Prompt (Chrome DevTools)

Use Tier 3 when an authenticated browser profile / SSO session is required or no Playwright harness is installed. Send **one** tightly scoped prompt to the `browser` subagent:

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

Proof & Token rules:
- Save final verified state screenshot(s) (or failure screenshot) to <proofDir> (mask or avoid sensitive PII if visible).
- Do not take intermediate click-by-click screenshots unless debugging a failure.
- If login is required and cannot proceed automatically, pause and ask the user to sign in on this tab.
- Return a structured summary under 250 words: Route | Flow | DOM State | Console Errors | Network Status | Backend Mode | Saved Screenshot Path(s).
```
