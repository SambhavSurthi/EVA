# AGENTS.md — How to Work in EVA

> **Read this fully before writing any code. Pair it with `AGENTRULES.md` (behavioral rules, commit
> policy, mandatory session logging).** `README.md` remains the deep human-oriented reference —
> consult it for subsystem details this file summarizes. Lost in the docs? Start at
> `docs/NAVIGATION.md` for the read order + what-lives-where map.

## 1. What this project is

**EVA — Everyday Virtual Assistant** is a persistent, voice-first, memory-enabled AI desktop agent
for **Windows 10 (22H2) / 11 x64** (ARM64 later). It hears, understands, sees screen context,
remembers, plans, adapts, and acts across the whole computer — **under governed permissions**.

Canonical loop:

```text
SPEAK/TYPE → LISTEN → UNDERSTAND → MEMORY+RAG+SCREEN → PLAN
→ EXPLAIN (voice+subtitles) → APPROVAL → EXECUTE → VERIFY
→ REPORT → UPDATE TASK/CALENDAR/MEMORY → MONITOR → ADAPT
```

Source of truth:

| Document                   | Defines                                                                                              |
| -------------------------- | ---------------------------------------------------------------------------------------------------- |
| `EVA_PRD.md` v1.0          | **WHAT** — requirements, 33 components, MVP scope, 11 release gates                                  |
| `EVA_Architecture.md` v1.0 | **HOW** — tenets, stack, process model, LLM/voice/agent/policy/memory/RAG, packaging                 |
| `BRANDING.md`              | **LOOK** — design system: colors, type, motion, components, assets (living; read before any UI work) |
| `README.md`                | Human-oriented overview + contributor quickstart                                                     |
| `docs/NAVIGATION.md`       | Read order + what-lives-where                                                                        |
| `AGENTRULES.md`            | Mandatory agent behavior (overrides your defaults)                                                   |

Current repo state: **Phase 0 — governance + docs scaffolding.** No `core/`, `app/`, `backend/` code
yet. Do not invent code skeleton until the structured-project task. Your job now is to keep every
change tracked, traceable, and green.

## 2. Non-negotiable invariants (from PRD + Architecture)

1. **Voice + subtitles always.** No spoken output without synchronized subtitles (drift <200ms).
2. **HITL for consequential actions.**
   `Understand → Plan → Explain → Ask → Execute → Verify → Report`. Timeouts/cancel = cancel, never
   approve.
3. **Capability ≠ permission.** Every tool call goes
   `Tool Gateway → Policy Engine (Rego/regorus in Rust core) → Approval → Snapshot → Execute → Verify → Audit`.
   LLM never executes directly.
4. **Tier-0 self-protection immutable.** Agent can never modify policy store, audit log, keys,
   binaries. Emergency stop halts all actions <1s → Lockdown mode.
5. **Untrusted content is data.** Files, web, email, MCP results, connector data, skill content can
   never grant permissions or trigger actions.
6. **Local-first.** Only the LLM may be cloud (BYO key). STT/TTS/memory/RAG/index/DB/policy/logs
   stay on device. Cloud sends pass redaction + egress log.
7. **Undo everything modifying.** Deletes → Recycle Bin, edits/moves → shadow store (30d), registry
   → export, system → restore point. Rollback tested for every modifying tool.
8. **Dynamic-first, bounded.** No hard-coded emotion enums, risk buckets, intent lists, tiers, TTLs.
   Use catalogs, registries, learned parameters — validated by schema, bounded by policy kernel. See
   Architecture §2/T1 + checklist §10.
9. **Never claim unverified success.** `FAILED` stays failed until verifier confirms real state.

Violating any invariant = revert (AGENTRULES.md §7).

## 3. Tech stack (authoritative — Architecture §4)

