- **Generated:** 2026-07-08 12:16 UTC
- **Updated:** 2026-07-08 12:16 UTC
- **Commit:** 110b599
- **Scope:** packages/pwa/e2e/touch-drag.spec.ts
- **Target file hash:** 189517c304f5e4efa73d9d916ef547053c4985bb0943c7930e1697535370b71f
- **Reviewers:** hand-applied: code-reviewer, type-design-analyzer, silent-failure-hunter, pr-test-analyzer

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 3
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-07-08

## File-level summary

`packages/pwa/e2e/touch-drag.spec.ts` is a Playwright end-to-end spec that
regresses [#317](https://github.com/wainwmr/spem-player/issues/317): touch drag
on the canvas overview must commit bar state only on `touchend`, not on every
`touchmove`. It contains two tests, one for tap commit and one for drag commit,
both running on touch-emulated Chromium; the drag test uses CDP
`Input.dispatchTouchEvent` and is Chromium-only.

Consumption path: discovered and executed by Playwright via
`packages/pwa/playwright.config.ts` when running `pnpm e2e` or `pnpm --filter @spem/pwa e2e`.

## Code character

- Small, focused Playwright spec (129 lines)
- Two private helpers inline for observing `music-controls` `bar` attribute changes
- One test uses mobile viewport with `hasTouch`
- Magic-number `waitForTimeout` sleeps instead of deterministic waits
- Loose final-bar assertions (`> 0`) verify only that *some* non-zero bar was committed

## Markers and attack vectors

- No code markers (`grep HACK|TODO|FIXME|XXX` = 0).
- Attack vectors:
  - Loose assertions allow a regression in canvas hit-test mapping to pass
  - Fixed sleeps may mask timing-dependent flakes
  - Inline mutation-observer helpers duplicated across specs if more e2e tests adopt the pattern

## Test coverage

This file is itself an e2e test. It exercises `music-canvas` touch handling via
the production build. The spec's own branches (tap vs drag, Chromium-only drag)
are covered by the test file itself.

Must test:

- Canvas hit-test mapping: assert a coordinate-derived expected bar for each gesture
- Deterministic wait: replace sleeps with state polls

Should test:

- Edge of canvas taps and drags
- Behaviour when `music-controls` is missing (`startBarCounter` throws; currently exercised implicitly)

Skip:

- Pixel-perfect touch coordinates (too brittle)

## Call frequency

Invoked by Playwright on every e2e run. The spec is imported and executed as
part of the `packages/pwa/e2e/` test directory. The Playwright config runs e2e
tests serially (`fullyParallel: false`, `workers: 1`) against a production
preview server started by the `webServer` block.

## Static analysis findings

1. **Loose final-bar assertions (Q7 maintainability).** Lines 61 and 113 sleep
   for fixed durations (`100ms` and `150ms`) rather than waiting for a
   deterministic state. This is a timing assumption that can flake or hide
   latency. Replace with explicit state polls, for example waiting until
   `__barChanges` stops increasing or asserting the attribute value through a
   Playwright locator retry.

2. **Fixed `waitForTimeout` sleeps (Q7 maintainability).** Lines 69 and 126
   assert `expect(finalBar).toBeGreaterThan(0)`. A tap near the centre and a
   drag from `x=0.2*w` to `x=0.8*w` should commit to a predictable bar range;
   the lower-bound-only check cannot catch a regression in the canvas hit-test
   mapping. Replace with coordinate-derived expected bars within a tolerance.

3. **Ad-hoc mutation-observer helpers (Q7 maintainability / design).** Lines
   26-47 define `startBarCounter` and `getBarChanges` privately in the spec.
   `packages/pwa/e2e/helpers/computed-style.ts` already centralises one e2e
   observation pattern; a shared mutation-observer helper could remove inline
   duplication once a second spec needs attribute-change observation. Until
   then, the local helpers are acceptable.

## Defects

None identified.

## Tech Debt

1. **Loose final-bar assertions (Q7).** Lines 69 and 126 assert only
   `finalBar > 0`; a regression that maps a right-side touchend to a left-side
   bar would pass. Tighten to coordinate-derived expected bars.

2. **Fixed `waitForTimeout` sleeps (Q7).** Lines 61 and 113 use magic-number
   sleeps. Replace with deterministic state waits.

3. **Ad-hoc mutation-observer helpers (Q7 / design).** Lines 26-47 duplicate the
   observation-helper pattern. Evaluate extracting a shared helper when a
   second spec needs it.

## Investigations

None identified.

## False Positives

None identified.

## Known / Yeah-We-Know

None identified.

## Resolved

None identified.
