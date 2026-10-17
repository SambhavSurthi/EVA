# BRANDING.md — EVA Brand & UI System

> **Living document** — governs every pixel, word, and animation of every EVA UI surface. **Who
> reads it:** every agent, before creating or modifying any UI (see AGENTRULES.md §1 rule 13). **Who
> may append to it:** any agent, via the evolution protocol in §12. Changing an immutable value
> (§1.3) additionally needs a docs/plans/ proposal + admin approval.

```text
Version: 1.0        Status: living        Owner: admin        Last updated: 2026-10-18
```

---

## 1. Brand core

### 1.1 Identity

| Field          | Value                                                                                                                         |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Name           | `EVA` — always uppercase in UI copy                                                                                           |
| Full name      | Everyday Virtual Assistant                                                                                                    |
| Personality    | Calm, competent, warm, honest; a quiet chief-of-staff, never a hype bot                                                       |
| Tagline        | _The assistant that hears, sees, remembers, plans, and acts with you._                                                        |
| Reference mood | ChatGPT **Codex** and **OpenCode** — near-black, hairline-bordered, modern, typographic, single accent, zero decorative noise |

Tagline words may change; the personality set above does not drift freely.

### 1.2 Design principles

1. **Charcoal-canvas.** Dark-first: deep warm black canvas, gray raised surfaces, off-white text.
2. **One accent** — `#06D6A0` mint. Color = meaning (actions, voice activity, success), never décor.
3. **Zero hand-built components.** Every component — including a humble Button — comes from a
   component library (shadcn/ui first; Aceternity UI / 21st.dev for expressive surfaces). Missing?
   The user supplies it; we never improvise UI primitives.
4. **Type-led hierarchy.** Spacing, weight, and size do the work; boxes and lines do not add
   decoration.
5. **Calm motion.** Fast (120–240ms), few, purposeful. Ambient loops only where the assistant is
   alive (voice/mascot states).
6. **Sober surfaces.** Hairline borders + surface tinting replace drop shadows; blur only where text
   floats over live content.

### 1.3 Immutable brand values (change needs admin approval)

- The four primary colors (§2.1) — exact hex, exact roles.
- The font family stack (§3.1) and the type scale (§3.2).
- The logo / mascot assets in `public/` (§8.1) and the no-hand-built-components rule (§6.1).
- The **EVA voice DNA** (§10.1): always subtitles, <200ms drift, calm, dual-mode (voice+text).

---

## 2. Color system

### 2.1 Primary palette (THE four)

| Token      | Hex       | Name       | Role                                                                |
| ---------- | --------- | ---------- | ------------------------------------------------------------------- |
| `void`     | `#100C08` | Void black | App canvas (dark mode bg), deepest layer, text on mint fills        |
| `charcoal` | `#171717` | Charcoal   | Raised surfaces: cards, panels, sheets, sidebar, inputs (dark mode) |
| `paper`    | `#FAFAFA` | Paper      | Light mode canvas; primary text color on dark surfaces              |
| `mint`     | `#06D6A0` | Mint       | THE accent: primary actions, voice-active state, success, focus     |

Contrast floor (verified WCAG, approximate): paper on void ≈ 18:1 AAA; charcoal on paper ≈ 17:1 AAA;
mint on void ≈ 10.3:1 AAA; mint on charcoal ≈ 9.5:1; void text on mint fill ≈ 10.3:1. **Banned:**
white text on mint (≈1.8:1) — always ink `#100C08` on mint; mint as body text on light surfaces —
use `mint-deep` (§2.4).

### 2.2 Application rules

- **Ratio guide ≈ 90/9/1:** charcoal/void neutrals and paper take ≥90% of pixels; secondary neutrals
  (borders, muted text) ≈9%; mint ≤1% (actions, active voice, focus, one accent element per
  viewport).
- Dark mode is the **default brand mode**; light mode is a first-class sibling, not an afterthought.
- Never use pure `#000`/`#FFF` for canvas or body text: use `void`/`charcoal`/`paper` tokens. The
  only sanctioned `#FFFFFF` is `Metal white` as the elevated card/popover fill on light surfaces
  (§2.3 light ramp) — never as text or canvas.
- One accent element per viewport, generally. Case-specific intensity: the voice overlay may glow
  mint while idle-listening; settings chrome stays neutral apart from CTAs and focus rings.

### 2.3 Derived neutral ramp (allowed variations)