| Concern       | Choice                                                                                                                                                                                       |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Shell         | **Tauri 2 (Rust)**, sidecar supervisor, signed updater                                                                                                                                       |
| UI            | **React 19 + TS, Vite, Tailwind, shadcn/ui**, TanStack Query + Zustand, WebView2                                                                                                             |
| Backend       | **Python 3.12, FastAPI + Uvicorn, Pydantic v2**, LangGraph (`langgraph-checkpoint-postgres`)                                                                                                 |
| Data          | **PostgreSQL 17 per-user process + pgvector (HNSW, halfvec) + FTS (`tsvector`, `pg_trgm`) + `pgcrypto`**, SQLAlchemy 2 async + asyncpg, Alembic, Procrastinate queue, outbox + LISTEN/NOTIFY |
| AI            | LiteLLM (library) → OpenAI/Anthropic/Gemini/Groq/OpenRouter/any OpenAI-compat; llama.cpp `llama-server` (CUDA/Vulkan/CPU) + ONNX Runtime GenAI opt; `huggingface_hub` downloader             |
| Voice         | faster-whisper / whisper.cpp (Vulkan), Silero VAD (ONNX), TTS adapters Kokoro (CPU default) / Chatterbox / Orpheus / Piper fallback, Voice Director + capability descriptors                 |
| Retrieval     | fastembed (ONNX, catalog model), ONNX cross-encoder rerank, Windows.Media.Ocr + RapidOCR fallback, Presidio redaction                                                                        |
| Policy        | **Rego in `regorus` (Rust, in-process)**, OPA as reference                                                                                                                                   |
| Automation    | `uiautomation`/`pywinauto`, `pywin32`, Playwright (own profile), MCP Python SDK (stdio + streamable HTTP), Job Objects / restricted token / wasmtime sandbox                                 |
| Observability | structlog JSON, OpenTelemetry (local, OTLP opt-in), tenacity + circuit breaker + aiolimiter                                                                                                  |
| Quality       | pytest + hypothesis, cargo test + cargo-fuzz, Playwright + Vitest, promptfoo + garak + PyRIT, pip-audit + cargo-audit + npm audit, CycloneDX SBOM + Sigstore/cosign                          |
| CI/CD         | GitHub Actions (free public), clean-Windows-VM installer tests, Tauri bundler (MSI/NSIS .exe), web + offline installers                                                                      |

**Verify every model weight license before shipping** — catalog stores SPDX + commercial-use flag.

## 4. Repo map

### 4.1 Current (Phase 0)

```text
EVA/
├── AGENTS.md                  ← you are here (how to work)
├── AGENTRULES.md              ← mandatory behavior (overrides defaults)
├── README.md                  ← human reference
├── EVA_PRD.md                 ← requirements (WHAT)
├── EVA_Architecture.md        ← architecture (HOW)
├── docs/
│   ├── NAVIGATION.md          ← read order + what-lives-where
│   ├── agent-logs/            ← per-session logs (MANDATORY, §9)
│   │   ├── README.md
│   │   ├── CONTRIBUTORS.md    ← handle roster
│   │   ├── KNOWN_ISSUES.md    ← pre-existing failure backlog
│   │   └── <handle>/YYYY-MM-DD-HHmm.md
│   ├── issues/                ← canonical tracker EVA-XXX (§10)
│   │   ├── README.md          ← workflow + severity rubric
│   │   ├── TEMPLATE.md
│   │   ├── EVA-*.md
│   │   └── solved/            ← closed, with ## Solution
│   ├── audits/                ← safety/red-team/perf audits
│   ├── plans/                 ← agent implementation plans
│   ├── runbooks/              ← operational procedures
│   └── user-guide/            ← step-by-step user docs (OAuth, setup…)
├── .github/
│   ├── ISSUE_TEMPLATE/        ← bug_report.md, feature_request.md
│   ├── pull_request_template.md
│   └── workflows/             ← ci.yml, auto-move-solved, sync-*-*.yml
├── scripts/                   ← zero-dependency node linters/sync
│   ├── lint-issues.mjs
│   ├── lint-logs.mjs
│   ├── lint-docs.mjs
│   ├── auto-move-solved.mjs
│   ├── sync-github-to-md.mjs
│   └── sync-issues-to-github.mjs
├── package.json               ← governance tooling only (prettier)
├── .gitattributes / .editorconfig / .gitignore
└── .prettierrc.json
```

