# React Conversion Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Convert the single-file portfolio (`index.html`, 8,421 lines) into a Vite + React + TypeScript project that renders pixel-perfect identical to the original.

**Architecture:** JSX is split into components that keep every original ID and class name; the original CSS is ported verbatim into one global stylesheet; the original animation script is relocated into per-component `useGSAP`/`useEffect` hooks plus shared `lib/` singletons. The original file is preserved at `reference/original.html` and served side-by-side for visual comparison during every task.

**Tech Stack:** Vite 5, React 18, TypeScript (strict), Tailwind CSS 3.4 (build-time), GSAP 3.12.2 (+ScrollTrigger, +Draggable), @studio-freight/lenis 1.0.34, Tone 14.8.49, lucide 0.435.0.

## Global Constraints

- **Pixel-perfect:** any visual or behavioral diff from `reference/original.html` is a bug (spec rule 6).
- **Pin exact library versions** matching the original CDN scripts: `gsap@3.12.2`, `@studio-freight/lenis@1.0.34`, `tone@14.8.49`, `lucide@0.435.0`. Tailwind must be **v3.4.x** (the `cdn.tailwindcss.com` script is the v3 JIT engine; v4 has different preflight/defaults and would break pixel-fidelity).
- **Never rename an ID or class.** All CSS and GSAP code selects by `#id`/`.class`.
- **Test cycle for every task** (this is a visual port; unit tests cannot assert pixel output): `npx tsc --noEmit` passes → `npm run build` passes → visual compare against `http://localhost:8001` (original) at 1470×832 and 390×844 viewports.
- **Source line references** are to `reference/original.html` (identical to the committed `index.html` at commit `18429af`).
- Image paths change `./name.ext` → `/name.ext` (files will live in `public/`; the ~90 image files are currently missing and will be dropped in later — broken image requests are expected and NOT a task failure).
- Commit after every task with the trailer: `Co-Authored-By: Claude Opus 4.8 (1M context) <noreply@anthropic.com>`

## JSX Conversion Rules (used by every JSX task)

Apply these when porting an HTML range to a component's return value:

1. `class=` → `className=`
2. Inline `style="a: b; c: d"` → `style={{ a: 'b', c: 'd' }}` with camelCased properties. CSS custom properties keep their exact name in quotes: `style={{ '--spot-x': '50%' } as React.CSSProperties}`.
3. SVG attributes camelCase: `stroke-width`→`strokeWidth`, `stroke-linecap`→`strokeLinecap`, `stroke-linejoin`→`strokeLinejoin`, `stroke-dasharray`→`strokeDasharray`, `path-length`/`pathLength` stays `pathLength`, `xmlns` stays.
4. `<!-- comment -->` → `{/* comment */}`
5. Void elements self-close: `<img />`, `<br />`, `<line ... />`
6. Boolean attrs: `muted loop playsinline autoplay` → `muted loop playsInline autoPlay`; `crossorigin` → `crossOrigin=""`.
7. Escape literal `{` `}` `>` in text nodes if TSX complains: wrap in `{'{'}` etc.
8. `tabindex`→`tabIndex`, `for`→`htmlFor`, `aria-*` and `data-*` stay as-is.
9. Do NOT reformat, reorder, or "clean up" markup. Whitespace between inline elements matters for rendering — keep the original line structure inside JSX.

## Script Porting Rules (used by every hook task)

1. Copy the referenced line range **verbatim** into the hook body; do not refactor logic.
2. The original script runs once after DOM parse. In React, each region runs inside `useGSAP(() => { ... }, [])` (from `@gsap/react`) inside its owning component — DOM is committed before effects, so `document.getElementById(...)` works unchanged.
3. Regions that use Draggable/ScrollTrigger rely on plugins registered once in `src/lib/gsap.ts` (Task 3) — never re-register locally.
4. TypeScript errors about implicit `any` are fixed by annotating (`: HTMLElement | null`, `: number`, etc.) or, where signatures are gnarly, `// @ts-expect-error` is FORBIDDEN — use explicit `as` casts. Do not change runtime behavior to satisfy types.
5. **Cross-region variables:** if `tsc` reports "Cannot find name 'X'" in a hook, variable `X` is defined in another region. Move its declaration to `src/lib/shared.ts` (Task 3), export it, and import it in both hooks. `tsc --noEmit` passing means all cross-references are resolved — this is the correctness check for the split.
6. `addEventListener` on `window`/`document` inside `useGSAP` must return a cleanup only if the component can unmount — here nothing unmounts (single static page), so faithful no-cleanup is acceptable and matches original behavior.

