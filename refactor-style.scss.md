# Refactor Report: `packages/pwa/src/scss/style.scss`

- **Generated:** 2026-06-11 21:28 UTC
- **Updated:** 2026-07-16 (post-merge #798, 96cdf0a: inline feedback-error styling added; post-merge #801, a99917e: .viewportDiv visibility release is the FOUC-guard release)
- **Commit:** 92d6b37
- **Scope:** `packages/pwa/src/scss/style.scss`
- **Target file hash:** 919d78de7daeeced6c959b902357ae4a60b4b3e53596525c38724ab9b8d4d2bc
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 2 (user-facing: 2, internal: 0)
- Tech Debt: 12
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-06-24 (byte-identical reviewers-only fast-path, TELE — code-simplifier + comment-analyzer, 0 false all-clears, 0 bugs; +5 RR-TD items 6-10; height-override escalation verified not-a-bug = item 1)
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

- **D1 (user-facing) [#796](https://github.com/wainwmr/spem-player/issues/796) — header hover tooltips make the page horizontally pannable at rest.** `.tooltip .tooltiptext` (lines 179-194): 124px boxes centred (`left: 50%; transform: translateX(-50%)`) under the right-edge header icons extend past the viewport at phone widths; `visibility: hidden` keeps them in layout, hidden boxes still contribute to scrollable overflow, and no ancestor clips overflow-x, so `documentElement.scrollWidth` is 459 against a 375px viewport and the page pans to scrollX 84. Surfaced by the 2026-07-13 feedback-modal e2e-hardening probe; cold-verified (defect-verifier: defect; defect-weigher: fix, route bug, no floor).
- **D2 (user-facing) [#797](https://github.com/wainwmr/spem-player/issues/797) — header row min-content exceeds narrow phone widths.** The `header` flex row (lines 91-200: non-shrinking nowrap title group at 2rem, recording label, four icons) exceeds 375px with production fonts: `#darkswitch` renders half-clipped at x 366-386 there and fully off-screen at 360px, with `documentElement.scrollWidth` 440. Distinct root cause from D1; the two together account for the measured at-rest horizontal overflow. Same probe; cold-verified (defect-verifier: defect; defect-weigher: fix, route bug, no floor).

## Tech Debt

1. Remove dead `height` on `music-score`. Line 291 sets `height: 50%;` but line 302 overrides it with `height: 350px;`. Remove the dead value. (Dead code; RR-TD. Re-judged 2026-07-21 (Item #1411): QUALIFIES Q6, rides along (6 commits/90d).)
2. Collapse `border-*` properties on `music-score`. Lines 299-301 use three separate declarations. Collapse to `border: 4px solid hsla(var(--color-c1), 80%, 55%, 1);`. (Style; RR-TD. Re-judged 2026-07-21 (Item #1411): QUALIFIES Q6, rides along.)
3. Remove stale `// BUG` comment. Line 377 references [#99](https://github.com/wainwmr/spem-player/issues/99), closed as "Can't reproduce". The comment is misleading. (Clarity; RR-TD. Re-judged 2026-07-21 (Item #1411): QUALIFIES Q7, rides along.)
4. Remove redundant `class="header"`. The `<header>` element in `packages/pwa/index.html` has `class="header"` but the SCSS uses the element selector `header`. Remove the unused class. (Clarity; RR-TD. Re-judged 2026-07-21 (Item #1411): QUALIFIES Q6, rides along.)
5. Remove commented-out `.button` block. Lines 444-463 contain a large block of commented-out CSS for an old play/pause button design. Delete it. (Dead code; RR-TD. Re-judged 2026-07-21 (Item #1411): QUALIFIES Q6, rides along.)
6. Reword the stale `// adds a saturation of 50%` comment. Line 55: the comment states the JS consuming `--color-c1..c8` applies a fixed 50% saturation, but `MusicScore.ts:293` uses 80% (score border) and `MusicCanvas.ts` uses 80% for selected/playing parts and 50% only for the dull/unselected case (hotspots use their own). The "only define hue" half is correct; the "50% saturation" half misleads. Reword to "JS adds a context-dependent saturation (80% selected, 50% dull) and modifies lightness". (Clarity; RR-only — Q7 maintainability. comment-analyzer.)

7. Remove commented-out `.footer` `position:fixed` block. Lines 379-382 (`// position: fixed; // left: 0; // bottom: 0; // right: 0;`) are an abandoned fixed-position layout; the footer is now a flex child (`flex-basis: 50px`). Tied to the stale `// BUG` marker on 377 (item 3). Delete. (Dead code; RR-TD. Re-judged 2026-07-21 (Item #1411): QUALIFIES Q6+Q7, rides along. Both reviewers.)

8. Remove commented-out `// animation: pulse` line. Line 426 inside `#spinner` references a `pulse` animation with no `@keyframes pulse` defined anywhere in the file (only `rotator`/`colors`/`dash`), so it is inert even uncommented. Delete. (Dead code; RR-TD. Re-judged 2026-07-21 (Item #1411): QUALIFIES Q6+Q7, rides along. Both reviewers.)

9. Shorten redundant `padding` value on `music-score`. Lines 295-297: `padding: 0 0.2rem 0 0.2rem` reduces to `padding: 0 0.2rem` with no rendered change. (Style; RR-TD. Re-judged 2026-07-21 (Item #1411): QUALIFIES Q6, rides along. code-simplifier.)

10. (Decline-leaning) Merge the three plain `body { }` blocks. Lines 11-18, 49-63, 65-68 set distinct properties on `body` and could merge into one (the `body.light-theme` override at 42 and `body[data-branch]` at 20 are different selectors and stay). code-simplifier flags this BORDERLINE: it brushes the house "keep existing patterns, don't re-standardise" rule, and the split may be deliberate (dark defaults, then theme override at 42, then theme-independent tokens at 49). Recommend decline. (Q6; RR-only, likely decline.)
11. **Orphaned fieldset/legend rules in the feedback-modal block** [#800](https://github.com/wainwmr/spem-player/issues/800). Lines 575 and 590-609 style `#feedback-modal fieldset`/`legend`, elements that exist nowhere in the package (the rating markup became div/span without updating the CSS): 20 dead lines, 3 selectors, actively suggesting a structure the markup no longer has. Ruled ticketable by the live smell-weigher (Q6+Q7) and folded into the #800 assistive-technology campaign, whose rating fix decides fieldset-restore versus delete. Found 2026-07-13 (index.html hunt, type-design reviewer; the related display:none rating operability defect is #800 D4 in refactor-index.html.md).

12. **`.bmc-btn` specificity vs. `#help a` (resolved by #799).** The new `.bmc-btn` block added by [#799](https://github.com/wainwmr/spem-player/issues/799) / PR [#860](https://github.com/wainwmr/spem-player/pull/860) (merged `282a7d7`, 2026-07-16) paints the Buy Me a Coffee button label with its own colours, but `#help a` (specificity `(1,1,1)`) outranks `.bmc-btn` (`(0,2,0)`), which painted the label dark-on-dark at a measured 1.0012:1 contrast. The help panel's link rule now excludes the button: `#help a:not(.bmc-btn)`. The fix ships in `282a7d7`.

13. **Dead mobile shrink rule for `.bmc-wrapper`.** The `#feedback-modal` mobile media query sets `transform: scale(0.65)` on `.bmc-wrapper` at specificity `(1,1,0)`, but the non-media rule is `(1,2,0)`, so the mobile shrink never wins. Media queries add no specificity. RR-only tech debt. Pre-existing; surfaced by the #799 domain reviewer.

14. **`.viewportDiv { visibility: visible }` is the release for the inline FOUC guard.** Lines 88-96 set `visibility: visible` on `.viewportDiv`. It looks redundant because `visible` is the initial value, but it is the deliberate release that the inline `#fouc-guard` style in `packages/pwa/index.html` waits for. If it is removed, the fallback added by [#801](https://github.com/wainwmr/spem-player/issues/801) reveals the page at `window.load` on every visit instead of only when the stylesheet fails, because the guard would never see its release. Before #801, removing it blanked the page instantly. The healthy-load guard is now pinned by `e2e/fouc-fallback.spec.ts`, `e2e/smoke.spec.ts`, `e2e/feedback-modal.spec.ts` and `e2e/tooltip.spec.ts` (see `refactor-index.html.md`). Do not remove it as a no-op.

_Reviewer pass (2026-06-24, byte-identical reviewers-only fast-path, TELE): code-simplifier + comment-analyzer re-run, 0 false all-clears, 0 bugs. Items 6-10 are new this pass. The one escalation — code-simplifier read item 1's same-rule `height` override as a candidate bug ("350px silently defeats 50%") — failed verify-before-file: `index.ts:115` sets `score.style.height` inline on splitter drag, so 350px is the shipped initial height and the score is resizable; the 50% on line 291 is dead, exactly item 1._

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