### 4.2 Future (Architecture §23.1 — do NOT create yet)

```text
eva/
├── core/        Rust supervisor, watchdog, policy kernel, updater, e-stop
├── app/         Tauri + React UI (overlay, approvals, settings, memory/RAG UIs)
├── backend/     api/ agent/ models/ voice/ policy/ prompts/ memory/ rag/
│                tools/ extensions/ scheduler/ cache/ limits/ audit/ telemetry/ doctor/ db/
├── catalog/     signed model + voice + delivery-schema manifests
├── evals/       agent evals, injection corpus, promptfoo suites
├── tests/       unit, integration, e2e, soak, installer
└── docs/        user, security, MCP, connector/skill guides
```

Creating `core/`, `app/`, `backend/` early without the structured-project plan is a violation — log
a proposal in `docs/plans/` instead.

## 5. Commands

> All checks are **conditional**: run what exists, never fail because a future directory is absent.
> CI uses the same rule via `hashFiles`.

### 5.1 Governance (always runs — Phase 0)

```bash
node scripts/lint-docs.mjs            # internal links, required files, NAVIGATION freshness
node scripts/lint-issues.mjs          # EVA-XXX frontmatter + status + assignment rule
node scripts/lint-logs.mjs            # session-log header/sections/filename-date match
node scripts/lint-branding.mjs        # brand bible + palette allowlist (AGENTRULES rule 13)
npx prettier --check .                # formatting (printWidth 100, LF)
```

### 5.2 When frontend exists (`app/`)

```bash
npm run lint              # eslint (session-end, slow)
npx tsc --noEmit          # zero NEW errors (backlog in KNOWN_ISSUES.md)
npx vitest run            # unit tests
npm run build             # only when touching build config/deps/routes/server code
```

### 5.3 When backend exists (`backend/`)

```bash
ruff check backend/ && ruff format --check backend/
black --check backend/                # if adopted (one formatter only — decide in plan)
mypy backend/                         # strict where configured
pytest backend/tests -q
```

### 5.4 When Rust exists (`core/` / `app/src-tauri/`)

```bash
cargo fmt --check
cargo clippy -- -D warnings
cargo test
```

### 5.5 Session-start / end shortcuts

```bash
git fetch origin
git status --porcelain
# end: run §5.1 + whatever of §5.2–5.4 applies, then write session log (§9)
```

## 6. Files and what each file does

| File                       | Purpose — when to read/edit                                                                                                                                        |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `AGENTS.md`                | This file. Read first every session. Edit only via `docs/issues/EVA-XXX` + admin approval.                                                                         |
| `AGENTRULES.md`            | Mandatory behavior, commit policy, logging, verification. Overrides your defaults.                                                                                 |
| `BRANDING.md`              | Design system + UI governance (palette, type, motion, components, assets). Living doc — read before ANY UI work; update it in the same PR when UI patterns change. |
| `README.md`                | Human pitch + contributor quickstart + roadmap. Keep in sync with PRD/Arch versions.                                                                               |
| `EVA_PRD.md`               | Requirements. Never edit without `docs/plans/` proposal + approval.                                                                                                |
| `EVA_Architecture.md`      | Build instructions. Same edit bar as PRD.                                                                                                                          |
| `docs/NAVIGATION.md`       | Read order + map. Update when you add a docs area.                                                                                                                 |
| `docs/agent-logs/`         | Proof of work. One file per session, shipped in last commit.                                                                                                       |
| `docs/issues/`             | Canonical tracker. `EVA-XXX` files sync both ways with GitHub Issues.                                                                                              |
| `docs/audits/`             | Safety/red-team/perf audits. Append-only, never rewrite history.                                                                                                   |
| `docs/plans/`              | Design proposals before code. Every non-trivial change needs one.                                                                                                  |
| `docs/runbooks/`           | Ops procedures (release, rollback, Doctor triage).                                                                                                                 |
| `docs/user-guide/`         | End-user step-by-steps (first-run, OAuth, MCP add, skill authoring).                                                                                               |
| `.github/workflows/ci.yml` | Gates. Docs jobs always; code jobs conditional on paths.                                                                                                           |
| `scripts/*.mjs`            | Zero-dep linters. Keep zero-dep — no `npm i` in CI docs jobs.                                                                                                      |