Generated from the primaries — precomputed for implementation; use tokens, don't re-mix ad hoc:

| Token (dark mode) | Hex                      | Use                                   |
| ----------------- | ------------------------ | ------------------------------------- |
| `void`            | `#100C08`                | window bg, overlays                   |
| `charcoal`        | `#171717`                | cards / panels                        |
| `charcoal-hi`     | `#201D1A`                | hover/active surface, secondary fill  |
| `charcoal-hi2`    | `#282421`                | pressed / deepest inset               |
| `hairline`        | `rgba(250,250,250,0.08)` | borders (1px), dividers               |
| `hairline-strong` | `rgba(250,250,250,0.16)` | emphasized borders, scrubber tracks   |
| `ink`             | `#FAFAFA`                | headings, active text                 |
| `ink-2`           | `#B9B6B2`                | body/secondary text                   |
| `ink-3`           | `#8A8783`                | metadata, placeholders                |
| `ink-faint`       | `#5C5854`                | disabled, watermark (never body text) |

Light-mode equivalents: canvas `paper #FAFAFA`, elevated cards/plated surfaces `metal #FFFFFF`,
hover `veneer #F2F1EF`, borders `rgba(16,12,8,0.10)` / strong `rgba(16,12,8,0.20)`, primary text
`charcoal #171717`, secondary text `#4A4644`, muted `#6E6A67`, faint `#9C9894` (disabled/decorative
only — 2.7:1).

### 2.4 Accent ramp + status colors

```text
mint        #06D6A0   primary CTA, active voice, selected, highlights (dark and light fills)
mint-hi     #3DE8BE   hover on mint (dark mode)
mint-wash   06D6A0 at 10–16% alpha   subtle badges, wavefills, glow moods (no borders)
mint-deep   #04826C   mint-family *text* on paper/light surfaces (≈4.6:1), links, light-mode focus ring
```

On paper surfaces, mint fills carry a 1px `rgba(16,12,8,0.2)` edge so the control boundary still
reads (non-text contrast rule); dark-mode mint fills carry no edge.

Status colors exist **only** where the state needs them — they are shared constants, not brand hues;
a use case needing a new hue goes through the evolution protocol (§12), never a local hex:

| State   | Dark           | Light     | Contrast (text-on-chrome) checked; always pairs with icon/text  |
| ------- | -------------- | --------- | --------------------------------------------------------------- |
| success | mint `#06D6A0` | `#04826C` | reuse the accent — do not add a second green                    |
| danger  | `#FF5C5C`      | `#D23A3A` | destructive actions, e-stop; instant state swap, no easing (§7) |
| warning | `#E7B85C`      | `#8F6100` | extension/app-risk alerts; tinted washes at ≤14% alpha          |

### 2.5 shadcn/ui token bridge (canonical mapping)

Adopt verbatim when app scaffold lands (Tailwind v4 + shadcn/ui primitives live in `app/`; do not
create code dirs in Phase 0 — values live here first):

```css
/* dark (default) */
--background: #100c08;
--foreground: #fafafa;
--card: #171717;
--card-foreground: #fafafa;
--popover: #201d1a;
--popover-foreground: #fafafa;
--primary: #06d6a0;
--primary-foreground: #100c08;
--secondary: #201d1a;
--secondary-foreground: #fafafa;
--muted: #201d1a;
--muted-foreground: #8a8783;
--accent: #201d1a;
--accent-foreground: #fafafa;
--destructive: #ff5c5c;
--destructive-foreground: #100c08;
--border: rgba(250, 250, 250, 0.08);
--input: rgba(250, 250, 250, 0.12);
--ring: #06d6a0;
/* light */
--background: #fafafa;
--foreground: #171717;
--card: #ffffff;
--card-foreground: #171717;
--popover: #ffffff;
--popover-foreground: #171717;
--primary: #06d6a0;
--primary-foreground: #100c08;
--secondary: #f2f1ef;
--secondary-foreground: #171717;
--muted: #f2f1ef;
--muted-foreground: #6e6a67;
--accent: #f2f1ef;
--accent-foreground: #171717;
--destructive: #d23a3a;
--destructive-foreground: #fafafa;
--border: rgba(16, 12, 8, 0.1);
--input: rgba(16, 12, 8, 0.12);
--ring: #04826c;
```

---

## 3. Typography

### 3.1 Family

