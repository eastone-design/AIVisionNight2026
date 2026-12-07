# Handoff: AI Vision Night 2026 — Opening Title Motion

## Overview

A single-screen, full-bleed opening title sequence for an event (SNET GROUP × Dell Technologies, 2026.12.09). It runs on the venue's main LED wall before the programme starts: the artwork fades up out of black, the two logos and the event title reveal in sequence, a particle field and bokeh drift continuously, and the star on the tree breathes light. It then holds that state indefinitely for the rest of the evening.

It is also presenter-driven: a laser remote (PageDown / PageUp / F5 / Esc / B) steps through the entrance beats and blanks the screen, mirroring PowerPoint's slide-show key map.

**Target runtime: a fixed 1920×1080 stage, letterboxed and scaled to any display.**

## About the Design Files

The files in this bundle are **design references created in HTML** — a working prototype showing intended look, timing and behaviour. They are **not production code to copy directly**.

The task is to **recreate this design in the target codebase's existing environment** (React, Vue, Svelte, SwiftUI, native, or a dedicated video/compositing pipeline — see *Implementation notes* below for why this last option may be the right one), using its established patterns and libraries. If no environment exists yet, choose the most appropriate one for the project and implement the design there.

Everything in the prototype is deterministic: every visual state is a pure function of a single time value `t` (seconds). That property is the core of the design and should be preserved in the reimplementation — it is what makes remote-driven stepping, scrubbing, and QA screenshots possible.

## Fidelity

**High-fidelity (hifi).** Colors, typography, positions and timings are measured from the client's PowerPoint deck and reproduced exactly. Recreate the UI pixel-perfectly using the codebase's existing libraries and patterns.

Two exceptions, called out so they aren't mistaken for drift:
- The **base artwork** (`base.jpg`) is a rendered image from the client's deck. It contains the tree, the star, the bokeh, and the background. Do not try to rebuild it in code — it is supplied as an asset.
- The **dust particles, bokeh motion, star glow and tree hotspots** are procedurally driven over that artwork. Those *are* meant to be reimplemented in code.

## Canvas and Stage

| Property | Value |
|---|---|
| Design size | 1920 × 1080 px (16:9) |
| Stage scaling | `scale = min(vw/1920, vh/1080)`, centered, `transform-origin: 0 0` |
| Letterbox fill | `#000` on `html, body, #fit` |
| Overflow | hidden on the stage and all layers |

The stage transform used:

```
translate((-1920*s)/2 px, (-1080*s)/2 px) scale(s)
```

applied to a stage element whose CSS is `position:absolute; left:50%; top:50%; transform-origin:0 0`.

Recalculate on `resize`. There is no other responsive behaviour — this is a fixed-format screen, not a web page.

## Layers (z-order, bottom to top)

1. `#bg` — `base.jpg`, full-bleed, `object-fit` implicit (it is exactly 1920×1080). `opacity` 0 → 1 over `t=0.55→2.95`, `scale` 1.06 → 1.00.
2. `#bokeh` — 10 absolutely-positioned PNG discs. Container has `mix-blend-mode:screen; opacity:.52`. Each image carries `filter:saturate(.62) brightness(.86)`.
3. `#orbs` — 14 small radial-gradient hotspots sitting on the tree's already-glowing mesh. Container `mix-blend-mode:screen`.
4. `#dust` — `<canvas width="1920" height="1080">`, `mix-blend-mode:screen`.
5. `#star` — zero-size anchor at `left:1514px; top:287px` holding the glow stack (see *Star*).
6. Logo masks — `#snet-mask` at `left:79.6px; top:67.7px`, `#dell-mask` at `left:1570.2px; top:67.7px`.
7. Title / subtitle / detail-row masks.
8. `#hint` — key legend, `opacity:0` by default, flashes on motion.

Above the stage (viewport-fixed, not scaled): `#curtain` (blackout) and `#osd` (step counter).

## Screens / Views

There is **one screen**, with 8 stepping states (see *Interactions*).

### The title screen

**Purpose** — announce the event and hold attention. No interaction required from the audience.

**Layout** — everything is absolutely positioned on the 1920×1080 stage. Text sits in the left third; the tree artwork occupies the right half.

#### Logos

| Element | Position | Size | Asset |
|---|---|---|---|
| SNET GROUP | 79.6, 67.7 | 370.8 × 79.1 | `logo-snet.png` |
| Dell Technologies | 1570.2, 67.7 | 270.2 × 78.5 | `logo-dell.png` |

Each sits inside an overflow-hidden mask of the same size (mask 371 × 79 and 271 × 79). The image translates up from `130%` to `0` and fades in.

#### Title

