- **Generated:** 2026-05-18 02:10 UTC
- **Updated:** 2026-05-18 02:10 UTC
- **Commit:** 7caae73
- **Target file hash:** d7eb188852729c0bbae19053be7cd848d82043a53fbd0173636c5a229835e3dd
- **Scope:** index.html

## File-level summary

`index.html` (190 lines, 8985 bytes) is the single-page application shell for Spem Player. It defines the document structure, loads stylesheets and module scripts, hosts custom element tags, and contains static content including the help panel, feedback modal, and Netlify form markup.

The file is consumed by Vite during `npm run dev` and `npm run build`. The `html-version` Vite plugin replaces `%VERSION%`, `%YEAR%`, and `%BRANCH%` placeholders at build time. It is never invoked at runtime as a standalone file; the built `dist/index.html` is served by Netlify.

## Code character

High churn with a long history (90+ commits). The dominant risks are:

- **Accumulated debris:** Commented-out code, redundant attributes, and duplicate external scripts have built up over time without cleanup.
- **Accessibility gaps:** Missing semantic landmarks, unclosed custom element tags, and form grouping issues.
- **Performance suboptimalities:** Render-blocking font loading, script placement outside `<head>`, and duplicate external script requests.

No markers (TODO, HACK, BUG). Comments are minimal; one line of commented-out code for a removed play/pause button (lines 181-188).

## Markers and attack vectors

- **Mapped:** None.
- **Unmapped:** None.
- **Debris:** Commented-out play/pause button HTML (lines 181-188).
- **Duplicate script:** The Buy Me a Coffee button script is loaded twice (help panel and feedback modal). Attack vector: script may not be idempotent; second execution could create duplicate buttons or overwrite state from the first.
- **Custom element validity:** `<music-score>`, `<music-canvas>`, `<music-controls>`, and `<music-canvas-watcher>` are not closed. Attack vector: browser auto-closing behaviour may differ between engines or future HTML spec changes.

## Test coverage

- **File:** No direct test file exists for `index.html`.
- **Coverage:** N/A (HTML files are excluded from coverage reporting).
- **Status:** The file is exercised implicitly by Playwright e2e tests and by manual browser testing. There is no automated test that validates HTML structure, meta tags, or script loading order.

## Call frequency

- `index.html` is served on every page load by Netlify.
- It is parsed by browsers on every user visit.
- External scripts (Google Fonts, Google Analytics, Cloudflare, Buy Me a Coffee) are fetched on every visit (subject to caching).
- It is not invoked by the application JavaScript at runtime.

## Static analysis findings

### 1. Duplicate Buy Me a Coffee script

The external script `https://cdnjs.buymeacoffee.com/1.0.0/button.prod.min.js` is included twice:

- Lines 112-115: inside the help panel
- Lines 141-144: inside the feedback modal

Both instances have identical `data-*` attributes. The script may not be idempotent; loading it twice could cause duplicate button creation or state conflicts.

### 2. Commented-out dead code

Lines 181-188 contain a commented-out `<div>` with an SVG spinner and play/pause button. This code has been inactive for multiple commits and should be removed.

### 3. Google Analytics script outside `<head>`

The Google tag scripts (lines 35-43) are placed between `</head>` and `<body>`. While valid HTML, this is suboptimal for performance and maintainability. Analytics scripts typically belong in `<head>` with `async` or `defer`.

### 4. Missing `<main>` landmark

The primary page content (lines 48-177) is wrapped in `<div class="viewportDiv">`. Using `<main>` would provide a programmatic landmark for assistive technologies and improve WCAG compliance.

### 5. Missing `description` meta tag

No `<meta name="description">` is present in `<head>`. This affects search engine result snippets and social sharing previews.

### 6. Custom elements without closing tags

Lines 163, 165, 169, and 173 use self-closing-style custom element tags:

```html
<music-score></music-score>
<music-canvas></music-canvas>
```