## Source Map of `reference/original.html`

| Lines | Content | Destination |
|---|---|---|
| 1–37 | head: meta, title, CDN scripts, font links | `index.html` (fonts/meta) + npm deps |
| 38–3282 | the single `<style>` block | `src/styles/global.css` |
| 3284 | `<body class="...">` | `index.html` body tag |
| 3285–3293 | body-top noise/grain overlays | `App.tsx` |
| 3294–3330 | preloader bg + content | `Preloader.tsx` |
| 3332–3339 | skip button | `Preloader.tsx` |
| 3342–3349 | cursor divs, hover labels, diary-focal-overlay | `CursorLayer.tsx` |
| 3351–3375 | floating nav | `MainNav.tsx` |
| 3377–3401 | top ribbon header | `TopRibbon.tsx` |
| 3404–3407 | `#world-viewport > #world-container > main` open | `App.tsx` |
| 3408–3521 | `<section id="hero">` | `sections/Hero.tsx` |
| 3524–3940 | `<section id="about">` (diary) | `sections/About.tsx` |
| 3943–4018 | `<section id="experience">` | `sections/Experience.tsx` |
| 4021–4275 | `<section id="vending">` | `sections/Vending.tsx` |
| 4278–4442 | `<section id="gallery">` incl. its own inline `<script>` at 4329–4441 | `sections/Gallery.tsx` (markup) + hook (script) + `lib/assets.ts` (image array) |
| 4445–4495 | `<section id="contact">` | `sections/Contact.tsx` |
| 4496–4507 | footer | `sections/Footer.tsx` |
| 4509–4511 | main/world close | `App.tsx` |
| 4513–4555 | dissect modal + stray 2nd `#preloader-bg` | `DissectModal.tsx` (see tag-balancing note in Task 8) |
| 4557–8419 | main script | hooks, split below |

Main script regions (absolute line numbers):

| Lines | Region banner | Destination |
|---|---|---|
| 4558–4599 | setup, `lucide.createIcons()` | `App.tsx` app hook |
| 4600–4720 | AUDIO DESIGN (TONE.JS) | `src/lib/audio.ts` |
| 4721–4746 | LENIS SCROLL SETUP | `src/lib/lenis.ts` |
| 4747–5007 | PRELOADER & HERO REVEAL | `useIntroSequence.ts` (App-level) |
| 5008–5019 | BUILD TIMELINE TRACK TICKS | `MainNav.tsx` hook |
| 5020–5131 | NAVIGATION STATE TRACKER | `MainNav.tsx` hook |
| 5132–5270 | SYSTEM TRANSIT WARP | `MainNav.tsx` hook |
| 5271–5400 | CURSOR LOGIC | `CursorLayer.tsx` hook |
| 5401–5569 | HERO PARALLAX + LABELS + 3D TILT | `sections/Hero.tsx` hook |
| 5570–6292 | ABOUT: diary cinematic | `sections/About.tsx` hook |
| 6293–6328 | STICKERS DRAGGABILITY | `sections/About.tsx` hook |
| 6329–6731 | TERMINAL TYPEWRITER, DECRYPTION, STACK TRACE, STACK CURSOR, CLICK-OUTSIDE | `sections/Experience.tsx` hook |
| 6732–8295 | VENDING & 3D COVERFLOW + CAREER TRANSIT + METRO WELCOME + HERO LABELS ENHANCEMENT | `sections/Vending.tsx` hook (keep whole block together — it shares locals) |
| 8296–8362 | TOP RIBBON HUD + QUOTES ROTATOR | `TopRibbon.tsx` hook |
| 8363–8375 | DEFERRED SCROLLTRIGGERS | `useIntroSequence.ts` (end) |
| 8376–8391 | PROJECTS SECTION REVEAL | `sections/Experience.tsx` hook |
| 8392–8406 | CONTACT ANIMATION | `sections/Contact.tsx` hook |
| 8407–8419 | SPREAD OBSERVER FOR DECKS | `sections/About.tsx` hook (end) |