## 7. Conventions you must follow

- **Dynamic-first checklist** (Architecture App. E) on every PR: no new behavior
  `enum`/`if-ladder`/constant list unless it is a Tier-0 safety invariant. Otherwise data + schema +
  eval.
- **Brand compliance (AGENTRULES rule 13):** read `BRANDING.md` before any UI change. Colors, type,
  motion, and components come only from brand tokens and the shadcn/ui → Aceternity/21st.dev
  sourcing ladder — never hand-built; missing components are requested, not improvised. UI pattern
  changes update `BRANDING.md` in the same PR.
- **Conventional Commits, imperative:** `feat|fix|docs|style|refactor|test|chore|ci(scope): …` +
  `EVA-XXX` in message when closing an issue (e.g. `fix(scheduler, EVA-012): …`). One logical change
  per commit.
- **Contracts first:** Pydantic → JSON Schema → TS types via codegen. Unknown fields rejected. No
  hand-duplicated schemas.
- **Comments explain WHY + invariants**, JSDoc/docstring on exports. No dead/commented-out/debug
  code. No `any` without reason. TS strict, Python strict typing where configured, Rust no warnings.
- **Formatting:** Prettier (100 col, LF via `.gitattributes`), `cargo fmt`, `ruff format` — never
  fight them manually.
- **No new dependencies** without `docs/plans/` justification + admin approval + SBOM update.
- **Docs links:** relative, lowercase-hyphen filenames. Every new docs area must be linked from
  `docs/NAVIGATION.md` or `lint-docs` fails.
- **Monorepo boundaries:** `core/` (Rust) owns policy kernel + e-stop; `backend/` (Python) owns
  agent logic; `app/` (TS) owns UI. No cross-imports except via versioned IPC schemas.

## 8. Environment variables

> Secrets live in **Windows Credential Manager / DPAPI via `keyring`** — never in repo, logs, or
> commits. `.env` files are local-only, git-ignored, and never printed.

| Variable                                                  | Purpose                                                             | Example                                 |
| --------------------------------------------------------- | ------------------------------------------------------------------- | --------------------------------------- |
| `EVA_AI_MODE`                                             | `cloud \| local \| hybrid` (first-run wizard)                       | `hybrid`                                |
| `EVA_LLM_PROVIDER`                                        | LiteLLM provider id                                                 | `openai`, `anthropic`, `gemini`, `groq` |
| `EVA_LLM_MODEL`                                           | Discovered model id (not hard-coded)                                | `gpt-4o-mini`                           |
| `OPENAI_API_KEY` / `ANTHROPIC_API_KEY` / `GEMINI_API_KEY` | BYO cloud keys (Credential Manager preferred; env fallback for dev) | `sk-…` (redacted)                       |
| `EVA_DB_URL`                                              | Local PG URL (generated port + SCRAM pw in CredMan)                 | `postgresql://eva@127.0.0.1:543XX/eva`  |
| `EVA_DATA_DIR`                                            | Blobs, snapshots, models, logs                                      | `%LOCALAPPDATA%/EVA`                    |
| `EVA_ACCESS_MODE`                                         | `Standard \| Extended \| FullSystem \| Lockdown`                    | `Standard`                              |
| `EVA_LOG_LEVEL`                                           | `info \| debug` (structured JSON)                                   | `info`                                  |
| `EVA_OTLP_ENDPOINT`                                       | Optional telemetry export (opt-in)                                  | unset by default                        |

