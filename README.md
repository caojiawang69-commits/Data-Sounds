# Data Sounds.

**设计人 / Designed by: Jiawang Cao**

An interactive scrollytelling piece exploring daily routines, physiological signals, and the quiet space we leave for ourselves.

## Structure (ACT 00 – ACT 05)
- **ACT 00 — The Choice**: Interactive 3D WebGL watch & daily prompt (`16:30`).
- **ACT 01 — The Routine**: Horizontal parallax documentary reel & optical circadian heart-rate ribbon (`07:10` → `01:05`).
- **ACT 02 — The Signals**: 200 persistent Canvas 2D hearts with Pudding-inspired camera zoom choreography (`Cluster` → `Sleep` → `Fatigue`).
- **ACT 03 — The Cost**: Persistent entity coordinate handoff into 50 cubicles & documentary photography sequence.
- **ACT 04 — Listen Again**: Blur-revealed reflection & second choice with guided 6-second breathing rhythm.
- **ACT 05 — Make Space for Yourself**: 3×3 life mosaic convergence, photography & technical references.

## References & Inspiration
- **The Pudding** — *A Love Story*, *This is a Teenager*
- **Codrops** — *Sticky Sections*, *ScrollBlurTypography*, *On-Scroll Layout Formations*
- **Tracksmith** — *Five Years Running*
- **Hello Monday** — *In My World*
- **Nexwell**, **Frequency Breathwork**, **Shorthand**, **MERSI**, **Trionn**, **Dondre Green**

## Engineering Highlights
- **Single Source of Truth Scroll Engine**: Unified inertial wheel & mobile touch-momentum scheduler across all acts with zero double-smoothing lag and 100% bidirectional reversibility.
- **Zero-Copy Shared Assets**: Single decoded glTF 2.0 3D watch mesh & shared font buffers across chapters, with automatic off-screen WebGL/Canvas hibernation.
- **Desktop & Mobile Responsive**: Full support for desktop widescreen and mobile portrait viewports.

## Quick Deploy (Zero Build Required)
Upload this folder (`index.html`) directly to **GitHub Pages**, **Cloudflare Pages**, **Vercel**, or **Netlify** for an instant HTTPS live demo link.