**Effect execution order:** React fires child effects in tree order, parent (App) last. Original top-to-bottom order is preserved *within* each region; cross-region timing is safe because the intro sequence gates on the window `load` event and ScrollTriggers are position-based. The app hook ends with `ScrollTrigger.refresh()` to settle measurements — this is the only added line of behavior, required because fonts/layout settle after hooks run.

---

### Task 1: Scaffold the Vite project

**Files:**
- Create: `package.json`, `vite.config.ts`, `tsconfig.json`, `tailwind.config.js`, `postcss.config.js`, `src/main.tsx`, `src/App.tsx`, `src/vite-env.d.ts`, `public/.gitkeep`
- Move: `index.html` → `reference/original.html` (git mv), then create new Vite `index.html`
- Modify: `.gitignore`

**Interfaces:**
- Produces: running dev server on :5173; `reference/original.html` served on :8001 for comparison; `App` component (empty shell) that later tasks fill.

- [ ] **Step 1: Preserve the original and scaffold**

```bash
mkdir -p reference && git mv index.html reference/original.html
npm create vite@latest . -- --template react-ts   # answer "Ignore files and continue" if prompted
npm install
npm install gsap@3.12.2 @gsap/react @studio-freight/lenis@1.0.34 tone@14.8.49 lucide@0.435.0
npm install -D tailwindcss@3.4 postcss autoprefixer
npx tailwindcss init -p
printf "node_modules/\ndist/\n" >> .gitignore
```

- [ ] **Step 2: Replace generated boilerplate**

Delete `src/App.css`, `src/index.css`, `src/assets/` from the template. Write `src/App.tsx`:

```tsx
export default function App() {
  return <div id="app-root-placeholder" />
}
```

Write `src/main.tsx`:

```tsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App'
import './styles/global.css'

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
)
```

Create empty `src/styles/global.css` (filled in Task 2).

**StrictMode note:** StrictMode double-fires effects in dev. `useGSAP` handles cleanup via context revert, but this port intentionally keeps non-idempotent original code. **Remove `<React.StrictMode>`** wrappers — render `<App />` directly. Document this choice in the code with: `// StrictMode intentionally omitted: ported animation script is single-run by design`.

- [ ] **Step 3: Configure Tailwind**

`tailwind.config.js`:

```js
/** @type {import('tailwindcss').Config} */
export default {
  content: ['./index.html', './src/**/*.{ts,tsx}'],
  theme: { extend: {} },
  plugins: [],
}
```

- [ ] **Step 4: Vite entry `index.html`** — port head lines 1–15 and 33–36 (meta, title `Adi`, font links) and the body tag classes from line 3284. Omit ALL CDN `<script>` tags (now npm deps):

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Adi</title>
    <meta name="description" content="Aditya Nair — Creative Director & Growth Marketer based in Mumbai. Building brands, campaigns, and cultural moments through structured storytelling." />
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link href="https://fonts.googleapis.com/css2?family=Gloria+Hallelujah&family=Schoolbell&family=Teko:wght@400..700&family=DM+Mono:wght@400;500;700&family=Dr+Sugiyama&family=Inter:wght@400;600;800;900&family=Bebas+Neue&family=DM+Sans:ital,wght@0,300;0,400;0,500;0,600;1,400&family=Lilita+One&display=swap" rel="stylesheet" />
    <link href="https://fonts.cdnfonts.com/css/open-sauce-one" rel="stylesheet" />
  </head>
  <body class="overflow-x-hidden selection:bg-[var(--blue)] selection:text-[var(--beige)]">
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

