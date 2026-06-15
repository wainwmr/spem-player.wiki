# Refactor Report: `packages/pwa/src/scss/style.scss`

- **Generated:** 2026-06-11 21:28 UTC
- **Updated:** 2026-06-15
- **Commit:** `96cfce4`
- **Scope:** `packages/pwa/src/scss/style.scss`
- **Target file hash:** `014f72ae14e8e79631d77d2e9650502edf608159e8d9c067d9ad1d86291aaabb`

## Summary

- Defects: 0
- Tech Debt: 5
- Investigations: 0
- False Positives: 0
- Dispositions: open 5, fixed 0, accepted 0, resolved 0
- Bugs filed: 1
- Audited: 2026-06-11

## File-level summary

`packages/pwa/src/scss/style.scss` is the sole SCSS source file. It is imported by `packages/pwa/index.ts` and compiled by Vite at build and dev time. It defines CSS custom properties for the dark/light theme, layout for custom elements (`music-score`, `music-canvas`, `music-controls`, `music-canvas-watcher`), header and help panel styling, spinner animations, the feedback modal, the star-rating widget, and the PWA update toast. No other SCSS or CSS source files exist.

Consumption path: imported by `packages/pwa/index.ts`; Vite processes it into the bundled CSS.

## Code character

- Single monolithic file (752 lines) with no modular splitting.
- Deep nesting (up to 4 levels inside `music-score` and `#feedback-modal`).
- Mix of element selectors (`header`, `body`), ID selectors (`#backdrop`), and class selectors (`.star-rating`).
- Four separate `body` rule blocks that could be consolidated.
- Some dead code (duplicate `height` on `music-score`, stale `// BUG` comment, large commented-out `.button` block).
- SCSS variables (`$offset`, `$duration`) used only for spinner animations.

## Markers and attack vectors

- **BUG** (line 358): `// BUG: looks ugly when Bar wraps to next line` — references [#99](https://github.com/wainwmr/spem-player/issues/99), closed as "Can't reproduce" but comment remains.
- **BUG** (lines 225, 652, 693): Three selectors used `color: var(--color-background)` as a foreground colour, invisible in light mode. **Fixed in [#569](https://github.com/wainwmr/spem-player/issues/569):** a new `--color-on-light` variable (stays dark across themes) replaces `--color-background` on `#help a`, the feedback submit/cancel buttons, and the star-rating labels. Regression covered by `packages/pwa/e2e/lightmode-contrast.spec.ts`.
- **DEAD CODE** (lines 272, 283): `music-score` declares `height: 50%` then overrides it with `height: 350px`.
- **DEAD CODE** (lines 425-444): Large commented-out `.button` block.
- **UNUSED CLASS** (line 51 in `packages/pwa/index.html`): `<header class="header">` — `.header` is not targeted in the SCSS.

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

Three light-mode contrast failures identified by `probes/probe-scss-contrast.cjs` (**all fixed in [#569](https://github.com/wainwmr/spem-player/issues/569)** via the `--color-on-light` variable):

1. `#help a` (line 225): white (`#ffffff`) on light blue (`#abcced`) = 1.67:1.
2. `.star-rating label` (line 693): white at 40% opacity on light blue = 1.67:1.
3. `.feedback-actions button[type="button"]` (line 652): white on transparent over light blue = 1.67:1.

All fail WCAG AA (4.5:1 for normal text, 3:1 for large text/UI components).

## Defects

None identified.

## Tech Debt

1. **Remove dead `height` on `music-score`.** Line 272 sets `height: 50%;` but line 283 overrides it with `height: 350px;`. Remove the dead value. `open`

2. **Collapse `border-*` properties on `music-score`.** Lines 280-282 use three separate declarations. Collapse to `border: 4px solid hsla(var(--color-c1), 80%, 55%, 1);`. `open`

3. **Remove stale `// BUG` comment.** Line 358 references [#99](https://github.com/wainwmr/spem-player/issues/99), closed as "Can't reproduce". The comment is misleading. `open`

4. **Remove redundant `class="header"`.** The `<header>` element in `packages/pwa/index.html` has `class="header"` but the SCSS uses the element selector `header`. Remove the unused class. `open`

5. **Remove commented-out `.button` block.** Lines 425-444 contain a large block of commented-out CSS for an old play/pause button design. Delete it. `open`

## Investigations

None identified.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#90](https://github.com/wainwmr/spem-player/issues/90) — (closed — completed) "Better font/graphic for Spem Player title".
- [#155](https://github.com/wainwmr/spem-player/issues/155) — (closed — completed) "Add Prettier for automatic code formatting".
- [#316](https://github.com/wainwmr/spem-player/issues/316) — (closed — completed) "Unquoted font name Helvetica neue prevents correct font matching".
- [#334](https://github.com/wainwmr/spem-player/issues/334) — (closed — completed) "Tooltip in header is not centered under its icon".
- [#569](https://github.com/wainwmr/spem-player/issues/569) — (closed — completed) "Light mode makes help links and feedback controls invisible".
