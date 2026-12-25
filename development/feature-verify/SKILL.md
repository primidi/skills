---
name: feature-verify
description: >-
  Verifies changed features live against running code and captures tangible
  verification proof (screenshots, screen recordings, or GIFs): verifies
  affected localhost routes for Frontend changes via a 3-tier browser strategy
  and exercises changed or affected Backend APIs via configured API clients
  (e.g. Bruno MCP + bru CLI HTML report rendered to PNG/WebM/GIF) or a 3-tier
  HTTP strategy, enforcing strict mocking boundaries, PII redaction,
  zero-repo-pollution storage, and token-efficient proof. Use after
  implementing a feature, before committing via quality-gate, or after merging
  contract changes via branch-sync.
---

# Live Feature Verification & Tangible Proof

Stateless Domain Service that literally exercises changed features, captures sanitized verification proof (`evidenceArtifacts[]`), and emits a `FunctionalVerifyResult` per [DOMAIN.md](../DOMAIN.md).

Load **only** the reference files needed for the layers touched by the diff:
- **Frontend changes:** [references/frontend-verify.md](references/frontend-verify.md)
- **Backend changes:** [references/backend-verify.md](references/backend-verify.md)
- **Proof capture (`proofCapture.mode != off`):** [references/proof-media.md](references/proof-media.md)

## 1. Detect Layer, `featureMap`, `proofDir` & Probe Matrix

Read `WORKSPACE.md` (`externalPlaywrightPath`, `ffmpegAvailable`, `apiClient`), `PROFILE.md` (`runtimeVerify`, `proofCapture`, optional `apiClient`, optional `featureMap`, `policyMode`), `TASK.md` ACs, and `git diff --name-only <base>...HEAD` (+ working tree):
- **`featureMap` Fast-Path:** Match changed files against `PROFILE.md`'s `featureMap` first to pinpoint affected routes, endpoints, or Bruno folders without scanning the whole repo.
- **Resolve `proofDir` (Zero Repo Pollution):** Save all screenshots, `.webm`, `.gif`, and HTML/JSON reports strictly **outside** the target repo — `<contextHub>/<feature>/<task_id>/proof/` when a `TaskSuite` exists (persists across sessions for `pr-create`), or `<artifactDir>/scratch/proof/` otherwise.
- **Resolve `proofCapture.mode` (default `auto`):**
  - `auto`: `screenshot` (`.png`) for static/single-view checks; `gif` (Playwright `.webm` → `ffmpeg` `.gif`, auto-falling back to `.webm` if `ffmpeg` is missing or GIF > `maxSizeMb`) for multi-step interactive flows or multi-endpoint API sequences.
  - Explicit override: `screenshot` | `gif` | `video` | `off`.
- **Repro-First Bug Mode (Fail-Before-Fix):** For bug fixes, optionally run the targeted probe **before** patching code (`before-fix.png`), then re-run after (`after-fix.png`) to prove `FAIL -> PASS`.
- **Layer Order:** Full-Stack runs **Backend first**, then **Frontend**. Types/docs/config-only diffs report `Skipped — no runtime surface` explicitly.

## 2. Frontend Verification (`localhost` Browser — 3-Tier Strategy)

Follow `PROFILE.md` (`devCommand`, `baseUrl`, `healthcheck`, `authNote`, `backendMutability`) and [references/frontend-verify.md](references/frontend-verify.md):
- **Tier 1 (Repo Native E2E):** Repo already has Playwright/Cypress → run targeted check (temp specs in `<artifactDir>/scratch/` when `external-only`) and export proof to `<proofDir>`.
- **Tier 2 (External Playwright Harness — Recommended):** Resolve Playwright via `createRequire('<externalPlaywrightPath>/package.json')` in `<artifactDir>/scratch/verify-fe.mjs`. Launch isolated headless Chromium, attach `console`/`pageerror`/`response` listeners, verify AC flows, mask `redactSelectors`, and capture passing proof (`.png` / `recordVideo` `.webm` / `ffmpeg` `.gif`) in the **same single run**.
- **Tier 3 (Built-in `browser` Subagent / Chrome DevTools):** Use for real SSO/logged-in Chrome profile reuse or live visual inspection; save final-state `.png` proof to `<proofDir>` (capped ≤ 250 words).

**Frontend Safety & Teardown:** Verify any running server on `baseUrl` belongs to this app before trusting it (45s startup timeout if spawned); run persistent writes only on `local-disposable` or `mocked` (never destructive writes on `shared-staging` without confirmation); require all 3 signals (AC DOM state, `0` new console/page errors, `0` unexpected `4xx`/`5xx`); always stop spawned dev servers and browsers in `finally`.

## 3. Backend Verification (API Client + 3-Tier HTTP Strategy)

Follow [references/backend-verify.md](references/backend-verify.md):
- **Tier 1a (Configured API Client — e.g. Bruno MCP + `bru` CLI):** When `apiClient.provider` is `bruno`, author/update `.bru` requests & assertions via `@usebruno/mcp` in `collectionPath` (`<HOME_REPO>/repos/<repo>/bruno/` when `external-only`), execute `bru run <folder> --env <defaultEnv> --reporter-html <proofDir>/bruno-report.html --reporter-json <proofDir>/bruno-report.json --reporter-skip-headers <skipHeaders>`, parse JSON counts, and render `bruno-report.html` into `.png` / `.webm` / `.gif` via external Playwright. *(Supports `insomnia` `inso` / `newman` similarly.)*
- **Tier 1b (Live Local Server):** Probe running local server via async HTTP/`curl` when no API collection is configured.
- **Tier 2 (Repo Native HTTP Harness):** In-process `supertest`/Vitest/Jest checks (also ideal as a Hybrid Split alongside Tier 1a for seeded IDOR/error branches).
- **Tier 3 (Ephemeral Scratch HTTP Server):** Fallback in `<artifactDir>/scratch/`: boot real HTTP stack on `127.0.0.1:0` → async probes (10s timeout, never sync `curl`) → `finally { close() }` in one command.

**Mocking Boundary & Probe Rules:** Never mock router, DTO validation, auth guards, service logic, interceptors, or exception filters—mock only unreachable external I/O. Probe auth (`401`/`403`), validation (`400`), happy path (`200`/`201` + JSON envelope), cross-tenant/not-found (`404`), and custom error branches.

## 4. Redact, Preserve Token Budget & Emit Honest Verdict

- **Mandatory Redaction:** Strip `Authorization`/`Cookie`/`X-API-Key` headers and mask sensitive JSON/DOM fields before saving any proof file (see [references/proof-media.md](references/proof-media.md)).
- **Token Guardrail:** Do **not** read passing screenshots/videos/GIFs back into LLM context—rely on programmatic assertions and JSON counts, printing only 1-line probe tables + saved `<proofDir>` paths.
- **3-State Verdict:** Emit `PASS (Live)` | `PASS (Ephemeral / Mocked I/O)` | `BLOCKED / PARTIAL`, listing `Live: [...]` vs `Mocked: [...]`, verbatim probe/flow counts, and `Evidence Artifacts` (`label`, `type`, `localPath`, `flow`) for `quality-gate` and `pr-create`.
