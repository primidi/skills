# Proof Media Reference (Storage, `auto` Mode, GIF Conversion & Redaction)

Load this reference during [SKILL.md](../SKILL.md) whenever `proofCapture.mode != off`.

---

## 1. Storage Layout & `external-only` Boundary

- **Never** write screenshots, recordings, GIFs, or HTML reports inside the target repository.
- Resolve `<proofDir>` in this order:
  1. `<contextHub>/<feature>/<task_id>/proof/` *(preferred — persists across sessions so `pr-create` finds all files cleanly)*
  2. `<artifactDir>/scratch/proof/` *(fallback when no `TaskSuite` / Context Hub exists)*
- **Deterministic filenames:**
  - Frontend: `01-fe-<flow>.png`, `fe-flow.webm`, `fe-flow.gif`
  - Backend (Bruno / HTTP): `bruno-report.html`, `bruno-report.json`, `01-be-<endpoint>.png`, `be-flow.webm`, `be-flow.gif`, `be-transcript.md`
  - Repro-First bug fixes: `before-fix.png` + `after-fix.png` (or `be-before-fix.png` + `be-after-fix.png`)

---

## 2. Mode Resolution (`proofCapture.mode`)

| Configured Mode | Behavior |
| :--- | :--- |
| **`auto` *(Recommended default)*** | Uses **`screenshot` (`.png`)** for single-view/static UI checks or single-endpoint API checks; uses **`gif`** (via Playwright `.webm` → `ffmpeg` `.gif`) for multi-step interactive UI flows or multi-endpoint Bruno request sequences. |
| **`screenshot`** | Captures crisp `.png` on every key verified state (and on failure). Zero `ffmpeg` dependency. |
| **`gif`** | Records `.webm` via Playwright and converts to compact `.gif` via `ffmpeg` (falls back cleanly to `.webm` + final `.png` if `ffmpeg` is absent or GIF exceeds `maxSizeMb`). |
| **`video`** | Records `.webm` via Playwright (`1280×720`) without GIF conversion (ideal for longer flows > 10s). |
| **`off`** | Captures screenshots **only on failure** (debug only); emits no `evidenceArtifacts[]` for PR/MR attachment. |

---

## 3. High-Quality Compact GIF Conversion (`ffmpeg`)

Check `ffmpeg -version` (or `WORKSPACE.md` `ffmpegAvailable`). When present, convert Playwright `.webm` to a crisp, small `.gif` using a 2-pass palette (`10 fps`, `960px` wide):

```powershell
ffmpeg -y -i "<proofDir>\flow.webm" `
  -vf "fps=10,scale=960:-1:flags=lanczos,split[s0][s1];[s0]palettegen=max_colors=128[p];[s1][p]paletteuse=dither=bayer" `
  "<proofDir>\flow.gif"
```

**Size & Fallback Guardrail (`maxSizeMb`, default `10 MB`):**
- If `ffmpeg` is not installed: **do not fail verification** — keep `<proofDir>\flow.webm` (+ final-state `.png`) and note `ffmpeg unavailable; attached .webm + .png`.
- If the generated `.gif` exceeds `maxSizeMb`: either drop to `fps=6,scale=720:-1` once, or fall back to `.webm` + `.png` so VCS uploads never reject the file.

---

## 4. Mandatory Redaction & Privacy Checklist

Because `pr-create` uploads these artifacts to GitLab (or hands them off for GitHub/Bitbucket PRs), sanitize **before** rendering or saving:
1. **HTTP Headers (Bruno / HTTP):** Always strip `Authorization`, `Cookie`, `Set-Cookie`, `X-API-Key`, and any custom auth header (`--reporter-skip-headers`).
2. **Payloads & Transcripts:** Replace values of keys matching `/token|secret|password|hash|apiKey|otp|ssn|credit/i` with `<REDACTED>`.
3. **Frontend DOM:** Pass `PROFILE.md`'s `redactSelectors` into Playwright `page.screenshot({ mask })` and avoid recording DevTools/network panels with live bearer tokens.
4. **Staging Data:** Avoid capturing real customer PII in screenshots/recordings; prefer local seed/mock data when available.

---

## 5. `FunctionalVerifyResult` Output Format

Keep compact (`evidenceArtifacts[]` flows verbatim into `QualityGateReport`, `HANDOFF.md`, and `pr-create`):

```markdown
### Functional Verification (`feature-verify`)
- **Verdict:** `PASS (Live)` | `PASS (Ephemeral / Mocked I/O)` | `BLOCKED / PARTIAL`
- **Layer / Mode:** `<Frontend Tier 1/2/3 | Backend Tier 1a (Bruno) / 1b / 2 / 3 | Full-Stack>`
- **Collaborators:** `Live: [...]` | `Mocked: [...]`
- **Repro Baseline (Optional, Bugs):** `<FAIL before fix (<signal>) -> PASS after fix>`
- **Results (`<X>/<X>` passed):**
  - `<METHOD /path or /route>` — `<concise observed statuses / states>`
- **Evidence Artifacts (`proofCapture: <mode>`):**
  - `<label>` (`screenshot` | `gif` | `video` | `html`) — `<localPath>` *(flow: `<flow>`)*
- **Console / Network Errors:** `<0 / details>` (Frontend) | **Cleanup:** `<server/browser stopped, 0 untracked files>`
```
