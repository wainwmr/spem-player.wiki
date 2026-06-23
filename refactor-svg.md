# Refactor Report — SVG Icons

- **Generated:** 2026-06-12 09:09 UTC
- **Updated:** 2026-06-23 18:03 UTC
- **Commit:** `22085b1`
- **Scope:** `packages/pwa/src/icons/*.svg`, `packages/pwa/public/master-icon.svg`

## Summary

- Defects: 0
- Tech Debt: 6
- Investigations: 0
- False Positives: 1
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-06-23
- BT-v2 reclassified: 2026-06-17

## Group-level summary

The application uses eight SVG icon files in `packages/pwa/src/icons/` that are consumed by the UI (seven at this report's first audit; `help.svg` added since).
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

- `pause.svg` (186 bytes, UTF-8) — Imported by `MusicControls.ts`. Two vertical
  bars. In-house since [#643](https://github.com/wainwmr/spem-player/issues/643) (PR #672).

- `play.svg` (183 bytes, UTF-8) — Imported by `MusicControls.ts`. Single
  right-pointing triangle. In-house since [#643](https://github.com/wainwmr/spem-player/issues/643) (PR #672).

- `recordingswitch.svg` (2 352 bytes, UTF-8, last modified 2026-04-30) — Injected
  into `#recordingswitch` by `packages/pwa/index.ts`. Complex path with excessive coordinate
  precision.

- `scoreswitch.svg` (813 bytes, UTF-8, last modified 2026-04-30) — Injected into
  `#scoreswitch` by `packages/pwa/index.ts`. Single filled path.

- `help.svg` — Injected into `#help-icon` by `packages/pwa/index.ts`. (Added since
  this report's first audit; noted at the 2026-06-17 BT-v2 sweep. Not separately
  re-classified — its markup-hygiene profile matches the cluster above.)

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
  No other icon has an attribution comment. **Resolved by [#643](https://github.com/wainwmr/spem-player/issues/643)** (merged PR #672): play.svg/pause.svg are now in-house icons — the SVG-Repo provenance comment and the related provenance-hygiene finding are gone.

### Hardcoded element IDs

- `darkswitch.svg`: `id="moon-icon"`, `id="sun-icon"`
- `loading.svg`: `id="spinner"`
- `pause.svg`: `id="pause"`
- `play.svg`: `id="play"`

- The `#spinner` ID is referenced by CSS, `moon-icon` / `sun-icon` are
  referenced by `packages/pwa/index.ts` (the dark-mode toggle uses
  `getElementById("moon-icon")` / `getElementById("sun-icon")`, lines 479/482),
  and `pause` / `play` are referenced by
  `packages/pwa/src/test/controls.test.ts` (lines 137-143). If multiple
  instances of any SVG were inlined, duplicate IDs would violate HTML validity.

### Dimension inconsistency

- `loading.svg` declares `width="800px" height="800px"` but is rendered at
  `2rem × 2rem` by CSS. The declared dimensions are misleading.

- `recordingswitch.svg` declares `width="20px" height="20px"` with a
  `viewBox="0 0 256 256"`. The 20 px dimensions are scaled up by CSS to match
  the other toggle icons.

## Defects

None identified.

## Tech Debt

**BT-v2 reclassification 2026-06-17.** Re-judged against the current icon files
and their consumers. These are user-facing assets, so a real-and-broken finding
would be a **Bug** — but none is broken: every icon renders correctly in both
themes today (the report's own colour analysis confirms it). All are markup /
a11y / provenance hygiene, RR-only under the worth-the-cost rule (#484). **Two
changes:** old item 8 (delete `bits.svg`/`spem.svg`) is **Resolved** — no
`src/svg/` directory remains (removed in PR #213); and old item 3's
recommendation to drop the `moon-icon`/`sun-icon` IDs is a **False Positive** —
they are load-bearing (`index.ts` toggles dark mode via
`getElementById("moon-icon")` / `getElementById("sun-icon")`). **Surfaced for the
coherent-unit gate:** items 1-6 form one "icon markup cleanup" unit. (Former item 7
— pause/play licensing — is now **Resolved** by
[#643](https://github.com/wainwmr/spem-player/issues/643) (PR #672): both icons are
in-house and the SVG-Repo comment is gone; moved to Resolved.) My verdict on the
remaining items is RR-only ride-along. (Inventory note: an eighth icon, `help.svg`,
now exists — see File inventory.)

1. **Unify colour strategy.** Rely on parent CSS (like `recordingswitch.svg`) or `currentColor` for `pause.svg`, `play.svg`, and `loading.svg` instead of hardcoded `stroke`/`fill`. **BT-v2:** RR-only — not broken (the icons render correctly; play/pause depend on `#playpausebutton`'s fixed white background, consistent across themes). Stripping the hardcoded stroke naively would break dark mode, so the refactor is design-level, not a pure tidy; no ticket.

2. **Normalize XML declarations.** Add `<?xml ...?>` to all icons or none (it is optional for `?raw` inlining; the inconsistency is noise). **BT-v2:** RR-only — Q6 consistency, trivial.

3. **Review the `pause` / `play` element IDs.** `id="pause"` and `id="play"` are referenced by `packages/pwa/src/test/controls.test.ts` (lines 137-143) but not by production CSS or TS, so they are a theoretical collision risk if an icon were inlined twice. **BT-v2:** RR-only — Q6 simplify, trivial. **Correction:** `moon-icon`/`sun-icon` (and `#spinner`) are NOT dead — they are referenced by `index.ts` / CSS; removing them would break the dark-mode toggle (see False Positives).

4. **Fix `loading.svg` dimensions.** Replace `width="800px" height="800px"` with `width="24" height="24"` (matching the `viewBox`). **BT-v2:** RR-only — not broken (CSS renders it at 2rem); Q6/Q7, trivial.

5. **Simplify `recordingswitch.svg` path.** Run it through an optimiser (such as `svgo`) to cut excessive coordinate precision (it is the largest icon at ~2.3 KB). **BT-v2:** RR-only — Q5 bundle-size win is marginal (~1 KB on one icon, not discernible) / Q6 readability; no ticket.

6. **Add `aria-hidden="true"` to decorative icons.** The toggle and playback icons are decorative; their parents carry the text context via tooltips/position. **BT-v2:** RR-only — Q7 a11y, trivial.

(Former item 7 — replace `pause.svg`/`play.svg` with clearly-licensed alternatives — is **Resolved** by [#643](https://github.com/wainwmr/spem-player/issues/643) (PR #672); see Resolved. The residual hardcoded `stroke="#000000"` on those icons is the colour-strategy point of item 1, not a licensing matter.)

## Investigations

None. (Former I1 — SVG Repo licence provenance for `pause.svg`/`play.svg` — is resolved: [#643](https://github.com/wainwmr/spem-player/issues/643)/PR #672 replaced both with in-house icons, so there is no SVG-Repo provenance to verify. See Resolved.)

## False Positives

1. **"Remove the `moon-icon` / `sun-icon` IDs"** (a sub-claim of old Tech Debt 3). **False Positive (BT-v2 2026-06-17).** These IDs are load-bearing, not dead: `packages/pwa/index.ts` drives the dark-mode toggle via `getElementById("moon-icon")` and `getElementById("sun-icon")` (lines 479, 482). Removing them would break the toggle. (`#spinner`, referenced by CSS, is likewise not dead.) Only the `pause`/`play` IDs are genuinely unreferenced — kept as Tech Debt 3.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- **Replace `pause.svg`/`play.svg` with clearly-licensed alternatives** (was Tech Debt 7) — **Resolved** by [#643](https://github.com/wainwmr/spem-player/issues/643) (PR #672, commit `1743b00`): both icons replaced with in-house graphics. No SVG-Repo attribution comment remains in any icon on `main` (verified 2026-06-23; files shrank to 186/183 bytes). The licensing/provenance concern is closed; the residual hardcoded `stroke="#000000"` is tracked under Tech Debt 1 (colour strategy), not licensing.
- **Delete unused SVGs** (was Tech Debt 8) — **Resolved**: `src/svg/bits.svg` and `src/svg/spem.svg` (the latter ~1.7 MB) removed in PR #213; no `src/svg/` directory remains on `main` (verified 2026-06-17).
- [#90](https://github.com/wainwmr/spem-player/issues/90) — (closed — completed) "Better font/graphic for Spem Player title" (Done).
- [#155](https://github.com/wainwmr/spem-player/issues/155) — (closed — completed) "Add Prettier for automatic code formatting" (Done).
- [#268](https://github.com/wainwmr/spem-player/issues/268) — (closed — completed) "build: deduplicate SVG paths with defs and use to reduce file size" (Review). This concerns score SVGs, not icon SVGs.
- Item [#41](https://github.com/wainwright1000/spem-tools/issues/41) — (closed — completed) `spem.svg` purpose.
- Item [#42](https://github.com/wainwright1000/spem-tools/issues/42) — (closed — completed) `bits.svg` purpose.
- Item [#43](https://github.com/wainwright1000/spem-tools/issues/43) — (closed — completed) Icon colour hard-coding (confirmed by this audit).
- Item [#186](https://github.com/wainwright1000/spem-tools/issues/186) — (closed — completed) SVG Repo licence provenance for pause.svg and play.svg.
