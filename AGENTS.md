# AGENTS.md

Rules for any AI coding agent (Claude Code, Copilot, Codex, Grok or other) working in this repository. [CLAUDE.md](CLAUDE.md) only points here, so the rules live in one place.

## What this is

FitIn is a bilingual (English / Traditional Chinese) furniture-layout checker for Hong Kong public-housing flats, built by a small team for the HacKU 2026 hackathon in October 2026. The project is **finished and archived** (see "Current Status" in [README.md](README.md)). Treat any new work as maintenance unless the owner says otherwise.

Read these before changing anything:

1. [README.md](README.md): what the app does, setup, scripts, status, limits.
2. [docs/DEVELOPMENT_METHOD.md](docs/DEVELOPMENT_METHOD.md): the team's judge-and-fix loop.
3. [docs/DECISIONS.md](docs/DECISIONS.md): every decision and why. Do not undo one unless the owner asks.
4. [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for code, [docs/TEST_PLAN.md](docs/TEST_PLAN.md) for checks, [docs/DESIGN_ASSISTANT.md](docs/DESIGN_ASSISTANT.md) and [.github/skills/fitin-layout-design/SKILL.md](.github/skills/fitin-layout-design/SKILL.md) for the Design assistant, [PRODUCT.md](PRODUCT.md) for users and product principles.

## Tech stack

- Next.js 16.3.8 (App Router), React 19.3, TypeScript 5.9 (`strict`), Node.js 22.12 or newer (`.nvmrc`: 22), npm with the committed `package-lock.json`.
- Three.js 0.186 with React Three Fiber 9 and Drei 10 for the 3D view; SVG for the 2D plan.
- Tailwind CSS 4 (PostCSS plugin) and `src/app/globals.css`; drawing colours in `src/lib/theme.ts`.
- pdf.js (`pdfjs-dist`) for floor-plan PDFs in the browser; `polygon-clipping` for room outlines.
- `@fal-ai/client` on the server only, for the two optional AI routes.
- Vitest 5 (Node environment, `src/**/*.test.ts`), ESLint 9 with the Next config.
- Direct dependencies are pinned to exact versions. Do not add, remove or upgrade one unless the owner asks.

## Folder layout

```text
src/app/                   App Router shell, page, globals.css, icon
src/app/api/model3d/       Optional AI 3D look route (server only, reads FAL_KEY)
src/app/api/floorplan/     Optional AI room-reading route (server only, reads FAL_KEY)
src/components/            Header, source panel, 2D plan (plan/), 3D scene (scene/), rotation dial
src/features/flat-editor/  Editor reducer with undo history, per-flat sessions, side panels
src/features/floor-trace/  "Read my floor plan" trace screen and its reducer
src/features/design-assistant/  Rule-based Design assistant (pure, plus hook and panel)
src/features/model-looks/  Optional AI 3D looks, outside the reducer
src/features/fit-check/    Thin client entry used by the page
src/lib/geometry/          Pure geometry: parsing, SAT, clipping, distance, walls, locks
src/lib/floorplan/         Pure drawing analysis, walls from rooms, validation, flat files, AI parsing
src/lib/model3d/           AI-look contract, validation, rate limit, fal helpers
src/data/                  Demo flat, Harmony preset, scenarios, furniture library
src/i18n/                  Typed English / Traditional Chinese dictionaries (with parity tests)
src/types/domain.ts        Domain types shared by everything
public/models/furniture/   Kenney Furniture Kit models (CC0) and their licence
public/plans/              Harmony 1 reference SVG
docs/                      Architecture, decisions, test plan, compliance, demo data, method
hackathon-*-prompt.md      The team's fixing prompts, kept as history; do not edit
.impeccable/, PRODUCT.md   Config and product context for the Impeccable design skill
```

## Code style

- TypeScript in strict mode; double quotes, semicolons, two-space indent. Match the file you are in; there is no formatter.
- Geometry, floor-plan analysis and Design assistant logic are pure functions that return stable codes, IDs and unrounded numbers. They import no React, Three.js or translation code. Only the UI turns codes into text.
- Units are centimetres. X right, Z toward the back, Y up; positive angles are clockwise on the plan, angles stored in [0, 360).
- Every user-facing string goes in `src/i18n/` in both English and Traditional Chinese; the dictionary tests check parity.
- Invalid input is rejected with a field error, never silently clamped.
- Each new behaviour gets a Vitest test next to its file (`*.test.ts`).
- Docs use plain British English ("centimetres", "behaviour"), title-case headings, and say clearly what was and was not verified.

## Branch and PR rules

- Work on a new branch and open a **draft** pull request. Never push to `main`, never merge, and never force-push without the owner's (TALMasterA's) explicit approval.
- One coherent change per PR. Update README.md, AGENTS.md, the "Current Status" section and docs/DECISIONS.md in the **same PR** as the code they describe.
- Do not deploy, create repositories or commit secrets (`.env.local` stays local; only `.env.example` is committed).
- Older docs say "work on main" (Revisions 1 to 4 did). This rule replaces that.

