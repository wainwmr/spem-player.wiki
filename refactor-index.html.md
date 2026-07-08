- **Generated:** 2026-06-11 16:20 UTC
- **Updated:** 2026-06-23 17:48 UTC
- **Commit:** f72f115
- **Target file hash:** b8955eb89a36226320f467c18a9ea2d93e530acbeb5d57d676d38d7868c4200c
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)
- **Scope:** packages/pwa/index.html

## Summary

- Defects: 0
- Tech Debt: 7
- Investigations: 0
- False Positives: 1
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-06-23
- BT-v2 reclassified: 2026-06-17

## File-level summary

`packages/pwa/index.html` (191 lines, 9031 bytes) is the single-page application shell for Spem Player. It defines the document structure, loads stylesheets and module scripts, hosts custom element tags, and contains static content including the help panel, feedback modal, and Netlify form markup.

The file is consumed by Vite during `npm run dev` and `npm run build`. The `html-version` Vite plugin replaces `%VERSION%`, `%YEAR%`, and `%BRANCH%` placeholders at build time. It is never invoked at runtime as a standalone file; the built `dist/index.html` is served by Netlify.

## Code character

High churn with a long history (90+ commits). The dominant risks are:

- **Accumulated debris:** Commented-out code, redundant attributes, and duplicate external scripts have built up over time without cleanup.
- **Accessibility gaps:** Missing semantic landmarks, form grouping issues, and suboptimal script placement.
- **Performance suboptimalities:** Render-blocking font loading, script placement outside `<head>`, and duplicate external script requests.

No markers (TODO, HACK, BUG). Comments are minimal; one line of commented-out code for a removed polyfill (line 23) and a commented-out play/pause button div (lines 182-189).

## Markers and attack vectors

- **Mapped:** None.
- **Unmapped:** None.
- **Debris:** Commented-out ungap custom-elements polyfill (line 23) and play/pause button HTML (lines 182-189).
- **Duplicate script:** The Buy Me a Coffee button script appears in both the help panel and the feedback modal. (BT-v2 2026-06-17: this is the intended one-button-per-modal pattern, not a duplicate to remove — reclassified as a False Positive.)

## Test coverage

- **File:** No direct test file exists for `packages/pwa/index.html`.
- **Coverage:** N/A (HTML files are excluded from coverage reporting).
- **Status:** The file is exercised implicitly by Playwright e2e tests and by manual browser testing. There is no automated test that validates HTML structure, meta tags, or script loading order.

## Call frequency

- `packages/pwa/index.html` is served on every page load by Netlify.
- It is parsed by browsers on every user visit.
- External scripts (Google Fonts, Google Analytics, Cloudflare, Buy Me a Coffee) are fetched on every visit (subject to caching).
- It is not invoked by the application JavaScript at runtime.

## Static analysis findings

### 1. Duplicate Buy Me a Coffee script (BT-v2 2026-06-17: False Positive)

The external script `https://cdnjs.buymeacoffee.com/1.0.0/button.prod.min.js` is included twice:

- Lines 113-116: inside the help panel
- Lines 142-145: inside the feedback modal

Both instances have identical `data-*` attributes. **Reclassified as a False Positive** — the widget renders a button adjacent to each script tag, so the two instances are the intended pattern (one button per modal), not removable duplication. See False Positives.

### 2. Commented-out dead code

Lines 182-189 contain a commented-out `<div>` with an SVG spinner and play/pause button. Line 23 contains a commented-out ungap custom-elements polyfill script. Both have been inactive for multiple commits and should be removed.

### 3. Google Analytics script outside `<head>`

The Google tag scripts (lines 37-44) are placed between `</head>` and `<body>`. While valid HTML, this is suboptimal for performance and maintainability. Analytics scripts typically belong in `<head>` with `async` or `defer`.

### 4. Missing `<main>` landmark

The primary page content (lines 47-178) is wrapped in `<div class="viewportDiv">`. Using `<main>` would provide a programmatic landmark for assistive technologies and improve WCAG compliance.

### 5. Missing `description` meta tag

No `<meta name="description">` is present in `<head>`. This affects search engine result snippets and social sharing previews.

### 6. Redundant `defer` on module scripts

Lines 27-30 include `defer` on `type="module"` scripts. Module scripts are deferred by default in modern browsers; the attribute is redundant.

## Defects

None identified.

## Tech Debt

