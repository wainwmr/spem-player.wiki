# Architecture — SVG Icons

- **Generated:** 2026-05-16
- **Updated:** 2026-05-22
- **Commit:** `603e9e9`

This page documents the inline SVG icons used by the UI. It is the canonical reference for any ticket touching `src/icons/`.

## Overview

The application uses seven SVG icon files in `src/icons/` that are consumed by the UI. All icons are inlined at runtime rather than referenced as external assets. The icon set lacks consistency in XML structure, colour strategy, and markup hygiene.

## Files in scope

- `src/icons/darkswitch.svg` — light/dark mode toggle
- `src/icons/feedback.svg` — feedback modal trigger
- `src/icons/loading.svg` — loading spinner
- `src/icons/pause.svg` — playback pause
- `src/icons/play.svg` — playback play
- `src/icons/recordingswitch.svg` — recording toggle
- `src/icons/scoreswitch.svg` — score viewmode toggle
- `public/master-icon.svg` — header logo

## Loading mechanism

Icons are loaded via Vite `?raw` imports, which return the SVG content as a string.

- `MusicControls.ts` imports `loading.svg`, `pause.svg`, and `play.svg`, then parses each string through `DOMParser()` and appends the resulting element to `#playpausebutton`.
- `index.ts` imports `darkswitch.svg`, `feedback.svg`, `recordingswitch.svg`, and `scoreswitch.svg`, then injects each string directly into its target DOM element via `.innerHTML`.
- `public/master-icon.svg` is referenced in `index.html` as a standard `<img src="master-icon.svg">`.

## Theming

No icon uses `currentColor`. Theming is achieved entirely through CSS overrides:

- `recordingswitch.svg` and `scoreswitch.svg` have no colour attributes and rely on CSS `fill`.
- `darkswitch.svg` and `feedback.svg` set `stroke-width` but omit `stroke`, relying on CSS.
- `pause.svg` and `play.svg` set `stroke="#000000"` as a fallback.
- `loading.svg` sets `stroke="red"` and `fill="white"` as fallbacks.

## Known fragility

- **Hardcoded element IDs.** Several icons contain `id` attributes (`moon-icon`, `sun-icon`, `spinner`, `pause`, `play`). Only `#spinner` is referenced by CSS. Duplicate IDs would violate HTML validity if multiple instances were inlined.
- **Dimension inconsistency.** `loading.svg` declares `width="800px" height="800px"` but renders at `2rem × 2rem` via CSS. `recordingswitch.svg` declares `width="20px" height="20px"` with a `viewBox="0 0 256 256"`.
- **XML declaration inconsistency.** `loading.svg`, `pause.svg`, and `play.svg` include an XML declaration; the other four active icons do not.
- **Third-party attribution.** `pause.svg` and `play.svg` carry an SVG Repo attribution comment. Licence provenance is unverified.