These are not void elements in HTML5. Browsers auto-close them, but the markup is technically invalid.

### 7. Redundant `defer` on module scripts

Lines 26-29 include `defer` on `type="module"` scripts. Module scripts are deferred by default in modern browsers; the attribute is redundant.

## Refactor items

### 1. Remove duplicate Buy Me a Coffee script

**Location:** Lines 141-144.

Remove the second `<script>` tag for the BMC button in the feedback modal. If both panels need a button, load the script once in `<head>` or verify that the script is idempotent and safe to load twice. If the script reads its own `data-*` attributes and appends to its parent, consider wrapping each instance in a dedicated container and initialising programmatically.

### 2. Remove commented-out dead code

**Location:** Lines 181-188.

Delete the commented-out play/pause button div. If the feature is needed in future, it can be retrieved from git history.

### 3. Move Google Analytics scripts into `<head>`

**Location:** Lines 35-43.

Move the gtag.js scripts inside `<head>`, after the Cloudflare script. The `async` attribute already prevents blocking; placing it in `<head>` is the conventional and expected location.

### 4. Add `<main>` landmark

**Location:** Line 48.

Replace `<div class="viewportDiv">` with `<main class="viewportDiv">`. Verify that CSS selectors targeting `.viewportDiv` continue to match (they will, since the class is preserved).

### 5. Add `description` meta tag

**Location:** After line 7.

Add a concise description:

```html
<meta name="description" content="A browser-based practice tool for singers learning Thomas Tallis's 40-part motet, Spem in alium.">
```

### 6. Close custom element tags explicitly

**Location:** Lines 163, 165, 169, 173.

Add explicit closing tags:

```html
<music-score></music-score>
<music-canvas></music-canvas>
<music-controls></music-controls>
<music-canvas-watcher class="hide"></music-canvas-watcher>
```

### 7. Remove redundant `defer` attributes

**Location:** Lines 26-29.

Remove `defer` from the four module script tags. The attribute has no effect on `type="module"` scripts.

## Investigation items

### A. Evaluate render-blocking font loading

**Location:** Line 19.

Google Fonts are loaded via `@import` inside a `<style>` tag. This blocks rendering until the font CSS is fetched. Consider replacing with:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Alegreya:ital,wght@0,400..900;1,400..900&family=Quintessential&family=EB+Garamond&family=Macondo&family=Eagle+Lake&family=Macondo+Swash+Caps&display=swap" rel="stylesheet">
```

Measure first paint timing before and after the change to quantify the impact.

**Resolved 2026-05-27:** Refactor. The `font-display` half of the original
concern is already handled — every `family=` directive in the Google Fonts
URL has `&display=swap`, so fonts use fallbacks during load and swap in
when ready. The render-blocking half remains: `@import` inside `<style>`
blocks first paint on a cold cache by ~100-200ms (one extra round-trip
for the font CSS). The FOUC-prevention `.viewportDiv { visibility: hidden; }`
block at lines 14-17 absorbs part of that latency because the viewport
intentionally waits for external CSS anyway. The recommended fix above
remains the right approach — `<link rel="stylesheet">` parallelises with
other resources and `preconnect` warms the DNS+TLS to `fonts.googleapis.com`
and `fonts.gstatic.com`. Tracked as Item
[#132](https://github.com/wainwright1000/spem-tools/issues/132).

## Already tracked

- [#292](https://github.com/wainwmr/spem-player/issues/292) — (closed — completed) Fix help panel copyright showing single year instead of range — help panel content
- [#297](https://github.com/wainwmr/spem-player/issues/297) — (closed — completed) Replace HELP text with ? icon — help button text
- [#10](https://github.com/wainwmr/spem-player/issues/10) — (closed — completed) Hitting space or arrows on iPad wiggles the page — viewport and scroll behaviour
- Item [#132](https://github.com/wainwright1000/spem-tools/issues/132) — (closed — completed) Font loading is render-blocking — evaluate preload or font-display
