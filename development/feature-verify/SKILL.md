---
name: feature-verify
description: >-
  Verifies changed features live against running code: verifies affected
  localhost routes for Frontend changes via a 3-tier browser strategy (repo
  E2E, external Playwright harness with zero repo pollution, or Chrome DevTools
  browser subagent) and sends real HTTP requests to changed or affected APIs
  for Backend changes, enforcing strict mocking boundaries, data-safety rules,
  and token-efficient proof. Use after implementing a feature, before
  committing via quality-gate, or after merging contract changes via
  branch-sync.
---

# Live Feature Verification

Stateless Domain Service that literally exercises changed features and emits a `FunctionalVerifyResult` per [DOMAIN.md](../DOMAIN.md). See [REFERENCE.md](REFERENCE.md) for the external Playwright template, browser prompt, Backend runner pattern, and output format.

## 1. Detect Layer, `featureMap` & Build Probe Matrix

Read `WORKSPACE.md` (`externalPlaywrightPath`), `PROFILE.md` (`runtimeVerify`, optional `featureMap`, `policyMode`), `TASK.md` ACs, and `git diff --name-only <base>...HEAD` (+ working tree):
- **`featureMap` Fast-Path:** If `PROFILE.md` defines `featureMap` (`feature` -> `routes/endpoints` -> `files` -> `verifyProbe`), match changed files against it first to pinpoint affected routes, endpoints, and starter probes without scanning the whole repo.
- **Repro-First Bug Mode (Fail-Before-Fix):** When verifying a bug fix (from `bug-diagnose` or `task-workflow-and-continuity`), optionally run the targeted probe **before** patching code to capture the failing baseline, then re-run after the fix to prove `FAIL -> PASS`.
- **Frontend files changed:** Plan affected `localhost` routes + AC user flows.
- **Backend files changed:** Plan every changed and adjacent affected HTTP endpoint (`METHOD /path`) + status/envelope scenarios.
- **Full-Stack:** Run **Backend first**, then **Frontend**.
- **No runtime surface (types/docs/config only):** Report `Skipped — no runtime surface` explicitly.

## 2. Frontend Verification (`localhost` Browser — 3-Tier Strategy)

Follow `PROFILE.md` (`devCommand`, `baseUrl`, `healthcheck`, `authNote`, `backendMutability`):
- **Tier 1 (Repo Native E2E):** Repo already has Playwright/Cypress installed → run targeted check against affected routes (write any temporary spec in `<artifactDir>/scratch/` when `external-only`).
- **Tier 2 (External Playwright Harness — Zero Repo Pollution):** Repo has no Playwright, `WORKSPACE.md` defines `externalPlaywrightPath` → write a short single-command script in `<artifactDir>/scratch/verify-fe.mjs` resolving Playwright via `createRequire('<externalPlaywrightPath>/package.json')` (never install dependencies or files inside the target repo). Launch isolated headless Chromium, attach `console`/`pageerror`/`response` listeners, assert AC flows, print a 1-line-per-flow table, save screenshot only on failure, and close browser + spawned dev server in `finally`.
- **Tier 3 (Built-in `browser` Subagent / Chrome DevTools):** Use for real SSO/logged-in Chrome profile reuse, live visual inspection, or when no Playwright harness exists. Run a single-pass session capped to ≤ 250 words; capture screenshots only on final verified state or failure.

**Frontend Safety & Teardown Rules:**
1. **Reuse or Start Server:** Verify any already-running server on `baseUrl` matches the target app before trusting it; otherwise launch `devCommand` with a 45s startup timeout (fail fast with stderr tail).
2. **Data-Safety Rule:** Run read/navigation/filter/validation flows automatically. Trigger persistent write/destructive actions only when `backendMutability` is `local-disposable` or `mocked`; on `shared-staging`, stop at payload inspection or confirm first.
3. **3 Required Signals per Route:** (a) AC DOM/visual state rendered, (b) `0` new console/page errors, (c) `0` unexpected `4xx`/`5xx` network errors. (If a new BE endpoint is not deployed yet, verify against FSD-compliant mocked/intercepted responses and label `PASS (Ephemeral / Mocked I/O)`.)
4. **Teardown (Mandatory):** Always stop any dev server started by this skill—even on failure, timeout, or browser permission block. Emit `BLOCKED / PARTIAL` honestly if browser connection, URL permission, or login is blocked.

## 3. Backend Verification (Affected API Requests — 3-Tier Strategy)

Prefer highest feasible tier (allow Hybrid Split when live DB lacks edge/IDOR seed data):
- **Tier 1 (Live Local Server):** Probe the running local server directly via async HTTP/`curl`.
- **Tier 2 (Repo Native HTTP Harness):** Run in-process HTTP checks via the repo's own test runner (`supertest`/Vitest/Jest) so `tsconfig`, path aliases, and `node_modules` resolve cleanly.
- **Tier 3 (Ephemeral Scratch HTTP Server):** Fallback in `<artifactDir>/scratch/` (never inside `external-only` repos): boot real HTTP stack on `127.0.0.1:0` → fire async probes with 10s timeout → `finally { close() }` in a **single command**. Never block the server's own event loop with sync `curl`.

**Mocking Boundary & Probe Rules:**
- **Never mock** router, DTO validation, auth guard enforcement, service logic, interceptors, or exception filters. Mock **only** unreachable external I/O (DB repos, Redis, storage, external HTTP).
- Probe every changed/adjacent endpoint for: auth (`401`/`403`), validation (`400`), happy path (`200`/`201` + exact JSON envelope), missing/cross-tenant (`404`), and every custom error branch.
- **Token Guardrail:** Print a 1-line-per-probe pass/fail table; dump full response bodies only on failure.

## 4. Emit Honest 3-State Verdict

Report `PASS (Live)` | `PASS (Ephemeral / Mocked I/O)` | `BLOCKED / PARTIAL`, listing `Live: [...]` vs `Mocked: [...]` collaborators and verbatim probe/flow counts.
