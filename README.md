# FitIn

**FitIn helps a household in a Hong Kong public-housing flat check whether its furniture fits, before anything is bought or moved.** You pick a flat (a built-in plan, or your own flat read from a Housing Authority floor-plan PDF), place furniture on a 2D plan that stays in step with a 3D view, and FitIn shows in centimetres what collides, what blocks a door, and what breaks your own spacing rules. All measuring and checking runs in the browser, in English or Traditional Chinese.

It is a team project built for the **HacKU 2026** hackathon (Deep Technology Problem Statement 4, "The Capability That Hasn't Travelled") in early October 2026, by a small team (two contributors appear in the Git history). It is a working proof of concept, not a product: it was never deployed, and nothing here is professional or building-code advice. The code was written with AI coding assistants (GitHub Copilot, Claude Code) under the team's direction and review; see [AI Coding-Assistant Use](#ai-coding-assistant-use).

**Tech:** Next.js 16 (App Router), React 19, TypeScript (strict), Three.js with React Three Fiber, Tailwind CSS 4, pdf.js, Vitest (463 tests). Optional AI features go through fal.ai and are off unless configured.

**For AI coding agents:** read [AGENTS.md](AGENTS.md) first. [CLAUDE.md](CLAUDE.md) points to it.

## Current Status

Last updated 5 December 2026.

