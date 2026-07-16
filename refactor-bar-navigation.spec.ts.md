# Refactor Report — bar-navigation.spec.ts

- **Generated:** 2026-07-12 07:55 UTC
- **Updated:** 2026-07-12 07:55 UTC
- **Commit:** 082b6b9
- **Scope:** packages/pwa/e2e/bar-navigation.spec.ts
- **Target file hash:** 7a74aeb6ea421a6518770c7b5bd99cbc4a13264b257ce3dac01e0202fab5b570
- **Reviewers:** spawned: spem-code-reviewer, spem-type-design-analyzer, spem-silent-failure-hunter, spem-pr-test-analyzer

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 3
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 1
- Audited: 2026-07-12

## 1. File-level summary

A single Playwright end-to-end spec (14 lines) that pins one boundary of bar
navigation: pressing ArrowRight while on the last bar (139) wraps the player to
bar 0. It loads `/?bar=139`, asserts the `music-controls` `bar` attribute is
`139`, presses ArrowRight, and asserts the attribute becomes `0`. Consumed by
Playwright across Chromium, Firefox, and WebKit via `packages/pwa/playwright.config.ts`
(no `testMatch` filter, so it runs on all three projects). The e2e suite is a
**nightly detector, not a merge gate** (`.github/workflows/pwa-e2e.yml` runs on
schedule/dispatch only; `ci` is `check && build && test:unit`).

## 2. Code character

Terse and clean. One `test.describe`, one `test`. Concrete assertions, a plain
custom-element locator (`page.locator("music-controls")`, not a positional
`nth`), and a pre-state guard (`bar == "139"`) before the key press. No markers,
no skips, no `@ts-` suppressions.

## 3. Markers and attack vectors

- No markers found (no TODO / FIXME / HACK / skip / only / @ts- in the file).

## 4. Test coverage

This file *is* a test. The behaviour it exercises (bar wrap on arrow navigation)
is additionally pinned in fast jsdom unit tests, so the e2e is real-browser
confirmation rather than the sole coverage:

- `packages/pwa/src/test/setbar.test.ts` — wraps 140 -> 0, 141 -> 0, and negative -> 139 (both `setBar` branches).
- `packages/pwa/src/test/keyboard.test.ts` — the page-level ArrowLeft/ArrowRight seek handlers, auto-repeat exemption, Alt fine-seek.

Untested end-to-end (Should, not Must, since the logic is unit-covered): the
symmetric ArrowLeft wrap (bar 0 -> 139); propagation of the wrapped bar to
`music-score` and `music-canvas`; the user-visible `#bar-field` value.

## 5. Call frequency

Invoked by the Playwright runner on the nightly `pwa-e2e.yml` schedule and on
manual `workflow_dispatch`; the spec is auto-collected by
`packages/pwa/playwright.config.ts` (no `testMatch` narrowing). Not run in the
PR merge gate.

## 6. Static analysis findings

Windows anti-pattern grep (`grep_windows_antipatterns.py`): no matches. No
static errors. Four in-housed reviewers (spawned as independent fresh-context
subagents) converged: the single assertion is sound and **not** false-green
(the line-8 guard proves the URL seed took; the target `0` differs from every
non-wrap outcome), the locator is non-positional, and `toHaveAttribute`
auto-waits (no race). No defect.

## 7. Defects

None identified.

## 8. Tech Debt

1. **Harden the spec: pin focus, assert score/canvas, add the symmetric wrap.**
   [#794](https://github.com/wainwmr/spem-player/issues/794) — internal.
   The wrap fires only because focus rests on `<body>` (the page-level
   `keyboardTapped` early-returns for `.control`/input targets, `index.ts:262-264`,
   and nothing autofocuses the bar `<input>`); focus is never set or asserted, so
   a future autofocus of `#bar-field` would route ArrowRight to the native input
   (`MusicControls.ts:134-152`, caret default, no wrap) and redden the test for an
   unrelated reason. `setBar` writes the wrapped bar to `music-controls`,
   `music-score`, and `music-canvas` (`index.ts:170-176`); the test asserts only
   `music-controls`, so a stale-derived-value regression on score/canvas passes
   unseen. The symmetric ArrowLeft wrap (bar 0 -> 139) has no e2e. Q7-maintainable;
   last un-hardened e2e spec of the #776/#780/#788/#789 tranche. The wrap logic
   itself is already unit-pinned (see § 4), so the value is the real-browser
   integration-through-focus path plus false-failure removal.

2. **Magic `139` couples silently to the `barCount` invariant** (lines 4, 5, 8).
   The last-bar index is hardcoded with no pointer to the app's computed
   `barCount` (`lily.ts:299/325`; `config.ts:28-29` final bar-array entry). An
   e2e drives a real browser via URL and cannot cheaply import the runtime
   module-level `barCount`, so hardcoding a boundary is acceptable; a one-line
   comment tying `139` back to the source of truth removes the surprise. RR-only;
   fold into #794 if it lands. (Note: bar 0 is the intro/pre-roll bar, per
   `doc/CONTRIBUTING § Key Conventions`.)

3. **Architecture-Test overstated this spec's scope** (`wiki/Architecture-Test.md`).
   The page described `bar-navigation.spec.ts` as covering "keyboard and click
   navigation"; the file covers one keyboard boundary and no click navigation.
   Corrected in this hunt (see § Resolved). RR-only doc-accuracy fix, not
   ticketed.

4. **Pause-on-forward-wrap is documented but unasserted** (spec header comment;
   `setBar`, packages/pwa/index.ts). The forward wrap (`b >= 140`) also calls
   `controls.pause()`; the backward wrap does not, deliberately. The #794 tests
   run on a paused page, so the pause is a no-op there and is not asserted: a
   regression removing that `controls.pause()` would pass the suite silently
   (playback runs off the end and loops). Pinning it needs a play-then-wrap
   e2e test (start playback near bar 139, ArrowRight across the wrap, assert
   paused). Raised by the Vera gate on
   [#794](https://github.com/wainwmr/spem-player/issues/794) (cycle 3,
   2026-07-16, pr-test lens); no open ticket covers it (board searched,
   parked included). Maintainable, RR-only ride-along for the next
   playback-adjacent e2e change.

## 9. Investigations

None identified.

## 10. False Positives

None identified.

## 11. Known / Yeah-We-Know

None identified.

## Resolved

- Tech Debt 3 (Architecture-Test scope overstatement): corrected in this hunt —
  the Test architecture page's bar-navigation line now names the actual scope
  (ArrowRight boundary wrap), 2026-07-12.
