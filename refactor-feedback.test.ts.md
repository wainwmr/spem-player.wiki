# Refactor Report: packages/pwa/src/test/feedback.test.ts

- **Generated:** 2026-07-04 15:39 UTC
- **Updated:** 2026-07-14 (post-merge #798, 96cdf0a: failure-path coverage added)
- **Commit:** 96cdf0a
- **Scope:** packages/pwa/src/test/feedback.test.ts
- **Target file hash:** a80e2cf90d502f2b3461a24adc99a70dc67b7d1ae3c3cae9a154e5b88fc8eaf5
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 8
- Investigations: 0
- False Positives: 3
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 1
- Audited: 2026-07-04

## 1. File-level summary

Vitest jsdom integration suite (38 tests, 1050 lines) for the feedback-modal feature added
by [#175](https://github.com/wainwmr/spem-player/issues/175). The code under
test is the feedback section of `packages/pwa/index.ts` (element lookups,
`showFeedback` / `resetFeedbackForm` / `showFeedbackResult` /
`showFeedbackError` / `updateFeedbackContext` / the rating and message sync
helpers, and the event wiring in `init()`). The suite now covers the failure
path added by [#798](https://github.com/wainwmr/spem-player/issues/798): message
and rating preserved, no auto-close, the error shown inline, and the logged
cause. Setup goes through the shared `setupIntegrationFixture` helper
(`helpers.ts`, extracted by
[#694](https://github.com/wainwmr/spem-player/issues/694) /
PR [#740](https://github.com/wainwmr/spem-player/pull/740)) with a configure
callback that injects the feedback-specific markup. Collected by Vitest's
default include; runs in `pnpm --filter @spem/pwa test:unit` and pwa-ci.

## 2. Code character

Clean, modern Vitest style: one `describe` with a nested `form submission`
block, fake timers scoped to the submission tests, `vi.stubGlobal` for fetch
with `unstubAllGlobals` teardown. Tests drive behaviour through DOM events
rather than `exportedForTesting`, which is the right integration shape. The
suite shares one fixture via `beforeAll`, so test order carries state (see Tech
Debt 4). Lifecycle functions are used part-imported, part-global
(`globals: true`), which two reviewers cleared as legitimate.

## 3. Markers and attack vectors

No TODO/FIXME/HACK markers. Attack vectors examined:

- the duplicate `#feedback-modal` id (Tech Debt 5)
- fixture-production drift (Tech Debt 6)
- fake-timer/auto-close interplay (Tech Debt 2)
- the untested Enter-submit path (Tech Debt 3)
- jsdom's listener-exception swallowing (recorded in `refactor-helpers.ts.md`)

## 4. Test coverage

This file is itself a test; the question is what it proves about `index.ts`. A
targeted coverage run (this file alone) gives `index.ts` 63.87% statements /
45.25% branch; the Enter-in-textarea `requestSubmit` lines 597-598 are
uncovered. KeyF and body-level Escape are covered by
`keyboard.test.ts:561-614`, so their absence here is correct (the body-Escape
test here is in fact a duplicate — Tech Debt 7).

- **Pinned (solid):** open via trigger; close via cancel/backdrop/Escape (including Escape from inside the textarea, which pins the input-exemption branch of `keyboardTapped`); rating→hidden sync; message→hidden sync; the three fetch-outcome messages; failure-path message/rating preservation; no auto-close on failure; inline error rendering; the logged cause.
- **Must:** the Netlify POST contract (Tech Debt 1).
- **Should:** Enter-submit; close-path assertion depth and context JSON (Tech Debt 3-4).
- **Skip:** focus-on-open (cosmetic convenience).

## 5. Call frequency

Every `test:unit` run, locally and in pwa-ci on each PR push. ~16 s standalone
(fixture bootstrap dominates; 30 s `beforeAll` timeout matches the other
integration suites).

## 6. Static analysis findings

`grep_windows_antipatterns.py`: clean. `validate_findings.py`: 10/10 records
valid. Toolkit reviewers run (per-file, Medium risk, test-file rule):
type-design-analyzer, silent-failure-hunter, pr-test-analyzer.

## Defects

None identified.

## Tech Debt

Items 1-6 were bundled into ticket
[#752](https://github.com/wainwmr/spem-player/issues/752) (one coherent editing
pass: fixture first, then assertions), closed not_planned on 2026-07-12 under
the cold ticketability judge's ruling (Item
[#1293](https://github.com/wainwright1000/spem-tools/issues/1293): real and
qualifying, but not worth a standalone ticket). All six are RR-only and ride
along with adjacent work; the #752 citations are kept for traceability.

1. **Pin the Netlify POST contract.** [#752](https://github.com/wainwmr/spem-player/issues/752) All three submission tests stub fetch but never read its call arguments (lines 149-184), so the URL, method, urlencoded content-type, and body fields `form-name`/`bot-field`/`rating`/`message`/`context` (`index.ts:746-753`) are unguarded by any layer; Netlify silently drops mismatched submissions. Q7 (Maintainable): parse the body back through `URLSearchParams` in each test. Top-rated gap by pr-test-analyzer; found independently by silent-failure-hunter.
2. **Pin the 1500 ms auto-close and modal reuse.** [#752](https://github.com/wainwmr/spem-player/issues/752) Fake timers are armed (line 136) but never advanced, so `showFeedbackResult`'s close path (`index.ts:499-507`: modal+backdrop hide, `resetFeedbackForm` for the next open) never fires in any test. Q7: `vi.advanceTimersByTime(1500)` in the success test.
3. **Test the Enter-in-textarea submit path.** [#752](https://github.com/wainwmr/spem-player/issues/752) `index.ts:711-716` (preventDefault + `requestSubmit`, Shift+Enter exempt) is uncovered (coverage lines 597-598); the modal's primary send gesture. Q7: dispatch Enter / Shift+Enter with a `requestSubmit` spy. Cross-ref: `refactor-index.ts.md` item on uncovered regions already names this handler.
4. **Deepen close-path assertions; stop cross-test state leak.** [#752](https://github.com/wainwmr/spem-player/issues/752) Cancel/Escape tests assert only `modal.style.display` — not backdrop hidden, not form reset; the context JSON is never parsed; the star-4/message state from earlier tests leaks into the submission tests because the submission `beforeEach` (lines 135-142) resets only display and result text. Q7.
5. **Remove the duplicate `#feedback-modal`.** [#752](https://github.com/wainwmr/spem-player/issues/752) `helpers.ts:22` ships an empty stub in BASE_INTEGRATION_FIXTURE and the `beforeAll` injects a second modal (lines 19-38); the injected one wins `getElementById` (tests AND `index.ts:50`) only by tree order of the `afterend` insertion. A fixture reorder silently rebinds everything to the empty stub. Q7; flagged independently by all three reviewers.
6. **Source the fixture from production markup (design).** [#752](https://github.com/wainwmr/spem-player/issues/752) The injected markup is a hand-copy of `index.html:125-161` and has drifted: production radios are DOM-ordered 5,4,3,2,1 (fixture 1..5, so `stars[3]` means value "4" in test, "2" in production); the production visible form's load-bearing `name="feedback-visible"` (must NOT match `index.ts:55`'s `form[name="feedback"]` selector) is absent from the fixture, so that invariant is untested; production hides the modal via CSS, the fixture via inline style. The class bit before (commit 4b74674). Q7 (design lens): extract `#feedback-modal` + `form[name="feedback"]` from `index.html` in the configure callback so drift breaks the test; subsumes items 4-5's fixture halves. *(Updated 2026-07-13: the index.html hunt re-verified the coupling (field sets identical today) and added the priority evidence: on drift, three layers stay silent at once — this fixture-pinned test passes, Netlify returns 200 and discards unknown fields, and the user sees "Thank you" — so user feedback would be lost with no signal anywhere. Recorded against the hidden form in refactor-index.html.md; still rr-only per the #752 ruling, surfaced to Andrew in the hunt report.)*
7. **Drop the duplicate body-level Escape test.** Lines 89-96 duplicate `keyboard.test.ts:598-614` (same document listener, same close-both assertion); only the textarea-Escape variant (lines 98-108) adds value here. Q6, trivial: RR-only, rides along with #752's editing pass.
8. **Name or delete the arbitrary 100 ms afterAll sleep.** Lines 53-58 pause the controls then wait a real 100 ms documenting no condition; whatever async settling it covers errors invisibly outside the window. RR-only (the companion rAF-stub note lives in `refactor-helpers.ts.md`).

## Investigations

None identified.

## False Positives

1. Mixed lifecycle imports (`afterAll`/`beforeEach` used unimported, line 53/135) — legitimate: `globals: true` in `vite.config.ts:68` plus `"vitest/globals"` types; cleared by two reviewers.
2. Optional-chaining assertions (`modal?.style.display`) suspected vacuous — not so: a null element yields `undefined`, which fails the exact-string matcher.
3. `as HTMLFormElement`-style casts — house style mirroring `index.ts:40-64` per `doc/CONTRIBUTING.md` § Code Style; not re-standardised.

## Known / Yeah-We-Know

None identified.

## Resolved

None identified.
