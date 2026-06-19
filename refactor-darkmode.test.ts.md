# Refactor Report: packages/pwa/src/test/darkmode.test.ts

- **Generated:** 2026-06-10 22:33 UTC
- **Updated:** 2026-06-19
- **Commit:** 779e912
- **Scope:** packages/pwa/src/test/darkmode.test.ts
- **Target file hash:** 226909c03c37c876b528ca3e417c5d20c2eed78ddf09ca28d6e70b215e24c071

## Summary

- Defects: 0
- Tech Debt: 2
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Audited: 2026-06-19
- BT-v2 reclassified: 2026-06-17
- bh3 lens pass: 2026-06-19 (CLAUDE) — 1 ticketable-TD filed (#683, dead matchMedia mock across 4 files); item 2 confirmed RR-only; 0 defects

## File-level summary

Vitest integration test for dark/light mode toggling. Four tests exercise the default theme, click toggling on `#darkswitch`, and icon visibility updates. The suite imports custom elements and `packages/pwa/index.ts` inside a `beforeAll` block that constructs a DOM fixture and installs window/media mocks.

## Code character

- Small surface area: 110 lines, 4 tests.
- Stateful test sequence: later tests assume earlier tests leave the DOM in a particular class state.
- Heavy shared setup copied from three sibling integration test files.

## Markers and attack vectors

- No TODO/HACK/BUG/FIXME markers found.
- Attack vectors considered:
  - Shared mutable DOM state between tests.
  - Dead mocks propagated by copy-paste.
  - Incorrect element type cast in `afterAll` cleanup.

## Test coverage

Coverage was not re-run for this hunt (low risk, prior scan 2026-05-18). The file tests:

- Default dark mode body class.
- Click toggle to light and back.
- Icon `display` attribute updates.

Untested branches/gaps:

- URL parameter parsing for theme (`?dark=false`) is handled in `packages/pwa/index.ts:parseURL()` and not covered here.
- `colors(true)` and `canvas.draw()` calls inside `toggleDark()` are not asserted.

Categorisation: Skip — the existing tests cover the user-facing toggle behaviour; the gaps are side-effect paths better tested at integration or e2e level.

## Call frequency

Invoked by `pnpm test:unit` and the full `pnpm test` suite. The file is one of four integration-style test files that transitively import `packages/pwa/index.ts` to exercise end-to-end wiring. Each run constructs the DOM fixture once (per-file, `beforeAll`) and dispatches four click events.

## Defects

None identified.

## Tech Debt

1. **Dead `matchMedia` mock** (lines 11–18). The mock is copied into `darkmode.test.ts`, `feedback.test.ts`, `keyboard.test.ts`, and `setbar.test.ts`, but `packages/pwa/index.ts` does not consult `window.matchMedia`. Already documented in `tests-local/architecture-test.md`; remove from all four files or extract shared setup so the dead code is not propagated. BT-v2: real, not broken, RR-only Tech Debt (Simplify — spans four files, but the prior hunt called it too small). **Reclassified 2026-06-19 (CLAUDE), ticketed [#683](https://github.com/wainwmr/spem-player/issues/683)** — verified dead (0 production `matchMedia` uses), ~32 lines across four files, with a copy-paste propagation cost (Q6 Simplify + Q7).

2. **Incorrect `HTMLMediaElement` cast in `afterAll`** (lines 86–88). `document.querySelector("music-controls")` returns a custom element, not an `HTMLMediaElement`. The cast is misleading even though `pause()` exists on the custom element. BT-v2: real, not broken, RR-only Tech Debt (Maintainable — misleading type).

## Investigations

None identified.

## Known / Yeah-We-Know

None identified.

## Resolved

- [#542](https://github.com/wainwmr/spem-player/issues/542) — (closed — completed) test ordering dependency in `darkmode.test.ts` (merged c1ba558). Verified on `main`: `beforeEach` resets body class and icon state; test 1 captures `defaultHadLightTheme` at load time.