## Checks to run before finishing

```sh
npm ci --legacy-peer-deps   # plain `npm ci` fails on main, see "Known problems"
npm run typecheck
npm run test:run
npm run lint
npm run build
```

- Last result (5 December 2026, Node 22.23.5): typecheck passes, 463 of 463 tests pass in 38 files, build passes, **lint fails** to load `eslint-config-next/core-web-vitals` (known problem below).
- There is no CI workflow in this repository; run the checks yourself and write the results in the PR.
- The tests need no browser, GPU, network or API key. Browser behaviour is checked by hand; list anything you could not check under "Pending Manual Check" in docs/TEST_PLAN.md.
- A docs-only change needs no checks beyond reading the rendered Markdown, but say so in the PR.

## Account sync

FitIn has **no accounts, no database and no server-side saving**. All layout state lives in the browser and is lost on reload, except a flat file the user downloads. If accounts or online saving are ever added, the app must **fetch the newest server state before the user can view or edit a layout**, so an old tab or device can never overwrite newer work.

## Things not to change

Unless the owner asks for it in so many words:

- The stack and folder layout above; no new framework, state library, database or analytics.
- **AI never measures or checks anything.** Every size comes from the drawing or the user; AI only changes appearance (3D look) or suggests which rooms a plan shows. Checks always use each item's box.
- Measurements, layouts and floor plans never leave the device, except a picture or photo the user explicitly sends after a consent screen. `FAL_KEY` stays server-side; both AI routes stay off unless `MODEL3D_ENABLED=true` / `FLOORPLAN_ENABLED=true`, with their rate limits.
- The honesty labels: the demo flat is an assumption, the Harmony preset is an approximate trace, and "no issues" is not a guarantee of fit.
- The Design assistant stays rule-based and in the browser (no AI, no network), and applies nothing without the user's acceptance.
- No bundled Housing Authority PDFs or committed traced flats; no runtime fetch of fonts, models or textures.
- `hackathon-*-prompt.md` files and the history in docs (verification records, revision log) are records: add to them, do not rewrite them.

## Key decisions (short list)

The full list with reasons is [docs/DECISIONS.md](docs/DECISIONS.md).

| Decision | Why |
| --- | --- |
| All geometry runs in the browser as pure, deterministic functions | Results are exact and repeatable, testable without a browser, and no household data needs a server. |
| Exact rotated footprints (SAT, clipping, edge distance) instead of axis-aligned boxes | Furniture is placed at any angle; a swapped-axis box would report false fits and false clashes. |
| Overlap is a visible warning, not a block; only user locks reject an edit | Users must be able to move through bad positions while arranging; locks express what they truly require. |
| AI never decides a measurement | AI readings of plans were wrong or incomplete in testing; sizes come from the plan's scale bar and drawn walls. |
| fal.ai as the only paid service, behind two server routes, off by default | Keeps the key off the browser, limits cost, and the app works fully without it. |
| Kenney CC0 low-poly models stretched to each checked box | Free licence, no runtime fetch, and the picture always matches what is checked. |
| One editor reducer per flat, with 100-step undo history | Switching between the demo, Harmony and your own flat keeps each one's work and history separate. |
| Design assistant is a rule-based bounded search, not AI | Its reasons can be grounded in real measurements, it costs nothing, and nothing is sent. |
| System serif fonts and one colour module (`src/lib/theme.ts`) | No font fetch at runtime; the plan and the 3D view share the same colours. |
| ESLint 9 kept with pinned Next lint plugins | ESLint 10 is outside those plugins' peer ranges. |
| Judge-and-fix loop: change only what a fixing prompt lists | Stops unrequested features and redesigns of working parts. |

## Known problems

- `npm ci` fails with `ERESOLVE`: `eslint-config-next` is `^14.2.35` (after revert 13e0a41) but ESLint is 9. Use `npm ci --legacy-peer-deps`. Lint then still fails because version 14 has no flat-config entry points. The likely fix is to re-apply 8e3213e (`eslint-config-next` 16.3.8); ask the owner first, as it changes dependencies.
- docs/DECISIONS.md mentions a `DESIGN.md` that is not in the repository.
- Physical-phone, accessibility and household testing were never done (see docs/TEST_PLAN.md).
