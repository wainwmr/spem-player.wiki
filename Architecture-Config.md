# Architecture — Config

- **Area(s):** Config
- **Related files:** `packages/pwa/public/spem.json`, `packages/pwa/public/site.webmanifest`, `packages/pwa/src/ts/common.ts`, `packages/pwa/src/ts/config.ts`, `packages/pwa/src/ts/url.ts`, `package.json`
- **Verified against:** origin/main@7ab6e4637d5b83ff84ad064cb7f7be041a5f730d (2026-07-24)

This page documents the Spem Player's runtime configuration and shared application state. It is the canonical reference for any ticket touching `spem.json`, the `State` interface, or bar-time mappings.

## Overview

Configuration lives in three layers: a static JSON manifest (`packages/pwa/public/spem.json`), a TypeScript module exporting the canonical config object (`packages/pwa/src/ts/config.ts`), and a types/colours helper (`packages/pwa/src/ts/common.ts`). Most runtime code imports from `common.ts`, which re-exports the config object alongside type definitions and conversion utilities.

## Files in scope

- `packages/pwa/public/spem.json` — static runtime metadata: choir count, part names, score types, audio/svg prefixes, tempo, LilyPond path. Loaded by the PWA manifest and available to external tools.
- `packages/pwa/src/ts/common.ts` — `State` interface, `PartType`, `Position`, `Colors`, `Status`, the `MusicEventType` and `MusicEventDetail` event types and the `HTMLElementEventMap` augmentation that types every `music-*` event ([#646](https://github.com/wainwmr/spem-player/issues/646)), and helper functions: `colors()`, `getBarFromTime()`, `getTimeFromBar()`, `toRecordingIndex()`. Also validates config invariants at module load.
- `packages/pwa/src/ts/config.ts` — the canonical config object: version, parts, scores, recording metadata, choir names, `choirHues`, `intro_beats`, `barno` / `bartime` tempo-mapping arrays.
- `packages/pwa/src/ts/url.ts` — `parseURLSearch`, the seam between an untrusted URL and the initial `State`. See **The URL seam** below.

## Data flow

`config.ts` exports a plain object literal. `common.ts` imports it and provides:

- **Type safety** — `State`, `RecordingIndex`, `PartType`, and other domain types.
- **Bar/time conversion** — `getBarFromTime()` and `getTimeFromBar()` linearly interpolate between the `barno` / `bartime` anchor points per recording. These are the bridge between the audio playback position and the global bar state.
- **Colour resolution** — `colors()` reads CSS custom properties from `document.body` at runtime (dark/light theme, choir hues). The result is memoised in `loadedColors` and returned as a frozen `Readonly<Colors>` so callers cannot mutate the shared cache. A `reload` parameter bypasses the cache. When the stylesheet is absent (unit tests, early load) it falls back to a hard-coded default; the fallback builds a fresh choir array on every call so caller mutation cannot corrupt later views.
- **Validation** — `common.ts` throws at module load if `config.recording.length !== 2` (RecordingIndex assumes two recordings) or if `bartime[v].length !== barno[v].length` (interval lookup would corrupt).

Consumers:

- `MusicControls.ts` — reads `config.recording`, `config.choirs`, `bartime`/`barno` for playback position and file selection.
- `MusicCanvas.ts` — reads `colors().choir` for rendering; `config.choirHues` mirrors the CSS custom properties.
- `MusicScore.ts` — reads `config.choirs` for filename mapping.
- `packages/pwa/index.ts` — initialises the canonical `State` object from defaults and URL parameters.

## The URL seam

`url.ts` exports one function, `parseURLSearch`, called once at startup from
`parseURL()` (`packages/pwa/index.ts:204`) to seed `State` from
`window.location.search`. Three invariants govern any finding about it, all
established by the 2026-07-08 bug hunt:

- **The application has no URL writer.** The only `URLSearchParams` in the package
  (`index.ts:744`) builds the feedback-form POST body; nothing calls `pushState`,
  `replaceState`, or writes `location.search`. Every query string reaching the
  parser is hand-authored, or produced by an e2e spec. Under *What is a Bug* Q2, a
  wrong result reachable only through a hand-authored URL is real but **not broken**
  — which is why this parser has many recorded tech-debt items and no defects.
- **The parser does not range-check; the setters clamp.** `setChoir`
  (`index.ts:147`) clamps with `Math.min`/`Math.max`; `setBar` (`index.ts:183-190`)
  resets `>= 140` to 0 and `< 0` to 139; `setRecording` narrows via
  `toRecordingIndex`. A parser-side guard for `choir` or `bar` would be dead code —
  two such findings were reclassified as False Positives once the consumers were
  traced. Trace the consumer before flagging a missing guard here.
- **`part` is the exception: it has no downstream clamp.** `setPart`
  (`index.ts:166-170`) assigns bare, and `PartType` is `"all" | number`
  (`common.ts:6`), so a non-integer survives into `State`. It is floored three
  layers away by `toNum` inside `MusicElement.setPart`, which is a coincidence, not
  an invariant. See `refactor-common.ts.md` item 22.

`recording` is the one parameter that falls back to a *non-default* value: any token
other than the exact lowercase `"alc"` selects CotE, including the config's own
spelling `"ALC"` and the index `"0"` the app writes into the DOM. Tracked as
[#784](https://github.com/wainwmr/spem-player/issues/784).

## Known fragility

- **Manual sync: `choirHues` vs CSS** — `config.choirHues` provides the per-hue fallback in `colors()`'s live CSS branch, and the count drives the `--color-c1`..`--color-c8` loop. The SCSS values and `config.choirHues` must still be kept in sync by hand; the CSS branch reads the stylesheet first and only falls back to `config.choirHues[i]` when a property is blank or non-numeric.
- **Hard-coded `RecordingIndex = 0 | 1`** — `toRecordingIndex()` and the `RecordingIndex` type assume exactly two recordings. Adding a third requires touching the type, the clamp logic, and the validation throw in `common.ts`.
- **Bar/time boundary clamping** — both `getBarFromTime()` and `getTimeFromBar()` clamp out-of-range inputs to the first/last anchor point. This can cause audio sync drift at the end of the piece. See [#104](https://github.com/wainwmr/spem-player/issues/104) and [#176](https://github.com/wainwmr/spem-player/issues/176).
- **Non-finite time handling** — `HTMLMediaElement.currentTime` can be `NaN` before metadata loads. `getBarFromTime()` guards against this, but the wider semantic question (clamp vs throw vs log) is open. See [#368](https://github.com/wainwmr/spem-player/issues/368).

## Cross-cutting interactions

- `common.ts` is imported by nearly every module in `packages/pwa/src/ts/`. Changes to the `State` interface or `Position` type propagate across all custom elements.
- The `Config` type shape in `common.ts` is deliberately narrower than the runtime config object (it omits `barno`, `bartime`, `choirHues`) to keep the interface stable, although it currently still declares a `lilypond` field that the runtime object does not define. The full object is imported directly where needed.
