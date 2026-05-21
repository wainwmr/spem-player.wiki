# Architecture — Config

- **Generated:** 2026-05-16 (stub)
- **Updated:** 2026-05-21
- **Commit:** c0b846e

This page documents the Spem Player's runtime configuration and shared application state. It is the canonical reference for any ticket touching `spem.json`, the `State` interface, or bar-time mappings.

## Overview

`src/ts/common.ts` defines the central `State` interface, `Position`, `Colors`, and `Config` types, plus three runtime functions: `colors()` (reads CSS custom properties for theming), `toNum()` (string-to-number parsing with clamping), and `getBarFromTime()` / `getTimeFromBar()` (bidirectional audio-to-bar mapping).

`src/ts/config.ts` exports `bartime` / `barno` arrays mapping audio time to bar number per recording, plus choir names and other static configuration.

## Files in scope

- `public/spem.json` — runtime config: choir count, parts, tempo, `intro_beats` per recording.
- `public/site.webmanifest` — PWA manifest.
- `src/ts/common.ts` — `State` interface and shared types consumed by all custom elements.
- `src/ts/config.ts` — `bartime` / `barno` arrays mapping audio time to bar number per recording; tempo calculations.

## Data flow

`getBarFromTime(t, recording)` and `getTimeFromBar(b, recording)` interpolate linearly between tempo-change boundaries defined in `config.bartime[recording]` and `config.barno[recording]`. These are called by `MusicControls.ts` during playback and seeking.

`toNum(s, integer, max)` is used by `MusicElement.ts` for parsing attribute values (choir, part, bar) and by `MusicScore.ts` for scroll-bar clamping.

`colors(reload)` reads CSS custom properties from `document.body` and caches the result. Called by `MusicCanvas.ts` on every animation frame and by `MusicScore.ts` on theme changes.

## Known fragility

- `getBarFromTime` / `getTimeFromBar` return `0` when the input falls exactly on a boundary or beyond the last defined segment. This breaks audio sync at the end of the piece. Tracked as [#176](https://github.com/wainwmr/spem-player/issues/176).
- `toNum()` uses a truthy check on `max` (`if (max)`), which skips clamping when `max = 0`. Tracked as Workbench [#153](https://github.com/wainwright1000/spem-tools/issues/153) and [#157](https://github.com/wainwright1000/spem-tools/issues/157).
- `HDSQTIME` is hardcoded from ALC tempo (`config.bartime[0]`) and used regardless of which recording is active. Tracked as Workbench [#130](https://github.com/wainwright1000/spem-tools/issues/130).
- `colors()` manually reads 8 CSS custom properties (`--color-c1` through `--color-c8`). If the number of choirs changes, hues will be missing. Tracked as [#101](https://github.com/wainwmr/spem-player/issues/101).

## Cross-cutting interactions

- `toNum()` is called from `MusicElement.ts`, `MusicScore.ts`, `MusicCanvas.ts`, and `MusicControls.ts`. A boundary bug here propagates to all components.
- `colors()` is called from `MusicCanvas.ts` (animation frame hot path) and `MusicScore.ts` (theme changes). Slow CSS reads here could cause jank.
- `getBarFromTime()` / `getTimeFromBar()` are called only from `MusicControls.ts`, but their output drives `setBar()` which propagates to `MusicScore.ts` and `MusicCanvas.ts`.
