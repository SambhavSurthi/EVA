# docs/NAVIGATION.md — Read Order + What-Lives-Where

> Start here when lost. This file is enforced by `scripts/lint-docs.mjs` — every docs area below
> must exist and be linked.

## Read order

### For every AI agent (mandatory, in order)

1. `AGENTRULES.md` — behavior, commit policy, logging, verification. Overrides your defaults.
2. `AGENTS.md` — architecture summary, commands, conventions, env, testing, deployment.
3. `BRANDING.md` — design system (palette, type, motion, components, assets). **Mandatory before
   creating or modifying any UI**; update it in the same PR when UI patterns change.
4. `README.md` — human reference (vision, roadmap, gates).
5. `EVA_PRD.md` — requirements (WHAT). Skim §§1–7, then deep-dive your subsystem.
6. `EVA_Architecture.md` — build design (HOW). Read §§2–3 overview, then your subsystem section.
7. `docs/agent-logs/CONTRIBUTORS.md` + `KNOWN_ISSUES.md` — who is who, what is already broken.
8. `docs/issues/README.md` — how to file/work/close `EVA-XXX` issues.

### For humans (first day)

1. `README.md` → 2. `EVA_PRD.md` §§1–6 → 3. `EVA_Architecture.md` §§1–3 → 4. `docs/user-guide/` → 5.
   `docs/plans/` (active proposals).

### For issue raisers

`.github/ISSUE_TEMPLATE/` (GitHub) **or** `docs/issues/TEMPLATE.md` (repo) → `docs/issues/README.md`
for severity + lifecycle.

## What-lives-where

| Path                                                        | Contains                                                             | Owner       |
| ----------------------------------------------------------- | -------------------------------------------------------------------- | ----------- |
| `AGENTS.md`                                                 | How to work (stack, cmds, map, conventions, env, testing, deploy)    | admin       |
| `AGENTRULES.md`                                             | Mandatory behavior + proof-of-work                                   | admin       |
| `BRANDING.md`                                               | Design system: palette, type, motion, components, assets (living)    | every agent |
| `README.md`                                                 | Human overview + quickstart                                          | admin       |
| `EVA_PRD.md`                                                | Requirements v1.0 (frozen; change via plan + approval)               | admin       |
| `EVA_Architecture.md`                                       | Architecture v1.0 (frozen; change via plan + approval)               | admin       |
| `docs/NAVIGATION.md`                                        | This map                                                             | admin       |
| `docs/agent-logs/`                                          | Per-session logs `<handle>/YYYY-MM-DD-HHmm.md`, roster, known issues | every agent |
| `docs/issues/`                                              | Tracker `EVA-XXX-*.md` + `solved/` archive                           | every agent |
| `docs/audits/`                                              | Safety/red-team/perf/release audits                                  | auditors    |
| `docs/plans/`                                               | Design proposals (required before non-trivial code)                  | every agent |
| `docs/runbooks/`                                            | Ops: release, rollback, Doctor triage, incident                      | maintainers |
| `docs/user-guide/`                                          | User step-by-steps (first-run, OAuth, MCP, skills)                   | every agent |
| `.github/`                                                  | Issue/PR templates + 4 workflows                                     | admin       |
| `scripts/`                                                  | Zero-dep node linters + GitHub↔md sync                               | admin       |
| `core/`, `app/`, `backend/`, `catalog/`, `evals/`, `tests/` | **Future code — DO NOT CREATE YET** (needs structured-project plan)  | —           |

## Adding a new docs area

1. Create `docs/<area>/README.md` explaining purpose + templates.
2. Link it in the table above.
3. Update `scripts/lint-docs.mjs` `REQUIRED` list if it must always exist.
