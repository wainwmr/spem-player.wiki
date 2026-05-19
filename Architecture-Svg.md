# Architecture — SVG Icons

- **Generated:** 2026-05-16
- **Updated:** 2026-05-19
- **Commit:** _stub — to be populated by first bug-hunt covering these files_

This page documents the inline SVG icons used by the UI. It is the canonical reference for any ticket touching `src/icons/`.

## Overview

The application consumes seven SVG icon files from `src/icons/` via Vite's `?raw` import suffix. The SVG strings are parsed with `DOMParser` and injected into DOM elements at runtime. Four toggle icons are managed by `index.ts`; three playback icons are managed by `MusicControls.ts`.

`public/master-icon.svg` is referenced directly by `index.html` as an `<img>` tag.

## Files in scope

- `src/icons/darkswitch.svg` — light/dark mode toggle (injected into `#darkswitch`)
- `src/icons/feedback.svg` — feedback modal trigger (injected into `#feedback-icon`)
- `src/icons/loading.svg` — loading spinner (injected into `#playpausebutton`)
- `src/icons/pause.svg` — playback pause (injected into `#playpausebutton`)
- `src/icons/play.svg` — playback play (injected into `#playpausebutton`)
- `src/icons/recordingswitch.svg` — recording toggle (injected into `#recordingswitch`)
- `src/icons/scoreswitch.svg` — score viewmode toggle (injected into `#scoreswitch`)
- `public/master-icon.svg` — header logo and favicon source

## Loading mechanism

All icons in `src/icons/` are imported as raw strings:

```typescript
import darkswitchSvg from "./src/icons/darkswitch.svg?raw";
```

Vite's `?raw` suffix returns the file contents as a string. The string is then parsed:

```typescript
const svgElement = new DOMParser()
  .parseFromString(darkswitchSvg, "image/svg+xml")
  .querySelector("svg");
```

The resulting `SVGElement` is appended to a parent container in the DOM.

## Theming

None of the icons use `currentColor`. Colour is controlled by CSS rules on the
parent container:

- `#darkswitch path { stroke: var(--color-title); }`
- `#scoreswitch path, #recordingswitch path { fill: var(--color-title); }`
- `#feedback-trigger svg path { stroke: var(--color-title); }`

Some icons carry hardcoded fallback colours (`stroke="#000000"` in `play.svg`
and `pause.svg`; `stroke="red"`, `fill="white"` in `loading.svg`). These are
overridden by CSS in normal operation.

## Known fragility

- **Hardcoded colours** in `play.svg`, `pause.svg`, and `loading.svg` create a
  fragile fallback if CSS fails to load or a selector does not match.

- **Inconsistent markup** — some icons have `<?xml ...?>` declarations, others do
  not. Some have hardcoded `id` attributes, others do not.

- **ID collision risk** — `play.svg` (`id="play"`), `pause.svg` (`id="pause"`),
  `loading.svg` (`id="spinner"`), and `darkswitch.svg` (`id="moon-icon"`,
  `id="sun-icon"`) all contain element IDs. If multiple instances of the same
  SVG were inlined, duplicate IDs would violate HTML validity.

- **Missing accessibility attributes** — none of the icons contain `<title>`
  elements or `aria-hidden` attributes. Screen readers may announce them as
  unlabeled graphics.

- **Third-party licence** — `play.svg` and `pause.svg` were sourced from SVG Repo.
  Licence provenance has not been verified.
