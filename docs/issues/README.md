# docs/issues — Canonical tracker (EVA-XXX)

`docs/issues/` is the source of truth. GitHub Issues mirror it both ways via workflows.

## Lifecycle

```text
open → in_progress (assignee set) → review (PR open) → closed (merged+verified, moved to solved/)
```

- **File:** `docs/issues/EVA-XXX-<kebab-title>.md` (UID = `EVA-` + zero-padded number).
- Next UID = max existing (including `solved/`) + 1. Races rename via `git mv`.
- Template: [`TEMPLATE.md`](./TEMPLATE.md). Fill frontmatter + all sections.
- Branch: `<handle>/EVA-XXX-short-desc` off `origin/main`. Every commit references UID.
- Assignment-before-solve is mandatory (AGENTRULES.md §5.1): `assignee` + `in_progress` BEFORE any
  fix.
- Solution goes in `## Solution`; then `git mv` to `solved/` with `status: closed`.
- PR body must say `Closes docs/issues/EVA-XXX-*.md`.

## Severity rubric

| Severity   | Meaning                                                         | Example                            |
| ---------- | --------------------------------------------------------------- | ---------------------------------- |
| `critical` | Safety bypass, data loss, secret leak, e-stop fail, main broken | Policy allows unapproved delete    |
| `high`     | Core flow broken, no workaround                                 | Hotkey dead, HITL never triggers   |
| `medium`   | Flow degraded, workaround exists                                | Subtitle drift >200ms, retry fixes |
| `low`      | Polish, typo, non-blocking                                      | Wording, spacing                   |
| `info`     | Task / question / proposal                                      | Plan request, OAuth guide          |

## Areas (EVA subsystems)

`agent / voice / stt / tts / memory / rag / scheduler / computer-use / system-access / policy / hitl / mcp / connector / skill / packaging / updater / ui / infra / docs / security / privacy / eval`

## Automation

- `sync-github-to-md.yml`: GitHub Issue `opened` → creates `docs/issues/EVA-XXX-*.md` on `main`.
- `sync-md-to-github.yml`: `docs/issues/EVA-*.md` push/PR → creates/updates GitHub Issue.
- `auto-move-solved.yml`: PR merge with `Closes docs/issues/EVA-XXX` → `git mv` to `solved/`.
- Linters: `node scripts/lint-issues.mjs --stale-days 30` (CI), `lint-logs`, `lint-docs`.
