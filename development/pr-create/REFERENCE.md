# PR / MR Creation Reference

Use these title rules, host CLI commands, and description template with [SKILL.md](SKILL.md).

---

## 1. Title Normalization Examples

| Scenario | Raw Ticket / Subtasks | Derived Title |
| :--- | :--- | :--- |
| Single-repo parent task | `[APP][BE] Billing - API List Monthly Invoices` (`1001`) | `feat: list monthly invoices api #1001` |
| Multi-repo parent (1 BE subtask) | Parent has `BE:` + `FE:`; subtask is `BE: add rate-limit guard` (`abc123`) | `enhance: add rate-limit guard #abc123` |
| Multi-repo parent (multiple coupled BE subtasks) | `BE: Invoice Detail API` (`1002`) + `BE: Invoice Download API` (`1003`) under parent `1004` | `feat: invoice detail and download apis #1004` |
| Multiple mixed-type subtasks in same repo | `fix` null crash + `enhance` validation under `xyz789` | `enhance: harden validation and handle null input #xyz789` |

---

## 2. Host CLI Commands

### GitLab (`glab`)

#### Optional: Upload `evidenceArtifacts[]` via GitLab Project Uploads API
Upload each sanitized proof file (`.png`, `.gif`, `.webm`, `.html`) **before** `glab mr create` and embed the returned `markdown` field under `### Visual Proof`:
```powershell
# Upload one proof artifact and capture its GitLab markdown link (`![label](/uploads/...)`)
$upload = glab api --method POST "projects/:id/uploads" -F "file=@<local_artifact_path>" | ConvertFrom-Json
$upload.markdown
```
*(Verify each file is redacted and ≤ `maxSizeMb` before uploading.)*

```powershell
glab mr create `
  --source-branch "<source>" `
  --target-branch "<target>" `
  --draft `
  --title "<title>" `
  --description-file "<temp_description_path>" `
  --assignee "<assignee>" `
  --reviewer "<reviewer1,reviewer2>" `
  --push=false `
  --yes
```

### GitHub (`gh`)
*(GitHub has no public REST/GraphQL API to upload PR body media attachments. Create the Draft PR with a `### Visual Proof` placeholder and return the exact local `<proofDir>` paths so the user can drag-and-drop them in 2 seconds before marking the PR Ready.)*
```powershell
gh pr create `
  --head "<source>" `
  --base "<target>" `
  --draft `
  --title "<title>" `
  --body-file "<temp_description_path>" `
  --assignee "<assignee>" `
  --reviewer "<reviewer1,reviewer2>"
```

### Bitbucket / Other
- Use the configured Bitbucket CLI/MCP if installed, or output the exact pre-filled PR title, reviewer(s), and markdown description along with the compare URL and local `<proofDir>` paths for drag-and-drop attachment.

---

## 3. Description Template

Write to a temporary/scratch file before invoking the host CLI:

```markdown
## Summary
<1–2 sentence overview of what changed and why.>

- **Ticket:** <PM URL or ID>
  - **Subtask(s):** <list subtask IDs, titles, and commit SHAs if applicable>
- **Target Branch:** `<target>`

## Changes
### <Area / Subtask 1>
- `<file>`: <concise bullet>

## Verification
- **Automated:** `<test command>` (<X/X passed>), `<typecheck>` (0 errors), `<lint>` (0 errors)
- **Standards & Spec (`standards-audit`):** `<0 hard violations, N judgement calls triaged, 0 spec gaps>`
- **Feature Verify (`feature-verify`):** `<PASS (Live) | PASS (Ephemeral / Mocked I/O)>` — `<summary of probes / browser flows>`
- **Security (`security-audit`):** `<0 Critical/High findings; external-only clean tree>`

### Visual Proof *(Include when `evidenceArtifacts[]` is non-empty)*
<!-- GitLab: embed returned ![label](/uploads/...) links directly. GitHub/Bitbucket: keep placeholder checklist for Draft PR drag-and-drop handoff. -->
- **<Flow / Endpoint Label>:** `![<label>](/uploads/...)` *(or `<!-- Attach: <localPath> -->`)*
```