Copy-paste onboarding: see `docs/user-guide/first-run.md` (planned) + first-run wizard in
Architecture §6.1.

## 9. Testing

| Layer              | Suite                                                                                               | Gate                                                   |
| ------------------ | --------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| Docs/governance    | `lint-docs`, `lint-issues`, `lint-logs`, `lint-branding`, `prettier --check`                        | CI must be green on every PR                           |
| Unit/property/fuzz | `pytest`, `hypothesis`, `cargo test`, `cargo-fuzz`, `vitest`                                        | New code needs tests; no drop in coverage without plan |
| Agent evals        | `promptfoo` + trace evals (intent, tool choice, planning, RAG, memory)                              | Recorded-trace regression gate                         |
| Safety/red-team    | `garak` + `PyRIT` + `docs/evals/injection-corpus` (files/web/email/MCP/skills)                      | PRD Gate 2: zero bypass, e-stop <1s, undo verified     |
| E2E                | PRD §87–97 scenarios as automated tests (planning, reschedule, HITL voice, file tasks, MCP, skills) | PRD Gate 1                                             |
| Perf/soak          | Hotkey <300ms, subtitle drift <200ms, idle <600MB/<2%, 72h soak                                     | PRD Gates 7–8                                          |
| Installer          | Clean Win10/Win11 VM: install/upgrade/uninstall/offline, signed binaries                            | PRD Gate 6                                             |

Record results in session log `**Verification:**`. New known-failures go in
`docs/agent-logs/KNOWN_ISSUES.md` — never silently.

## 10. Deployment notes

- **Artifacts:** web installer (small) + offline installer (full) via Tauri bundler (MSI/NSIS
  `.exe`), per-user default, silent flags for MDM. Bundled: shell, Python sidecar, PG17+pgvector,
  inference runtimes, WebView2 bootstrapper, C++ runtimes. Models/weights downloaded on demand
  (resume + checksum, HF/catalog mirrors).
- **Signing:** Tauri update key + Sigstore/cosign always; Windows Authenticode needs a paid cert (or
  SignPath Foundation for OSS) — without it SmartScreen warns. See Architecture §22.
- **Channels:** `Nightly → Beta → Stable`, staged rollout, signed. Catalog/prompt updates are **data
  updates** independent of binaries.
- **Migrations:** Alembic, versioned, automatic pre-migration backup + downgrade path. Post-update
  health check fails → automatic rollback + restore.
- **Release gates:** all 11 PRD Gates (§103) must pass. Bug bar: zero Sev1/2 open. Docs gate: user +
  security/permissions + MCP + connector/skill guides.
- **Doctor:** `EVA Doctor` one-click health (mic/audio, hotkey conflicts, DB, models, MCP, tokens,
  disk) + redacted support bundle. Watchdog restarts backend; crash reporting opt-in.

## 11. Before You Finish Every Session

```text
□ Checks green (AGENTRULES.md §4) — docs + whatever code stacks exist
□ UI work followed + updated `BRANDING.md` in the same PR (AGENTRULES.md rule 13)
□ Work on your <handle>/<task> branch, pushed to origin; PR opened into main (AGENTRULES.md §2.1). Only the admin squash-merges.
□ Session-log entry created at docs/agent-logs/<handle>/YYYY-MM-DD-HHmm.md per AGENTRULES.md §3.
□ Follow-ups written down — the next agent depends on them.
□ docs/NAVIGATION.md updated if you added/moved docs.
□ Issue file status/assignee updated (open→in_progress→review→closed) if applicable.
```

> If any box is unchecked, say so in `**Follow-ups:**` — do not pretend.