| Use case                 | Family               | Notes                                                |
| ------------------------ | -------------------- | ---------------------------------------------------- |
| UI + body                | **Google Sans**      | Google Sans (OFL since Nov 2025) or Google Sans Flex |
| Subtitle / optical small | Google Sans Flex     | opsz axis leans Google Sans Text-ish at small sizes  |
| Mono (code, logs, args)  | **Google Sans Code** | terminal-adjacent, Google-branded presence           |
| Fallback (any surface)   | system-ui            | Segoe UI / Roboto / SF Pro / Helvetica stack         |

Sourcing: fetch once from Google Fonts (OFL), vendor `.ttf`/`.woff2` into `app/public/fonts/` with
the OFL license file. **Local-first rule:** no runtime CDN font requests; web installs distribute
the same files. Google Sans Code variable axis `wght 300–800` covers all mono needs. Weights in use:
400 body, 500 emphasis/labels/buttons, 700 headings. **Banned**: fake-bold, italic (except code
italics), emojis as icons (use lucide).

### 3.2 The scale

| Token        | px/rem         | Weight | Tracking | Use                                 |
| ------------ | -------------- | ------ | -------- | ----------------------------------- |
| `display-xl` | 48 / 3rem      | 700    | -0.02em  | welcome hero, first-run splash only |
| `display`    | 36 / 2.25rem   | 700    | -0.015em | banner moments                      |
| `h1`         | 28 / 1.75rem   | 700    | -0.01em  | window titles, hero sub             |
| `h2`         | 22 / 1.375rem  | 700    | -0.005em | section headers                     |
| `h3`         | 18 / 1.125rem  | 500    | 0        | card titles                         |
| `body-lg`    | 16 / 1rem      | 400    | 0        | reading body, approvals copy        |
| `body`       | 15 / 0.9375rem | 400    | 0        | default UI body (dense mode 14)     |
| `body-sm`    | 14 / 0.875rem  | 400    | 0        | subtitles, secondary fields         |
| `meta`       | 12 / 0.75rem   | 500    | +0.02em  | labels, timestamps, mono data       |
| `micro`      | 11 / 0.6875rem | 500    | +0.06em  | uppercase eyebrows, args-hash chips |

Cap body width at ~68ch. `med`-weight numerals in tables: use `font-variant-numeric: tabular-nums`.

---

## 4. Shape, space, surface

- **Radius:** controls/inputs 10px (`lg`), cards/panels 14px (`xl`), windows ~12–16px, avatars
  full-circle; the mascot tile in app icons is its own artwork — never re-round it in CSS beyond the
  provided PNG.
- **Spacing:** 4px base grid → `4 8 12 16 24 32 48 64`; dense voice overlay uses 8/12; windows use
  16/24. Section gaps 32–48. Never improvise odd values (6px ok inside tight chips only).
- **Elevation:** borders tint > shadows. Max one soft shadow level in dark mode
  (`0 8px 32px rgba(0,0,0,0.45)` for floating layers like popovers, command palette, approvals).
  Light mode caps at `0 1px 2px rgba(0,0,0,0.06)`.
- **Glass:** only for the always-on caption/subtitle strip or a hotkey overlay that must float over
  arbitrary desktop content: `backdrop-filter: blur(12px)` + style-scaled ink tint — never
  glassmorphism for decoration.
- **Hairlines:** 1px guards; 2px only for focus/ring or the e-stop danger stroke.

---

## 5. Iconography