Compare against original lines 1–37 and copy any additional `<meta>` tags found there verbatim.

- [ ] **Step 5: Verify both servers run**

```bash
(cd reference && python3 -m http.server 8001 &)   # original for comparison
npm run dev &
```

Expected: `http://localhost:5173` shows a blank page with title "Adi"; `http://localhost:8001/original.html` shows the original site.

- [ ] **Step 6: Commit**

```bash
git add -A && git commit -m "chore: scaffold Vite + React + TS project, preserve original as reference"
```

---

### Task 2: Port the global stylesheet

**Files:**
- Modify: `src/styles/global.css`

**Interfaces:**
- Produces: every original selector available globally; Tailwind utilities compiled from JSX classes.

- [ ] **Step 1: Write the stylesheet.** Top of file:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

Then append the **entire contents** of `reference/original.html` lines 39–3281 (everything between `<style>` and `</style>`), unmodified.

- [ ] **Step 2: Verify it compiles**

```bash
npm run build
```

Expected: build succeeds. (Tailwind v3 parses the appended plain CSS untouched.)

- [ ] **Step 3: Commit**

```bash
git add src/styles/global.css && git commit -m "feat: port original 3,244-line stylesheet verbatim"
```

---

### Task 3: Shared libraries (gsap registration, audio, lenis, shared state)

**Files:**
- Create: `src/lib/gsap.ts`, `src/lib/audio.ts`, `src/lib/lenis.ts`, `src/lib/shared.ts`

**Interfaces:**
- Produces: `import { gsap, ScrollTrigger, Draggable } from '../lib/gsap'` (registered once); `src/lib/audio.ts` exporting every function/synth the script regions call (discovered from lines 4600–4720 — e.g. the sound-toggle handler and each `play*` helper defined there, exported under their original names); `lenis` instance from `lib/lenis.ts`; `shared.ts` starts empty and accumulates cross-region variables per Script Porting Rule 5.

- [ ] **Step 1: `src/lib/gsap.ts`**

```ts
import gsap from 'gsap'
import ScrollTrigger from 'gsap/ScrollTrigger'
import Draggable from 'gsap/Draggable'
import { useGSAP } from '@gsap/react'

gsap.registerPlugin(ScrollTrigger, Draggable, useGSAP)

export { gsap, ScrollTrigger, Draggable, useGSAP }
```

- [ ] **Step 2: `src/lib/audio.ts`** — port lines 4600–4720 verbatim. Add `import * as Tone from 'tone'` at top. Every `const`/`function` that other regions reference gets `export` prepended (run `npx tsc --noEmit` later to discover which — start by exporting all top-level declarations in the region; the original code treats them as globals).

- [ ] **Step 3: `src/lib/lenis.ts`** — port lines 4721–4746 verbatim with `import Lenis from '@studio-freight/lenis'`; export the created instance under its original variable name.

- [ ] **Step 4: `src/lib/shared.ts`** — create with only a comment header:

```ts
// Cross-region variables from the original monolithic script land here
// (Script Porting Rule 5). Each is exported under its original name.
```

- [ ] **Step 5: Verify + commit**

```bash
npx tsc --noEmit && npm run build
git add src/lib && git commit -m "feat: port audio and lenis engines into shared lib modules"
```

---

### Task 4: Overlay components (JSX only)

**Files:**
- Create: `src/components/Preloader.tsx` (lines 3294–3339), `src/components/CursorLayer.tsx` (3342–3349), `src/components/MainNav.tsx` (3351–3375), `src/components/TopRibbon.tsx` (3377–3401)
- Modify: `src/App.tsx`

**Interfaces:**
- Produces: components rendering exact original markup, no behavior yet. Each is a default-export niladic component.

- [ ] **Step 1:** Port each line range to its component using the JSX Conversion Rules. Each component returns a fragment wrapping its divs.

- [ ] **Step 2:** Render them in `App.tsx` in original document order:

