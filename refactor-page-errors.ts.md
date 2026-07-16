# Refactor Report: packages/pwa/e2e/helpers/page-errors.ts

- **Generated:** 2026-07-16 01:30 UTC
- **Updated:** 2026-07-16 01:30 UTC
- **Commit:** b6e1821
- **Scope:** packages/pwa/e2e/helpers/page-errors.ts
- **Target file hash:** 11a8f03d4c2e874457404079c53bb163acef501e303baf16d72dd234edcba016
- **Reviewers:** spawned: cold-verify sweep (defect-verifier + smell-weigher), 2026-07-15

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 2
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-07-16

## File-level summary

`packages/pwa/e2e/helpers/page-errors.ts` (196 lines) is the e2e page-error
capture fixture (#775). Playwright's defaults ignore uncaught page exceptions,
unhandled rejections and console errors, none of which fail a test, which is a
false-green channel because `MusicControls` updates the asserted UI before firing
its events. The fixture wraps `test`/`expect` and attaches per-test collectors for
`pageerror`, `console.error`, and failed or wrong-content-type `/audio/`
requests, failing the test at teardown if any arrived, unless matched by the
`ALLOWLIST` of expected substrings. It also registers context-level routes that
stub known off-origin beacons (for example Cloudflare Web Analytics, fulfilled 204
at `:120-121`). Every e2e spec imports `test`/`expect` from this module.

## Code character

Small, single-purpose Playwright fixture module. One `base.extend` wrapping,
three event collectors, one `ALLOWLIST`, a small set of `context.route` stubs, and
a teardown assertion. Comments are dense and carry the rationale (why
content-type not status, why context not page routes, why service workers are
blocked). No shared mutable state beyond the per-test captured array.

## Markers and attack vectors

- **Silent-suppression risk:** the whole module exists to remove a false-green
  channel, so any widening of `ALLOWLIST` or a reverted import re-opens it.
- **Coverage boundary:** listeners attach to the per-test `page` only; popups,
  `context.newPage()` pages, and dedicated workers are not captured (documented at
  `:15-24`).
- **Engine-string dependence:** the cancelled-audio exemption keys on an abort
  errorText that differs per browser engine (see Tech Debt 1).
- **Off-origin surface:** `index.html` loads several off-origin resources; only a
  subset is stubbed (see Tech Debt 2).

## Test coverage

`page-errors.spec.ts` pins several fixture behaviours (the ALLOWLIST match, the
audio content-type gate). It does not pin the cancelled-audio abort exemption
(Tech Debt 1) nor assert full off-origin hermeticity (Tech Debt 2).

## Call frequency

Imported by every `packages/pwa/e2e/*.spec.ts` (each spec's `test`/`expect` come
from this module rather than `@playwright/test`), so the fixture runs once per test
across the whole e2e suite, on every CI e2e run.

## Static analysis findings

None. Clean under the project lint/type gate.

## Defects

None identified.

## Tech Debt

### 1. Cancelled-audio abort exemption keys on one engine's string, with no test

The requestfailed handler exempts a cancelled audio load via `/cancel/i.test(errorText)`
(`:146`, handler `:135-148`) plus a status-0 exemption in the response handler
(`:149-172`). The regex matches WebKit's "Load request cancelled"; the code comment
(`:140-145`) notes chromium and firefox emit no requestfailed event for the
cancellation at all. No test asserts that a genuinely aborted audio fetch the app
should keep is exempted rather than counted as a page error. **BT-v2:** Tech Debt,
RR-only. Cold-verified (defect-verifier: refactor, real but not broken;
smell-weigher: qualifying-but-ride-along, Q7 maintainability, test-weighted per
[#630](https://github.com/wainwmr/spem-player/issues/630)). Was ticket
[#836](https://github.com/wainwmr/spem-player/issues/836), closed as rr-only by the
2026-07-15 cold-verify sweep. Fix: assert the exemption across engines, and pin the
audio-load gate a real abort must not trip.

### 2. Off-origin stubbing is partial, so the fixture is not fully hermetic

The context routes stub some off-origin resources (for example
cloudflareinsights.com, `:120-121`), but `index.html` loads several off-origin
resources the fixture does not stub, so a page-error spec's outcome can depend on
real third-party network behaviour (an outage of an unstubbed host) rather than
being fully controlled. **BT-v2:** Tech Debt, RR-only. Cold-verified
(defect-verifier: refactor, real but not broken; smell-weigher:
qualifying-but-ride-along, Q7 maintainability, a fragile structure made robust).
Was ticket [#851](https://github.com/wainwmr/spem-player/issues/851), closed as
rr-only by the 2026-07-15 cold-verify sweep. Fix: stub all off-origin resources
`index.html` references so the fixture's result is independent of real networks.

## Investigations

None identified.

## False Positives

None identified.

## Known / Yeah-We-Know

None identified.

## Resolved

None.
