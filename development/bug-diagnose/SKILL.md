---
name: bug-diagnose
description: >-
  Disciplined repro-first bug diagnosis and performance debugging loop
  (reproduce -> minimize -> hypothesize -> instrument -> fix ->
  regression-test) that enforces a failing reproduction before editing
  production code and emits a DiagnosisReport. Use when diagnosing a bug,
  crash, wrong output, flaky test, or performance regression.
---

# Repro-First Bug Diagnosis

Stateless Domain Service for isolating and fixing bugs without guesswork, emitting a `DiagnosisReport` per [DOMAIN.md](../DOMAIN.md). See [REFERENCE.md](REFERENCE.md) for the feedback-loop ladder, instrumentation cleanup, and output template.

> **Hard Gate:** Never edit production code until you have a deterministic failing reproduction (or explicitly report why no feedback loop can be built and ask the user for missing artifacts, logs, or access).

## 1. Reproduce & Minimize (`reproduce -> minimize`)

1. Load `PROFILE.md` (`verificationCommands`, `runtimeVerify`, `featureMap`, `policyMode`) and any external `GOTCHAS.md`.
2. Build the fastest deterministic pass/fail loop (order of preference: failing unit/integration test -> HTTP/`feature-verify` repro probe -> CLI fixture -> scratch Playwright script in `<artifactDir>/scratch/` -> trace replay / `git bisect`).
3. Run the loop and confirm it reproduces the **exact symptom reported** (not a nearby error).
4. Shrink inputs, fixtures, and scope to a fast `minimalRepro`.
   - **Flaky bugs:** Raise reproduction rate first (repeat loops, concurrency, seeded RNG, pinned clock) until debuggable.
   - **Performance regressions:** Capture a repeatable baseline metric (timing/profiler/query plan) before changing anything.

## 2. Hypothesize (`hypothesize`)

Generate **2–4 ranked, falsifiable hypotheses** before running probes—never anchor on the first guess:
- Format: *"If `<cause>` is true, then `<change/probe>` will produce `<predicted signal>`."*
- Share the ranked list concisely with the user when domain context could re-rank it; proceed without blocking if clear.

## 3. Instrument & Isolate (`instrument`)

- Test **one hypothesis at a time** at module boundaries (prefer debugger/REPL or targeted assertions over wide log dumps).
- Tag every temporary log with a unique prefix (`[DEBUG-<id>]`) so cleanup is 100% deterministic.
- Narrow down until you confirm the exact `rootCause` (`file:line`) backed by observed output.

## 4. Fix & Regression Test (`fix -> regression-test`)

1. **Write the Failing Regression Test First:** Add a focused test at the **real seam** exercising the actual bug pattern, and watch it **fail** on unpatched code. *(If no clean test seam exists, document that architectural gap explicitly in `DiagnosisReport`.)*
2. **Apply Minimal Surgical Fix:** Patch only the root cause—zero unrelated refactoring.
3. **Verify Both Signals:**
   - Watch the new regression test **pass**.
   - Re-run the original (un-minimized) Step 1 reproduction loop to prove the reported symptom is resolved.

## 5. Cleanup, Quality Gate & Compounding

1. Remove all `[DEBUG-<id>]` logs and temporary scratch files; confirm `git status` is clean of harness files in `external-only` repos.
2. Emit `DiagnosisReport` (see [REFERENCE.md](REFERENCE.md)).
3. Hand off to **`quality-gate`** before committing, and offer a **non-blocking** **`compound-learn`** pass if an AST rule, guardrail, or gotcha can prevent this bug class from recurring.
