# Architecture — UI

- **Area(s):** UI, SCSS, SVG
- **Related files:** `packages/pwa/index.html`, `packages/pwa/src/scss/style.scss`, `packages/pwa/src/icons/*.svg`, `packages/pwa/src/ts/pwa-update.ts`, `packages/pwa/src/ts/MusicElement.ts`, `packages/pwa/index.ts`
- **Verified against:** origin/main@282a7d7 (2026-07-16)

This page documents the user-interface shell, theming system, and inline SVG icons. It is the canonical reference for any ticket touching `packages/pwa/index.html`, `packages/pwa/src/scss/style.scss`, or `packages/pwa/src/icons/`.

## Overview

The UI is a single-page application hosted in `packages/pwa/index.html`. Four autonomous custom elements (`music-score`, `music-canvas`, `music-controls`, `music-canvas-watcher`) render the main content. All styling lives in one SCSS file (`style.scss`). Icons are inline SVGs loaded as strings via Vite's `?raw` suffix.

## Loading contract

The app's render and interactivity must depend only on same-origin assets. This contract was violated by [#799](https://github.com/wainwmr/spem-player/issues/799) (third-party hosts dead-locking render and interactivity) and is now enforced as follows:

- Third-party scripts must be `async` (never `defer`, which shares an ordered execution queue with the module scripts).
- `init()` in `packages/pwa/index.ts` runs at module scope (never on `window load`, which waits on every subresource).
- No parser-blocking classic script may sit on the page.

The guard is `packages/pwa/e2e/third-party-stall.spec.ts`.

## Custom element event system

The four music custom elements communicate through DOM `CustomEvent`s dispatched by `MusicElement.fireEvent()` in `packages/pwa/src/ts/MusicElement.ts`. Every event carries the same payload shape:

```typescript
{ position: Position }
```

where `Position` is defined in `packages/pwa/src/ts/common.ts` as `{ choir: number; part: PartType; bar: number }`.

Emitters:

- `MusicElement` setters fire `music-controls-changed`.
- `MusicControls` fires `music-controls-changed`, `music-controls-loading`, `music-controls-playing`, and `music-controls-paused`.
- `MusicCanvas` fires `music-canvas-click`, `music-canvas-hover`, `music-canvas-touchstart`, `music-canvas-touchmove`, and `music-canvas-touchend`.
- `MusicScore` fires `music-score-click`, `music-score-loaded`, and `music-score-ready`.

