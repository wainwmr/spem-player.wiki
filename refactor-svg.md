- **Generated:** 2026-05-04 09:18 local time
- **Commit:** `42f7622`
- **Scope:** All SVG icon and asset files used by the application

## Group-level summary

The application uses nine SVG files across three directories. Six are actively consumed by the UI (three toggle icons injected by `index.ts`, three playback icons injected by `MusicControls.ts`, and one logo referenced in `index.html`). Two files in `src/svg/` are completely unused, including a 1.7 MB file (`spem.svg`) that appears to be an orphaned full-score rendering.

None of the inspected icons contain `<title>` elements or ARIA attributes. They do not use `currentColor` for theme adaptability, relying instead on parent CSS for colour styling.

## File inventory

**Active icons (`src/icons/`)**

- `darkswitch.svg` (864 bytes, UTF-8, last modified 2026-04-30 23:04) — Injected into `#darkswitch` by `index.ts`. Used for dark/light mode toggle.
- `recordingswitch.svg` (2 352 bytes, UTF-8, last modified 2026-04-30 23:04) — Injected into `#recordingswitch` by `index.ts`. Used for recording source toggle.
- `scoreswitch.svg` (813 bytes, UTF-8, last modified 2026-04-30 23:04) — Injected into `#scoreswitch` by `index.ts`. Used for early/modern notation toggle.
- `loading.svg` (276 bytes, UTF-8, last modified 2026-04-29 16:59) — Imported by `MusicControls.ts`. Injected into `#playpausebutton`. Spinner animation.
- `pause.svg` (321 bytes, UTF-8, last modified 2026-04-29 16:59) — Imported by `MusicControls.ts`. Injected into `#playpausebutton`.
- `play.svg` (725 bytes, UTF-8, last modified 2026-04-29 16:59) — Imported by `MusicControls.ts`. Injected into `#playpausebutton`.

**Active asset (`public/`)**

- `master-icon.svg` (1 241 bytes, UTF-8, last modified 2026-04-29 16:59) — Referenced in `index.html` as `<img src="master-icon.svg" class="logo">`. Favicon and header logo source.

**Unused assets (`src/svg/`)**

- `bits.svg` (8 814 bytes, UTF-8, last modified 2026-04-29 16:59) — Present in repo. No references found in TypeScript source or HTML.
- `spem.svg` (1 707 796 bytes, UTF-8, last modified 2026-04-29 16:59) — Present in repo. No references found in TypeScript source or HTML. Contains a full score SVG (`width="5500.00mm"`).

## XML integrity

All nine files parse as well-formed XML. Files in `src/icons/` begin with either `<svg` (bytes `3C 73 76`) or `<?xml` (bytes `3C 3F 78`). No BOMs were detected.

## Accessibility

None of the inspected icons contain a `<title>` element or `aria-label` / `aria-hidden` attribute:

- `darkswitch.svg`: no title, no aria attributes
- `recordingswitch.svg`: no title, no aria attributes
- `play.svg`: no title, no aria attributes

Because these SVGs are injected into parent elements (`<span id="darkswitch">`, `<div id="playpausebutton">`) that already have tooltips or visual context, the missing titles may not cause accessibility failures. However, screen readers may announce the SVG as an unlabeled graphic.

## Theme compatibility

None of the inspected icons use `currentColor` for fill or stroke. Colour is controlled by CSS rules on the parent container:

- `#darkswitch path { stroke: var(--color-title); }`
- `#scoreswitch path, #recordingswitch path { fill: var(--color-title); }`

This works because the icons are simple line or path graphics that inherit styling from the parent. If any icon were to use inline `fill` or `stroke` attributes, the CSS override would fail.

## ID collisions

`play.svg` contains `id="play"`. When multiple instances of the same SVG are inlined on a page, duplicate IDs can cause rendering or DOM query issues. In this case, `play.svg` is only inserted once into `#playpausebutton`, so the collision risk is low.

No other IDs were detected in the inspected icon files.

## Refactor items

1. **Delete unused SVGs.** `src/svg/bits.svg` and `src/svg/spem.svg` are dead data. `spem.svg` alone consumes 1.7 MB of repo space. If they are retained for a future feature, document the intended use; otherwise delete them.

   **Status:** Fixed in PR #213.

2. **Add accessibility attributes.** Add `aria-hidden="true"` to decorative icons (darkswitch, recordingswitch, scoreswitch, loading, pause, play) since their parent elements provide equivalent text context via tooltips. If any icon needs to be independently meaningful, add a `<title>` element.

3. **Verify inline colour overrides.** Confirm that no icon uses hard-coded `fill` or `stroke` attributes that would override the parent CSS. A quick audit of each icon's path attributes would suffice.

## Investigation items

1. **`spem.svg` purpose.**
**Investigation document:** `scripts/investigations/svg-spemsvg-purpose.md` (status: unprocessed) This 1.7 MB file contains a full score SVG with a 5.5 metre width. Was it an experiment in single-page score rendering? Is it referenced by a feature branch or a planned enhancement? If not, it should be removed.

2. **`bits.svg` purpose.**
**Investigation document:** `scripts/investigations/svg-bitssvg-purpose.md` (status: unprocessed) The filename suggests it may contain small UI chrome elements (scrollbars, splitters, etc.). If it is obsolete, it should be removed.

3. **Icon colour hard-coding.**
**Investigation document:** `scripts/investigations/svg-icon-colour-hard-coding.md` (status: unprocessed) A systematic check of all icon files for inline `fill` or `stroke` attributes would confirm whether the parent CSS colour strategy is robust.

## Already tracked

- Ticket #90 — "Better font/graphic for Spem Player title" (Done). This added the `Macondo Swash Caps` font and may have touched the logo SVG.
- Ticket #155 — "Add Prettier for automatic code formatting" (Done). This may have reformatted SVG files but does not affect their content.
- Workbench #41 — spem.svg purpose.
- Workbench #42 — bits.svg purpose.
