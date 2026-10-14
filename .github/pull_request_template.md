# Pull request

> Title convention (AGENTRULES.md §2): `type(scope, EVA-XXX): imperative summary` — e.g.
> `fix(scheduler, EVA-012): persist reschedule proposal until verified`. Docs-only work without an
> issue uses `docs(scope): …`. One concern per PR.

## Linked issue

<!-- docs/issues/EVA-XXX-*.md (or `n/a — docs-only`) -->

Closes docs/issues/EVA-XXX-*.md

## Plan

<!-- docs/plans/… link, or `n/a` with reason (trivial/docs-only). -->

## What changed (by subsystem)

-
-

## Safety / Dynamic-first checklist (check or N/A with reason)

- [ ] HITL preserved for CONFIRM_REQUIRED/RESTRICTED tools; approvals args-hash-bound
- [ ] Snapshot/undo path exists for every modifying tool touched
- [ ] No untrusted-input → action path (files/web/email/MCP/skills = data only)
- [ ] No new hard-coded behavior enum (Architecture App. E) — or Tier-0 justification
- [ ] No secrets/weights/PII committed

## Checks

<!-- Mark each: pass / N/A + reason. Governance linters + prettier are mandatory. Code stacks conditional per AGENTS.md §5. -->

- [ ] `node scripts/lint-docs.mjs` — pass
- [ ] `node scripts/lint-issues.mjs` — pass
- [ ] `node scripts/lint-logs.mjs` — pass
- [ ] `npx prettier --check .` — pass
- [ ] `npx tsc --noEmit` — pass / N/A (no `app/`)
- [ ] `npx vitest run` — pass / N/A (no `app/`)
- [ ] `ruff check` + `pytest` — pass / N/A (no `backend/`)
- [ ] `cargo fmt --check` + `clippy` + `cargo test` — pass / N/A (no Rust)
- [ ] `npm run build` — pass / N/A (no build-relevant change)

## Session log

<!-- docs/agent-logs/<handle>/YYYY-MM-DD-HHmm.md included in this PR -->

## Follow-ups for the next agent

-
-

<!-- Merge: admin squash-merges only. After merge, auto-move-solved relocates the issue file. -->
