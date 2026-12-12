---
name: wrapped-anything
description: Turn any data the user gives (CSV, sheet, JSON, logs, lists, chat exports) into a Spotify Wrapped-style animated story of slides. Use for 'wrapped', 'make a wrapped of', 'year in review' requests.
---

# Wrapped Anything

Build a Spotify Wrapped-style story from any dataset: full-screen animated slides, big bold numbers, playful copy, and a shareable summary card at the end.

## 1. Get the data
- Accept anything: attached CSV/XLSX/JSON, a Google Sheet (use the Sheets connector), pasted text, a list, a chat export, app logs.
- If no data was given, ask for it in one short question. Do not invent data.
- Load it with code (Python/pandas) — never estimate numbers by eye.

## 2. Understand it
Work out on your own:
- **Subject**: what is being tracked (songs, teas, runs, expenses, games, commits…).
- **Time column** (if any) and the period covered.
- **Category columns** (names, types, places) and **numeric columns** (amounts, durations, scores).
If something is truly ambiguous (e.g. which column is the 'item'), make the most reasonable guess and say it in one line.

## 3. Compute the stats (with code)
Pick the 7–12 most interesting slides from this menu, based on what the data supports:
- **Total**: count / sum for the period ("You drank 412 cups of tea").
- **Top 1** item, then **Top 5** list with counts.
- **Top category** and its share in %.
- **Peak time**: busiest month, weekday, hour.
- **Streak**: longest run of consecutive active days.
- **Biggest single day / record entry**.
- **Newcomer**: first-seen item that grew the most.
- **Comeback / forgotten**: something big early that disappeared.
- **Fun comparison**: translate a total into something relatable ("that's 27 hours — a full flight to Australia and back").
- **Personality / archetype**: a playful label derived from the pattern ("The Night Owl Explorer") with a one-line reason grounded in the numbers.
- **Top X%**: only if the user provides a real benchmark — never fabricate percentiles.
Every number shown must come from the computation. Keep a stats JSON and build the page from it.

## 4. Build the story (single self-contained HTML)

Read the `frontend-design` skill first. The goal is something that looks made by a design studio, NOT by an AI.

### Banned (the 'AI look')
- Purple/blue/pink soft gradients, glassmorphism cards, blurry floating blobs, rounded cards with drop shadows centered on a gradient.
- Emojis as decoration, sparkle ✨ icons, Inter/Poppins/system font, everything centered, every slide using the same layout.
- Generic copy like "What a year!", "You're amazing!", "Let's dive in".

