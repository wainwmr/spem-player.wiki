# Architecture — Config

- **Generated:** 2026-05-16 (stub)
- **Updated:** 2026-05-20
- **Commit:** c0b846e

This page documents the Spem Player's runtime configuration and shared application state. It is the canonical reference for any ticket touching `spem.json`, the `State` interface, or bar-time mappings.

## Overview

Two config systems exist:

1. **`src/ts/config.ts`** — The active runtime config. Exported as an untyped plain object containing `parts`, `scores`, `recording`, `choirs`, `intro_beats`, `barno`, and `bartime`. Imported directly by `common.ts`, `MusicElement.ts`, and other modules.
2. **`public/spem.json`** — Static JSON in the public directory, copied to `dist/` at build time. Structure matches the `Config` type in `common.ts` but is **not referenced anywhere in source**. Status unclear — may be legacy or consumed by external tooling.

## Files in scope

- `public/spem.json` — runtime config: choir count, parts, tempo, `intro_beats` per recording. **Usage status: unverified.**
- `public/site.webmanifest` — PWA manifest.
- `src/ts/common.ts` — `State` interface, `Colors` interface, `Config` type (unused), `toNum()`, `getBarFromTime()`, `getTimeFromBar()`, `colors()`.
- `src/ts/config.ts` — `bartime` / `barno` arrays mapping audio time ↔ bar number per recording; tempo calculations.

## Data flow

`config.ts` is imported as a module by:

- `common.ts` (for `HDSQTIME` calculation and `toNum` bounds)
- `MusicElement.ts` (for choir count, part count, recording count)
- `MusicScore.ts` (for SVG path prefix)
- `MusicControls.ts` (for audio path prefix, recording labels)

`spem.json` is not imported by any source file. If it is fetched at runtime, the fetch call has not been located.

## Known fragility

- **`toNum()` max falsy check:** `if (max)` skips clamping when `max === 0`. Latent — no current caller passes `max === 0`.
- **`HDSQTIME` hardcodes ALC:** Derived from `config.bartime[0]` and `config.barno[0]` regardless of recording. See Item [#130](https://github.com/wainwright1000/spem-tools/issues/130).
- **Boundary return 0:** `getBarFromTime()` and `getTimeFromBar()` return `0` when the input falls exactly on a boundary or beyond the last segment. See [#104](https://github.com/wainwmr/spem-player/issues/104) and [#176](https://github.com/wainwmr/spem-player/issues/176).
- **Untyped export:** `config.ts` exports a plain object with no type annotation. The `Config` type in `common.ts` is exported but unused.

## Cross-cutting interactions

- `common.ts` defines the `State` interface consumed by all custom elements and `index.ts`.
- `colors()` reads CSS custom properties at runtime; it falls back to hardcoded defaults if the stylesheet is not loaded.
- `toNum()` is called by every setter in `MusicElement.ts` and by `MusicScore.ts` for bar parsing.

## Open questions

- Is `spem.json` dead code or consumed by external tooling? See Item [#161](https://github.com/wainwright1000/spem-tools/issues/161).
- Should `config.ts` be typed with the `Config` interface?