- Content: `AI VISION` then `NIGHT 2026` on a new line, two separate masks
- Type: Pretendard Bold, `140px`, `letter-spacing:-3px`, `#fff`
- Baseline positions (from the deck's XML): line 1 baseline y = 440.0, line 2 baseline y = 574.0
- Left edge x = 182.9
- Line box height = `round(140 × 1.45)` = 203px; baseline offset inside the box is derived from Pretendard metrics (see *Typography metrics*)
- Reveal: translates `108%` up, `outQuart`, `1.55s` each, staggered 0.30s

#### Subtitle

- Content: `Dell Technologies` in `#0087CC` followed by `와 함께하는 AI 혁신의 미래` in `#fff`
- Type: Pretendard Regular, `48px`, `letter-spacing:-1px`
- Baseline y = 661.0, x = 182.9
- Reveal: translates `120%` up, `outCubic`, `1.25s`

#### Detail rows

Two label pills with values to their right.

| Row | Pill position | Pill size | Value baseline |
|---|---|---|---|
| 일시 | 182.9, 750 | 123.1 × 53 | y = 792.0, x = 328.7 |
| 장소 | 182.9, 813 | 123.1 × 53 | y = 855.0, x = 328.7 |

- Pill: `border:1.5px solid #0087CC; border-radius:26.5px; background:#000`, label centered, Pretendard Regular `36px`, `letter-spacing:-1px`, `#fff`
- Value type: Pretendard Regular `40px`, `letter-spacing:-1px`, `#fff`
- Content:
  - `2026년 12월 9일 (수), 14:30 - 19:15`
  - `JW 메리어트호텔 서울 (3층), Salon 1, 2, 3`
- **Typographic detail that must be preserved:** PowerPoint inserts a thin gap where Hangul meets Latin. The prototype inserts `U+2009` (thin space) at every Hangul↔Latin boundary that has no existing whitespace. Without it the values pull in ~6px narrower than the deck.
- Reveal: pills translate `150%` up, `outCubic`; pill and value start 0.09s apart.

## Interactions & Behavior

### The entrance timeline (autoplay)

A single clock `t` in seconds. All ranges are `[start, end]`.

| Element | Range | Motion |
|---|---|---|
| Background | 0.55 → 2.95 | opacity 0→1 (smoothstep), scale 1.06→1.00 |
| SNET logo | 2.95 → 4.25 | translateY 130%→0, `outExpo` |
| Dell logo | 3.70 → 5.00 | same |
| `AI VISION` | 5.30 → 6.85 | translateY 108%→0, `outQuart` |
| `NIGHT 2026` | 5.60 → 7.15 | same |
| Subtitle | 7.45 → 8.70 | translateY 120%→0, `outCubic` |
| 일시 pill / value | 9.10 → 10.00 / 9.19 → 10.11 | translateY 150%→0, `outCubic` |
| 장소 pill / value | 9.50 → 10.40 / 9.59 → 10.51 | same |
| Star bloom | 8.95 → 11.45 | smoothstep ramp-in |

Total entrance ≈ 11.45s (the "9-second reveal" in the source refers to the visible beat before the last row settles).

Opacity on text uses `clamp(e × 1.7, 0, 1)` so text is fully opaque at 59% of its travel — this reads as a faster fade than the movement and matches the deck.

After 11.45s the sequence holds. **All ambient motion continues indefinitely** — the background never freezes.

### Ambient motion

**Bokeh (10 discs).** Each has its own x/y drift amplitude, x/y period, scale period, twinkle depth and twinkle period. Per disc, at time `t`:

```
dx  = ampX * alive * sin(2π·t/periodX + phase)
dy  = ampY * alive * sin(2π·t/periodY + phase*1.6 + 0.9)
sc  = 1 + 0.14 * alive * sin(2π·t/(periodX*1.5) + phase*0.7)
br  = 1 - tw*0.5 + tw*0.5 * sin(2π·t/twPeriod + phase*2.3)
opacity = alive * clamp(br, 0, 1)
```

`phase = index * 1.77`. `alive = smoothstep(2.75, 4.95, t)` so nothing drifts before the background has landed. Drift amplitudes range 20–66px, periods 7–22s; twinkle periods 7.2–11.5s. See the `BLOBS` table in the prototype for the exact per-disc values.

**Tree hotspots (14).** Positioned on the tree's mesh, each pulses on its own period 5.2–10.4s: scale `0.80 + 0.55·pulse + 0.16·sin(...)`, plus a ±4px orbit. Opacity `alive · (0.30 + 0.55·pulse)`. `mix-blend-mode:screen`.

**Dust (150 particles).** Canvas, `globalCompositeOperation:'lighter'`. Each particle has a home point, a linear drift (`vx` −6..6, `vy` −8..−2 px/s), and a lissajous wobble (amp 10–34 / 8–26 px, period 9–26 / 7–22 s). Twinkle period 4.5–13s. Radius 1.0–2.6px plus a star-proximity bonus; each is drawn as a radial gradient out to `R×3.1` so the glow, not the dot, is what you see.

Alpha 0.13–0.36 (halved twice from the first pass by client request — this is the approved level). 62% of particles are warm `rgb(255,246,232)→rgb(255,226,190)`, 38% cool `rgb(238,246,255)→rgb(196,222,255)`.

**Spatial density matters.** Particles are rejection-sampled against a density map:

| Region | Density |
|---|---|
| Type block, x 110–730, y 250–665 | 0.16 |
| Top band, y < 250 | 1.0 |
| Right of x 940 | 0.95 |
| Bottom, y > 800 | 0.45 |
| Elsewhere | 0.55 |

This keeps the copy block ~13× sparser than the top band. Preserve it — it is the difference between an atmospheric screen and an unreadable one.

**Star glow.** Three concentric radial-gradient discs plus four light streaks, all `mix-blend-mode:screen`, all centered on the zero-size `#star` anchor:

| Layer | Diameter | Blur | Breathing period |
|---|---|---|---|
| Core | 230px | 5px | 8.0s |
| Halo | 620px | 20px | 12.0s |
| Outer | 1100px | 30px | 21.0s |

Gradients are hollow at the centre (core is transparent to 20%, peak alpha .205 at 47%) so light bleeds *outward* from the ornament rather than laying a bright disc on it. Opacity simultaneously follows a **ping train** — a deterministic, endless sequence of twinkles:

```
PING_T0 = 2.8, PING_GAP = 4.4, PING_JIT = 1.6, PING_LIFE = 1.7
pingTime(k) = PING_T0 + (k+1)*PING_GAP + hash01(k)*PING_JIT
hash01(k)   = frac(sin(k*127.1 + 311.7) * 43758.5453123)
```

Each ping swells in over 28% of its life (power 1.6) and decays over the remaining 72% (power 1.9). This is generated, not stored — it can run for a full event day without repeating or running out.

Streaks: horizontal and vertical `250×16` / `16×250` ellipses blurred 4px, plus two `120×9` diagonals at +38° and −38° blurred 5px.

Five sparks are thrown off at offsets from the star, each riding a ping a few steps back. They fade over 1.5s with a quadratic falloff.

## Presenter Controls

The venue operator drives this with a laser remote. Keys mirror PowerPoint's slide-show map because that is the muscle memory of anyone running an event screen.

| Key | Action |
|---|---|
| `F5` | Restart from `t=0`, enter fullscreen |
| `→` `↓` `PageDown` `Space` `Enter` `N` | Next build |
| `←` `↑` `PageUp` `Backspace` `P` | Previous build |
| `B` or `.` | Black curtain (toggle) |
| `W` or `,` | White curtain (toggle) |
| `Home` / `End` | First / final state |
| `S` | Pause / resume the clock |
| `Esc` | Dismiss curtain, then exit fullscreen |
| Left click | Next |
| Right click | Previous |

**Critical behaviour — stepping is not seeking.** A "next" press does not cut to the next state; it plays the clock *forward* to the next build's end time at real speed and stops there. `stopAt` holds the pending target. Pressing "next" again while a step is still animating must use `stopAt` (not the current `t`) as its base, so 80ms-apart double presses advance exactly two builds and never skip three.

Build end times, in order: `4.25, 5.00, 7.15, 8.70, 10.00, 10.40, 11.45` — 8 states including `t=0`.

**Debounce.** Remotes frequently emit one key twice. Guard repeats of the *same* key within 45ms only; do not use a blanket time gate, or two deliberate presses of different keys will collide.

**On-screen feedback.** `#osd`, fixed bottom-center, shows 마지막 장입니다 / 단계 N / 8 / 처음 / 블랙 스크린 / 화이트 스크린 / 재생 / 일시정지 for 1.4s. `#hint` (key legend inside the stage, bottom 32px) flashes for 2.2s on mousemove. Both are invisible in normal operation.

## State Management

Three variables plus one render function is the entire model:

| State | Type | Meaning |
|---|---|---|
| `t` | number | Current time in seconds |
| `playing` | boolean | Whether the clock advances |
| `stopAt` | number \| null | Target to halt at (stepping) |
| `curtain` | `'off' \| 'b' \| 'w'` | Blackout state |

Frame loop:

```
dt = min((now - last)/1000, 0.05)     // clamp for tab-throttle / breakpoints
if (playing) t += dt
if (stopAt !== null && t >= stopAt) { t = stopAt; stopAt = null; playing = false }
render(t)
```

`render(t)` sets styles from scratch every frame — no incremental state, no CSS transitions on animated properties. This is deliberate: it means any `t` can be rendered correctly in one call, which is what makes stepping, seeking and screenshot QA reliable.

## Typography metrics

Fonts: **Pretendard** Regular 400 / Medium 500 / Bold 700, supplied as woff2 with `font-display: block`.

Because the design reproduces PowerPoint's baseline placement, each text mask's top is computed rather than hand-placed:

```
ASC = 1950/2048        // Pretendard ascent ratio
DESC = 494/2048        // descent ratio
lh   = round(size * 1.45)
off  = (lh - (ASC + DESC) * size) / 2 + ASC * size
mask.top = baselineY - off
inner.height = inner.lineHeight = lh
```

Values: `AI VISION` / `NIGHT 2026` baseline 440.0 / 574.0 at 140px; subtitle 661.0 at 48px; values 792.0 / 855.0 at 40px. Left edge 182.9 for text, 328.7 for values.

## Design Tokens

```
Color
  brand blue      #0087CC
  text primary    #FFFFFF
  stage background #000000
  thumbnail bg    #04060B

Typography
  family          Pretendard, -apple-system, sans-serif
  title           140px / 700 / -3px tracking
  subtitle         48px / 400 / -1px
  detail value     40px / 400 / -1px
  pill label       36px / 400 / -1px
  weight ramp      400, 500, 700

Geometry
  stage            1920 × 1080
  pill radius      26.5px (height 53)
  pill border      1.5px solid #0087CC
  pill size        123.1 × 53
  text left edge   182.9px
  value left edge  328.7px

Motion
  outCubic         1-(1-t)^3
  outQuart         1-(1-t)^4
  outExpo          t>=1 ? 1 : 1-2^(-10t)
  smoothstep       t*t*(3-2*t)
```

## Assets

All in `assets/`, all supplied (do not regenerate):

| File | Dimensions | Use |
|---|---|---|
| `base.jpg` | 1920×1080 | Full-bleed background artwork from the client deck (tree, star, bokeh, gradient) |
| `bk0.png` – `bk9.png` | 300², 276², 224², 200², 166², 150², 132², 114², 98², 86² | Bokeh discs. **Square canvases with fully transparent borders** (verified alpha 0 on all four edges) — this is what lets them drift without clipping |
| `star.png` | 114×126 | The ornament, re-layered above the glow so its silhouette survives |
| `logo-snet.png` | 900×191 | Client logo |
| `logo-dell.png` | 900×261 | Client logo |
| `fonts/Pretendard-Regular.woff2` | — | 400 |
| `fonts/Pretendard-Medium.woff2` | — | 500 |
| `fonts/Pretendard-Bold.woff2` | — | 700 |

Unused leftovers in the folder (`b0–b9.png`, `blob0–9.png`, `bg.jpg`, `bokeh.png`, `tree-ghost.png`) are earlier iterations. **Ignore them.**

## Files

| File | What it is |
|---|---|
| `AI Vision Night 2026 - Motion.html` | The complete design reference — markup, CSS, and the full render loop in one self-contained script |

That is the whole thing. There is no build step, no framework, no dependency.

A bundled single-file build (all assets inlined as data URIs, no network needed) also exists in the project as `AI Vision Night 2026 - 행사용.html`. That is the file actually shipped to the venue. It is byte-for-byte the same logic.

## Implementation notes

**If the target is a web app** — port `render(t)` into a `requestAnimationFrame` loop or a canvas/WebGL scene. Keep the "every frame is a pure function of `t`" discipline; do not convert to CSS keyframe animations, because stepped stepping and scrubbing depend on being able to evaluate any `t` instantly.

**If the target is a video pipeline** (After Effects, Remotion, ffmpeg) — the timeline is fully specified above and deterministic, so it maps cleanly: 11.45s entrance, then an infinite loop of the ambient layers. Render the entrance and the loop separately, or render a 5-minute hold and cut it in the player.

**Performance** — the prototype keeps roughly 24 compositor layers alive (10 bokeh + 14 orbs) plus a 1920×1080 canvas repainted every frame. That was measured stable on the venue hardware. On weaker displays, drop the orb count first (they are the least visible), then reduce canvas particle count. Do not reduce the bokeh.

**Accessibility / fallback** — no reduced-motion variant exists. If the target environment requires one, hold the artwork at `t=11.45` with the ambient layers at their mean opacity.
