# Refactor Report — SVG Icons

- **Generated:** 2026-06-12 09:09 UTC
- **Updated:** 2026-06-12 09:09 UTC
- **Commit:** `22085b1`
- **Scope:** `packages/pwa/src/icons/*.svg`, `packages/pwa/public/master-icon.svg`

## Summary

- Defects: 0
- Tech Debt: 8
- Investigations: 1
- False Positives: 0
- Dispositions: open 9, fixed 0, accepted 0, resolved 0
- Bugs filed: 0
- Audited: 2026-06-12

## Group-level summary

The application uses seven SVG icon files in `packages/pwa/src/icons/` that are consumed by the UI.
`packages/pwa/index.ts` injects four toggle icons (`darkswitch`, `recordingswitch`, `scoreswitch`,
`feedback`) into DOM elements. `MusicControls.ts` injects three playback icons
(`play`, `pause`, `loading`) into `#playpausebutton`.

`packages/pwa/public/master-icon.svg` is referenced in `packages/pwa/index.html` as the header logo.
The `src/svg/` directory previously contained unused files (`bits.svg`,
`spem.svg`) which have since been removed.

The icon set lacks consistency in XML structure, colour strategy, and markup
hygiene. Some icons carry hardcoded colours that are overridden by CSS; others
rely entirely on CSS with no fallback attributes. No icon uses `currentColor`
for theme adaptability.

## File inventory

### Active icons (`packages/pwa/src/icons/`)

- `darkswitch.svg` (864 bytes, UTF-8, last modified 2026-04-30) — Injected into
  `#darkswitch` by `packages/pwa/index.ts`. Two stroke-based paths (`moon-icon`, `sun-icon`).
  `sun-icon` uses `display="none"` and is toggled by JavaScript.

- `feedback.svg` (374 bytes, UTF-8, last modified 2026-05-19) — Injected into
  `#feedback-icon` by `packages/pwa/index.ts`. Stroke-based speech-bubble outline.

- `loading.svg` (276 bytes, UTF-8, last modified 2026-04-29) — Imported by
  `MusicControls.ts`. Circle with `class="path"` for CSS animation.

- `pause.svg` (321 bytes, UTF-8, last modified 2026-04-29) — Imported by
  `MusicControls.ts`. Two vertical bars.

- `play.svg` (725 bytes, UTF-8, last modified 2026-04-29) — Imported by
  `MusicControls.ts`. Single right-pointing triangle.

- `recordingswitch.svg` (2 352 bytes, UTF-8, last modified 2026-04-30) — Injected
  into `#recordingswitch` by `packages/pwa/index.ts`. Complex path with excessive coordinate
  precision.

- `scoreswitch.svg` (813 bytes, UTF-8, last modified 2026-04-30) — Injected into
  `#scoreswitch` by `packages/pwa/index.ts`. Single filled path.

### Active asset (`packages/pwa/public/`)

- `master-icon.svg` (1 241 bytes, UTF-8, last modified 2026-04-29) — Referenced in
  `packages/pwa/index.html` as `<img src="master-icon.svg" class="logo">`.

### Removed assets (`src/svg/` — deleted in PR #213)

- `bits.svg` and `spem.svg` were removed. No references were found at time of
  deletion.

## Static errors

- All inspected files parse as well-formed XML. No BOMs detected.

## Cross-file inconsistencies

### Colour strategy fragmentation

- `recordingswitch.svg` and `scoreswitch.svg` have no colour attributes. They rely
  entirely on CSS (`#recordingswitch path { fill: var(--color-title); }`).

- `darkswitch.svg` and `feedback.svg` set `stroke-width="2"` but omit `stroke`.
  They rely on CSS rules (`#darkswitch path { stroke: var(--color-title); }` and
  `#feedback-trigger svg path { stroke: var(--color-title); }`).

- `pause.svg` and `play.svg` set `stroke="#000000"`. `loading.svg` sets
  `stroke="red"` and `fill="white"`. Only `loading.svg`'s `stroke="red"` is
  overridden in normal operation (by the `@keyframes colors` animation on
  `.path`). The `stroke="#000000"` on `pause.svg`/`play.svg` and `fill="white"`
  on `loading.svg` are not overridden; they render as written. The
  black-on-white play/pause appearance is consistent across themes because
  `#playpausebutton` keeps `background: white` in both light and dark modes.

### XML declaration inconsistency

- `loading.svg`, `pause.svg`, and `play.svg` begin with
  `<?xml version="1.0" encoding="utf-8"?>`. The other four active icons do not.

### Third-party attribution

- `pause.svg` and `play.svg` carry a comment header:
  `<!-- Uploaded to: SVG Repo, www.svgrepo.com, Generator: SVG Repo Mixer Tools -->`.
  No other icon has an attribution comment.

### Hardcoded element IDs

- `darkswitch.svg`: `id="moon-icon"`, `id="sun-icon"`
- `loading.svg`: `id="spinner"`
- `pause.svg`: `id="pause"`
- `play.svg`: `id="play"`

