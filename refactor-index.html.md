- **Generated:** 2026-07-13 09:31 UTC
- **Updated:** 2026-07-16 (post-merge #798, 96cdf0a: inline error region added to feedback modal; post-merge #801, a99917e: FOUC-guard fallback reveals the app when the stylesheet fails)
- **Commit:** 92d6b37
- **Target file hash:** 670182830f490aca837ac2ccdd5a8eadcefc511b7d01bafddff60ec4ad3c59e7
- **Reviewers:** spawned: spem-code-reviewer, spem-type-design-analyzer, spem-silent-failure-hunter
- **Scope:** packages/pwa/index.html

## Summary

- Defects: 2 (user-facing: 2, internal: 0)
- Tech Debt: 9
- Investigations: 0
- False Positives: 2
- Known / Yeah-We-Know: 0
- Bugs filed: 4
- Tech debt filed: 0
- Audited: 2026-07-13

## File-level summary

`packages/pwa/index.html` (190 lines, 9031 bytes) is the single-page
application shell for Spem Player. It defines the document structure, loads
stylesheets and module scripts, hosts custom element tags, and contains static
content including the help panel, feedback modal, and the hidden Netlify form
that registers the feedback schema at deploy time.

The file is consumed by Vite during `npm run dev` and `npm run build`. The
`html-version` Vite plugin replaces `%VERSION%`, `%YEAR%`, and `%BRANCH%`
placeholders at build time. It is never invoked at runtime as a standalone
file; the built `dist/index.html` is served by Netlify on every visit.

## Code character

High churn historically (88 commits), but stable since the 2026-06-13
workspace move; content is byte-identical to the 2026-06-23 audit. The
dominant risks have shifted with this audit from cosmetic debris to
structural coupling: third-party scripts sit in the render and interactivity
critical path, the FOUC guard has no failure path, and the page's
assistive-technology semantics were applied to one overlay but not its
siblings. No markers (TODO, HACK, BUG); the commented-out polyfill and
play/pause button debris remain (Tech Debt 1).

## Markers and attack vectors

- **Mapped:** None.
- **Unmapped:** None.
- **Debris:** Commented-out ungap custom-elements polyfill (line 23) and play/pause button HTML (lines 182-189).
- **Couplings probed this audit:** the ~17 element ids consumed by `index.ts` (all resolve, casts match); the `%VERSION%`/`%YEAR%`/`%BRANCH%` placeholders against the `html-version` plugin (all consumed); the hidden Netlify form fields against the `index.ts` POST payload (exact match today); the two BMC embeds' loading mode (see Defects).

## Test coverage

- **File:** No direct test file exists for `packages/pwa/index.html`.
- **Coverage:** N/A (HTML files are excluded from coverage reporting).
- **Status:** Exercised implicitly by Playwright e2e tests and manual browser testing. No automated test validates HTML structure, meta tags, script loading order, or the Netlify form field set; `feedback.test.ts` pins the form coupling only against its own fixture copy (see `refactor-feedback.test.ts.md` Tech Debt 6 and the declined [#752](https://github.com/wainwmr/spem-player/issues/752) cluster).

## Call frequency

- `packages/pwa/index.html` is served (as `dist/index.html`) by Netlify on every page load and parsed by browsers on every user visit.
- It is invoked by Vite at every dev serve and build (the `html-version` plugin transforms it).
- External scripts (Google Fonts, Google Analytics, Cloudflare, Buy Me a Coffee) are fetched on every visit, subject to caching; the hidden Netlify form is consumed by Netlify's deploy-time form scan.

## Static analysis findings

- Windows anti-pattern grep: clean (HTML is outside the screen's file-type scope; no matches).
- The 2026-06-23 findings (gtag placement, missing main landmark, missing description meta, redundant defer attributes, unclosed help-panel p, adjacent style blocks) stand unchanged as Tech Debt items below.
- New this audit: the loading-mode, FOUC-fallback, and assistive-technology defects below, surfaced by the spawned reviewer set (the 2026-06-23 zero-defect result was reviewer-uninsured; this audit supplies the insurance).

## Defects

- **D1 (user-facing) [#800](https://github.com/wainwmr/spem-player/issues/800) — help overlay opens without dialog semantics.** `#help` (line 80) is a bare div and `showHelp` toggles display only, so a screen-reader user gets no announcement and no focus move while the backdrop blocks the pointer: the help feature wholly fails in that modality, unlike the sibling `#feedback-modal` (line 125, full dialog semantics plus focus move). Cold-verified (defect-verifier; defect-weigher: fix/bug). Found 2026-07-13; the feedback modal's asserted-but-unenforced `aria-modal` (focus not trapped or restored) is folded into the same ticket.
- **D2 (user-facing) [#800](https://github.com/wainwmr/spem-player/issues/800) — star rating invisible and inoperable to keyboard and screen-reader users.** The rating radios (lines 131-135) are `display: none` (`style.scss:705-707`), removing focusability and the arrow-key group path; the labels are tabIndex -1 with no role; Tab traversal of the open modal never stops at the rating and the dialog aria snapshot contains no radio, while mouse label clicks work. Cold-verified with a real-Chromium trace; defect-weigher: fix/bug. Found 2026-07-13 (surfaced by a cold verifier examining the rating-semantics finding).

## Tech Debt

**BT-v2 reclassification 2026-06-17** re-judged items 1-5 against source;
items 6-7 added 2026-06-23; items 8-10 added 2026-07-13. All RR-only unless a
linked ticket says otherwise.

### 1. Remove commented-out dead code

**Location:** Lines 23 and 182-189.

Delete the commented-out ungap polyfill script and the commented-out play/pause button div. If either feature is needed in future, it can be retrieved from git history. **BT-v2:** RR-only — Q6 simplify (dead-code removal), trivial. **Judged 2026-07-22 by the cold smell-weigher, SUPERSEDING the verdict recorded above:** matched simplify, area weight app; Ticket: Tech Debt, filed as [#893](https://github.com/wainwmr/spem-player/issues/893).

### 2. Move Google Analytics scripts into `<head>`

**Location:** Lines 36-44.

The gtag.js scripts sit between `</head>` and `<body>`. Move them inside `<head>`; the `async` attribute already prevents blocking. **Amended 2026-07-16 (post-merge #799, `282a7d7`):** the INLINE gtag config block is parser-blocking, and an inline classic script cannot execute while a stylesheet is pending, so under a stalled `fonts.googleapis.com` the parser halts there, ahead of every player element, and the DOM is never built. That is the proximate cause of the fonts leg of [#839](https://github.com/wainwmr/spem-player/issues/839), and it was proven by probe (removing the block made `toBeAttached` start passing while paint and interactivity still failed). This raises the item from cosmetic to load-bearing. **BT-v2:** RR-only — real, not broken in normal conditions (browsers hoist the stray nodes and analytics loads); Q5 perf is marginal (`async` already non-blocking for the external tag), no ticket.

### 3. Add `<main>` landmark

**Location:** Line 49.

Replace `<div class="viewportDiv">` with `<main class="viewportDiv">`; CSS targeting `.viewportDiv` still matches. **BT-v2:** RR-only — Q7 maintainability / a11y, one-line, no ticket. Rides along naturally with [#800](https://github.com/wainwmr/spem-player/issues/800).

### 4. Add `description` meta tag

**Location:** After line 8.

Add a concise description:

```html
<meta name="description" content="A browser-based practice tool for singers learning Thomas Tallis's 40-part motet, Spem in alium.">
```

**BT-v2:** RR-only — real, not broken (the app works); Q7 (SEO / social preview), trivial.

### 5. Remove redundant `defer` attributes

**Location:** Lines 27-30.

Remove `defer` from the four module script tags; it has no effect on `type="module"` scripts (deferred by default). The attributes are also **inconsistent**: lines 24-26 (`common.ts`, `music-classes.ts`, `lily.ts`) are the same `type="module"` with no `defer`, so the four `defer` tokens are both redundant and inconsistent with the first three. **Resolved**, folded into [#799](https://github.com/wainwmr/spem-player/issues/799) via PR [#860](https://github.com/wainwmr/spem-player/pull/860) (merged `282a7d7`, 2026-07-16). RR-fold, Item [#620](https://github.com/wainwright1000/spem-tools/issues/620). (Inconsistency confirmed by code-simplifier, 2026-06-23.)

### 6. Unclosed `<p>` before `<table>` in the help panel

**Location:** Lines 81-82.

The help-panel paragraph `<p><em>Spem in alium...</em><br />Thomas Tallis (1505 - 1585)` (line 81) is never closed before the `<table>` opens (line 82). The parser auto-closes the `<p>` at the block-level `<table>`, so it renders correctly, but the markup is structurally sloppy. Add `</p>` at the end of line 81. **RR-TD 2026-06-23:** Q7 maintainability (markup clarity), trivial (code-simplifier).

### 7. Two adjacent `<style>` blocks in `<head>`

**Location:** Lines 13-18 (FOUC guard) and 19-21 (font `@import`).

Two separate adjacent `<style>` elements; the second holds only the Google Fonts `@import`. They could merge into one `<style>` block, removing one open/close pair. **Amended 2026-07-16 (post-merge #799, `282a7d7`):** the `@import` now also carries `family=Cookie`, which the coffee button needs. Cross-ref [#839](https://github.com/wainwmr/spem-player/issues/839), which will make that stylesheet non-blocking. **RR-TD 2026-06-23:** Q6 simplify, trivial and optional — the FOUC rule and font import may be kept separate deliberately; leave if separation is preferred (code-simplifier). Note 2026-07-13: the [#801](https://github.com/wainwmr/spem-player/issues/801) fallback lands in this region; reconcile there.

### 8. Header controls lack focus and ARIA affordances [#800](https://github.com/wainwmr/spem-player/issues/800)

**Location:** Lines 56-77 with `index.ts:74-77`, `:579-589`.

The five header controls are bare spans with click-only listeners, no role, no focusability (the icons carry `tabindex="-1"`), and hover-only tooltips absent from the accessibility tree. Not broken (the functions stay keyboard-operable via the document-level letter keys), but the affordances are undiscoverable. Ruled **ticketable** by the live smell-weigher (Q7, app-weighted, non-trivial across five controls; the hunting agent's ride-along lean was overruled); folded into the [#800](https://github.com/wainwmr/spem-player/issues/800) campaign. 2026-07-13.

### 9. Help table omits four supported gestures

**Location:** Lines 92-108 with `index.ts:285-294`, `:358-383`.

ArrowUp/ArrowDown choir cycling, Cmd/Ctrl+Left/Right section seek, Alt+Left/Right fine seek, and Escape are supported but undocumented; every documented row is accurate. Sparse, not wrong. RR-only per the live smell-weigher (qualifying-but-ride-along, Q7): add four rows on the next index.html touch. 2026-07-13.

### 10. Rating markup drifted from its CSS (orphaned fieldset/legend rules) [#800](https://github.com/wainwmr/spem-player/issues/800)

**Location:** Lines 128-137 with `style.scss:575`, `:590-609`.

The rating group was converted from fieldset/legend to div/span without updating either side: the SCSS still styles `#feedback-modal fieldset`/`legend` (20 dead lines, 3 selectors) and the markup lost the group semantics. Ruled **ticketable** by the live smell-weigher (Q6+Q7; the hunting agent's ride-along lean was overruled); folded into [#800](https://github.com/wainwmr/spem-player/issues/800), whose rating fix decides fieldset-restore versus delete. The style.scss half is cross-referenced in `refactor-style.scss.md`. 2026-07-13.

## Investigations

None identified.

## False Positives

1. **Duplicate Buy Me a Coffee script** (lines 113-116 and 142-145). **False Positive (BT-v2 2026-06-17).** Not removable duplication. The BMC widget renders a button adjacent to its own `<script>` tag, so the two instances produce exactly one button in the help panel's `.bmc-wrapper` and one in the feedback modal's `.bmc-wrapper` — the intended layout. The "load once in `<head>`" fix would break it (the widget needs an inline tag at each button location). The `src` is fetched once (HTTP-cached); the second execution renders the second button without conflict, and both buttons are live on the deployed site. Not a defect. (2026-07-13: the embeds' parser-blocking loading mode is Defect D1 / [#799](https://github.com/wainwmr/spem-player/issues/799); the duplication itself remains a False Positive.)

2. **The four component module scripts each become their own Vite entry chunk** (lines 24-28). **False Positive (2026-07-14, cold `defect-verifier` at the #799 Vera gate.)** The claim is falsified by the artefact: building the current source with the project's own Vite emits **one** entry chunk (`assets/index-*.js`) and **one** module script tag in `dist/index.html`, with no `common-*`/`MusicCanvas-*`/`MusicControls-*`/`MusicScore-*` chunks and no modulepreload links. `packages/pwa/index.ts` imports all four components, so Rolldown subsumes those four HTML inputs into `index.ts`'s module graph and folds all five into a single chunk. The production bundle is identical in shape to a single-tag `index.html`, so there is no request-count, bundle-size or double-execution cost (an ES module evaluates once per URL). The residual point, that the four tags are redundant because `index.ts` already imports them, is real but cosmetic and carries no Q5 performance win; it is adjacent to Tech Debt item 1 above (the redundant `defer` tokens on the same tags) and rides along with it. Do not re-flag this as a performance finding without first checking `dist/`.

3. **The removed Buy Me a Coffee vendor script uses `document.currentScript` to self-locate.** **False Positive (2026-07-16, post-merge #799 verification.)** The vendor script does NOT use `document.currentScript` (0 occurrences in its 12,439 bytes); it self-locates via `querySelector('script[data-name="bmc-button"]')`. Any future reviewer reasoning from the old comment (which assumed `currentScript`) would repeat the mistake.

## Known / Yeah-We-Know

None identified.

## Resolved

### Fixed

- **Third-party script stalls dead-lock render and interactivity** ([#799](https://github.com/wainwmr/spem-player/issues/799)). **Fixed in [#860](https://github.com/wainwmr/spem-player/pull/860)** (merged `282a7d7`, 2026-07-16). The Buy Me a Coffee vendor scripts were removed entirely; the button is now our own static anchor. The fix was NOT the ticket's prescription (`async` on the embeds): the vendor script renders with `document.writeln`, which the browser discards from any script that is not parser-inserted, so `async` and `defer` each delete the button silently. The parser-blocking half is in this file; the `init()` half (gated on `window load`) is fixed in `refactor-index.ts.md`. Cold-verified (defect-verifier: defect; defect-weigher: fix/bug, no floor). Found 2026-07-13 (VERA hunt; three reviewers corroborated).

- **Blank page when the stylesheet fails (FOUC guard has no fallback)** ([#801](https://github.com/wainwmr/spem-player/issues/801)). **Fixed in [#834](https://github.com/wainwmr/spem-player/pull/834)** (merged `a99917e`, 2026-07-16). The fix adds two independent reveal paths in `<head>`: a `link` `error` listener and a `window.load` backstop that checks computed `visibility` of `.viewportDiv`. Both paths are load-bearing: measured on 2026-07-14 on the built app, for a hashed asset gone because a deploy landed under an open tab (served back as 200 `text/html`), Chromium fires `load` (backstop path), while Firefox and WebKit fire `error` (fast path). Deleting either path breaks that failure on one or more engines. `e2e/fouc-fallback.spec.ts` pins each path. The fallback also mirrors `#help`, `#feedback-modal` and header tooltips in a separate `<style id="fallback-hide">` so revealing the unstyled app does not undress it ([#829](https://github.com/wainwmr/spem-player/issues/829)). A stylesheet request that hangs is still not covered ([#828](https://github.com/wainwmr/spem-player/issues/828)). The release rule remains `.viewportDiv { visibility: visible }` in `style.scss`; see `refactor-style.scss.md` for the coupling note.

### Previously tracked

- [#292](https://github.com/wainwmr/spem-player/issues/292) — (closed — completed) Fix help panel copyright showing single year instead of range — help panel content
- [#297](https://github.com/wainwmr/spem-player/issues/297) — (closed — completed) Replace HELP text with ? icon — help button text
- [#10](https://github.com/wainwmr/spem-player/issues/10) — (closed — completed) Hitting space or arrows on iPad wiggles the page — viewport and scroll behaviour
- Item [#132](https://github.com/wainwright1000/spem-tools/issues/132) — (closed — completed) Font loading is render-blocking — evaluate preload or font-display
