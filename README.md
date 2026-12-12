# wrapped-anything

A Claude skill that turns **any data** (CSV, Excel, JSON, Google Sheets, logs, lists, chat exports) into a **Spotify Wrapped-style** animated story.

## What it does
- Computes real stats with code: totals, top 5, peak times, streaks, records, comebacks, fun comparisons, and a personality archetype.
- Builds one self-contained HTML story: full-screen slides, a bold art direction (no "AI look"), GSAP / WebGL / canvas animations, designed transitions, and a downloadable summary card.
- Supports Hebrew and other RTL languages.
- Tests itself with Playwright on phone and desktop before delivering: text fits, every button works.

## Install
Copy the `wrapped-anything` folder into your skills folder (e.g. `~/.claude/skills/`), or zip it and upload it as a skill in Claude.

## Use
> "Make me a wrapped of my tea log for 2026"
