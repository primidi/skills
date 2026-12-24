# Branch Sync Reference: Contract Checklist & Merge Integrity Prompt

Use these checklists during [SKILL.md](SKILL.md).

---

## 1. Cross-Branch Runtime Contract Checklist

Check incoming commits (`HEAD..origin/<target>`) for subtle non-conflicting contract shifts:
- **Path / Key Formats:** Leading/trailing slashes, bucket prefixes, filename patterns, route prefixes.
- **DTO / Type / Entity Shapes:** Renamed, narrowed, nullable, or pruned columns/fields used by our queries or UI.
- **Shared Helpers / Constants / i18n Keys:** Changed defaults, rounding behavior, status enums, or translation keys.
- **Route / Middleware Order:** New wildcard routes (e.g., `@Get(':id')`) shadowing newly added static/nested routes (`@Get(':id/download')`).
- **Auth / Guard Changes:** Modified user payload shape (`req.user`) or role/tenant checks.

---

## 2. Merge Integrity & Security Subagent Prompt

**Role:** `Merge Integrity Reviewer`

```text
You are auditing a staged merge resolution before commit to ensure 100% merge integrity and security.

Inputs:
- Source branch (ours): <source>
- Target branch merged in (theirs): origin/<target>
- Incoming commits: <paste git log HEAD..origin/<target> --oneline>
- Conflicted files resolved: <list files or "None (auto-merged)">
- Diff commands to inspect: git diff --cached and git diff MERGE_HEAD -- <conflicted-files> (if shell git is restricted, inspect the listed resolved files directly)

Tasks:
1. Verify zero conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) remain anywhere in tracked files.
2. Confirm 100% of both branches' logic, tests, and imports were preserved cleanly without accidental drops or regressions.
3. Check whether any incoming runtime contract change (path formats, DTOs, route order, guards, enums) breaks our feature or vice versa.
4. Confirm security invariants (auth guards, tenant/IDOR scoping, input validation, parameterized queries, `external-only` clean tree) remain intact.

Report ONLY concrete defects with exact file:line, or explicitly output "PASS — merge integrity & security verified" with a 3-bullet summary. Keep strictly under 350 words.
```
