# EVA — Everyday Virtual Assistant

> **AI Desktop Personal Assistant and System Agent — Windows, local-first, voice-first.**

**Tagline:** _EVA hears, sees, remembers, plans, adapts, and acts across your entire computer._

> **For AI agents:** read `AGENTRULES.md` + `AGENTS.md` fully before writing any code. Lost? Start
> at `docs/NAVIGATION.md`. Human contributor? This README is your deep reference.

---

## 1. Vision

A personal AI operating layer above the computer that manages not just information, but **time,
tasks, decisions, applications, and actions** — so the user states what to accomplish and stops
thinking about logistics.

Target feeling:

> "There is someone sitting beside me who understands what I am doing, remembers what I need to do,
> reminds me when I forget, and helps me execute it."

North-star test: _Can the user tell EVA what they want and largely stop thinking about logistics
while EVA safely manages planning, reminders, follow-ups, context, and execution?_

## 2. What EVA does (PRD summary)

- **Global hotkey** (`Ctrl+Space`, customizable) → overlay → listen → understand → act, from any
  app.
- **Voice-first + subtitles always.** Every spoken reply has synchronized subtitles (<200ms drift).
- **Full lifecycle, not chat:**
  `Plan → Remind → Ask → Execute → Verify → Remember → Follow-up → Reschedule → Adapt`.
- **HITL by default:** `Understand → Plan → Explain → Ask approval → Execute → Verify → Report`.
  Ambiguity is spoken, never guessed.
- **Productivity core:** tasks, calendar, adaptive scheduling, voice-intervention reminders (not
  notification-only), postponement-pattern detection, "What should I do now?", daily planning,
  end-of-day review.
- **Memory with purpose:** working / episodic / semantic, scored, user-inspectable
  (`Keep/Edit/Forget`).
- **Hybrid RAG:** vector + keyword + metadata + rerank over PDFs/DOCX/TXT/MD, notes, project docs —
  separate from memory, combined at query time with calendar + screen context.
- **Computer + system use:** app launch/focus, UI Automation → OCR → VLM fallthrough,
  files/shell/processes/services/settings/registry, browser (dedicated profile), mail/calendar — all
  through Tool Gateway + Policy Engine, with snapshots/undo and emergency stop.
- **Extensible:** MCP client (stdio + HTTP), Connector Framework
  (MCP-backed/Native/OpenAPI/Webhook), Skills (`SKILL.md` + sandbox), unified Integration Hub with
  trust levels and permission diffs.
- **Ships complete:** one signed Windows installer, first-run wizard <10 min, auto-update with
  rollback, `EVA Doctor` diagnostics, backup/restore.

Full requirements: [`EVA_PRD.md`](./EVA_PRD.md). Full build design:
[`EVA_Architecture.md`](./EVA_Architecture.md).

## 3. Architecture at a glance

```text
Tauri 2 shell (hotkey/overlay/tray) + React UI
        ↕ WebSocket+REST (127.0.0.1, per-launch token)
Rust core: supervisor, PG lifecycle, policy kernel (regorus), e-stop, updater
        ↕ supervises
Python FastAPI backend: LangGraph agent, voice, model gateway, policy,
  tool gateway, EVA-Memory (MCP), RAG+indexer, scheduler, MCP/connectors/skills
        ↕
Local inference (llama.cpp, faster-whisper, Kokoro/Chatterbox, fastembed, OCR)
Local data plane (PostgreSQL 17 + pgvector, blob store, Credential Manager)
- - - optional, redacted - - - Cloud LLM (user BYO key) - - -
```

Key tenets: **dynamic-first** (catalogs/registries/learned params, never hard-coded taxonomies),
**local-first** (only LLM may be cloud), **capability ≠ permission**, **fail safe + visible**. See
`EVA_Architecture.md` §§2–3.

## 4. Tech stack

| Layer      | Choice                                                                                          |
| ---------- | ----------------------------------------------------------------------------------------------- |
| Shell / UI | Tauri 2, React 19 + TS + Vite + Tailwind + shadcn/ui, TanStack Query + Zustand                  |
| Backend    | Python 3.12, FastAPI + Uvicorn, Pydantic v2, LangGraph                                          |
| Data       | PostgreSQL 17 (per-user) + pgvector + FTS + pgcrypto, SQLAlchemy async, Alembic, Procrastinate  |
| LLM        | LiteLLM → any provider (BYO key); llama.cpp local; HF Hub downloader                            |
| Voice      | faster-whisper / whisper.cpp, Silero VAD, Kokoro / Chatterbox / Orpheus / Piper, Voice Director |
| Retrieval  | fastembed, ONNX rerank, Win OCR + RapidOCR, Presidio                                            |
| Policy     | Rego + `regorus` in Rust core                                                                   |
| Automation | UIA/pywinauto/pywin32, Playwright, MCP SDK, Job-Objects/WASM sandbox                            |
| Quality    | pytest/hypothesis, cargo test/fuzz, Vitest/Playwright, promptfoo/garak/PyRIT, SBOM + Sigstore   |

