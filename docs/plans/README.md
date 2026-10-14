# docs/plans — Design Proposals Before Code

Every non-trivial change (new subsystem, DB/migration, policy/threshold, tool contract,
prompt-registry, dependency, packaging) needs a plan file BEFORE implementation.

- **File:** `docs/plans/EVA-XXX-<slug>.md` (same UID as the tracking issue) or
  `YYYY-MM-DD-<slug>.md` for explorations.
- **Template:** [`TEMPLATE.md`](./TEMPLATE.md).
- Plans are versioned thinking: update the same file with `## Revision log`, never rewrite history
  silently.
- Implementation PRs must reference the plan (`Implements docs/plans/…`).