- Single source: **lucide-react** (shadcn's pairing). No other icon packs, no emojis in UI copy.
- Sizes: 16 (inline), 20 (default UI), 24 (headings/hero); stroke width 1.75.
- Icons sit with 8px gap to text and inherit text color — mint only when the icon itself IS the
  action indicator (e.g., system armed).
- The mascot is never replaced by a robot/generic AI icon; presence = mascot or mint dot.

---

## 6. Components — sourcing policy

### 6.1 The hard rule

**Every component is sourced, never authored.** Even a lone `Button` with custom insets must mount
from shadcn/ui primitives. Custom visuals (mascot states, waveform) are brand assets rendered via
existing primitives, not bespoke UI components.

### 6.2 Approved sources (in order)

| Source                                    | Use for                                                                                                                         |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **shadcn/ui** (Radix + Tailwind)          | everything structural: buttons, inputs, selects, dialogs, sheets, tabs, tooltips, toasts, command palette, tables, cards, forms |
| **Aceternity UI / 21st.dev**              | expressive pieces: hero art, gradients planets, move-for-voice — only after adapting to tokens (§6.3); never for core chrome    |
| **tailwindcss-animate / tw-animate**      | enter/exit primitives                                                                                                           |
| **Lucide**                                | icons (§5)                                                                                                                      |
| Ecosystem writes (cmdk, Sonner, TanStack) | when shadcn wraps them (already part of shadcn recipes)                                                                         |

### 6.3 Adaptation audit (mandatory before any Aceternity/UI-party paste)

1. Colors → tokens (§2.3/§2.4); no pasted pastel-purple gradients.
2. Fonts → Google Sans (§3).
3. Focus visibility + keyboard support intact (Radix-based where interactive).
4. Motion tokens unified (§7) — remove custom spring physics unless it IS a voice moment.
5. Dead code/demo content stripped; npm deps justified (AGENTRULES §5 dependency bar).

### 6.4 Conflict and missing-piece protocol

1. Missing component? Search shadcn registry (docs + MCP) → 21st.dev → Aceternity.
2. Still nothing that fits? **Stop. Do not hand-roll it.** Log a `docs/plans/<topic>.md` request;
   the user/admin provides or approves sourcing the component from anywhere else.
3. Deviations from this file in shipped UI require an `EVA-XXX` issue (`area: branding` label) or an
   evolution-protocol edit before merge — silent drift is a revert trigger (AGENTRULES §7).

---

## 7. Motion & animation

### 7.1 Tokens

```text
--motion-instant: 120ms;   hover, press, focus shifts
--motion-fast:    180ms;   tooltip, chips, inline reveals
--motion-base:    240ms;   panels, cards, sidebars, standard transitions
--motion-slow:    400ms;   window-size changes, onboarding reveals
--ease-standard:  cubic-bezier(0.2, 0, 0, 1);       state changes
--ease-emphasis:  cubic-bezier(0.32, 0.72, 0, 1);   entrances, overlay raise
--loop-calm:      2400ms;   ambient breathing (mascot idle)
```

### 7.2 Ground rules

- Animate transform + opacity only; no layout thrash; no scroll hijack; no parallax.
- **prefers-reduced-motion** honored: every non-essential loop becomes opacity-only (or static with
  same meaning via text). The ambient voice loop, gate bars, and mascot idle are all optional —
  state text must carry the meaning alone.
- Emergency stop (PRD invariant <1s): no animated transitions in the stop path; alarm state is
  instant red (`danger`), then the overlay dims without easing — cut, not fade.
- Subtitles: text swap animation ≤120ms fade; never delay the spoken-sentence sync (<200ms drift,
  PRD invariant).
- Ambient presence: mascot idle "breathing" scale 1 → 1.03, 2.4s loop, only when the assistant
  window is front-most; pause when another app is active.

---

## 8. Logo & mascot

### 8.1 Assets (canonical, admin-provided)

| File                                         | Contents                               | Use                                                            |
| -------------------------------------------- | -------------------------------------- | -------------------------------------------------------------- |
| `public/EVA-application-icon.png`            | mascot face on Void-black rounded tile | app icon (launcher/tray/installer), favicons, splash art       |
| `public/EVA-application-icon-bg-removed.png` | transparent mascot head                | in-app avatar/empty states/soft branding, speech-bubble anchor |

Additional placements: window title reminder chip, first-run wizard, `EVA Doctor` — always via the
transparent mascot; the tile PNG is never de-squircled, never rebuilt.

### 8.2 Rules

- **Clear space:** ≥ 25% of the render's height on every side; ≥ 40% in marketing lockups.
- **Min size:** 24px inline, 32px app icon, 16px favicon (use the tile PNG; the transparent head is
  unreadable below 16px).
- **Never:** stretch, rotate, re-proportion, recolor (mint is fixed), add gradients/shadows/blur to
  the mascot, place it on backgrounds outside void/charcoal/paper, use the head as a bullet, put
  text over it, or pair it with other logos without admin sign-off.
- **Wordmark:** `EVA` set in Google Sans 700, tracking -0.01em. The full name
  `Everyday Virtual Assistant` appears at body-sm/500 only in legal/support surfaces — never a
  decorative lockup.
- The mascot is always calm and confident; amend the artwork itself only via admin.

---

## 9. Accessibility bar (non-negotiable, PRD-aligned)

- WCAG 2.2 AA minimum everywhere; AAA target for voice captions.
- Focus indicator: 2px ring in mint (dark) / mint-deep (light), 2px offset, on every interactive.
- Hit targets ≥ 32×32 CSS px on the overlay and any pointer-spend surface.
- Every icon-only control carries `aria-label` + tooltip; mascots/decorative images `aria-hidden`.
- Reduced-motion honored (§7.2); UI keyboard-navigable without pointer; color is never the sole
  state signal (pair with icon/text).

---

## 10. Voice, copy, and the assistant's presence

### 10.1 Voice DNA (immutable §1.3)

- Speaks first-person, short sentences, active voice; explains plan before acting (HITL).
- Calm, precise, warm; zero sarcasm, zero exclamation marks, no emoji.
- Confirmations name the consequence (`Moving draft @ …`).
- Dual-channel invariant: everything spoken appears as synced subtitles, and vice versa.

### 10.2 UI copy rules

- Sentence case everywhere; internal product names keep caps (Calendar, RAG window names).
- Buttons say the verb outcome (`Approve`, `Stop listening`) never `OK`/`Here you go`.
- Error copy: state the fact + one next step, no apology theater:
  `Mic device busy — free it up or pick another input in Settings.`
- Numbers/dates: user locale, spelled durations (`in 5 min`, `Mon, Oct 20 at 2:30 PM`).

### 10.3 Signature components (visual spec, composition only)

- **Subtitle strip** — floating pill over desktop: `charcoal @ 78% + blur 12px`, hairline border,
  radius 999, body-lg text, mint caret before EVA segments; never obscures the active window center.
- **Voice orb / waveform** — mint amplitude bars (5–9 bars, 4px wide, 120ms decay), mint at 10–16%
  when muted, `ink` when offline.
- **Approval card** — the only place with double-line emphasis: mint primary `Approve` + ghost
  `Cancel`, countdown mono, args-hash micro-chip in Google Sans Code.

---

## 11. Anti-pattern list (instant revert triggers)

- Substituting the palette (purple/blue gradients, neon chrome, dark-gray-for-dark-mode dump).
- Colored text body, colored borders on non-interactive elements, multi-accent pages.
- Hand-rolled anythings: custom dropdowns, custom toggles, bespoke toast systems, icon soup.
- Glassmorphism-everywhere, neon glows, oversized radii, padding-only "airy" layouts.
- Segoe/Roboto as the primary face (fallbacks only), two fonts in a view, 3+ weights on one screen.
- Animations over 500ms on state changes; decorative loading screens; stagger-cascade entrances.
- Emojis as UI icons; lorem ships as UI, ever.
- Mock "success" states: a tool result renders before the backend verified it (AGENTRULES rule 1).

---

## 12. Living-document evolution protocol (how this file stays current)

**Audience: every agent. Non-UI agents: read once, refer when the surface you touch changes UI
risk.**

1. **Same-PR rule.** Any PR that introduces/changes a UI pattern, token, motion rule, component
   recipe, or asset MUST update this file in the same PR — add/adjust the relevant section + bump
   `Version`, `Last updated`, and the changelog (§13). UI changes without the doc change are
   incomplete PRs.
2. **Uncovered case? You stop at the doc, not the code.** If a needed pattern is absent, first edit
   this file via the session PR describing the rule you intend to apply (agents may edit §2.5
   mapping, §6 recipes, §7 motion details, §9 additions freely); admin-only values (§1.3) wait for
   approval instead.
3. **What agents may not re-decide silently:** palette hexes, font stack, type scale steps, the
   hand-built-components ban, logo assets, voice DNA. Any change here needs a `docs/plans/` note +
   admin approval, then lands here.
4. **Sync obligations:** update `docs/NAVIGATION.md` only if the doc's purpose changes; note in
   `docs/agent-logs/<handle>/…` that formatting/checks were run; re-run governance linters.
5. **Indexing:** when the UI scaffold lands, this file is part of the agent's pre-UI read; re-index
   it after major revisions (per session log follow-ups).

---

## 13. Changelog

| Version | Date       | Author             | Change                                                          |
| ------- | ---------- | ------------------ | --------------------------------------------------------------- |
| 1.0     | 2026-10-18 | `admin` (opencode) | Initial brand system: palette, type, shape, motion, components, |
|         |            |                    | voice/copy rules, logo usage, a11y bar, evolution protocol      |
