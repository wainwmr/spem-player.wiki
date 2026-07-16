# Refactor Report: packages/pwa/e2e/pwa-update-toast.spec.ts

- **Generated:** 2026-07-16 11:29 UTC
- **Updated:** 2026-07-16 11:29 UTC
- **Commit:** d0b2700
- **Scope:** packages/pwa/e2e/pwa-update-toast.spec.ts
- **Target file hash:** 61d236bd4cd9495b2ef11596a617e542e46e4551b1bd9255fc39e6df4779aeb8
- **Reviewers:** spawned: spem-code-reviewer, spem-code-simplifier, spem-comment-analyzer, spem-type-design-analyzer, spem-pr-test-analyzer, spem-silent-failure-hunter, spem-performance

## Summary

- Defects: 3 (user-facing: 3, internal: 0)
- Tech Debt: 4
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: TBD
- Tech debt filed: TBD
- Audited: 2026-07-16

## 1. File-level summary

Playwright e2e spec (28 lines, 2 tests) for the PWA update toast added by
[#518](https://github.com/wainwmr/spem-player/issues/518) (a11y, PR
[#524](https://github.com/wainwmr/spem-player/pull/524)). The code under test is
`packages/pwa/src/ts/pwa-update.ts` (60 lines): `registerSW` wiring and
`showUpdateToast()`. The spec drives the production-shipped window hook
`__pwaShowUpdateToast` because service workers are blocked suite-wide
(`playwright.config.ts:14-21`, documented; the hook is the deliberate bridge).
Collected by `testDir ./e2e` with no `testMatch` filter, so it runs on
chromium, firefox, and webkit, workers 1, against `npm run preview` (a
production-mode build). Invoked by `pnpm run e2e` locally and the nightly
`pwa-e2e.yml` (02:00) plus `workflow_dispatch`; e2e is a nightly detector, not
a merge gate. The jsdom unit sibling
`packages/pwa/src/test/pwa-update-toast.test.ts` (9 tests) pins the
toast-local contract; this spec is the only layer where real focus semantics
and the app's global keydown handler (`index.ts` keyboardTapped) coexist.

## 2. Code character

Minimal and clean: two tests, shared shape (goto, trigger hook, assert),
imports `test`/`expect` from the page-errors fixture per the ESLint-enforced
rule. No comments of its own; the why of the hook-driven design lives only in
`playwright.config.ts`. Neither test can pass vacuously (each guards with a
positive locator assertion before acting).

## 3. Markers and attack vectors

- No TODO/FIXME/HACK markers.
- Attack vectors examined: the optional-chained hook call (silent no-op path);
  the cross-surface Escape interplay with keyboardTapped; focus theft and
  restoration; keyboard activation of the focused Refresh button; the
  ships-in-production test hook.

## 4. Test coverage

Instrumented coverage: not meaningful for a Playwright spec (the code under
test runs in a spawned browser); skipped by judgement, same class as the
subprocess-integration precedent (2026-07-08). Behavioural coverage of the
toast feature, judged across both layers:

- **Pinned here (real browser):** focus moves to Refresh on show; Escape
  dismisses.
- **Pinned in the unit sibling (jsdom):** registration wiring, toast content,
  refresh click calls updateSW(true), dismiss click, single-toast invariant,
  role/aria attributes, focus-on-show, Escape dismissal, listener cleanup.
- **Must (unpinned anywhere, and e2e-only by nature):** the three defects below
  — Escape arbitration, keystroke rerouting from the stolen focus, focus
  restoration. These are the test plan of ticket
  [#861](https://github.com/wainwmr/spem-player/issues/861) (the cold
  smell-weigher independently ruled this coverage ticketable, Q7 app-weighted;
  folded into #861 rather than a duplicate hardening ticket).
- **Should:** a Refresh-click half-pin (click, toast gone, no page error);
  updateSW(true) under the SW block may reject, so decide the page-errors
  interplay deliberately (spem-pr-test-analyzer, criticality 4).
- **Skip:** the real service-worker update path (deliberately out of reach;
  `serviceWorkers: "block"` is load-bearing for the page-errors fixture).

## 5. Call frequency

Invoked on every full e2e run: nightly `pwa-e2e.yml`, manual `pnpm run e2e`,
and ad-hoc `playwright test` runs; three browser projects each run both tests.
~10s per browser including navigation; no fixed waits.

## 6. Static analysis findings

`grep_windows_antipatterns.py`: clean. `validate_findings.py`: 8/8 records
valid. All seven toolkit reviewers spawned (per-file, high risk, test-file
rule); no stalls. spem-performance and spem-code-reviewer returned clean;
spem-type-design-analyzer ruled the repeated inline window cast proportionate
(the split e2e/src tsconfig scopes make a shared ambient declaration
structurally unavailable, so the cast is the honest shape).

## Defects

All three live in the module under test and its seam with `index.ts`; they were
surfaced by this spec's hunt (the spec itself is the layer that CAN pin them —
see § Test coverage). All three are bundled into ticket
[#861](https://github.com/wainwmr/spem-player/issues/861); cold
`defect-verifier` ruled each **defect** independently; the harm-floor (Q8,
data loss) fired on the Enter-reload path, so the bundle is a must-fix Bug.

1. **user-facing** — [#861](https://github.com/wainwmr/spem-player/issues/861)
   **One Escape dismisses every surface.** `pwa-update.ts:35-40,51` installs a
   second document-level Escape keydown consumer beside keyboardTapped
   (`index.ts:378-380`), with no arbitration in either direction: dismissing
   the toast also closes an open feedback modal (destroying the typed draft on
   current main; held #820 fixes the wipe half, not the double-dismissal) and
   the help panel. Probe-confirmed on chromium against the production preview
   at d0b2700: one Escape left the toast hidden AND the modal `display:none`
   AND the draft wiped.
2. **user-facing** — [#861](https://github.com/wainwmr/spem-player/issues/861)
   **Focus theft reroutes typing: Space starts playback, Enter reloads.**
   `pwa-update.ts:54` moves focus to the Refresh button (contrary to the ARIA
   alert pattern), and the button carries no `control` class, so keyboardTapped
   does not exempt it (`index.ts:281-288`; the #634 mechanism protects only the
   app's own controls). Probe-confirmed: Space fired `music-controls-loading`
   (audio src set) with the native button activation suppressed by the
   scroll-key preventDefault; Enter natively activated Refresh (updateSW(true),
   a reload in production, where a waiting SW exists whenever the toast shows).
   The cold verifier independently identified the missing `control` class as
   "the established, deliberate exemption mechanism ... simply not applied to
   the new toast".
3. **user-facing** — [#861](https://github.com/wainwmr/spem-player/issues/861)
   **No focus restoration on dismissal.** `removeToast()`
   (`pwa-update.ts:30-33`) has no focus bookkeeping; after Escape or Dismiss,
   `document.activeElement` is BODY (probe-confirmed) and a keyboard or
   screen-reader user re-tabs from the top (WCAG 2.4.3, incomplete focus
   management — the file implements only the show-side half). Cold-ruled a
   defect over the hunter's improvement leaning; routed on the cold verdict.

## Tech Debt

1. **Contradictory ARIA pair.** `pwa-update.ts:14-15` sets `role="alert"`
   (implicit aria-live=assertive) with an explicit `aria-live="polite"`; the
   urgency signal is engine-dependent. Cold smell-weigher: Q6+Q7,
   qualifying-but-ride-along (one line). Rides along with
   [#861](https://github.com/wainwmr/spem-player/issues/861)'s fix, whose
   shape decides which signal to keep.
2. **The `?.()` hook call misdiagnoses a wiring failure** (this file, lines
   7-9 and 18-20). A renamed or unwired `__pwaShowUpdateToast` silently
   no-ops the evaluate and both tests fail as generic locator timeouts (red,
   not vacuous — five of seven reviewers converged on diagnosability). Fix
   shape: a small helper that throws a named error inside the evaluate when
   the hook is not a function, absorbing the duplicated goto+trigger setup
   and a pointer comment naming the hook's producer. Cold smell-weigher:
   rr-only (test-infrastructure tidying; the guarded app behaviour is
   already pinned).
3. **The registerSW error path is invisible** (`pwa-update.ts:3-7`,
   [#862](https://github.com/wainwmr/spem-player/issues/862)). No
   `onRegisterError`: vite-plugin-pwa discards both registration-failure
   classes, so a production failure leaves no trace anywhere, and the class is
   structurally unobservable in every test layer (e2e blocks SWs; unit mocks
   registerSW). Compounding no-op: Refresh after a failed registration
   silently does nothing. Cold-gated: DV1 refactor (removes visibility, does
   not cause the failure), DV3 **ticketable** (Q7 app-weighted) — filed as
   [#862](https://github.com/wainwmr/spem-player/issues/862).
4. **The test-seam comment omits its load-bearing constraint**
   (`pwa-update.ts:57-60`). "Expose for e2e testing" does not say the hook
   ships in production deliberately (the e2e suite drives the production
   preview build), while the codebase's only other test seam
   (`MusicScore.ts:234-236` testSvgLoader) is env-gated with a "tree-shaken
   from production bundles" comment — a precedent that invites a well-meaning
   gate here that would strip the hook from exactly the build the spec drives
   and fail both tests as opaque timeouts. Cold smell-weigher: Q7 Comments
   case, qualifying-but-ride-along (comment-only). See also the design note
   below (False-positive-adjacent: the *exposure itself* is deliberate and
   correct; only the comment is short).

## Investigations

None identified.

## False Positives

None identified. (Design note, recorded so the next hunter does not re-flag:
the production-shipped `window.__pwaShowUpdateToast` hook is a deliberate,
documented design — `playwright.config.ts:14-21` names this spec as its
consumer — not an accidental leak. The cold verifier confirmed the config
comment plus this spec together assert the intent. Revisit only if the hook
grows capability; it must never gain arguments that reach `updateSW`.)

## Known / Yeah-We-Know

None identified.

## Resolved

None identified.