```tsx
import Preloader from './components/Preloader'
import CursorLayer from './components/CursorLayer'
import MainNav from './components/MainNav'
import TopRibbon from './components/TopRibbon'

export default function App() {
  return (
    <>
      <Preloader />
      <CursorLayer />
      <MainNav />
      <TopRibbon />
    </>
  )
}
```

Also port body-top overlay divs (lines 3285–3293) as direct children at the top of the fragment if present in the original (verify that range — copy whatever elements exist there verbatim).

- [ ] **Step 3: Verify.** `npx tsc --noEmit && npm run dev` — at :5173 you should see the blue preloader layer covering the viewport with the loader (0%) bottom-left and the "I Intentionally / make Misalignment / look Intentional." text, identical to :8001 on a hard refresh (before its animation starts). Compare frozen states side by side.

- [ ] **Step 4: Commit**

```bash
git add -A && git commit -m "feat: port preloader, cursor, nav, ribbon markup to components"
```

---

### Task 5: World shell + Hero + Contact + Footer (JSX only)

**Files:**
- Create: `src/components/sections/Hero.tsx` (3408–3521), `src/components/sections/Contact.tsx` (4445–4495), `src/components/sections/Footer.tsx` (4496–4507)
- Modify: `src/App.tsx`

**Interfaces:**
- Produces: `#world-viewport > #world-container > main` wrapper in App with section slots; Hero/Contact/Footer render original markup.

- [ ] **Step 1:** Port the three sections per JSX Conversion Rules.

- [ ] **Step 2:** Add the world shell to `App.tsx` after `<TopRibbon />`, matching original lines 3404–3407 / 4509–4511:

```tsx
<div id="world-viewport">
  <div id="world-container">
    <main className="pt-0">
      <Hero />
      {/* About, Experience, Vending, Gallery land in Tasks 6–8 */}
      <Contact />
      <Footer />
    </main>
  </div>
</div>
```

- [ ] **Step 3: Verify.** Dev server: hero section renders (dark navy, "adi" script title, quote block, roles, badge, scroll hint — all static and mostly opacity-0 until animations arrive; inspect DOM to confirm structure matches original via devtools). `npx tsc --noEmit` passes.

- [ ] **Step 4: Commit**

```bash
git add -A && git commit -m "feat: port world shell, hero, contact, footer markup"
```

---

### Task 6: About section (JSX only)

**Files:**
- Create: `src/components/sections/About.tsx` (3524–3940)
- Modify: `src/App.tsx` (insert `<About />` after `<Hero />`)

**Interfaces:**
- Produces: the full 3D diary markup under original IDs.

- [ ] **Step 1:** Port lines 3524–3940 per JSX Conversion Rules. This is the largest markup block (~416 lines, heavy inline styles and data-URI backgrounds — port data-URIs untouched; they contain `%22` escapes that are JSX-safe inside quoted strings).

- [ ] **Step 2: Verify.** `npx tsc --noEmit && npm run build` pass; DOM inspection shows `#about-sticky-wrap`, notebook pages, `#about-scroll-spacer` (1500vh) present; page scrolls past a tall empty region (animations come later).

- [ ] **Step 3: Commit**

```bash
git add -A && git commit -m "feat: port about/diary section markup"
```

---

### Task 7: Experience + Vending sections (JSX only)

**Files:**
- Create: `src/components/sections/Experience.tsx` (3943–4018), `src/components/sections/Vending.tsx` (4021–4275)
- Modify: `src/App.tsx` (insert after `<About />`)

- [ ] **Step 1:** Port both ranges per JSX Conversion Rules.

- [ ] **Step 2: Verify.** `npx tsc --noEmit && npm run build`; blue experience section and beige vending section render statically, matching :8001's pre-animation state.

- [ ] **Step 3: Commit**

```bash
git add -A && git commit -m "feat: port experience and vending section markup"
```

---

### Task 8: Gallery + DissectModal (JSX + gallery data)

**Files:**
- Create: `src/components/sections/Gallery.tsx` (4278–4328 + 4442), `src/lib/assets.ts`, `src/components/DissectModal.tsx` (4513–4555)
- Modify: `src/App.tsx`

