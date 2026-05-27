- **Generated:** 2026-05-04 09:18 local time
- **Updated:** 2026-05-24
- **Commit:** `451ee0e`
- **Scope:** `src/scss/style.scss`
- **Target file hash:** `9ccc4340b1883926b981881cf9b1892d3cce04cc89483b105afacef13c8f5473`

## Summary

- Refactor items: 5
- Investigation items: 3
- Bugs filed: 2
- Audited: 2026-05-24

## File-level summary

`src/scss/style.scss` is the sole SCSS source file. It is imported by `index.ts` and compiled by Vite at build and dev time. It defines CSS custom properties for the dark/light theme, layout for custom elements (`music-score`, `music-canvas`, `music-controls`, `music-canvas-watcher`), header and help panel styling, spinner animations, and the feedback modal introduced in #175. No other SCSS or CSS source files exist.

Consumption path: imported by `index.ts`; Vite processes it into the bundled CSS.

## Code character

- Single monolithic file (686 lines) with no modular splitting
- Deep nesting (up to 4 levels inside `music-score` and `#feedback-modal`)
- Mix of element selectors (`header`, `body`), ID selectors (`#backdrop`), and class selectors (`.star-rating`)
- Four separate `body` rule blocks that could be consolidated
- Some dead code (duplicate `height` on `music-score`, stale `// BUG` comment)
- SCSS variables (`$offset`, `$duration`) used only for spinner animations

## Markers and attack vectors

- **BUG** (line 7): `font-family: Helvetica neue;` — unquoted font name prevents browsers from matching `Helvetica Neue`
- **BUG** (line 181): `margin-left: -120px` on a 120px-wide tooltip with `left: 50%` does not center the tooltip under its parent icon. Filed as [#334](https://github.com/wainwmr/spem-player/issues/334).
- **BUG** (line 361): `// BUG: looks ugly when Bar wraps to next line` — references [#99](https://github.com/wainwmr/spem-player/issues/99), closed as "Can't reproduce" but comment remains
- **DEAD CODE** (lines 275, 286): `music-score` declares `height: 50%` then overrides it with `height: 350px`
- **UNUSED CLASS** (line ~2084 in `index.html`): `<header class="header">` — `.header` is not targeted in the SCSS

## Test coverage

No direct SCSS unit tests exist. Visual regression is covered indirectly by Playwright e2e tests. The build pipeline compiles the SCSS; compilation errors would fail `npm run build`.

Must test:

- Build succeeds without SCSS compilation warnings
- Compiled CSS contains quoted font names after fix
- Feedback modal renders correctly at mobile viewport widths

Skip:

- Pixel-perfect colour matching (too brittle across browsers)

## Call frequency

The SCSS is compiled once per `npm run build` invocation and once when the Vite dev server starts. In production, the compiled CSS is loaded once per page load. No runtime recompilation occurs.

Import path: `index.ts` imports `./src/scss/style.scss`, which triggers Vite's Sass compilation. The compiled CSS is injected into the DOM as a `<style>` block. Event handlers in `MusicControls.ts` and `MusicCanvas.ts` may trigger class changes that invoke CSS transitions defined in this file.

## Refactor items

1. **Quote the font name.** Line 7: `font-family: Helvetica neue;` should be `font-family: "Helvetica Neue", Helvetica, Arial, sans-serif;`.

   **Status:** Filed as [#316](https://github.com/wainwmr/spem-player/issues/316).

2. **Remove dead `height` on `music-score`.** Line 275 sets `height: 50%;` but line 286 overrides it with `height: 350px;`. Remove the dead value.

3. **Collapse `border-*` properties on `music-score`.** Lines 283-285 use three separate declarations. Collapse to `border: 4px solid hsla(var(--color-c1), 80%, 55%, 1);`.

4. **Remove stale `// BUG` comment.** Line 361 references [#99](https://github.com/wainwmr/spem-player/issues/99), closed as "Can't reproduce". The comment is misleading.

5. **Remove redundant `class="header"`.** The `<header>` element in `index.html` has `class="header"` but the SCSS uses the element selector `header`. Remove the unused class.

## Investigation items

1. **CSS provenance.**
   Previously committed `style.css` contained `@media (prefers-color-scheme: dark)` and inverted theme defaults not present in the SCSS. Was it generated from an older commit or hand-edited? Investigation document: `scripts/investigations/scss-css-provenance.md` (status: resolved).

   **Resolved 2026-05-27:** False positive. The deleted `style.css` (removed in commit `9d4fc12`, "cleanup: remove dead assets and stale generated files (#194)") was never loaded at runtime — the only index.html reference was an invalid `<style src="src/scss/style.scss"></style>` tag (`<style>` does not accept `src`), removed in the same commit. The real CSS comes from Vite compiling `style.scss`. The provenance question is moot because the deleted file's contents had no runtime effect. Tracked as Item [#67](https://github.com/wainwright1000/spem-tools/issues/67).

2. **Autoprefixer configuration.**
   The deleted `style.css` contained vendor prefixes. Are these produced by a PostCSS/autoprefixer step in Vite, or were they added manually? Investigation document: `scripts/investigations/scss-autoprefixer-configuration.md` (status: resolved).

   **Resolved 2026-05-27:** False positive. Autoprefixer is configured and active: `.postcssrc.json` at repo root declares `{"plugins": {"autoprefixer": {}}}` (Vite reads PostCSS config automatically), and `autoprefixer ^10.4.21` is a `package.json` dependency. Commit history (`8d2b1d6` → `99516b1` → `a624e38`) shows the wiring was migrated from Live SASS compiler to Vite. Vendor prefixes in the runtime CSS are autoprefixer-generated. Tracked as Item [#69](https://github.com/wainwright1000/spem-tools/issues/69).

3. **Issue #99 closure.**
   [#99](https://github.com/wainwmr/spem-player/issues/99) was closed as "Can't reproduce" but `.footer` still has `flex-wrap: wrap` and the bug comment remains. Was the reproduction viewport wide enough to avoid wrapping?

## Already tracked

- [#90](https://github.com/wainwmr/spem-player/issues/90) — (closed — completed) "Better font/graphic for Spem Player title".
- [#155](https://github.com/wainwmr/spem-player/issues/155) — (closed — completed) "Add Prettier for automatic code formatting".
- [#316](https://github.com/wainwmr/spem-player/issues/316) — (closed — completed) "Unquoted font name Helvetica neue prevents correct font matching".
- [#334](https://github.com/wainwmr/spem-player/issues/334) — (closed — completed) "Tooltip in header is not centered under its icon".
