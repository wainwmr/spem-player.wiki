# Architecture — Config

- **Generated:** 2026-05-16 (stub)
- **Updated:** 2026-05-18
- **Commit:** c0b846e

This page documents the Spem Player's runtime configuration and shared application state. It is the canonical reference for any ticket touching `spem.json`, the `State` interface, or bar-time mappings.

## Overview

Configuration is split across two sources: `src/ts/config.ts` (compile-time bundle) and `public/spem.json` (runtime fetch). The TypeScript config defines the bar-to-time mappings, recording metadata, and UI labels that drive audio sync and score rendering. The JSON config defines choir count, parts, and tempo metadata consumed at app initialisation.

`src/ts/config.ts` is a 28-line static default export with no type annotation. It contains no logic — only data — but that data is on the hot path for audio playback.

## Files in scope

- `public/spem.json` — runtime config: choir count, parts, tempo, `intro_beats` per recording.
- `public/site.webmanifest` — PWA manifest.
- `src/ts/common.ts` — `State` interface and shared types consumed by all custom elements. Also hosts `getBarFromTime()`, `getTimeFromBar()`, and `HDSQTIME`.
- `src/ts/config.ts` — `bartime` / `barno` arrays mapping audio time ↔ bar number per recording; tempo calculations.

## Data flow

1. **Module load:** `config.ts` is imported at compile time by `common.ts`, `lily.ts`, `MusicCanvas.ts`, `MusicScore.ts`, `MusicControls.ts`, `MusicElement.ts`, and `index.ts`.
2. **Runtime fetch:** `spem.json` is fetched at app startup (not yet verified whether service worker caches it).
3. **Audio sync hot path:** during playback, `MusicControls.ts` calls `getBarFromTime(audio.currentTime, recording)` and `getTimeFromBar(bar, recording)` at approximately 60 Hz. These functions index into `config.bartime[v]` and `config.barno[v]`.
4. **HDSQTIME derivation:** at module load, `common.ts` computes `HDSQTIME` from `config.bartime[0]` and `config.barno[0]` (ALC only). This constant is used in `toNum()` for rounding across the entire application, including CotE playback.

## Known fragility

- **No type safety:** the config export is an anonymous object. TypeScript infers the shape, so renaming or removing a property is not caught at the module boundary.
- **Manual array maintenance:** `barno`, `bartime`, `recording_label`, and `intro_beats` are parallel arrays per recording. There is no runtime validation that they stay in sync. A mismatch causes silent boundary errors in `getBarFromTime()` and `getTimeFromBar()`.
- **HDSQTIME hardcodes ALC:** `HDSQTIME` is derived from ALC's total time and bar count only. If CotE's overall tempo differs, rounding in `toNum()` may accumulate errors during CotE playback. See Workbench #47.
- **CotE sparse mapping:** CotE has only 4 tempo entries (`[0, 1, 138, 139]`) versus ALC's 14. `getBarFromTime()` and `getTimeFromBar()` perform linear interpolation between consecutive points. Larger interpolation intervals may reduce seeking precision for intermediate bars. See Workbench #119.
- **Implicit choir count:** `config.choirs[0].length` is used as the canonical choir count. There is no explicit `choirCount` property, and no validation that `choirs[0].length === choirs[1].length`.

## Cross-cutting interactions

- **config.ts ↔ common.ts:** `barno`/`bartime` consumed by `getBarFromTime()`/`getTimeFromBar()`; ALC data used for `HDSQTIME`; `intro_beats` used by `toNum()`.
- **config.ts ↔ MusicControls.ts:** reads `recording`, `recording_label`, `intro_beats` for UI state and audio initialisation.
- **config.ts ↔ index.ts:** reads `choirs`, `parts`, `scores` for initial state and URL parsing.
- **config.ts ↔ spem.json:** both define `intro_beats`. It is not verified whether these values are kept in sync. See Workbench #53 (Does any built bundle or service worker fetch spem.json?).
