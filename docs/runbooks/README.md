# docs/runbooks — Operational Procedures

Step-by-step procedures for things done TO the project, not IN the code.

| Runbook                  | When                                                       |
| ------------------------ | ---------------------------------------------------------- |
| `release.md` (TBD)       | Cutting Nightly/Beta/Stable, gate sign-off, staged rollout |
| `rollback.md` (TBD)      | Post-update health-check failure, migration downgrade      |
| `doctor-triage.md` (TBD) | EVA Doctor failures, watchdog restarts, DB restore         |
| `incident.md` (TBD)      | Safety incident per AGENTRULES.md §7                       |

- **Template:** [`TEMPLATE.md`](./TEMPLATE.md). Every runbook needs preconditions, steps with
  expected outputs, rollback, and evidence to collect.
- Runbooks are tested: the author must have executed (or dry-run) every step before merging.