Events bubble (`bubbles: true`) and are dispatched on the emitting element. `packages/pwa/index.ts` listens for the control, score, and canvas events and routes them to `setChoir`/`setPart`/`setBar`. `packages/pwa/src/ts/MusicCanvasWatcher.ts` listens for `music-canvas-hover` to update its status line. Since [#646](https://github.com/wainwmr/spem-player/issues/646) the events are fully typed: `fireEvent` takes a `MusicEventType` (the union of all `music-*` event names) and dispatches `CustomEvent<MusicEventDetail>`, and `common.ts` augments `HTMLElementEventMap` so `addEventListener` and `e.detail` are typed at consumers without a cast.

## Files in scope

- `packages/pwa/index.html` — SPA shell, custom element host tags, static content (help panel, feedback modal), external scripts (fonts, analytics).
- `packages/pwa/src/scss/style.scss` — single-file stylesheet, CSS custom properties for theming, layout for all components.
- `packages/pwa/src/icons/*.svg` — inline SVG icons: darkswitch, feedback, help, loading, pause, play, recordingswitch, scoreswitch.

## Theming

Themes are implemented via CSS custom properties on `body`:

```css
body {
  --color-background: hsl(210, 65%, 20%);
  --color-text: hsl(0, 0%, 92%);
  --color-title: hsl(210, 65%, 80%);
  --color-highlight: hsl(210, 65%, 25%);
  --color-score-highlight: hsl(210, 65%, 25%);
}
```

Light theme overrides these values via `body.light-theme`. The `colors()` function in `common.ts` reads the same custom properties at runtime for Canvas 2D rendering.

Choir colours are HSL hues stored in `--color-c1` through `--color-c8`. The canvas uses these directly; the JavaScript fallback in `colors()` mirrors `config.choirHues`.

Font: `Alegreya` for modern notation, `Macondo Swash Caps` for early notation (switched via `body` CSS class).

### Dark/light toggle

`toggleDark()` in `packages/pwa/index.ts` toggles the `light-theme` class on `document.body`, calls `colors(true)` to reload the palette, and redraws the canvas. Moon/sun SVG icons are toggled via `display` attributes.

## SVG Icons

Icons live in `packages/pwa/src/icons/` as plain SVG files. They are imported as raw strings:

```typescript
import darkswitchSvg from "../icons/darkswitch.svg?raw";
```

This allows dynamic injection into the DOM. Most icons use `currentColor` for fill/stroke so they inherit the theme's text colour automatically. `play.svg` and `pause.svg` are exceptions: they use `stroke="#000000"` and render against `#playpausebutton`'s fixed white background.

### Icon inventory

- `darkswitch.svg` - Dark/light mode toggle
- `feedback.svg` - Feedback modal trigger
- `help.svg` - Help panel trigger
- `loading.svg` - Audio loading spinner
- `pause.svg` - Playback pause
- `play.svg` - Playback play
- `recordingswitch.svg` - Recording toggle
- `scoreswitch.svg` - Score viewmode toggle

## SCSS Structure

`style.scss` is a single file covering:

- CSS custom property definitions (default + light-theme override)
- Layout (`#backdrop`, `.viewportDiv`, flex containers)
- Component-specific rules for `music-score`, `music-canvas`, `music-controls`, `music-canvas-watcher`
- Help panel and feedback modal styling
- Narrow-viewport media queries

## Progressive Web App

The app is a PWA via `vite-plugin-pwa` (Workbox-based). The plugin is configured in `packages/pwa/vite.config.ts` with `manifest: false` because the manifest is maintained manually in `packages/pwa/public/site.webmanifest`.

### PWA files in scope

- `packages/pwa/public/site.webmanifest` — static manifest: app name, icons, theme colours, `display: standalone`.
- `packages/pwa/src/ts/pwa-update.ts` — update-toast logic. Imports `registerSW` from `virtual:pwa-register` and shows a DOM toast when Workbox reports an available update.

### Update toast behaviour

When a new service-worker version is ready:

1. `pwa-update.ts` creates a `.pwa-update-toast` div with "Update available", "Refresh", and "Dismiss" buttons.
2. "Refresh" calls `updateSW(true)` (the registration callback from `registerSW`), which activates the waiting worker and reloads the page.
3. "Dismiss" removes the toast; the update remains pending until the next page load.
4. On show, the toast moves keyboard focus to the Refresh button (`refreshBtn.focus()`) and installs a document-level Escape keydown handler for its own dismissal; `removeToast` removes that listener but restores no focus.

The toast is injected directly into `document.body`. It is not a custom element and does not participate in the `MusicElement` event system. A production-shipped test seam, `window.__pwaShowUpdateToast`, drives `showUpdateToast()` for the e2e spec (deliberate: the e2e suite runs the production preview build with service workers blocked; see `Architecture-Test`).

### Build implications

- `vite-plugin-pwa` generates the service worker and precache manifest at build time.
- The `manifest-version` custom plugin (in `packages/pwa/vite.config.ts`) injects the current version string into `dist/site.webmanifest` after the PWA plugin has copied the static manifest.
- `globPatterns` in the Workbox config precache `js,css,html,svg,png,ico,json,webmanifest` files.

## Related work

- [#839](https://github.com/wainwmr/spem-player/issues/839) — the fonts stylesheet is the fourth host and is NOT fixed by [#799](https://github.com/wainwmr/spem-player/issues/799). Blocked by [#801](https://github.com/wainwmr/spem-player/issues/801).
- [#840](https://github.com/wainwmr/spem-player/issues/840) — `assertReadableInMode` does not measure readability (it compares colour strings), so it passes on invisible text. [#799](https://github.com/wainwmr/spem-player/issues/799) carries its own `contrastRatio` until [#840](https://github.com/wainwmr/spem-player/issues/840) lands, at which point that computation moves into the helper and the spec imports it back.

## Known fragility

- **Single SCSS file** — all UI styling is in one file. Cross-cutting changes risk unintended side effects on unrelated components.
- **Manual choir hue sync** — `config.choirHues` and `--color-c1`..`--color-c8` must be kept in sync by hand. See `Architecture-Config`.
- **Feedback modal mobile layout** — `#feedback-modal` uses `position: absolute; max-width: 80%; left: 10%` by default and switches to full-width with a stacked footer below `35rem`. See [#513](https://github.com/wainwmr/spem-player/issues/513).
- **Duplicate BMC script** — the Buy Me a Coffee button script is loaded in both the help panel and the feedback modal. Second execution may not be idempotent.
- **Engine split on trailing margins in `inline-block`** — Chromium includes an element's trailing margin in its `inline-block` parent's shrink-to-fit box; Firefox (and WebKit while the tooltip boxes are in layout) does not, so the margin projects past the span and counts toward `documentElement.scrollWidth`. Keep trailing header spacing as padding, never margin. Bit as [#818](https://github.com/wainwmr/spem-player/issues/818) (5px horizontal pan at rest), sibling of [#796](https://github.com/wainwmr/spem-player/issues/796) and [#797](https://github.com/wainwmr/spem-player/issues/797).
- **Missing `<main>` landmark** — affects screen reader navigation.
- **Two unarbitrated document-level Escape consumers** — `keyboardTapped` (`index.ts`, which deliberately lets Escape through from input-like targets so the modal-close paths fire) and the update toast's transient handler (`pwa-update.ts:51`) both fire on one keypress. The toast's buttons also carry no `control` class, so the [#634](https://github.com/wainwmr/spem-player/issues/634) exemption in `keyboardTapped` does not cover them: after the toast's focus steal, Space toggles playback and Enter natively activates Refresh. One Escape dismisses the toast AND closes an open feedback modal or help panel. Tracked as [#861](https://github.com/wainwmr/spem-player/issues/861). The `control` class on a focusable widget is what opts it out of `keyboardTapped`.
- **PWA toast styling** — the `.pwa-update-toast` element is styled in `style.scss` (`position: fixed` bottom-right, `z-index: 1000`, themed via CSS custom properties). The earlier "unstyled" note was stale, corrected on 2026-06-18.