- The `#spinner` ID is referenced by CSS. The other IDs are not referenced in
  source or styles. If multiple instances of any SVG were inlined, the duplicate
  IDs would violate HTML validity.

### Dimension inconsistency

- `loading.svg` declares `width="800px" height="800px"` but is rendered at
  `2rem × 2rem` by CSS. The declared dimensions are misleading.

- `recordingswitch.svg` declares `width="20px" height="20px"` with a
  `viewBox="0 0 256 256"`. The 20 px dimensions are scaled up by CSS to match
  the other toggle icons.

## Defects

None identified.

## Tech Debt

1. **Unify colour strategy.** Remove hardcoded `stroke` and `fill` attributes from `open`
   `pause.svg`, `play.svg`, and `loading.svg`. Either rely entirely on parent CSS
   (like `recordingswitch.svg`) or switch to `currentColor` so icons inherit the
   text colour automatically. Verify each icon renders correctly in both dark and
   light modes after the change.

   Note: play/pause currently rely on `#playpausebutton`'s fixed white background.
   Stripping the hardcoded stroke without also setting `stroke` in
   `#playpausebutton svg` (or rethinking the white background) would inherit
   `color` from the parent text rule and break the icon in dark mode. The
   refactor is design-level, not a pure markup tidy.

2. **Normalize XML declarations.** Either add `<?xml ...?>` to all icons or remove `open`
   it from all. Since these are inlined as strings via `?raw`, the declaration is
   optional but inconsistency is noise.

3. **Remove or consolidate hardcoded IDs.** IDs that are not referenced in CSS or `open`
   JavaScript (`moon-icon`, `sun-icon`, `pause`, `play`) serve no purpose and
   create collision risk. The `sun-icon` ID could be replaced with a class since
   JavaScript toggles its `display` property.

4. **Fix `loading.svg` dimensions.** Replace `width="800px" height="800px"` with `open`
   `width="24" height="24"` (matching the `viewBox` and intended render size) to
   eliminate misleading markup.

5. **Simplify `recordingswitch.svg` path.** The path contains excessive decimal `open`
   precision (e.g., `71.99316`, `13.65674`) and redundant segments. At 2 352 bytes
   it is the largest icon by a wide margin. Running it through an SVG optimiser
   (such as `svgo`) would reduce file size and improve readability.

6. **Add `aria-hidden="true"` to decorative icons.** The toggle and playback icons `open`
   are decorative — their parent elements provide text context via tooltips or
   visual position. Adding `aria-hidden="true"` prevents screen readers from
   announcing unlabeled graphics.

7. **Replace `pause.svg` and `play.svg` with original or clearly-licensed alternatives.** `open`
   Investigation confirmed the SVG Repo attribution comment does not trace to a
   specific licence page. While SVG Repo's default terms are permissive, the
   provenance is insufficient for an MIT-licensed project. Replace both icons
   with original equivalents or assets from a source with an explicit public-domain
   or MIT-compatible licence.

8. **Delete unused SVGs.** `src/svg/bits.svg` and `src/svg/spem.svg` are dead data. `open`
   `spem.svg` alone consumes 1.7 MB of repo space.

   **Status:** Fixed in PR #213.

## Investigations

1. **SVG Repo licence provenance for `pause.svg` and `play.svg`.** `open`
   These files carry an SVG Repo attribution comment. The SVG Repo licence terms
   for the specific assets must be verified to ensure compliance with the
   project's MIT licence. If the assets require attribution or have restrictions,
   the project documentation or source comments should be updated accordingly.

   **Resolved 2026-05-29:** Refactor — replace both icons with original or
   clearly-licensed alternatives. The SVG Repo comment does not identify the
   original author or a specific licence page, so provenance cannot be verified.
   Tracked as Item [#186](https://github.com/wainwright1000/spem-tools/issues/186).

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#90](https://github.com/wainwmr/spem-player/issues/90) — (closed — completed) "Better font/graphic for Spem Player title" (Done).
- [#155](https://github.com/wainwmr/spem-player/issues/155) — (closed — completed) "Add Prettier for automatic code formatting" (Done).
- [#268](https://github.com/wainwmr/spem-player/issues/268) — (closed — completed) "build: deduplicate SVG paths with defs and use to reduce file size" (Review). This concerns score SVGs, not icon SVGs.
- Item [#41](https://github.com/wainwright1000/spem-tools/issues/41) — (closed — completed) `spem.svg` purpose.
- Item [#42](https://github.com/wainwright1000/spem-tools/issues/42) — (closed — completed) `bits.svg` purpose.
- Item [#43](https://github.com/wainwright1000/spem-tools/issues/43) — (closed — completed) Icon colour hard-coding (confirmed by this audit).
- Item [#186](https://github.com/wainwright1000/spem-tools/issues/186) — (closed — completed) SVG Repo licence provenance for pause.svg and play.svg.
