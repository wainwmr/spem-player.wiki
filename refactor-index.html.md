- **Generated:** 2026-06-11 16:20 UTC
- **Updated:** 2026-06-11 16:20 UTC
- **Commit:** f72f115
- **Target file hash:** b8955eb89a36226320f467c18a9ea2d93e530acbeb5d57d676d38d7868c4200c
- **Scope:** packages/pwa/index.html

## Summary

- Defects: 0
- Tech Debt: 6
- Investigations: 0
- False Positives: 0
- Dispositions: open 6, fixed 0, accepted 0, resolved 0
- Bugs filed: 0
- Audited: 2026-06-11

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
- **Duplicate script:** The Buy Me a Coffee button script is loaded twice (help panel and feedback modal). Attack vector: script may not be idempotent; second execution could create duplicate buttons or overwrite state from the first.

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

### 1. Duplicate Buy Me a Coffee script

The external script `https://cdnjs.buymeacoffee.com/1.0.0/button.prod.min.js` is included twice:

- Lines 113-117: inside the help panel
- Lines 142-146: inside the feedback modal

Both instances have identical `data-*` attributes. The script may not be idempotent; loading it twice could cause duplicate button creation or state conflicts.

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

### 1. Remove duplicate Buy Me a Coffee script `open`

**Location:** Lines 142-146.

Remove the second `<script>` tag for the BMC button in the feedback modal. If both panels need a button, load the script once in `<head>` or verify that the script is idempotent and safe to load twice. If the script reads its own `data-*` attributes and appends to its parent, consider wrapping each instance in a dedicated container and initialising programmatically.

### 2. Remove commented-out dead code `open`

**Location:** Lines 23 and 182-189.

Delete the commented-out ungap polyfill script and the commented-out play/pause button div. If either feature is needed in future, it can be retrieved from git history.

### 3. Move Google Analytics scripts into `<head>` `open`

**Location:** Lines 37-44.

Move the gtag.js scripts inside `<head>`, after the Cloudflare script. The `async` attribute already prevents blocking; placing it in `<head>` is the conventional and expected location.

### 4. Add `<main>` landmark `open`

**Location:** Line 49.

Replace `<div class="viewportDiv">` with `<main class="viewportDiv">`. Verify that CSS selectors targeting `.viewportDiv` continue to match (they will, since the class is preserved).

### 5. Add `description` meta tag `open`

**Location:** After line 8.

Add a concise description:

```html
<meta name="description" content="A browser-based practice tool for singers learning Thomas Tallis's 40-part motet, Spem in alium.">
```

### 6. Remove redundant `defer` attributes `open`

**Location:** Lines 27-30.

Remove `defer` from the four module script tags. The attribute has no effect on `type="module"` scripts.

## Investigations

None identified.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#292](https://github.com/wainwmr/spem-player/issues/292) — (closed — completed) Fix help panel copyright showing single year instead of range — help panel content
- [#297](https://github.com/wainwmr/spem-player/issues/297) — (closed — completed) Replace HELP text with ? icon — help button text
- [#10](https://github.com/wainwmr/spem-player/issues/10) — (closed — completed) Hitting space or arrows on iPad wiggles the page — viewport and scroll behaviour
- Item [#132](https://github.com/wainwright1000/spem-tools/issues/132) — (closed — completed) Font loading is render-blocking — evaluate preload or font-display
