# Refactor Report: lightmode-contrast.spec.ts

- **Generated:** 2026-07-07 20:56 UTC
- **Updated:** 2026-07-07 20:56 UTC
- **Commit:** b750665
- **Scope:** packages/pwa/e2e/lightmode-contrast.spec.ts
- **Target file hash:** 14abf9d7dc8d1d1202f2e4d54630a64215e3dbe6ca1e5accfa46b8b6cb85c9b9
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 8
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 1
- Audited: 2026-07-07

## File-level summary

Playwright e2e spec (80 lines, ASCII) pinning the fix for
[#569](https://github.com/wainwmr/spem-player/issues/569) (white-on-white help
links and feedback controls in light mode, fixed by
[#623](https://github.com/wainwmr/spem-player/issues/623) via the
mode-invariant `--color-on-light` variable). Two tests: (1) after toggling to
light mode, four selectors (`#test-help-link`, feedback submit/cancel buttons,
star-rating label) are not pure white; (2) the same four resolve identical
colours in both modes. A `beforeEach` injects a clean help link (so the
`#help a` cascade is tested rather than the Buy Me a Coffee script's
inline-styled anchor) and force-shows `#help` and `#feedback-modal` — the same
`style.display` mechanism production uses (index.ts:394/405).

Consumption: `pnpm run e2e` -> `@spem/pwa e2e` -> `playwright test` over
`./e2e`, three browser projects (chromium, firefox, webkit), webServer
`npm run preview`. CI: `.github/workflows/pwa-e2e.yml`. Type-checked by
`check:types:e2e` (tsconfig.e2e.json). Not orphaned.

## Code character

Recent (2026-06), reviewed code (#623 fix, #715 helper extraction); clear
comments explaining fixture choices; fail-loud fixture-drift guard in
`beforeEach`; uses the shared computed-style helpers (#714 pattern) rather
than jsdom style-string reads. No emotional markers, no commented-out code.

## Markers and attack vectors

- No TODO/FIXME/HACK markers (mapped: 0, unmapped: 0).
- Attack vectors examined instead: the spec's premises (initial-theme
  assumption, fixture divergence from production, cascade sources) and its
  assertion escape classes (see Tech Debt).

## Test coverage

Coverage instrumentation is not applicable (the target is itself an e2e test
file; the hunt was Low risk so no coverage run was owed). What the spec covers
of the system: the four `--color-on-light` consumers in
`packages/pwa/src/scss/style.scss` (232, 666, 671, 712) map one-to-one onto
its selector list — the #623 diff is fully covered. What it does not pin is
recorded as Tech Debt items 1-5.

## Call frequency

Invoked on every `pnpm run e2e` run and every CI e2e workflow run
(`pwa-e2e.yml`), across three browser projects; imported by no other file.

## Static analysis findings

- Windows anti-pattern screen (`scripts/grep_windows_antipatterns.py`): clean.
- Premises verified against production: `dark = true` default
  (`src/ts/url.ts:23`) so `page.goto("/")` boots dark and one `#darkswitch`
  click lands light; `--color-on-light` defined once on `body`
  (`style.scss:14`), no `body.light-theme` override, so test 2's cross-mode
  equality premise is sound.
- Reviewer passes (spem-code-reviewer, spem-type-design-analyzer,
  spem-silent-failure-hunter, spem-pr-test-analyzer, 2026-07-07): no defects;
  type design proportionate (strict mode, no `any`); no silent-failure paths
  (empty-computed-value guard fires inside `expectComputedStyleNot`; the
  `beforeEach` throw and `test.step` rejections propagate; `.first()`
  divergence impossible — three ID selectors plus a unique `label[for]`).

## Defects

None identified.

## Tech Debt

Items 1-7 are bundled into ticket
[#780](https://github.com/wainwmr/spem-player/issues/780) (harden the spec to
pin the full #569 invariant); item 8 rides along in the same PR.

1. Rule-deletion escape (spec:52, 78): deleting the `#help a` or
   `.feedback-actions button` colour rules falls back to UA defaults
   (link-blue / `buttontext`) — non-white AND theme-independent, so both
   tests stay green; only the star label is genuinely pinned (its fallback
   inherits the theme-varying `--color-text`). Fix: assert the exact resolved
   value (`rgb(18, 60, 84)`) via `expectComputedStyle`. [#780](https://github.com/wainwmr/spem-player/issues/780)
2. Unstyled modal/help text untested (spec:7-12 vs style.scss:560-698,
   202-237): `#feedback-modal` h2/legend/radio-labels/`.feedback-context-note`
   and `#help` p/th/em have no `color` rule and no global body colour exists —
   browser-default black on the light surface, readable by accident, read by
   no test; `body { color: var(--color-text) }` would reintroduce the #569
   class with a green suite. Fix: a sweep test over text-bearing elements
   asserting not-near-white in both modes. [#780](https://github.com/wainwmr/spem-player/issues/780)
3. Surface half of the invariant unverified: no test reads any
   `background-color`, so a theme-conditional modal/help surface change
   produces dark-on-dark with both tests green. Fix: read backgrounds of
   `#help` / `#feedback-modal` / submit button in test 2's equality; give
   `assertReadableInMode` its first consumer. [#780](https://github.com/wainwmr/spem-player/issues/780)
4. Near-white escape (spec:52): `not.toBe("rgb(255, 255, 255)")` passes any
   hardcoded near-white (#eee). Subsumed by the exact-value pin (item 1). [#780](https://github.com/wainwmr/spem-player/issues/780)
5. Transition hazard (spec:44-52, 73-78, latent): both tests read computed
   colour immediately post-toggle; a future `transition: color` /
   `transition: all` on tested selectors would return interpolated values
   (test 2 trivially green, test 1 reading the wrong mode). No such
   transition exists today (style.scss transitions at 414, 420, 500 are
   unrelated). Fix: transition-property guard or poll-to-stability. [#780](https://github.com/wainwmr/spem-player/issues/780)
6. Test 2 starting-mode premise unasserted (spec:71): `darkColours` is read
   without asserting `not.toHaveClass(/light-theme/)` first; a changed
   default would fail confusingly rather than at a named precondition. [#780](https://github.com/wainwmr/spem-player/issues/780)
7. Test 2 equality diagnosability (spec:78): `expect(lightColours)
   .toEqual(darkColours)` reports anonymous positional arrays; the tuple's
   `name` is dropped by `([s]) =>`. Fix: compare keyed by name or loop with
   the message arg. [#780](https://github.com/wainwmr/spem-player/issues/780)
8. Stale comment in the shared helper
   (packages/pwa/e2e/helpers/computed-style.ts:176): "The suite is
   Chromium/WebKit" — the Playwright config runs Chromium/Firefox/WebKit.
   One-line comment fix riding along in the
   [#780](https://github.com/wainwmr/spem-player/issues/780) PR.

## Investigations

None identified.

## False Positives

None identified.

## Known / Yeah-We-Know

None identified.

## Resolved

None identified.