**Interfaces:**
- Produces: `insomniacImages: string[]` exported from `lib/assets.ts` (the 56-filename array from line ~4371, paths rewritten `/name.ext`); gallery markup; modal markup.

- [ ] **Step 1:** Port gallery markup (4278–4328, closing at 4442) — the inline `<script>` (4329–4441) does NOT go into JSX. Move its image-array literal into `src/lib/assets.ts`; the rest of that script becomes the Gallery hook body in Task 12 (store it now inside `useGSAP` in `Gallery.tsx`, importing `insomniacImages`).

- [ ] **Step 2: DissectModal tag-balancing.** The original leaves `#modal-inner-content`, `#dissect-card-container`, and `#dissect-modal` **unclosed** — the browser auto-closes them at `</body>`, which puts the stray second `#preloader-bg` (line 4553) *inside* `#modal-inner-content`. Replicate that parsed DOM in JSX: nest the second preloader div inside `#modal-inner-content` and close all three containers explicitly. GSAP tweens use `querySelectorAll`, so both `#preloader-bg` elements receive the fade — removing the duplicate would change render, keep it.

- [ ] **Step 3:** Render `<Gallery />` after `<Vending />` inside main; `<DissectModal />` after the world-viewport div (original position: after line 4511).

- [ ] **Step 4: Verify.** `npx tsc --noEmit && npm run build`; full page DOM now mirrors the original end to end (diff `document.querySelectorAll('[id]')` lists between :5173 and :8001 in devtools — must be identical).

- [ ] **Step 5: Commit**

```bash
git add -A && git commit -m "feat: port gallery and dissect modal markup, extract image data"
```

---

### Task 9: Intro sequence hook (preloader, hero reveal, deferred triggers)

**Files:**
- Create: `src/hooks/useIntroSequence.ts` (lines 4558–4599 setup + 4747–5007 + 8363–8375)
- Modify: `src/App.tsx`

**Interfaces:**
- Consumes: `lib/gsap`, `lib/audio`, `lib/lenis`, `lib/shared`
- Produces: `useIntroSequence(): void` — called once in App; runs `lucide.createIcons()` (import `{ createIcons, icons }` from `lucide`, call `createIcons({ icons })`), the preloader timeline, hero reveal, deferred ScrollTriggers, then `ScrollTrigger.refresh()`.

- [ ] **Step 1:** Port the three ranges in original order into one `useGSAP(() => {...}, [])` inside the hook. Resolve cross-region names per Script Porting Rule 5 (expect the reveal timeline and nav/ribbon fade-ins to reference elements only — but function refs like sound helpers come from `lib/audio`).

- [ ] **Step 2:** Call the hook at the top of `App`.

- [ ] **Step 3: Verify against original:** hard-refresh :5173 — loader counts 00%→100%, bar fills, "Intentionally Misaligned" plays, skip button appears, preloader lifts, hero "adi" reveals with labels fading in, ribbon and nav appear. Behavior and timing must match :8001 side by side. `npx tsc --noEmit` passes.

- [ ] **Step 4: Commit**

```bash
git add -A && git commit -m "feat: port preloader and hero reveal sequence"
```

---

### Task 10: MainNav + TopRibbon + Cursor hooks

**Files:**
- Modify: `src/components/MainNav.tsx` (add hook: lines 5008–5270), `src/components/TopRibbon.tsx` (add hook: 8296–8362), `src/components/CursorLayer.tsx` (add hook: 5271–5400)

**Interfaces:**
- Consumes: `lib/gsap`, `lib/audio`, `lib/lenis`, `lib/shared`

- [ ] **Step 1:** Port each range into `useGSAP(() => {...}, [])` in its component. The transit-warp code (5132–5270) references sections and lenis — resolve imports per Rule 5.

- [ ] **Step 2: Verify:** nav ticks render, active section highlights while scrolling, nav clicks warp with the timeline flash, custom cursor dot + trail follows mouse, hover states change labels, ribbon quotes rotate, scroll % climbs. All identical to :8001.

