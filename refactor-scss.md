- **Generated:** 2026-05-04 09:18 local time
- **Updated:** 2026-05-12 22:45:56
- **Commit:** `ec8ce9f`
- **Scope:** `src/scss/style.scss` (active source), `src/scss/style.css` and `src/scss/style.css.map` (deleted in #194)

## Summary

- Refactor items: 4
- Investigation items: 3
- Bugs filed: 0
- Audited: 2026-05-20

## Group-level summary

The application has one SCSS source file (`style.scss`) that is imported by `index.ts` and compiled by Vite at build time. Two generated artifacts (`style.css` and `style.css.map`) are also present in `src/scss/` but are stale and structurally diverged from the source. The CSS has a different theme architecture (light-mode default with `prefers-color-scheme` media query) than the SCSS (dark-mode default with `.light-theme` override).

Additionally, `index.html` contains invalid markup: a `<style>` element with a `src` attribute, which browsers ignore.

## File inventory

- `src/scss/style.scss` (10 004 bytes, UTF-8, last modified 2026-05-12 22:45) — Source of truth. Imported by `index.ts` via Vite. Defines dark mode as default, light mode via `body.light-theme`.
- `src/scss/style.css` (10 629 bytes, UTF-8, last modified 2026-05-03 00:47) — Generated artifact. **Stale by ~14 hours.** Structurally diverged from SCSS: uses light mode as default, dark mode via `body.dark-theme`, and includes `@media (prefers-color-scheme: dark)`.
- `src/scss/style.css.map` (4 162 bytes, UTF-8, last modified 2026-04-29 16:59) — Generated source map. **Stale by ~4 days.** Likely invalid for the current SCSS.

## Static errors

### Invalid HTML in `index.html`

Line 18 of `index.html` contains:

```html
<style src="src/scss/style.scss"></style>
```

The `<style>` element does not support a `src` attribute per the HTML specification. Browsers ignore this attribute, so the SCSS is not loaded via this tag. The actual loading happens through `index.ts` (`import './src/scss/style.scss'`), which Vite processes correctly. The invalid `<style>` tag is harmless but incorrect and may confuse developers or future tools.

### Generated artifact desync

The SCSS was last edited on 2026-05-03 at 14:51. The CSS was generated on 2026-05-03 at 00:47, approximately 14 hours earlier. The source map is even older (2026-04-29). Both artifacts do not reflect the latest SCSS content.

### Theme architecture divergence

The SCSS and CSS have inverted default themes:

**SCSS (`style.scss`):**

- `body` = dark mode
- `body.light-theme` = light mode override

**CSS (`style.css`):**

- `body` = light mode
- `body.dark-theme` = dark mode override
- `@media (prefers-color-scheme: dark)` = auto-detect dark mode at OS level

This means the CSS cannot have been generated from the current SCSS. Either:

- The CSS was generated from an older version of the SCSS that had a different architecture, or
- The CSS was hand-edited after generation.

The application code (`MusicCanvas.ts`) checks for `document.body.classList.contains("light-theme")`, which matches the SCSS architecture, not the CSS architecture. If someone were to load the CSS directly (bypassing Vite), the theme logic would behave differently.

## Theme variable analysis

All CSS custom properties defined in `style.scss` are consumed somewhere in the stylesheet:

- `--color-background`, `--color-text`, `--color-title`, `--color-highlight` — used in body and theme overrides
- `--color-border`, `--color-background-lighter`, `--color-active-button`, `--color-score-highlight` — used in buttons, borders, and highlights
- `--color-c1` through `--color-c8` — used in choir colour strokes and animations
- `--font` — used in `music-score svg text`

No orphan CSS custom properties were identified.

## Selector usage

The SCSS contains selectors that target elements present in `index.html` and custom elements:

- `header`, `.title-group`, `.logo`, `.title`, `#info`, `.help-button`, `.tooltip`, `.tooltiptext`, `.header-spacer` — all present in `index.html`
- `#help`, `table`, `th`, `td`, `em`, `p`, `a`, `#recordings`, `.help-footer`, `.bmc-wrapper`, `.copyright`, `.version` — all present in `#help` markup
- `.viewportDiv`, `#backdrop`, `.split-container`, `music-score`, `music-canvas`, `.splitter` — present in `index.html`
- `music-controls`, `#playpausebutton`, `#spinner`, `.path`, `label`, `input`, `select` — present in `MusicControls.ts` (rendered DOM)
- `music-canvas-watcher`, `.statusspacer` — present in `MusicCanvasWatcher.ts`
- `.hide` — dynamically added/removed by `MusicCanvasWatcher.ts`

**One potential unused class:** The `<header>` element in `index.html` has `class="header"`, but the SCSS uses the element selector `header` rather than `.header`. The class attribute may be redundant.

## Generated artifact integrity

The CSS contains vendor prefixes (`-webkit-`, `-moz-`, `-ms-`) that are absent from the SCSS. This is normal for generated CSS (autoprefixer), but the presence of these prefixes combined with the theme architecture divergence confirms that the CSS was generated by a tool chain, then possibly modified, or generated from a different source version.

The source map (`style.css.map`) is four days older than the CSS and cannot be valid for either the current SCSS or the current CSS.

## Refactor items

1. **Remove or fix the invalid `<style src>` tag.** Either delete the line from `index.html` or replace it with a `<link rel="stylesheet">` if a direct CSS link is desired. The current form is non-standard and misleading.

   **Status:** Fixed in PR #213.

2. **Delete stale generated files.** `style.css` and `style.css.map` are stale and structurally diverged. Since Vite compiles `style.scss` on demand during development and at build time, the generated files in `src/scss/` serve no purpose and create confusion. If they must be retained for a specific reason, document that reason in a README.

   **Status:** Fixed in PR #213. Added `.gitignore` entries to prevent re-commit.

3. **Investigate theme architecture history.** Determine whether the CSS's inverted theme architecture (`light` default + `prefers-color-scheme`) was ever intentional. If it represents a planned feature (OS-level dark mode detection), that feature should be ported into the SCSS source. If it represents an abandoned experiment, the CSS should be regenerated from the current SCSS to confirm parity.

4. **Remove redundant `class="header"`.** If `.header` is not used in CSS or JS, remove the class from the `<header>` element in `index.html`.

## Investigation items

1. **CSS provenance.**
**Investigation document:** `scripts/investigations/scss-css-provenance.md` (status: unprocessed) The CSS's `@media (prefers-color-scheme: dark)` block and inverted theme defaults are not present in the SCSS. Was this CSS generated from an earlier commit, or was it hand-edited? A `git diff` between an old generated CSS and the current file would clarify.

2. **Source map validity.**
**Investigation document:** `scripts/investigations/scss-source-map-validity.md` (status: unprocessed) `style.css.map` is four days old. Does any tool or debugger currently rely on it? Vite generates its own source maps during dev, so the committed `.map` file is likely unused.

3. **Autoprefixer configuration.**
**Investigation document:** `scripts/investigations/scss-autoprefixer-configuration.md` (status: unprocessed) The CSS contains extensive vendor prefixes. Are these produced by a PostCSS/autoprefixer step configured in Vite, or were they added manually? Checking `vite.config.ts` and `package.json` for PostCSS plugins would answer this.

## Already tracked

- [#90](https://github.com/wainwmr/spem-player/issues/90) — (closed — completed) "Better font/graphic for Spem Player title" (likely Done or Ready for Main). This affected header styling and logo sizing.
- [#155](https://github.com/wainwmr/spem-player/issues/155) — (closed — completed) "Add Prettier for automatic code formatting" (Done). This may have touched the SCSS but does not explain the CSS divergence.
- Item [#67](https://github.com/wainwright1000/spem-tools/issues/67) — (Todo) CSS provenance.
