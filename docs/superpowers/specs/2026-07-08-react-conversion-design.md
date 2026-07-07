# React Conversion — Design Spec

**Date:** 2026-07-08
**Status:** Approved by user (pixel-perfect fidelity required)

## Goal

Convert the single-file portfolio site (`index.html`, 8,421 lines: ~3,000-line
`<style>` block, Tailwind CDN, ~3,600 lines of GSAP animation code) into a
Vite + React + TypeScript project. The rendered site must be **pixel-perfect
identical** to the current HTML version — same look, same animations, same
behavior. This is a relocation of code into components, not a redesign.

## Decisions

| Decision | Choice | Why |
|---|---|---|
| Framework | Vite + React (SPA) | Single-page animated site; no SSR conflicts with GSAP/window code |
| Language | TypeScript | Skill showcase, safety while refactoring 3,600 lines of animation code |
| Fidelity | Faithful port | Keep all IDs/classes so existing CSS + GSAP selectors work unchanged |
| Styling | Tailwind installed (build-time) + `global.css` | Replaces CDN JIT; custom CSS ported verbatim |
| Libraries | npm: `gsap`, `@gsap/react`, `lenis`, `tone`, `lucide-react` | Replaces CDN scripts, version-locked |

## Project structure

```
portfolio/
├── index.html                  # minimal Vite entry (fonts + root div)
├── package.json / vite.config.ts / tsconfig.json
├── public/                     # ~90 images + logos (restored later; paths ported now)
└── src/
    ├── main.tsx
    ├── App.tsx                 # section order + app-level orchestration hook
    ├── styles/global.css       # the ~3,000-line custom CSS, ported as-is
    ├── lib/
    │   ├── lenis.ts            # smooth-scroll singleton
    │   ├── audio.ts            # Tone.js sound manager (sound toggle)
    │   └── assets.ts           # image list data (56-image montage array etc.)
    ├── hooks/
    │   └── useCursor.ts        # custom cursor core + trail
    └── components/
        ├── Preloader.tsx       # loader bar + "Intentionally Misaligned" intro
        ├── TopRibbon.tsx       # header HUD (name / quotes / scroll %)
        ├── MainNav.tsx         # floating brutalist nav + timeline track
        ├── CursorLayer.tsx     # cursor divs + hover labels
        └── sections/
            ├── Hero.tsx        # banner (title, quote graph, roles, badge)
            ├── About.tsx       # 3D diary spread
            ├── Experience.tsx
            ├── Vending.tsx     # "best work" vending machine
            ├── Gallery.tsx     # draggable visuals wall
            └── Contact.tsx
```

## Port rules

1. **Keep every existing ID and class name.** CSS and GSAP select by `#id`;
   preserving them makes the port mechanical and pixel-safe.
2. **HTML→JSX is mechanical:** `class`→`className`, inline `style`
   strings→objects, self-close void tags, escape JSX-reserved characters.
3. **GSAP code splits by section** into `useGSAP()` hooks in each component
   (scoped, auto-cleanup). Cross-section orchestration (world-viewport
   transforms, nav timeline sync, scroll %) lives in an App-level hook that
   runs **after** section hooks, mirroring original script order.
4. **Preloader scroll-lock / skip state** becomes a small `introDone` context.
5. **Images move to `public/`** — `./x.png` → `/x.png` (one mechanical pass).
   Missing image files do not block conversion; they drop in when restored.
6. **No visual or behavioral changes** of any kind. Any diff from the original
   site is a bug.

## Verification

- Convert section by section; visually compare against the original at
  matching viewports (side-by-side localhost).
- `npm run build` must pass clean (TypeScript strict).
- Final: push converted project to GitHub `main`
  (github.com/MasterOogway0220/portfolio), replacing the flat single-file
  layout at repo root.

## Out of scope

- Restoring the missing ~90 image files (separate task, pending user)
- New features, routing, CMS, SEO work, animation changes