**BT-v2 reclassification 2026-06-17.** Re-judged against current source.
`packages/pwa/index.html` is the user-facing SPA shell, so a real-and-broken
finding here would be a **Bug** — but none of these is broken. Former item 1
(duplicate Buy Me a Coffee script) moved to **False Positives**: the two inline
scripts are the widget's intended pattern (one button per modal), not removable
debris. The five below stay RR-only Tech Debt — cosmetic / a11y / SEO polish,
each a trivial change that rides along under the worth-the-cost rule (#484).
**Surfaced for the coherent-unit gate:** the five could bundle into one small
"tidy `index.html`" maintainability unit; my verdict is RR-only ride-along —
nothing is broken and each is trivial.

### 1. Remove commented-out dead code

**Location:** Lines 23 and 182-189.

Delete the commented-out ungap polyfill script and the commented-out play/pause button div. If either feature is needed in future, it can be retrieved from git history. **BT-v2:** RR-only — Q6 simplify (dead-code removal), trivial.

### 2. Move Google Analytics scripts into `<head>`

**Location:** Lines 36-44.

The gtag.js scripts sit between `</head>` and `<body>`. Move them inside `<head>`; the `async` attribute already prevents blocking. **BT-v2:** RR-only — real, not broken (browsers hoist the stray nodes and analytics loads); Q5 perf is marginal (`async` already non-blocking), no ticket.

### 3. Add `<main>` landmark

**Location:** Line 49.

Replace `<div class="viewportDiv">` with `<main class="viewportDiv">`; CSS targeting `.viewportDiv` still matches. **BT-v2:** RR-only — Q7 maintainability / a11y, one-line, no ticket.

### 4. Add `description` meta tag

**Location:** After line 8.

Add a concise description:

```html
<meta name="description" content="A browser-based practice tool for singers learning Thomas Tallis's 40-part motet, Spem in alium.">
```

**BT-v2:** RR-only — real, not broken (the app works); Q7 (SEO / social preview), trivial.

### 5. Remove redundant `defer` attributes

**Location:** Lines 27-30.

Remove `defer` from the four module script tags; it has no effect on `type="module"` scripts (deferred by default). The attributes are also **inconsistent**: lines 24-26 (`common.ts`, `music-classes.ts`, `lily.ts`) are the same `type="module"` with no `defer`, so the four `defer` tokens are both redundant and inconsistent with the first three. **BT-v2:** RR-only — Q6 simplify (redundant attribute), trivial. (Inconsistency confirmed by code-simplifier, 2026-06-23.)

### 6. Unclosed `<p>` before `<table>` in the help panel

**Location:** Lines 81-82.

The help-panel paragraph `<p><em>Spem in alium...</em><br />Thomas Tallis (1505 - 1585)` (line 81) is never closed before the `<table>` opens (line 82). The parser auto-closes the `<p>` at the block-level `<table>`, so it renders correctly, but the markup is structurally sloppy. Add `</p>` at the end of line 81. **RR-TD 2026-06-23:** Q7 maintainability (markup clarity), trivial (code-simplifier).

### 7. Two adjacent `<style>` blocks in `<head>`

**Location:** Lines 13-18 (FOUC guard) and 19-21 (font `@import`).

Two separate adjacent `<style>` elements; the second holds only the Google Fonts `@import`. They could merge into one `<style>` block, removing one open/close pair. **RR-TD 2026-06-23:** Q6 simplify, trivial and optional — the FOUC rule and font import may be kept separate deliberately; leave if separation is preferred (code-simplifier).

## Investigations

None identified.

## False Positives

1. **Duplicate Buy Me a Coffee script** (was Tech Debt 1; lines 113-116 and 142-145). **False Positive (BT-v2 2026-06-17).** Not removable duplication. The BMC widget renders a button adjacent to its own `<script>` tag, so the two instances produce exactly one button in the help panel's `.bmc-wrapper` and one in the feedback modal's `.bmc-wrapper` — the intended layout. The "load once in `<head>`" fix would break it (the widget needs an inline tag at each button location). The `src` is fetched once (HTTP-cached); the second execution renders the second button without conflict, and both buttons are live on the deployed site. Not a defect.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#292](https://github.com/wainwmr/spem-player/issues/292) — (closed — completed) Fix help panel copyright showing single year instead of range — help panel content
- [#297](https://github.com/wainwmr/spem-player/issues/297) — (closed — completed) Replace HELP text with ? icon — help button text
- [#10](https://github.com/wainwmr/spem-player/issues/10) — (closed — completed) Hitting space or arrows on iPad wiggles the page — viewport and scroll behaviour
- Item [#132](https://github.com/wainwright1000/spem-tools/issues/132) — (closed — completed) Font loading is render-blocking — evaluate preload or font-display
