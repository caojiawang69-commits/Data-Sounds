# Data Sounds — Mobile Milestone 1 (m.html)

Status: built and tested in the sandbox. Nothing has been pushed or published.

## Files
- `m.html`: the mobile page. It is one document with no iframes. It is **generated** from `v7.html`, so edit the chapters there and rebuild.
- Build: `python3 /workspace/projects/bca56932-9ed1-465c-b1c9-fa562ccb6351/work/m1/build_m.py [source.html]`. The default source is `v7.html`.
  Runtime source: `.../work/m1/runtime.js`, which the build inlines.
- `index.mobile-redirect.html`: a copy of `index.html` with **one added `<script>`** right after `<meta charset>`. Touch devices (the same guard as `IS_TOUCH`) are sent to `m.html` with the query string and hash kept. Add `?desktop=1` to opt out. `index.html` itself is unchanged.

## What was merged
- All 6 chapters live in one document. Each chapter's DOM and CSS are mounted in its own **shadow root**, so CSS is scoped: `html`/`body`/`:root` are rewritten to `.ds-html`/`.ds-body`.
  Each chapter's JS runs inside one function scope. In that scope, `window`, `document`, `parent`, timers, rAF, observers and `devicePixelRatio` are per-chapter shims, so globals never collide.
  The parent→chapter API is unchanged (`__dsAct00MobileScrub`, `__dsAct01Progress`, `__dsHeartFrame2/3`, `__dsAct04Frame/SetPlayhead`, `__dsAct05Frame`, pause/resume messages). It is now called directly, with no postMessage across frames.
- Page structure follows the Pudding approach. There are 5 normal sections (`00`, `01`, `H` = ACT02+ACT03, `04`, `05`), each with a sticky 100lvh stage. Scroll progress is plain arithmetic on cached section offsets, with no per-frame layout reads.
  The 01→02 and 03→04 joins are now a CSS pull-up: the next section has `margin-top:-100lvh` and a higher z-index. This replaces the iframe `translate3d` simulation.
- **Release (item 3):** a chapter mounts when it is within 1 screen of the viewport and is fully released when it is more than 2 screens away (the gap prevents flip-flopping). Release means: rAF, timers, listeners and observers are cancelled; WebGL gets `loseContext()`; canvases are set to 1×1; the shadow host is removed. At most one chapter mounts per frame. Deferred photos get their real `src` when their chapter mounts.
- DPR is capped at **1.5** for every chapter through the shimmed `devicePixelRatio`.
- **ACT00/ACT04 watch:** still WebGL, but only alive near its own section.
- **ACT01 reel:** the live label used to read `offsetWidth` per frame. It now uses `translate3d(calc(p·trackW px − p·100%))`, so it is transform-only with no layout read. Cards and sky were already transform/opacity.
- **M7** (from v7): on touch, ACT00 "Skip it" plays the rewind by scrolling linearly through RUN00 over 2200 ms, then smooth-scrolls into ACT01. A new touch cancels it. Verified: scrollY 207→804 linear, then →1772 (the ACT01 top).
- **M8** (from v7): ACT01 node text and tick colours come from `getPalette(round(p*48)/48)` on mobile. This arrives automatically because the build reads v7's chapter source.

## Hearts (ACT02 + ACT03): now step-triggered
- **One shared sticky 2D canvas** (`#mHearts`, DPR ≤ 1.5) draws the hearts for both chapters. The old `#a2-canvas` and ACT03 `#field` get a no-op 2D context and are hidden. ACT02/03 keep driving their own DOM (rail text, ruler, stories, palette, focus heart, captions, photos), which is still scrubbed by scroll as before.
- Sprites are pre-rendered once at device-pixel size:
  - ACT02 heart: 3 fatigue colours × 5 baked tilts.
  - ACT03 heart: settled yellow-theme colour × 3 tilts.
  - Every draw is an axis-aligned `drawImage` at integer coordinates, with no `setTransform` per heart.
- **Steps (IntersectionObserver markers in the hearts section, center line):**
  0. ACT02 cluster
  1. sleep bands (at 30% of ACT02)
  2. fatigue bands (72%)
  3. ACT03 grid with cubicle outlines (12% into the 02→03 join)
  4. highlight: others dim to .26 (ACT03 u≈1.25)
  5. isolate: hearts fade out (u≈1.75)
- Entering a step tweens every heart from where it is to the new target. Each tween takes 1.15 s with a per-heart stagger and the original's curved swoop path, and ACT02 colours crossfade into ACT03 colours. Reduced motion jumps straight to the targets.
- **The rAF loop stops** when all tweens have settled and no touch is active. It ran no frames at rest in the walk test (`heartsRunning:false` at every checkpoint).
- The father heart is hidden on the canvas once ACT03's playhead is >1.001, the point where its DOM focus heart takes over.

## Lower quality on mobile / not yet ported
- No idle sway, breathing or noise on the hearts once settled (this is the cost of stopping rAF). The ACT02 2× camera zoom during cluster→sleep is dropped. ACT03 "person" hearts are no longer enlarged 1.05/1.12 in scene 1.
- **ACT03 leader lines** (callout → heart) are not drawn: they were on the stubbed canvas. The callout labels still appear.
- ACT02 heart tooltip on tap is gone (the canvas is hidden).
- The 04→05 change is now a pull-up over the finished dawn veil; the old crossfade at p45>.78 is gone. The dawn veil itself is kept (solid colour wash, as before on mobile).
- Mount cost: ACT02+03+hearts init happens over 2–3 frames when approaching the hearts section. This may hitch once on a phone; it is not measured on device.
- **Unverified:** the ACT04 watch was not visible in the sandbox screenshots at 30% and 80% of ACT04 (SwiftShader). The copy rendered. This needs an iPhone check against v7.
- Pause control and keyboard/wheel forwarding inside chapters are inert on mobile, as they were.

## Checks run (sandbox)
- Playwright Chromium with `--use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader`, 390×844, DSF 3, isMobile, hasTouch, local http server.
- One finger-like walk top→bottom→top:
  - **0 page errors.** The only console errors are 407s for Google/jsDelivr font CSS, caused by the sandbox proxy.
  - Runtime `errors: []`.
  - 16 chapter screenshots, none blank: `.../work/m1/shots/*.png`, contact sheets `sheet1.png` and `sheet2.png`.
- Not done (minimal testing was requested): an FPS measurement, an iPhone check, or a desktop check (desktop is untouched).

## MIT notice
The hearts engine reuses mechanisms, not code verbatim, from The Pudding's "leftovers" (pudding.cool/2024/03/teenagers): one sticky 2D canvas with sprite blits, IntersectionObserver steps that set targets, and a single loop easing toward targets with a reduced-motion snap. No Pudding art or data is used.

> MIT License — Copyright (c) 2022 The Pudding. Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions: The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software. THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND.
