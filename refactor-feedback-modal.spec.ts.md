# Refactor Report: feedback-modal.spec.ts

- **Generated:** 2026-07-12 15:01 UTC
- **Updated:** 2026-07-14 (post-merge #798, 96cdf0a: failure-path e2e coverage added)
- **Commit:** 96cdf0a
- **Scope:** packages/pwa/e2e/feedback-modal.spec.ts
- **Target file hash:** 063d222a91876c51c8d73d56b8c688a02e592fe437c79388ebc44d1cdb67fbca
- **Reviewers:** spawned: spem-code-reviewer, spem-pr-test-analyzer, spem-silent-failure-hunter, spem-type-design-analyzer

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 5
- Investigations: 0
- False Positives: 1
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 1
- Audited: 2026-07-12

## 1. File-level summary

A Playwright end-to-end spec (251 lines, eight tests) that is the regression net
for [#513](https://github.com/wainwmr/spem-player/issues/513) ("Prevent feedback
modal overflow on narrow viewports") and the failure path added by
[#798](https://github.com/wainwmr/spem-player/issues/798). The three viewport
tests open the feedback modal via `#feedback-trigger` and check horizontal
overflow on a 375px viewport, the same on a 412px viewport, and that the Cancel
button (`#feedback-cancel`) has a non-zero bounding box. The five failure-path
tests use the `failTheSend` fetch-stub helper to assert that a failed send keeps
the modal open with the message and rating intact, greys Send out while the POST
is in flight, announces the error to assistive technology, meets WCAG AA contrast
in both themes, and does not claim the confirmation's full height. It is consumed
only by `pnpm run e2e` (Playwright), which runs nightly via
`.github/workflows/pwa-e2e.yml` (cron 02:00 + `workflow_dispatch`) against
`npm run preview`; it is a detector, not a merge gate.

## 2. Code character

Clean, DAMP, stable id-based locators matching `packages/pwa/index.html`. Waits
for `toBeVisible()` before measuring. Two of the three tests are near-identical
(only the viewport differs). Low complexity; no error handling (as is normal for
a short spec). The weakness is not in the code's style but in what it verifies.

## 3. Markers and attack vectors

- No `TODO` / `FIXME` / `test.skip` / `.only` markers in the file.
- Attack vector (primary): the overflow assertion depends on the external Buy Me
  A Coffee widget rendering, but the spec never stubs or waits for it.
- Attack vector: the assertion measures the modal's own content box, not the
  viewport, so half the #513 fix is unguarded.

## 4. Test coverage

This file is itself a test. Coverage tooling is not applicable to an e2e spec
(the e2e suite is not instrumented). Coverage gaps in what the spec verifies are
recorded as Tech Debt below (no close flow, Send button unverified, no
near-breakpoint widths, no page-error capture). Custom-element analysis items do
not apply.

## 5. Call frequency

Invoked by `pnpm run e2e` (Playwright `testDir: "./e2e"`), which the nightly
`pwa-e2e.yml` workflow runs once per scheduled run and on manual dispatch. Not on
the pull-request path. Not imported by any other module.

## 6. Static analysis findings

- Windows anti-pattern grep (`grep_windows_antipatterns.py`): no matches.
- No lint or type issues flagged beyond the redundant element casts noted below.

## 7. Defects

None identified. The findings below are real but not broken (the #513 fix is
present and the tests pass), so they are Tech Debt, not defects.

## 8. Tech Debt

- **TD1 (internal) [#795](https://github.com/wainwmr/spem-player/issues/795) — the
  overflow regression net can pass vacuously.** `feedback-modal.spec.ts:13-16` and
  `:28-31` assert `#feedback-modal.scrollWidth <= clientWidth` but never stub or
  wait for the external Buy Me A Coffee widget (`.bmc-wrapper`, injected by
  `cdnjs.buymeacoffee.com`, embedded at `index.html:142`), which is the element
  #513 fixed. If the widget is blocked, slow, or unrendered at assertion time the
  check is trivially true, so a reverted #513 fix still passes. It also measures
  the modal's own content box rather than viewport-level overflow, leaving the
  fix's second half (`max-width: calc(100% - 20px); left: 10px`) unguarded. All
  four reviewers converged on this. Folded into #795: the Cancel test asserts only
  `box > 0` rather than a minimum tap target (its name says "tappable"; WCAG 2.5.8
  is ~24px), and the redundant `(el as HTMLElement)` casts at `:14`/`:29` re-open
  the #1074 inline-style compile-time guard (use `(el: Element) => ...`).
- **TD2 (internal, RR-only) — duplicated test bodies.** The two overflow tests
  (`:4-32`) repeat the `setViewportSize + goto + click` preamble and differ only
  in viewport size; parametrise over `[{name,width,height}]` and extract an
  `openFeedbackModal(page)` helper (rule of three met). Rides along with #795.
- **TD3 (internal, RR-only) — backwards variable name.** `const overflow = ...
  (scrollWidth <= clientWidth)` at `:13`/`:28` is `true` when there is no
  overflow, then `expect(overflow).toBe(true)`. Rename to `fitsWithoutOverflow`,
  or invert. Rides along with #795.
- **TD4 (internal, RR-only) — the `.bmc-wrapper` clip sub-rule is not separately exercised by the e2e net.** Found by the #795 Vera gate (cycle 1, pr-test-analyzer finding I1): the hardened mobile overflow tests guard the media block's column layout and the modal `max-width`/`left` rules, but deleting only the clip sub-rule (`max-width: 100%; overflow: hidden`) leaves all 18 tests green — verified by a clip-only negative control (2026-07-13). Cause: scrollable overflow uses post-transform boxes, so the wrapper's base `scale(0.75)` shrinks its own contribution back inside the modal; a stub wide enough to defeat that would lean on cross-engine transform-overflow semantics. If the clip ever needs its own guard, the shape is a per-test route serving a much wider stub plus transform-aware arithmetic; weigh the flake risk first. The spec comments state the gap honestly.
- **TD5 (internal, RR-only) — the Send-visibility test spends a full app boot on one assertion.** Found by the #795 Vera gate (cycle 1, spem-performance): folding the `#feedback-submit` visibility assertion into the Cancel test (same viewport, same DOM) saves roughly 10-15 s nightly, below the perceptibility bar. Cold smell-weigher verdict: rr-only. Fold in passing next time the spec is touched.

## 9. Investigations

None identified.

## 10. False Positives

- **The `type="text\javascript"` allegation.** A reviewer read the Buy Me A Coffee
  `<script>` tags at `index.html:113` and `:142` as carrying a backslash in the
  `type` attribute, which would stop the browser executing them (dead widget in
  production). Byte-verified with `cat -A`: both are `type="text/javascript"` with
  a forward slash. No defect. Recorded so it is not re-flagged.

## 11. Known / Yeah-We-Know

None identified.

## 12. Resolved

None identified.