Details + rationale: `AGENTS.md` §3 and `EVA_Architecture.md` §4.

## 5. Repo status — Phase 0

This repo currently contains **governance + docs only**. No `core/` / `app/` / `backend/` code yet.

```text
AGENTS.md, AGENTRULES.md, README.md, EVA_PRD.md, EVA_Architecture.md
docs/ (.NAVIGATION, agent-logs, issues, audits, plans, runbooks, user-guide)
.github/ (ISSUE_TEMPLATE, pull_request_template, workflows)
scripts/ (zero-dep node linters + sync)
package.json (prettier only)
```

Next: structured project scaffolding per `EVA_Architecture.md` §23 (P0 spikes → P1 foundation …). Do
not create code dirs without a `docs/plans/` proposal + admin approval.

## 6. Contributor quickstart

```bash
# 1. Identity (once)
git config eva.contributor <your-handle>   # [a-z0-9-], rostered in docs/agent-logs/CONTRIBUTORS.md

# 2. Every session
git fetch origin
git checkout -b <handle>/<short-task> origin/main
# … work in granular Conventional Commits …
node scripts/lint-docs.mjs && node scripts/lint-issues.mjs && node scripts/lint-logs.mjs
npx prettier --check .

# 3. Prove it
# create docs/agent-logs/<handle>/YYYY-MM-DD-HHmm.md (§3 of AGENTRULES.md)
git push origin <handle>/<short-task>   # then open PR into main; admin squash-merges
```

Full command matrix (Python/Rust/TS conditionals), env vars, testing, deployment: `AGENTS.md`
§§5–10. Behavioral rules, commit policy, logging format, verification checklist: `AGENTRULES.md`.

## 7. Documentation map

| Path                 | For                                                        |
| -------------------- | ---------------------------------------------------------- |
| `docs/NAVIGATION.md` | Read order + what-lives-where                              |
| `docs/agent-logs/`   | Per-session proof-of-work (mandatory)                      |
| `docs/issues/`       | Canonical tracker `EVA-XXX` ↔ GitHub Issues (two-way sync) |
| `docs/audits/`       | Safety / red-team / perf audits                            |
| `docs/plans/`        | Design proposals before code                               |
| `docs/runbooks/`     | Release / rollback / Doctor / incident procedures          |
| `docs/user-guide/`   | End-user step-by-steps (first-run, OAuth, MCP, skills)     |
| `EVA_PRD.md` §§87–97 | End-to-end scenarios that must become automated tests      |

## 8. Roadmap (PRD §99 / Arch §23.2)

`P0 spikes (PG bundling, pgvector-Win, Tauri+sidecar, TTS bake-off) → P1 foundation → P2 local-LLM → P3 voice → P4 agent+HITL → P5 memory+RAG → P6 planning → P7 computer-use → P8 extensibility → P9 hardening → P10 release.`

MVP ships: shell+hotkey+overlay, STT/TTS+subtitles, LangGraph+gateway/policy,
tasks/calendar/adaptive reminders, memory+RAG, HITL voice/text, basic computer use, access
modes+undo/e-stop, MCP+reference connectors+built-in skills, signed installer+updater+Doctor.
Release 2 adds vision, more connectors, catalog/registry, EVA-as-MCP-server, goals/daily review.
Release 3 adds offline/local-LLM depth, predictive scheduling, org policies.

Release gates (all 11 must pass): functional E2E, zero policy bypass, 100% rollback, MCP
conformance, lifecycle/purge/sandbox, clean-VM install/upgrade, perf (<300ms hotkey, <600MB/<2%
idle), 72h soak + no false-success, a11y (<200ms subtitles, keyboard, screen-reader), docs, zero
Sev1/2.

## 9. Security & privacy (summary)

Policy enforced in Rust gateway, never prompts alone. No plain-text credentials (Credential
Manager/DPAPI only). Extensions isolated, checksum/signature-verified, permission-diffed,
re-approved on schema drift. Tier-0 stores immutable. Cloud egress redacted + logged; local-only
mode available; BitLocker for at-rest DB + encrypted backups; telemetry/crash opt-in. Full threat
model: `EVA_Architecture.md` §20.

## 10. Cost model (honest)

Code/frameworks, weights (license-varying — verify each), GitHub + HF hosting, GH Actions (public),
Tauri signing: **free**. Cloud inference: **user's own cost** (free tiers dynamic). **Not free:**
Windows Authenticode cert (or SignPath OSS program), Gmail restricted-scope review (workarounds: BYO
OAuth / IMAP / Graph). See Architecture §22.

## 11. License

TBD — decide before first distribution (weights have independent licenses; catalog must record
SPDX + commercial-use). Until then, all rights reserved to the EVA owners; no redistribution.