### Art direction (pick ONE per wrapped and commit)
Choose a concept that fits the subject, e.g.:
- **Brutalist poster**: 2–3 flat saturated colors (e.g. acid green #C6F432, black, hot red), giant condensed type that bleeds off the edge, hard cuts between slides.
- **Risograph / print**: off-white paper, grain texture (SVG feTurbulence), misregistered two-color overprint, halftone dots.
- **Swiss grid**: strict grid, huge numbers, one accent color, lots of negative space, tiny labels in mono.
- **Subject-native**: style from the data's world (tea → steam + earthy ceramic glaze; running → track lines + split times; code → terminal CRT; music → vinyl).
Define a palette of 3–5 colors and 2 typefaces (a characterful display face like Anton, Bricolage Grotesque, Syne, Clash/Space Grotesk, Instrument Serif; + a mono like JetBrains Mono). For Hebrew use real Hebrew display fonts: Rubik Mono One / Secular One / Suez One / Karantina / Bellefair.

### Layout
- Every slide gets a DIFFERENT composition: numbers cropped by the edge, text rotated 90°, a giant number behind small text, asymmetric split screens, marquee strips, full-bleed color blocks.
- Typography IS the visual: big numbers, tight tracking, mixed weights.

### Cool tech (load from cdnjs or jsdelivr only)
Use at least 3 of these, where they fit:
- **GSAP**: per-letter reveals, text scramble on numbers, elastic stagger of the top-5 list, timeline per slide.
- **WebGL / three.js or a raw fragment shader** background: flowing noise, liquid distortion, particles that form the top number.
- **Canvas 2D**: generative art built FROM the data (each entry = a particle/stroke/dot; a heatmap of the year as a grid of days; streak drawn as a line racing across).
- **SVG**: animated path drawing (stroke-dashoffset), feTurbulence grain/displacement, morphing shapes.
- **CSS**: `mix-blend-mode`, `clip-path` wipe transitions, variable-font weight animation, infinite marquees.
- **Interaction**: cursor/touch makes the background react, hold to pause, a "Guess your #1" tap-to-reveal slide.
- **Web Audio** (optional, off by default with a sound toggle): subtle tick synced to count-ups.
- **Export**: summary card downloadable as PNG (html2canvas or canvas drawing).

### Story mechanics
- One slide at a time, 9:16 stage centered on desktop, full-screen on mobile. Tap/arrow to navigate, segmented progress bar, auto-advance ~6s, hold to pause.
- Transitions between slides are designed (wipes, color floods, zoom-through-number), not fades.
- Opening: "Your <subject> Wrapped <period>" with a strong title animation. Closing: a screenshot-worthy summary poster + replay + download PNG.

### Copy
- Short, specific, a little cheeky, built from the actual numbers ("Tuesday 9pm. Every. Single. Week."). Never mean; keep sensitive topics neutral.
- User's language; for Hebrew/Arabic set `dir="rtl"` and flip navigation.

## 5. Hard UI rules (these override style choices)

### Text must always fit
- Stage is a fixed box: `position:fixed; inset:0` on mobile, `aspect-ratio:9/16; height:min(100dvh, 900px)` on desktop, `overflow:hidden`. Use `dvh`, not `vh`.
- Size type with `clamp()` relative to the STAGE (container query units `cqw`/`cqh` with `container-type:size` on the stage), never raw `vw`.
- Add a `fitText(el, maxPx)` JS helper: after `await document.fonts.ready`, shrink font-size until `el.scrollWidth <= el.clientWidth && el.scrollHeight <= el.clientHeight`. Run it on every slide show and on resize.
- Long item names: `overflow-wrap:anywhere`, max 2 lines with `-webkit-line-clamp`, truncate strings longer than ~28 chars with …
- 'Bleeding off the edge' is allowed ONLY for decorative duplicates; the readable copy of every number and label stays inside the safe area (24px padding, below the progress bar, above the bottom controls).
- Big numbers: thousands separators, shorten (12.4K) when over 6 digits.
- Hebrew/RTL: test with the real strings; wrap numbers inside RTL text in `<bdi>`.

### Controls must always work
- Navigation = two invisible full-height tap zones (left 35% / right 65%) as real `<button>` elements, PLUS visible prev/next buttons and keyboard arrows/space. All decorative layers (canvas, WebGL, SVG, marquees) get `pointer-events:none` and sit BELOW the controls (z-index: background 0 → content 1 → tap zones 5 → UI buttons 10).
- Use `pointerdown`/`click`, not only `touchstart`. Attach handlers after DOMContentLoaded.
- One `goTo(i)` function is the only way to change slides: clamps the index, kills the previous slide's timeline, resets auto-advance, updates the progress bar. A `busy` flag guards double taps and ALWAYS clears via try/finally.
- Hold-to-pause, sound toggle, replay, download PNG: each must visibly work.
- If a CDN library fails to load (check `window.gsap`, `window.THREE`), fall back to plain CSS animations. Wrap shader/canvas init in try/catch.
- Respect `prefers-reduced-motion`. Keep everything in one HTML file; state in JS variables.

## 6. Mandatory testing before delivering (do not skip)
Write a Playwright script (`pip install playwright --break-system-packages && playwright install chromium` if needed) and run it on the file:
1. Viewports **375×812** and **1440×900**.
2. Console errors and page errors must be zero.
3. For EVERY slide: click the next tap zone, wait ~1.5s, then check every visible text element: `scrollWidth <= clientWidth+1`, `scrollHeight <= clientHeight+1`, bounding box inside the stage's safe area. Print failures with slide number and text.
4. Test keyboard → and ←, prev button, clicking on the last slide, replay returns to slide 1, download PNG produces a file.
5. Screenshot every slide and LOOK at them. Ask: "Would this be mistaken for an AI template?" If yes, push the concept harder.
Fix every failure and re-run until zero issues. Only then publish.

## 7. Deliver
- Publish the HTML as an artifact (or send the file if the user asked for a file).
- Reply with 1–2 sentences: the headline stat and the archetype; mention it was tested on phone and desktop. Offer one next step (another period, compare two years, export summary card).

## Checks before delivering
- Numbers on slides match the stats JSON.
- Empty or tiny datasets: fewer slides rather than padded ones.
