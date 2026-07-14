# Refactor Report: playback-toggle.spec.ts

- **Generated:** 2026-07-07 12:09 UTC
- **Updated:** 2026-07-13 20:08 UTC
- **Commit:** 7adab98
- **Scope:** packages/pwa/e2e/playback-toggle.spec.ts
- **Target file hash:** 8fef2930fc6372f84bde7733843a5e603e8be93a54f7b6868559b3ff865cc203
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 4
- Investigations: 0
- False Positives: 3
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 2
- Audited: 2026-07-07

## File-level summary

Playwright e2e spec (128 lines, 5 tests) for the playback toggle: Space/Enter
on body focus (the page-level `keyboardTapped` path in `packages/pwa/index.ts`),
Enter/Space on the focused play/pause button (native `<button>` activation, the
[#634](https://github.com/wainwmr/spem-player/issues/634) fix), and the
button-stays-circular layout regression from
[#398](https://github.com/wainwmr/spem-player/issues/398). Runs against a
production preview build (`webServer`, `reuseExistingServer: false`) in
chromium, firefox, and webkit. Each test patches
`HTMLAudioElement.prototype.play` via `page.evaluate` so autoplay policy cannot
block the toggle.

The e2e-unique value (2026-07-07 hunt assessment): native keyboard activation
of the button (jsdom cannot synthesise click from Enter/Space keydown), the
no-double-toggle contract (native click plus page handler would net to a no-op
and fail the visibility assertions if the `control`-class guard dropped), and
real layout under reflow. The toggle logic itself is duplicated at unit level
(`keyboard.test.ts`), which is comprehensive on the handler's guards.

## Code character

Clean, conventional Playwright. Auto-waiting web-first assertions throughout;
one non-retrying numeric read (`scrollY`) and one snapshot geometry check
(`boundingBox`). Audio-mock setup is copy-pasted per test rather than shared; the file imports
`test`/`expect` from `e2e/helpers/page-errors.ts` ([#775](https://github.com/wainwmr/spem-player/issues/775)).
Comments are accurate and cite tickets.

## Markers and attack vectors

- No TODO / FIXME / HACK / XXX markers found.
- Attack vectors used by the hunt: the mock's fidelity and timing, locator
  robustness, false-green channels (assertions that pass while the guarded
  behaviour is broken), and what the spec cannot see (page errors, media
  failures).

## Test coverage

The target is itself a test file; coverage here means what it pins, not what
covers it. The five tests exercise: body-focus Space toggle, body-focus Enter
toggle, focused-button Enter activation, focused-button Space activation plus
a no-scroll sample, and button circularity across a recording switch. Gaps
found by the hunt are recorded as Tech Debt below (ticketed
[#776](https://github.com/wainwmr/spem-player/issues/776)) — the notable ones:
the two #634 tests do not pin focusability itself, the page-level no-scroll
behaviour (#10 class) has no e2e pin, and icon exclusivity (spinner hidden
while playing) is unasserted. NumpadEnter stays with
[#711](https://github.com/wainwmr/spem-player/issues/711).

## Call frequency

Invoked by `pnpm run e2e` (Playwright `testDir: "./e2e"`,
`packages/pwa/playwright.config.ts`), which CI runs in
`.github/workflows/pwa-e2e.yml` on its schedule; also run locally before
pushing per `doc/CONTRIBUTING.md`. Not imported by any other module. The
workflow's silent-stop risk is tracked separately
([#726](https://github.com/wainwmr/spem-player/issues/726), In Progress).

## Static analysis findings

None identified. (Windows anti-pattern grep: clean; ESLint covers the file via
the repo config.)

## Defects

None identified. Two defect-candidates surfaced by reviewers (the #634
false-green channel and the missing page-error capture) were reclassified at
triage: both pass today and are latent detection gaps, which the isitabug rule
excludes from Tooling bug ("broken now, not a latent weakness that still
passes"). They are recorded as Tech Debt below and both are ticketed.

## Tech Debt

1. Ticketed [#776](https://github.com/wainwmr/spem-player/issues/776) —
   harden this spec (bundles hunt findings F1/F2/F4/F6/F7/F8): pin focus with
   `toBeFocused()` in the two #634 tests (closing the silent `focus()` no-op
   false-green channel — the page-level handler toggles anyway when focus stays
   on body); add the body-focus no-scroll case (tall page, settle a frame,
   `scrollY === 0`; Space only, arrows stay with
   [#240](https://github.com/wainwmr/spem-player/issues/240)) — the only layer
   that can catch a `{passive: true}` listener regression reintroducing the #10
   iPad wiggle; replace the positional `svg").nth(1)` locators with id-keyed
   `svg#pause` and assert the exclusive icon triple (the initial bare
   `toBeHidden()` is vacuous on a zero-match locator, and a stuck spinner
   during playback currently passes); extract a typed `mockAudioPlay(page)`
   helper (`this: HTMLAudioElement` parameter form, dropping the dead
   `dispatchEvent(new Event("play"))` — nothing listens for it); and assert an
   observable of the recording change in the #398 test (its reflow premise is
   currently assumed, not asserted).
2. Design note (hunt finding F10, RR-only): the spec-hardening findings share
   one shape — the e2e layer lacks a small shared helper/fixture module
   (error capture, audio mock, icon-state assertions) that specs compose;
   `e2e/helpers/computed-style.ts` (#714) established the pattern but nothing
   followed. Realised jointly by #775 and #776; no separate work.
3. RR-only (hunt finding F3): the NumpadEnter e2e case rides with
   [#711](https://github.com/wainwmr/spem-player/issues/711) — its parked
   branch adds the unit coverage; a body-focus NumpadEnter press is
   page-handler-only, so the e2e residue is marginal.

## Investigations

None identified.

## False Positives

1. `nth(1)` as a *silent* false-pass channel (type-design reviewer claim,
   2026-07-07): refuted — only the pause icon has the asserted
   hidden -> visible -> hidden pattern, and `#showIcon`'s all-or-nothing guard
   leaves all three icons visible when any SVG fails to parse, so every
   plausible misbinding fails an assertion loudly. The real (lesser) cost is a
   misleading failure message, recorded under Tech Debt item 1.
2. Recording-switch rebuild async gap in the #398 test (type-design reviewer
   claim, 2026-07-07): refuted — the chain `toggleRecording` -> `setRecording`
   -> `controls.setAttribute` -> `attributeChangedCallback` ->
   `#buildChoirDropdown` is fully synchronous (custom-element attribute
   reactions are synchronous), so the post-click `boundingBox()` reads settled
   geometry. The separate premise-unasserted weakness is Tech Debt item 1.
3. Mock installation timing (post-`goto` patch): verified sound — no `play()`
   call is reachable before the awaited `evaluate`, prototype patching covers
   the pre-existing `Audio` instance via dynamic lookup, and a non-applied mock
   self-detects (the bare catch reverts the icon and `toBeVisible` fails).

## Known / Yeah-We-Know

None identified.

## Resolved

### Resolved by #808 merge (2026-07-13)

- [#775](https://github.com/wainwmr/spem-player/issues/775) — (closed — completed) (was Tech Debt
  item 2) e2e-wide page-error capture, hunt findings F5/F9. Resolved by PR
  [#808](https://github.com/wainwmr/spem-player/pull/808), merge commit `cd38416`:
  the shared fixture `e2e/helpers/page-errors.ts` captures `pageerror`,
  `console.error`, and `/audio/` request failures suite-wide and fails the test at
  teardown on any capture. This spec's part was the one-line import swap to
  `import { test, expect } from "./helpers/page-errors"`.
