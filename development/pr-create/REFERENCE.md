# PR / MR Creation Reference

Use these title rules, host CLI commands, and description template with [SKILL.md](SKILL.md).

---

## 1. Title Normalization Examples

| Scenario | Raw Ticket / Subtasks | Derived Title |
| :--- | :--- | :--- |
| Single-repo parent task | `[KSI][BE] ADMBPR - API List Bukti Potong Pajak per Deposan` (`14znrcgva3u`) | `feat: bukti potong pajak list per deposan #14znrcgva3u` |
| Multi-repo parent (1 BE subtask) | Parent has `BE:` + `FE:`; subtask is `BE: add rate-limit guard` (`abc123`) | `enhance: add rate-limit guard #abc123` |
| Multi-repo parent (multiple coupled BE subtasks) | `BE: API Detail` (`14znrcgva41`) + `BE: API Download` (`14znrcgva42`) under parent `14znrcgva3w` | `feat: detail dan unduh bukti potong pajak #14znrcgva3w` |
| Multiple mixed-type subtasks in same repo | `fix` null crash + `enhance` validation under `xyz789` | `enhance: harden validation and handle null input #xyz789` |

---

## 2. Host CLI Commands

### GitLab (`glab`)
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
- Use the configured Bitbucket CLI/MCP if installed, or output the exact pre-filled PR title, reviewer(s), and markdown description along with the compare URL so the user can open it in one click.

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
```