- **Done (October 2026, Revision 4):** whole-flat 2D/3D furniture editor with exact rotated-footprint checks, locks, undo/redo and Before/After; Harmony 1 and demo flats; reading your own flat from a floor-plan PDF or picture; low-poly furniture models; optional AI 3D look from a photo and optional AI room reading (both via fal.ai); rule-based Design assistant; the "Lexicon & Plate" visual redesign (PR #1, merged).
- **In progress:** nothing. The hackathon is over and the project is **finished and archived**; no further revisions are planned.
- **Next (only if work restarts):** fix the `eslint-config-next` version below so `npm ci` and `npm run lint` work again; the team's manual checks listed under "Pending Manual Check" in [docs/TEST_PLAN.md](docs/TEST_PLAN.md) (physical phones, accessibility, a tape-measure check of a traced flat).
- **Known problems:**
  - `npm ci` fails on `main` with `ERESOLVE`: commit 13e0a41 reverted `eslint-config-next` to `^14.2.35`, which needs ESLint 7 or 8, while the project uses ESLint 9. `npm ci --legacy-peer-deps` installs, and then typecheck, tests and build pass, but `npm run lint` still fails because version 14 has no flat-config entry points (`eslint-config-next/core-web-vitals`). Re-applying commit 8e3213e (`eslint-config-next` 16.3.8, matching Next.js) is the likely fix; it was not tried here because this was a docs-only change.
  - [docs/DECISIONS.md](docs/DECISIONS.md) says the visual system is recorded in `DESIGN.md`, but that file is not in the repository. [PRODUCT.md](PRODUCT.md) and `src/lib/theme.ts` are what exists.
  - The other limits are design limits, listed under [Limitations and Error Statement](#limitations-and-error-statement).

FitIn Revision 4 is an English / Traditional Chinese furniture-layout editor for non-expert households. All measurements, layout and checks run in the browser. A whole flat is shared by a touch-capable, zoomable 2D plan and a view-only-for-dragging 3D scene. The flat is picked from **Flat plan**: the Harmony 1 Option 4 preset (selected at start), the five-room demo, or **the user's own flat, read from a Housing Authority floor plan** (PDF or picture) and measured with the plan's own scale bar. It starts empty: example placements or preset library items can be added, and every item can then be moved, rotated, resized, replaced or deleted, with undo/redo. Furniture is drawn with low-poly models stretched to each checked box, and any one item can optionally get its own 3D look, made by AI from a product photo.

The demo flat is a **simplified demo assumption** and the Harmony preset an **approximate, incomplete PDF trace**; neither is a measured reconstruction. A traced flat is measured from the plan's scale bar and drawn walls, so it is only as accurate as the plan and the user's check, and Housing Authority plans show a typical floor. None of them is a guarantee of real-world fit. Geometry is deterministic. Runtime AI is optional and never measures or checks anything: the photo-to-3D look (fal.ai TRELLIS) changes appearance only, and a vision model can say which rooms a plan shows, while every size comes from the drawing. Development follows the team's [judge-and-fix loop](docs/DEVELOPMENT_METHOD.md), not unrequested feature expansion.

## Design Assistant / 設計協作助手 (2026-10-03)

A **Design assistant** (toolbar button and fourth inspector tab) helps improve the furniture already in one room: describe needs with measurable goal chips (change as little as possible, keep a chosen door approach or the space in front of an item open, bring two items closer, move two apart), "keep in place" ticks and optional English / Traditional Chinese text; confirm the interpreted request; preview a proposal of real moves and quarter turns in both views with its reasons, trade-offs, checks and what was not checked; then accept it (one undoable step), or reject it with reasons and generate a revised proposal. Interpretation is **rule-based** and generation is a **bounded heuristic search** in the browser: **no AI, no new API, no MCP server, no key, nothing sent**. It is not a guarantee of an optimal design and relies only on the sizes and constraints in the app. Walking space for a whole room, lighting, daylight, style and similar needs are reported as not measured or unsupported. Details, limits and the repeatable demo: [docs/DESIGN_ASSISTANT.md](docs/DESIGN_ASSISTANT.md). A development-only agent Skill lives at [.github/skills/fitin-layout-design/SKILL.md](.github/skills/fitin-layout-design/SKILL.md); it is not the website's runtime designer.

## Selectable Plans (2026-10-03)

- **Harmony 1 Option 4**, initially selected: approximate page-4 PDF-derived outline, partially traced architecture, six neutral editing zones and twelve separate prepared furniture examples. Both views and checks use the same centimetre model; 3D uses an orthographic camera, an irregular polygon floor, and actual door/window openings. Unknown bay-wall/window/service details remain explicitly incomplete, not absent. The approximately 60.65 square-metre envelope includes walls and is not usable/saleable area. All vertical dimensions are demo assumptions.
- **Current demo**: the original five-room assumed plan and its twenty prepared furniture placements remain unchanged.
- **Your flat**: once a flat is traced or opened from a file (see **Using your own flat** below), it joins the picker under its own name. A later trace or file replaces it, after a confirmation when it has anything to lose; the two built-in plans are never touched by that.
- Switching retains each plan's furniture, drafts, locks, baseline, comparison and undo/redo histories independently for this browser session. Reset and undo affect only the active plan. Language is shared globally; optional looks and asynchronous targets are scoped by plan plus item ID. Nothing is persisted, except a flat file the user chooses to download.
- The shared editor supports library add/replace/delete, arbitrary rotation, numeric edits, issues, locks, examples, Before/After, models/boxes, camera controls and responsive views on every plan. See [docs/DECISIONS.md](docs/DECISIONS.md) for trace provenance and [docs/TEST_PLAN.md](docs/TEST_PLAN.md) for verification and remaining checks.
- Existing AI-backend limitation: this checkout contains only the photo POST route, not its status/download handlers. Successful live photo generation is not certified by this change; no backend/routes were changed. Historical AI/GLB descriptions below are not proof of current end-to-end availability.

## HacKU Positioning

Deep Technology Problem Statement 4: **"The Capability That Hasn't Travelled."**

| Element | FitIn mapping |
| --- | --- |
| Capability | Expert spatial-fit and furniture-placement verification, simplified to explicit preset constraints |
| New setting | A normal household choosing replacement furniture |
| Adoption barrier | User expertise: interpreting measurements and spatial constraints |
| Complete task | Arrange or replace furniture across one assumed flat, inspect exact rotated-footprint issues, apply optional locks, and compare the baseline/current layout immediately |

This is a simplified proof of capability. It does not establish professional approval, building-code compliance, safe use, delivery feasibility, or guaranteed fit in an actual flat.

## Current Workflow

1. Select Harmony or Current demo using **Flat plan**, or bring in your own flat (see **Using your own flat** below). Each starts with architecture only, no furniture and an empty baseline. Confirm the shared ceiling height (220-350 cm).
2. Optionally use **Example layouts** to add example placements, for the whole flat or for the selected room/editing area: on the demo and Harmony the team's fixed placements; on a traced flat a set per room kind (living: sofa, coffee table, TV console, dining table, 2 chairs; bedroom: bed, wardrobe, desk, with a double bed only in the largest bedroom; kitchen: counter, fridge; bathroom: toilet, vanity), probed one by one against the walls first and turned to face into the room. These are not computed recommendations or a guarantee of fit. Suggestions that are already present, or that would overlap existing furniture, a represented wall, a door swing or the envelope, exceed the ceiling or break a distance lock, are skipped with a bilingual reason. Existing furniture is never moved.
3. Choose a room/editing area with the room chips above the plan, the toolbar room picker or a double-tap on its empty floor. The 2D plan zooms to that room and the 3D camera frames it from the same viewing direction; **Whole flat** or Fit returns both views. Repeating a chip or Fit reframes both views again. Zoom the plan freely with the zoom buttons at the right end of the room-chip bar, a two-finger pinch or Ctrl/Cmd + wheel (the plain wheel zooms only once the plan is zoomed in; otherwise it scrolls the page), and drag empty floor to pan. Free 2D zoom does not move the 3D camera.
4. Select any item in the plan, 3D scene or list. After is the editable current layout; Before is the read-only baseline. Selecting from the list, 3D scene or Issues pans a zoomed plan to an item that is out of view.
5. Drag in the 2D plan with mouse or touch, or enter precise global X/Z coordinates. Rotate with the side-panel circular dial, numeric degree field or reset-to-0 button.
6. Edit width/depth/height manually to resize or replace dimensions without changing centre or rotation. Incomplete input retains the last accepted pose and shows field errors; values are not silently clamped.
7. Inspect live Issues: furniture, wall, door-swing, envelope and height warnings. Overlap is allowed and appears in both views; there is no Check button or valid-After gate.
8. Optionally lock positions or create several minimum edge-distance locks. A lock-breaking move/rotation/resize/replacement snaps to its last accepted state with required/attempted numbers.
9. Choose a room and library type to add a default-zero-degree item in a free initial position. Replace the selected item from a preset while keeping pose, or delete it and its related locks.
10. Toggle Before/After immediately in both views without resetting the camera. After includes faint baseline outlines and moved/rotated/resized/added/removed/preset-replaced markers.
11. Set current layout as baseline to take a new independent snapshot. Geometric warnings may be included; incomplete drafts may not. Switching comparison views discards incomplete drafts, not accepted layout changes.
12. Undo/Redo (toolbar buttons, or Ctrl/Cmd+Z, Ctrl/Cmd+Shift+Z and Ctrl+Y outside text fields) step through up to 100 layout changes. A whole drag or dial drag is one step, as is typing into one field until it loses focus, a suggestion batch, a lock change, a new baseline and Reset Demo. Rejected or incomplete edits, selection, room choice, language, Before/After, zoom and camera are not history.

13. Optionally give the selected item a **3D look** in the "3D look (optional)" section under the selected-item panel. **Make from photo (AI)** resizes the product photo on the device (at most 1024 px), shows "Your photo will be sent to fal.ai to build the 3D model. FitIn does not store it." and sends it only after Confirm; progress and Cancel are shown, and FitIn stops waiting after 3 minutes. The look is stretched to the item's box like the furniture models (Turn 90° and Remove look adjust it, with a small preview inside the W x D x H outline); checks still use the box. Looks are not undo history and are not saved; they survive Delete and Reset Demo so Undo restores the item with its look, and a library replacement clears the item's look.

Reset Demo empties the current flat (demo, Harmony or your own): empty baseline, the flat's default ceiling and empty locks; it resets transient controls, returns both views to the whole flat and keeps the language; Undo restores the previous layout. Reset View reframes the 3D camera on the current room focus, or the whole flat. Nothing is persisted, except a flat file the user chooses to download.

### Using your own flat

The toolbar's **Flat** menu, next to **Flat plan**, offers **Read my floor plan…**, **Open flat file…** and **Download this flat** (unavailable on Harmony, whose outline and diagonal walls a flat file cannot hold). A traced or opened flat becomes your own entry in **Flat plan** with a fresh document. It replaces the previous own flat, whose furniture, locks, undo history and AI looks are cleared (after a bilingual confirmation when there is anything to lose); the demo and Harmony keep theirs. **Read my floor plan…** replaces the editor with five steps until **Use this flat** or Cancel:

1. **Picture.** A PDF (a Housing Authority standard-block plan works best; a page picker shows every floor option) or a PNG/JPEG/WebP picture. It is rendered in the browser and never uploaded.
2. **Scale.** On a Housing Authority PDF, FitIn finds the scale bar from the PDF's text and places both markers on its 0 and 8 m ticks; otherwise tap the two ticks (each tap snaps to the tick's centre) or the two ends of a length you measured, and type the length. The step shows centimetres per pixel and what ±1 pixel means.
3. **Your flat.** Drag a box around your flat. The flat type (1P/1B/2B/3B) is read from the label inside the box, and a flat drawn at an angle is offered straightened.
4. **Rooms.** FitIn renders a sharp crop of your flat (about 0.5 cm per pixel on PDFs). Either **Read rooms with AI**, after a consent screen showing the exact picture that will be sent to fal.ai, or **Trace by hand**. Rooms can have any shape: **Draw room** places a corner at each tap (lines turn in 45° steps unless Alt is held; tap the first corner, double-tap or press Enter to finish), and **Box room** drags a rectangle. Every horizontal and vertical edge is snapped to the walls actually drawn and shown by its evidence: solid when matched to a drawn wall, dashed amber when not, dotted when open to the next room; angled edges stay where they were drawn. A selected room has round corner handles (its edges keep their angles; Alt moves only the corner) and square edge handles (they re-snap); double-tap an edge to add a corner, and Delete removes the selected one. **Add door** and **Add window** are dragged along a room's edge from one end of the opening to the other, so the drag sets the width; a door hinges where the drag began, and **Flip hinge** and **Opens into** (either room, or outside for the entrance) set its leaf. A tap uses the opening measured from the drawing, and asks for a drag when nothing is drawn there, never a default size. A selected door or window can be resized by its end handles or slid along its wall. Also: change room kinds, use **Find doors and windows in the drawing**, open a wall for an open plan, set the ceiling height and, optionally, the internal floor area from tenancy papers as a cross-check. Undo/redo work here too.
5. **Use.** Walls are generated from the rooms, doors and windows are attached, and the flat is checked. Errors (a room whose edges cross, overlapping rooms, a room narrower than 40 cm, a door off every wall or too wide, not exactly one entrance on an outer wall) block it; warnings (unreachable rooms, unmatched edges, bedroom count against the flat type, floor area more than 5% off the tenancy figure) do not. Unmatched edges must be confirmed with a tick before **Use this flat**.

A traced flat can be downloaded as a `.fitin-flat.json` file (version 2: geometry, room outlines, angled walls and door hinges, never the picture) and opened later; opened files, including version 1 files, are checked strictly. The scenario panel then states how the flat was measured and who read its rooms.

## Implemented Features

- Five directly connected rooms, 10 cm-thick walls, real door gaps, configured swing zones, entrance door and visual windows; no corridor.
- The flat is editor state, one session per plan: the demo flat, the Harmony preset, and your own flat traced from a floor plan or opened from a validated flat file. Furniture in the notch of an L-shaped traced flat is reported as outside the flat (hatched on the plan, tinted in 3D); Harmony is checked against its traced outline instead. The whole-flat camera adapts to the flat's size.
- Floor-plan tracing from a PDF (pdf.js, in the browser) or picture: scale from the plan's scale bar or a measured length, room edges snapped to the drawn walls (stroke centres to a fraction of a pixel, wall thickness from the line pair, partitions and window walls recognised), walls generated from the rooms, doors and windows measured from the drawing, validation, and an optional AI reading of which rooms there are.
- Empty start, team-prepared example placements (twenty on the demo flat, twelve on Harmony) and per-room-kind suggestions on traced flats (whole flat or per room, with skip reasons), and fourteen bilingual library presets; every placed item is movable/replaceable.
- Floor-plan zoom buttons, pinch, gated wheel zoom and empty-floor panning, plus a room focus shared by the 2D plan and 3D camera; labels, lock icons and outlines keep their on-screen size at any zoom.
- 100-step document undo/redo with one step per drag, dial drag or field-typing session, and an undoable Reset Demo.
- Pointer-captured mouse/touch plan dragging, expanded finger hit areas, numeric dimensions/positions, and accessible rotation dial/degree input.
- Continuous clockwise angles stored in [0, 360); input 360 is normalised to 0.
- SAT collisions, containment-correct minimum translation/penetration, convex overlap clipping, and exact polygon edge distance.
- Live red item tint, floor overlap polygons and numeric labels in 2D/3D; issue clicks select the item and outline all involved furniture.
- Multiple position and user-defined distance locks, editable/removable lists, zero-distance locks, no forced wall spacing, and lock-only snap-back.
- Immediate baseline/current comparison, both-view ghost outlines, change markers and user re-baselining.
- Adjustable shared ceiling height, open ceiling and translucent full-height walls for inspection.
- Low-poly furniture models (Kenney Furniture Kit, CC0) for every furniture kind, each stretched to exactly its item's width x depth x height box. Models are appearance only: collisions, locks, issues, the plan and Before/After use the box. A **Models / Boxes** toggle in the 3D toolbar shows the exact checked boxes (and the previous box/sofa look); a model that fails to load falls back to its box.
- English / Traditional Chinese labels, object names, numeric errors/issues, lock messages, sources and limitations.
- Preserved orbit, wheel/pinch zoom, zoom buttons, Reset View and Reset Demo; room focus frames the 3D camera with 2-10 m distance limits; no furniture dragging in 3D.
- Optional AI 3D look for any one item from a confirmed product photo (fal.ai TRELLIS through FitIn's own route handler, rate-limited, disabled unless `MODEL3D_ENABLED=true`); appearance only, with bilingual progress, cancel, timeout and failure messages.
- Design assistant: rule-based request reading (EN / 繁中), bounded heuristic proposals of moves and quarter turns in one room, isolated 2D/3D preview, grounded reasons and trade-offs, rejection with reasons and revised proposals, apply as one undo step, undo that refuses to overwrite newer edits, stale-session detection; no AI or network.
- Optional AI plan reading for the trace (a vision model through fal.ai's OpenRouter router and FitIn's own route handler, rate-limited, disabled unless `FLOORPLAN_ENABLED=true`): room boxes, kinds and rough doors only; every measurement comes from the drawing.
- No externally fetched models, textures or fonts in the browser, and no expensive effects or shadows; the bundled models are served with the app.
- Browser-only state and calculations, with textual results independent of WebGL availability.
- Pure geometry/input/lock/editor/baseline/history/suggestion, plan-zoom and camera-framing maths, floor-plan analysis on synthetic drawings, trace building/validation, flat files, AI reply parsing and routes, and bilingual-message tests.

## Explicit Non-Goals

No corridor, database/account, persistence beyond a downloaded flat file, deployment, camera scanning, AI measurement, AI layout or fit analysis, AR, external textures, 3D furniture dragging, autonomous or optimal layout solving (the Design assistant only proposes bounded, user-triggered moves and applies nothing without acceptance), wall-distance locks, persistence of history or zoom, 3D panning or wall cutaways, delivery/lift/corridor/doorway-passage analysis, analytics, curved walls, committed traced flats or bundled Housing Authority PDFs is added. The only server code is the `/api/model3d` route for the optional AI look and the `/api/floorplan` route for the optional AI plan reading, and the only paid runtime service is fal.ai for those two. Initial placement probes only the requested new library item, and suggestions only add the team's fixed example placements while skipping blocked ones; neither rearranges existing furniture. Only the Design assistant proposes rearrangements, and only after the user asks and accepts. No deployment was performed.

## Local Setup

Use **Node.js 22.12 or newer** and npm. Node 22 is recommended; `.nvmrc` selects major 22. Implementation verification used Node 22.23.2 and npm 10.9.8.

From the existing repository root:

```sh
npm ci
npm run dev
```

On the current `main`, plain `npm ci` stops with an `ERESOLVE` peer-dependency error (see [Current Status](#current-status)). Until that is fixed, install with `npm ci --legacy-peer-deps`.

Open <http://localhost:3000>. If port 3000 is already used:

```sh
npm run dev -- --port 3001
```

For a local production check:

```sh
npm run build
npm run start
```

The editor, including tracing a floor plan by hand, needs no environment variables. The optional AI features need a fal.ai key: copy `.env.example` to `.env.local` and set `FAL_KEY=`, then `MODEL3D_ENABLED=true` for AI 3D looks and `FLOORPLAN_ENABLED=true` for AI plan reading. `FLOORPLAN_MODEL` picks the vision model (an OpenRouter model ID, default `google/gemini-2.5-flash`); a model that refuses to run without reasoning, such as `google/gemini-2.5-pro`, also needs `FLOORPLAN_REASONING=true`. Without them the AI routes return 503, the panels say the AI feature is switched off, and everything else works. Never commit `.env.local`; `.env*` is ignored except `.env.example`. Next.js serves the application and assets and runs the `/api/model3d` and `/api/floorplan` route handlers; it does not receive measurements or layouts. Keep the committed npm lockfile.

## npm Scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Local Next.js development server |
| `npm run build` | Production compilation, type checks, and static page generation |
| `npm run start` | Serve the production build locally |
| `npm run lint` | Next.js ESLint rules for the project |
| `npm run typecheck` | Strict TypeScript checking without emitting code |
| `npm test` | Vitest watch mode |
| `npm run test:run` | Run the automated tests once |

## Deploy

FitIn has **never been deployed**; it ran locally and on a booth laptop for the hackathon. It is a standard Next.js app, so `npm run build` followed by `npm run start` on any Node.js 22 host would serve it. The two AI routes (`/api/model3d`, `/api/floorplan`) need a server runtime and the environment variables under [Local Setup](#local-setup); without them the app still works and those panels say the feature is switched off. Do not deploy without the team's approval.

## Technology and Credits

Direct dependencies are pinned; exact transitive versions are in the lockfile. These are stable releases, not alpha React Three Fiber packages.

| Library | Version | Purpose / upstream |
| --- | --- | --- |
| Next.js | 16.3.8 | [App Router and build tooling](https://nextjs.org/) |
| React / React DOM | 19.3.0 | [Client interface and state](https://react.dev/) |
| TypeScript | 5.9.3 | [Strict domain and component types](https://www.typescriptlang.org/) |
| Tailwind CSS / PostCSS plugin | 4.3.3 | [CSS tooling and stylesheet integration](https://tailwindcss.com/) |
| Three.js | 0.186.1 | [WebGL scene primitives](https://threejs.org/) |
| React Three Fiber | 9.8.1 | [React 19-compatible Three.js renderer](https://r3f.docs.pmnd.rs/) |
| Drei | 10.7.9 | [OrbitControls and edges](https://drei.docs.pmnd.rs/) |
| Lucide React | 1.50.0 | [Interface icons](https://lucide.dev/) |
| Vitest | 5.0.3 | [Pure TypeScript tests](https://vitest.dev/) |
| fal.ai client | 1.10.1 | [`@fal-ai/client`](https://github.com/fal-ai/fal-js), MIT: server-side upload, queue and result calls to fal.ai TRELLIS (`fal-ai/trellis`) for the optional AI look, and to fal's OpenRouter vision router (`openrouter/router/vision`) for the optional plan reading |
| polygon-clipping | 0.15.7 | [Polygon boolean operations](https://github.com/mfogel/polygon-clipping), MIT: the union of a traced flat's rooms and walls (its outline) and the overlap between traced rooms of any shape |
| pdf.js (`pdfjs-dist`) | 6.3.289 | [PDF rendering in the browser](https://mozilla.github.io/pdf.js/) by Mozilla, Apache-2.0: renders a floor-plan PDF page and crops of it, and reads its text labels; loaded only when the trace screen opens |
| Kenney Furniture Kit (asset) | 2.0 | [Low-poly furniture models](https://kenney.nl/assets/furniture-kit) by Kenney (www.kenney.nl), CC0 1.0; the fourteen used files are in `public/models/furniture/` with the kit's `License.txt` |
| ESLint / Next config | 9.39.5 / 16.3.8 | [Static checks](https://eslint.org/) |

ESLint 9 is retained because the selected stable Next lint configuration includes plugins whose peer ranges exclude ESLint 10. npm marks ESLint 9 as out of support; a compatible lint-stack upgrade remains maintenance work. No force or legacy-peer-dependency flags are used. Three.js emits an upstream `THREE.Clock` deprecation warning through R3F; browser verification found no application console errors. See [docs/DECISIONS.md](docs/DECISIONS.md).

The Housing Authority is credited as the public plan source/reference, not as the source or certifier of demo measurements. The full PDF is linked, not embedded or redistributed. The user-supplied isolated SVG reference for Harmony is served under `public/plans/`; only the cleaned semantic model drives the interactive views. A plan the user opens for tracing stays on their device, except the cropped picture sent for an AI reading they consent to. No software licence has been added to this repository.

## Architecture

```text
src/
	app/                   App Router shell, stylesheet, static icon
	app/api/model3d/       Optional AI look: one streaming photo-to-GLB route handler (server-only fal key)
	app/api/floorplan/     Optional AI plan reading: one route handler (server-only fal key)
	components/            Header/source, zoomable pointer plan, dial, 3D models/overlays/camera framing
	features/flat-editor/  Per-plan sessions over one reducer with undo history and the flat, item/lock/library/suggestion
	                       panels, Flat plan picker and Flat menu
	features/floor-trace/  Trace screen: PDF/picture source, scale, flat box, AI consent, room review, check
	features/model-looks/  3D-look state outside the reducer, photo job client, sidebar panel and preview
	features/fit-check/    Thin client entry retained for the App Router page
	lib/geometry/          Decimal parsing, SAT/clipping/distance, walls, locks
	lib/model3d/           AI-look contract, photo validation, rate limiter, fal server helpers
	lib/floorplan/         Drawing analysis (pens, wall snapping, openings, scale ticks), walls from rooms,
	                       flat building/validation, flat files, AI contract/prompt/parsing/server
	data/                  Demo-flat assumptions, Harmony preset and the plan list, library and official links
	i18n/                  Typed English / Traditional Chinese dictionaries
	types/                 Domain contracts and discriminated results
docs/                    Architecture, decisions, test plan, compliance
```

Geometry does not import React or translation functions. Three.js polygon triangulation is reused for concave floor containment and render geometry. Stable warning/lock codes, object IDs and unrounded numbers are translated in the UI. A session owner routes actions to one document reducer per plan (demo, Harmony and, once there is one, the user's own flat); each owns its flat, the current layout, independent baseline, drafts, selection, locks and bounded undo/redo history. Plan zoom, room focus and inspector choices are view state outside the reducers, and so are plan-scoped 3D looks and the Models / Boxes choice. Only one plan's GPU scene is active. Both views consume one displayed snapshot; rendering never decides whether an edit is accepted. Only locks can reject a complete pose proposal.

Further documentation:

- [AGENTS.md](AGENTS.md): rules for AI coding agents, and the key decisions in short
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
- [docs/DECISIONS.md](docs/DECISIONS.md)
- [docs/TEST_PLAN.md](docs/TEST_PLAN.md)
- [docs/HACKATHON_COMPLIANCE.md](docs/HACKATHON_COMPLIANCE.md)
- [docs/FLAT_DEMO_DATA.md](docs/FLAT_DEMO_DATA.md)
- [docs/DEVELOPMENT_METHOD.md](docs/DEVELOPMENT_METHOD.md)
- [docs/DESIGN_ASSISTANT.md](docs/DESIGN_ASSISTANT.md)
- [PRODUCT.md](PRODUCT.md): users, purpose and product principles

## Geometry and Coordinates

Domain units are **centimetres**. The global origin is the front-left outer-envelope floor corner. X increases right, Z increases toward the back, and Y increases upward. Item positions are footprint centres and models rest on Y = 0. Positive angles are clockwise in the X-right/Z-down plan. Three.js receives the negative Y angle, tested against the same corner transform.

Rectangles have four rotated corners, not a swapped-axis approximation. SAT tests all edge normals; penetration is the containment-correct smallest separating translation. Sutherland-Hodgman clipping returns the actual overlap polygon and its area. Minimum edge distance uses containment/overlap checks and point-to-segment minima for the convex polygons; overlapping or touching distance is zero. A **0.000001 cm** epsilon handles geometric touching/noise and lock comparisons, not real measurement tolerance.

Wall footprints are split at door openings. Door swings reserve conservative width-square bounds, not exact sweep shapes. Windows do not remove below-sill collision solids or create clearance rules. Harmony's visible wall panels are split vertically around doors/windows, including sill panels and headers; its full furniture footprints are checked against the concave outline, not just the bounding box or footprint corners. The current demo retains its rectangular X = 0-660, Z = 0-640 envelope and existing visual-window behavior. A traced flat has straight walls and no outline: its envelope is its bounding box, and the parts of that box outside every room and wall (the notch of an L-shaped flat) report furniture placed there as outside the flat. Height is compared directly with the shared ceiling. All relevant warnings are collected; geometry does not block edits.

Product dimensions remain finite positive plain decimals: width/depth <= 1000 cm, height <= 500 cm. Ceiling is 220-350 cm. Positions accept negative/outside-envelope values but are limited to +/-10000 cm to prevent extreme renderer overflow; this is an input bound, not wall spacing. Rotation accepts 0-360 with 360 normalised to 0. Distance-lock minimums are finite >= 0. Blank, malformed, nonfinite, units, commas and exponent text produce input errors; values are never silently clamped.

Each item mutation validates all its applicable locks. Position locks block centre changes but allow other edits unless distance locks reject them. Several distance locks may share an item or pair. Creation/editing must already satisfy the current layout, rather than moving furniture automatically. A violated edit restores the last accepted pose continuously during dragging, so it cannot rest in violation after release. A minimum-zero lock permits overlap; geometry warnings still remain.

## Current Demo Data

**All demo-flat dimensions are generated team demo assumptions, not Housing Authority-certified measurements.** A traced flat's dimensions come from the user's trace (see **Using your own flat**). The flat is 660 x 640 cm gross (42.24 square metres), with default ceiling 260 cm and uniform 10 cm walls. Five rooms total 38.21 square metres of assumed usable area: living/dining, kitchen, bathroom, master bedroom and second bedroom. There is no corridor.

The flat starts empty. Twenty suggested placements span all rooms (six wall-backed or seated items are turned 180 or 90 degrees so their models face into the room; each turned footprint is unchanged), and fourteen library presets include sofa, tables/chairs, beds, wardrobes, desks, counter, fridge, toilet and vanity. Even kitchen/bathroom boxes are editable; plumbing is not modelled. The empty default has no warnings or locks, and the full suggested set is also warning-free. The old entrance rectangle is replaced by the front-door swing zone and the sofa-table clear strip is removed.

All room/wall/opening/window/item dimensions and centres are recorded in [docs/FLAT_DEMO_DATA.md](docs/FLAT_DEMO_DATA.md), with data-sanity tests. New library items use a bounded 20 cm candidate grid plus room centre/edge candidates; if none is clear, nothing is added and a bilingual message identifies the room. Existing items are never moved by this process.

## Official Floor-Plan Reference

Preset label:

- English: **Harmony 1 Option 4**
- Traditional Chinese: **和諧一型方案四**

[Hong Kong Housing Authority standard-block typical floor plans](https://www.housingauthority.gov.hk/tc/global-elements/estate-locator/standard-block-typical-floor-plans/index.html)

[Harmony 1 official PDF](https://www.housingauthority.gov.hk/common/pdf/global-elements/estate-locator/standard-block-typical-floor-plans/02-Harmony1.pdf)

The selectable Harmony preset is an approximate, incomplete trace of page 4 of the official Harmony 1 plan; it is not a measured or certified reconstruction. The separate Current demo remains a simplified assumption inspired by Concord 1 Option 1, with no measurements extracted from its PDF. Housing Authority PDFs are typical full-floor plans with a metric scale bar but no dimension lines, so a flat can be measured approximately with **Read my floor plan**; individual flats and finishes may differ from the typical floor. No Housing Authority PDF is bundled or redistributed; the only derived picture in the repository is the isolated Harmony SVG reference under `public/plans/`. **Verify the dimensions of your own flat before making a purchase decision.**

## Testing

Run the required gates before committing:

```sh
npm run lint
npm run typecheck
npm run test:run
npm run build
```

Latest run (5 December 2026, Node 22.23.5, after `npm ci --legacy-peer-deps`): `npm run typecheck` passes, `npm run test:run` passes 463 of 463 tests in 38 files, and `npm run build` passes; `npm run lint` fails to load the ESLint config (see [Current Status](#current-status)).

The current suite has **463 tests in 38 files** (2026-10-03, after the Design assistant), covering the Design assistant (rule-based interpretation, conflicts and accumulation, heuristic generation on the demo flat, repeats, constraint-limited search, sessions with cancelled and late results, apply/undo/stale), and the floor-plan trace (drawing analysis on synthetic plans: pens, scale ticks, wall faces, openings, orientation; walls from rooms; build and validation; frames; the trace reducer; flat files; AI reply parsing, the `/api/floorplan` route with fal mocked and its client), flats as editor state (switching, voids, camera scaling, per-room-kind suggestions), furniture-model fitting/facing/mapping (including loading the committed model files), the AI-look routes with fal and fetch mocked (validation, 503 when disabled, per-IP and daily limits, status mapping, GLB streaming), the AI-look job client (polling, timeout, cancel), GLB parsing without external fetches, looks across delete/Reset/undo/replace/Remove, undo/redo granularity and limits, empty start and suggestion skip rules, plan zoom/pan/fit maths, 3D room-framing maths, rotated SAT at 0/30/45/90/135/360 degrees, contact/epsilon, penetration and clipping area, convex distance, walls/door openings/swings/envelope/height, locks and bounce-back, generic manual validation, library/baseline/change detection, flat sanity, transform consistency and bilingual templates. The latest type, unit and lint gates pass; builds pass at every pushed milestone.

Revision 2 uses cheap verification: typecheck/tests after meaningful changes, lint before commits, build only at milestone pushes, and roughly three-minute check limits. One bounded final browser smoke is recorded separately; any unperformed behavior stays under pending manual check in [docs/TEST_PLAN.md](docs/TEST_PLAN.md). Revision 1 browser evidence is not claimed for this editor. The Revision 3 and Revision 4 milestone 1-2 implementation sessions had no browser tools, so no browser smoke was run for them; their UI behaviour is listed under pending manual check. Revision 4 milestone 2 made one real fal.ai call through the dev server with `curl`. Milestone 3 (floor-plan tracing) was measured against the vector data of a real Housing Authority PDF, made real fal.ai plan-reading calls, and ran short headless-Edge smokes of the trace screen (see TEST_PLAN). Physical-phone touch/pinch, broader browsers, accessibility users and household studies still need team testing.

## Privacy, Data Flow, and Cost

**Measurements, layout and checks never leave the device.** They are browser state only. A floor-plan PDF or picture used for tracing stays on the device too, and tracing by hand sends nothing. **Only what the user explicitly chooses to send goes to fal.ai.** For AI plan reading, that is the cropped picture of the user's own flat, shown on the consent screen (at most 1536 px): it goes through FitIn's `/api/floorplan` route to fal.ai storage (one-hour expiry requested) and the vision model, and only the room reading comes back; the scale, wall positions and sizes are measured on the device. For an AI look, the resizes it on the device and sends it only after the user reads the consent text and taps Confirm. It passes through FitIn's `/api/model3d` route to fal.ai storage and TRELLIS, with a one-hour expiry requested, and the finished model comes back through the same route; no fal URL or key reaches the browser. **FitIn stores nothing**: no photo, plan, model, look, layout or account is kept by the app or its server, and reload resets everything (the session's model cache is browser memory only), apart from a flat file the user chooses to download. No analytics or tracking SDK is included. Fonts, models and textures are not fetched from third parties by the browser.

Initial page/assets are served by the local Next.js server. Opening an official-source link visits the Housing Authority website; browser networking and that site's policies then apply. Normal browser and GitHub/npm network activity during development is outside the application workflow. Next CLI telemetry was disabled in the implementation environment; other developers can opt out with `npm exec -- next telemetry disable`.

Revision 4 has **two optional paid runtime APIs, both through fal.ai**: TRELLIS for the AI 3D look, roughly US$0.02 per model at the time of writing, and the OpenRouter vision router for AI plan reading, charged by the model's tokens (a fraction of a US cent per reading with the default `google/gemini-2.5-flash` at the time of writing; at most two requests per reading). Check fal.ai pricing. The look is off unless `MODEL3D_ENABLED=true` and limited in memory to 5 accepted photos per IP per 10 minutes and 60 per server instance per day; plan reading is off unless `FLOORPLAN_ENABLED=true` and limited to 10 per IP per 10 minutes and 100 per server instance per day. Everything else uses no paid service. This is not a promise that every future version, infrastructure choice, or service will be free.

## Limitations and Error Statement

- The demo floor plan and furniture are simplified approximations. Actual flats may differ; user measurements can be wrong.
- A traced flat is as accurate as the plan, the scale calibration and the user's review. Housing Authority plans show a typical floor; individual flats, plaster and tiles differ (often 1-3 cm per face). Rooms and walls may run at any angle, but the drawing analysis reads horizontal and vertical lines only: angled edges are not snapped or measured from the drawing, and **Find doors and windows** looks along straight edges only. A flat drawn at an angle as a whole can still be straightened first. Where outer walls meet at an angle other than 90° their corner pieces overlap slightly. The AI's reading of rooms can be wrong or incomplete (in testing it mislabelled and missed rooms); edges that do not match a drawn wall are flagged, but room kinds and missing rooms must be checked by the user.
- Only rectangular footprints and wall rectangles are checked. Irregular shapes and compressible furniture are not modelled.
- Window sill/clearance, delivery routes, wall fixtures, skirting boards, pipes, plumbing and door lintel/vertical passage constraints are not modelled.
- Door swing squares are conservative demo constraints, not safety standards, building rules or exact sweep geometry.
- Only the displayed layout's implemented constraints are checked; no alternative layout or delivery route is solved.
- The 3D appearance is illustrative, not photorealistic. Furniture models and AI looks are stretched to the checked box, so proportions can be distorted; an AI look is an approximate reconstruction from one photo and may have the wrong shape, missing parts or the wrong facing (Turn 90° adjusts facing). It never affects a check. WebGL availability and device performance vary; textual checking does not depend on rendering success.
- No issues means only that no currently implemented constraint reports a warning for the displayed layout, not guaranteed fit. Temporary warnings are allowed unless an optional lock is violated.
- This is not professional, structural, accessibility, or building-code advice, design approval, delivery-route verification, or a guarantee of real-world fit.

## AI Coding-Assistant Use

GitHub Copilot assisted with implementation, tests, documentation, and browser-based verification. Revisions 3 and 4 were implemented with Claude Code (Anthropic). Coding assistance is not a runtime feature; the only runtime AI is the optional fal.ai TRELLIS look and the optional plan reading by a vision model through fal.ai. Team members must review the generated code, numerical assumptions, translations, source attribution, dependency constraints, and HacKU rules. Passing automated checks is not a substitute for human or household usability review.

## Next Judge / Fix Cycle

The team judges this running revision and lists desired fixes. Only a subsequent fixing prompt authorises further changes. Measured flat accuracy, physical-phone testing, accessibility review and a consent-based comparison with the current manual method are evidence tasks, not already completed claims. Scanning, AI layout analysis, AR, delivery analysis, angled walls and deployment remain unimplemented and require separate scope.