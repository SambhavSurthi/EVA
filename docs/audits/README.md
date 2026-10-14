# docs/audits — Safety / Red-Team / Perf / Release Audits

Append-only. Never rewrite an audit after it is logged — add a follow-up file.

- **File:** `docs/audits/YYYY-MM-DD-<slug>.md` (e.g. `2026-10-20-policy-bypass-probe.md`).
- **Template:** [`TEMPLATE.md`](./TEMPLATE.md).
- Required for: any safety incident (AGENTRULES.md §7), red-team runs (`garak`/`PyRIT` + injection
  corpus), perf/soak results, release-gate sign-offs (PRD §103 Gates 1–11).
- Link the `EVA-XXX` issue(s) it opens/closes. Record tool versions, commit SHA, and raw-evidence
  paths (redacted).
