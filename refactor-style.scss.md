# Refactor Report: `packages/pwa/src/scss/style.scss`

- **Generated:** 2026-06-11 21:28 UTC
- **Updated:** 2026-06-19
- **Commit:** `779e912`
- **Scope:** `packages/pwa/src/scss/style.scss`
- **Target file hash:** `c82a47790cdcef1e3df2ff071b728e9546ca20650873365c7a35b293d25af618`

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 5
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Audited: 2026-06-19
- BT-v2 reclassified: 2026-06-17
- bh3 perf-lens pass: 2026-06-19 (CLAUDE) — no continuous-repaint biggie; the only `infinite` animations are the load spinner (`#spinner` / `.path`), dormant while `display:none`. 5 items confirmed RR-only; 0 new tickets.

## File-level summary

`packages/pwa/src/scss/style.scss` is the sole SCSS source file. It is imported by `packages/pwa/index.ts` and compiled by Vite at build and dev time. It defines CSS custom properties for the dark/light theme, layout for custom elements (`music-score`, `music-canvas`, `music-controls`, `music-canvas-watcher`), header and help panel styling, spinner animations, the feedback modal, the star-rating widget, and the PWA update toast. No other SCSS or CSS source files exist.

Consumption path: imported by `packages/pwa/index.ts`; Vite processes it into the bundled CSS.

## Code character

- Single monolithic file (771 lines) with no modular splitting.
- Deep nesting (up to 4 levels inside `music-score` and `#feedback-modal`).
- Mix of element selectors (`header`, `body`), ID selectors (`#backdrop`), and class selectors (`.star-rating`).
- Four separate `body` rule blocks that could be consolidated.
- Some dead code (duplicate `height` on `music-score`, stale `// BUG` comment, large commented-out `.button` block).
- SCSS variables (`$offset`, `$duration`) used only for spinner animations.

## Markers and attack vectors

- **BUG** (line 377): `// BUG: looks ugly when Bar wraps to next line` — references [#99](https://github.com/wainwmr/spem-player/issues/99), closed as "Can't reproduce" but comment remains. Tracked as Tech Debt #3.
- **DEAD CODE** (lines 291, 302): `music-score` declares `height: 50%` then overrides it with `height: 350px`. Tracked as Tech Debt #1.
- **DEAD CODE** (lines 444-463): Large commented-out `.button` block. Tracked as Tech Debt #5.
- **UNUSED CLASS** (line 51 in `packages/pwa/index.html`): `<header class="header">` — `.header` is not targeted in the SCSS. Tracked as Tech Debt #4.

## Test coverage

No direct SCSS unit tests exist. Visual regression is covered indirectly by Playwright e2e tests. The build pipeline compiles the SCSS; compilation errors would fail `npm run build`.

Must test:

- Build succeeds without SCSS compilation warnings.
- Feedback modal renders correctly at mobile viewport widths.
- Help links, star-rating stars, and feedback buttons are visible in both dark and light mode.

Skip:

- Pixel-perfect colour matching (too brittle across browsers).

## Call frequency

The SCSS is compiled once per `npm run build` invocation and once when the Vite dev server starts. In production, the compiled CSS is loaded once per page load. No runtime recompilation occurs.

Import path: `packages/pwa/index.ts` imports `./src/scss/style.scss`, which triggers Vite's Sass compilation. The compiled CSS is injected into the DOM as a `<style>` block. Event handlers in `MusicControls.ts` and `MusicCanvas.ts` may trigger class changes that invoke CSS transitions defined in this file.

## Static analysis findings

Three light-mode contrast failures were identified by `probes/probe-scss-contrast.cjs` and **fixed in [#569](https://github.com/wainwmr/spem-player/issues/569)** via the `--color-on-light` variable:

1. `#help a` (line 225): white (`#ffffff`) on light blue (`#abcced`) = 1.67:1.
2. `.star-rating label` (line 693): white at 40% opacity on light blue = 1.67:1.
3. `.feedback-actions button[type="button"]` (line 652): white on transparent over light blue = 1.67:1.

All previously failed WCAG AA (4.5:1 for normal text, 3:1 for large text/UI components). Current source uses `--color-on-light` for these elements.

## Defects

None identified.

## Tech Debt

1. Remove dead `height` on `music-score`. Line 291 sets `height: 50%;` but line 302 overrides it with `height: 350px;`. Remove the dead value. (Dead code; RR-only — trivial.)
2. Collapse `border-*` properties on `music-score`. Lines 299-301 use three separate declarations. Collapse to `border: 4px solid hsla(var(--color-c1), 80%, 55%, 1);`. (Style; RR-only — trivial.)
3. Remove stale `// BUG` comment. Line 377 references [#99](https://github.com/wainwmr/spem-player/issues/99), closed as "Can't reproduce". The comment is misleading. (Clarity; RR-only — trivial.)
4. Remove redundant `class="header"`. The `<header>` element in `packages/pwa/index.html` has `class="header"` but the SCSS uses the element selector `header`. Remove the unused class. (Clarity; RR-only — trivial.)
5. Remove commented-out `.button` block. Lines 444-463 contain a large block of commented-out CSS for an old play/pause button design. Delete it. (Dead code; RR-only — small.)

## Investigations

None identified.

## Known / Yeah-We-Know

None identified.

## Resolved

### Previously tracked

- [#90](https://github.com/wainwmr/spem-player/issues/90) — (closed — completed) "Better font/graphic for Spem Player title".
- [#155](https://github.com/wainwmr/spem-player/issues/155) — (closed — completed) "Add Prettier for automatic code formatting".
- [#316](https://github.com/wainwmr/spem-player/issues/316) — (closed — completed) "Unquoted font name Helvetica neue prevents correct font matching".
- [#334](https://github.com/wainwmr/spem-player/issues/334) — (closed — completed) "Tooltip in header is not centered under its icon".
- [#569](https://github.com/wainwmr/spem-player/issues/569) — (closed — completed) "Light mode makes help links and feedback controls invisible". Fixed by introducing `--color-on-light` and applying it to `#help a`, feedback submit/cancel buttons, and star-rating labels. Regression covered by `packages/pwa/e2e/lightmode-contrast.spec.ts`.