- [ ] **Step 3: Commit**

```bash
git add -A && git commit -m "feat: port nav, ribbon, and cursor behavior"
```

---

### Task 11: Hero + About animation hooks

**Files:**
- Modify: `src/components/sections/Hero.tsx` (hook: 5401–5569), `src/components/sections/About.tsx` (hook: 5570–6328 + 8407–8419)

- [ ] **Step 1:** Port ranges into per-component `useGSAP` hooks (About gets one hook containing diary phases 5570–6292, stickers 6293–6328, then spread observer 8407–8419 at the end).

- [ ] **Step 2: Verify:** hero mouse parallax + label tilt work; scrolling through About plays the full diary: book opens, pages turn through 4 spreads, blueprint line traces, spotlight follows, epilogue quote fades, stickers drag. Compare the full scroll-through against :8001 — every phase boundary at the same scroll depth.

- [ ] **Step 3: Commit**

```bash
git add -A && git commit -m "feat: port hero parallax and diary scroll choreography"
```

---

### Task 12: Experience + Vending + Gallery + Contact hooks

**Files:**
- Modify: `src/components/sections/Experience.tsx` (hook: 6329–6731 + 8376–8391), `src/components/sections/Vending.tsx` (hook: 6732–8295), `src/components/sections/Gallery.tsx` (hook: gallery inline script 4330–4440 minus the array moved to `lib/assets.ts`), `src/components/sections/Contact.tsx` (hook: 8392–8406)

- [ ] **Step 1:** Port each range. Vending's 1,560-line block stays whole (shared locals: coverflow state, transit system, metro welcome, hero-labels enhancement). It injects HTML strings via template literals — keep verbatim; rewrite any `./image` paths inside those template literals to `/image`.

- [ ] **Step 2: Verify:** terminal typewriter types, decryption scramble on hover, stack cards expand/collapse, vending machine coverflow drags and vends, career transit metro runs with announcements and dissect modal opens/closes, gallery wall drags with montage, contact section animates in. Full parity with :8001.

- [ ] **Step 3: Commit**

```bash
git add -A && git commit -m "feat: port experience, vending, gallery, contact behavior"
```

---

### Task 13: Final pixel pass, cleanup, README, push

**Files:**
- Create: `README.md`
- Modify: anything the pixel pass flags

- [ ] **Step 1: Full comparison pass** at 1470×832, 1920×1080, 844×390, 390×844 (the original's breakpoint overrides target these exactly): scroll both sites end-to-end, exercise every interaction listed in Tasks 9–12. Fix any diff (diff = bug).

- [ ] **Step 2: Production build check**

```bash
npx tsc --noEmit && npm run build && npm run preview
```

Expected: clean build; preview at :4173 behaves identically to dev.

- [ ] **Step 3: README** — short: project intro, `npm install && npm run dev`, note that image assets are pending restoration into `public/`, note `reference/original.html` is the fidelity baseline.

- [ ] **Step 4: Commit and push**

```bash
git add -A && git commit -m "docs: add README and finish pixel-parity pass"
git push
```

---

## Self-Review Notes

- **Spec coverage:** structure (Tasks 1, 4–8), CSS port (2), npm deps pinned (1), GSAP hooks per section (9–12), Tailwind build-time (1–2), images→public paths (rules + 8, 12), verification & push (13). Missing-images caveat carried through. ✓
- **Deviation from spec:** spec named `Vending.tsx`/vending + transit as separable; source mapping showed the 6732–8295 block shares locals, so it stays one hook in `Vending.tsx` (noted in source map). Spec's `hooks/useCursor.ts` became the hook inside `CursorLayer.tsx` — same boundary, fewer files (DRY). `lib/gsap.ts` added for single plugin registration.
- **Type consistency:** shared names flow through `lib/shared.ts` with original identifiers; `tsc --noEmit` is the enforcement gate in every task. ✓
- **No placeholders:** every step names exact line ranges, files, commands, and expected outcomes; discovery steps (cross-region variables) have a deterministic procedure with a compiler-verified end state. ✓
