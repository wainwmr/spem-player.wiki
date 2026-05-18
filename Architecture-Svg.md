# Architecture — SVG Icons

- **Generated:** 2026-05-16 (stub)
- **Updated:** 2026-05-16
- **Commit:** _stub — to be populated by first bug-hunt covering these files_

This page documents the inline SVG icons used by the UI. It is the canonical reference for any ticket touching `src/icons/`.

## Overview

_(stub — populated by bug-hunt sessions)_

## Files in scope

- `src/icons/darkswitch.svg` — light/dark mode toggle
- `src/icons/loading.svg` — loading spinner
- `src/icons/pause.svg` — playback pause
- `src/icons/play.svg` — playback play
- `src/icons/recordingswitch.svg` — recording toggle
- `src/icons/scoreswitch.svg` — score viewmode toggle

## Loading mechanism

_(stub — populated by bug-hunt sessions; expected: Vite asset handling, inline-as-string vs file reference)_

## Theming

_(stub — populated by bug-hunt sessions)_

Icons should use `currentColor` for stroke and fill values rather than hard-coded colours, so they adapt to dark and light themes automatically. Hard-coded colours that look correct in one theme may be invisible or clash in the other.

## Known fragility

- **Duplicate IDs:** if two SVG files define the same `id` (e.g., in gradient or clip definitions) and both are inlined on the same page simultaneously, the browser resolves ID references to whichever definition appears first in the DOM, silently breaking the other icon.
