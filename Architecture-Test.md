# Architecture — Test

- **Generated:** 2026-05-18 16:13 UTC
- **Updated:** 2026-05-19
- **Commit:** c0b846e

This page documents the test architecture — unit tests via Vitest, end-to-end tests via Playwright, and shared dependencies. It is the canonical reference for any ticket touching `src/test/`, `e2e/`, or the test configuration.

## Overview

Unit tests run in Vitest with jsdom. E2E tests run in Playwright with Chromium, Firefox, and WebKit. The test suite is medium-sized: ~16 test files, ~136 tests total.

## Files in scope

- `src/test/*.test.ts` — Vitest unit tests (jsdom environment).
- `e2e/*.spec.ts` — Playwright end-to-end tests (real browser).
- See `Architecture-Tooling` for test configuration details (vite.config.ts, playwright.config.ts).

## Test pyramid

Unit tests cover:

- Parser logic (`lily.test.ts`) — Ohm grammar matching, note pitch classes, false-relation detection.
- Custom elements (`score.test.ts`, `canvas.test.ts`, `controls.test.ts`, etc.) — DOM lifecycle, attribute changes, event dispatch.
- State helpers (`common.test.ts`, `config.test.ts`) — bar/time conversion, URL parsing.
- Integration (`main.test.ts`, `spem.test.ts`) — event wiring, global state.

E2E tests cover:

- Smoke tests (`smoke.spec.ts`) — page loads, basic interaction.
- Bar navigation (`bar-navigation.spec.ts`) — keyboard and click navigation.
- Keyboard shortcuts (`keyboard-bar-jump.spec.ts`) — jump-to-bar behaviour.

jsdom limitations matter for custom-element tests. `music-canvas` requires the `canvas` package. `music-score` requires SVG parsing and `getBoundingClientRect` mocking.

## Prerequisites

Per CLAUDE.md:

- `npm run build:ohm` must be run at least once before unit tests pass.
- `npx playwright install chromium` must be run after `npm install` before E2E tests.

## Coverage

Coverage is run via `@vitest/coverage-v8`. As of 2026-05-18:

- `lily.ts`: 97.5% statements, 84.72% branch, 100% functions, 97.24% lines.
- `music-classes.ts`: 51.51% statements (many classes are exercised only indirectly).
- `config.ts`: 0% statements (object literal export not instrumented by v8 despite dedicated tests).

Branch coverage gaps tend to cluster around defensive paths (error handling, null checks) and edge cases in parser semantic actions.

## Known fragility

### Mutable global state and module isolation

`lily.ts` exports module-level mutable globals: `dict`, `ranges`, `scores`, `barCount`, `frLocations`. Multiple test files import these. The `setupLilypondParser` test asserts `dict.length === 0`, which only passes because Vitest isolates modules per test file by default. If isolation were disabled, the assertion would fail after any test that calls `processLilypond`.

Implication: tests of modules with mutable globals are silently dependent on Vitest's default isolation behaviour. Disabling isolation (e.g. for performance) would break tests in `lily.test.ts`, `canvas.test.ts`, `controls.test.ts`, and `spem.test.ts`.

### Full-suite CPU contention

Parser-intensive tests slow down ~3× under full suite load compared to isolation:

- `lily.test.ts` / `processLilypond`: ~0.7s isolated, ~2.3s full suite.
- `score.test.ts` / all-bars SVG load: ~7s isolated, times out at 20s full suite (ticket #307).

The slowdown is CPU contention from parallel test file initialisation, not a code defect. Mitigation: raise default timeout for parser-intensive tests, or run them serially.

### Ohm bundle staleness

Any test importing `lily.ts` or the Ohm grammar bundle will fail if `npm run build:ohm` has not been run after a grammar change. The error is typically a module-not-found or parse failure on the bundled grammar file.

### Coverage instrumentation gaps

v8 coverage (via `@vitest/coverage-v8`) does not instrument plain object literal exports as executable code. Modules such as `config.ts` that export `export default { ... }` show 0% coverage even when tests actively read from the object. This is a known instrumentation limitation, not a test gap.

Implication: 0% coverage on data-only modules should not trigger alarm. Verify by checking whether the test file imports and asserts against the module's values before treating it as uncovered.

### Playwright flakiness

E2E tests require a production build (`npm run build`). Running against a stale build is a known risk (ticket #239).

### Shared test setup drift and dead mocks

Four integration test files (`darkmode.test.ts`, `feedback.test.ts`, `keyboard.test.ts`, `setbar.test.ts`) share near-identical `beforeAll` blocks: DOM fixture construction, `matchMedia` mock, `requestAnimationFrame` mock, `HTMLMediaElement` prototype mocks, and custom element imports. The `matchMedia` mock is dead code — `index.ts` does not use it — propagated by copy-paste across all four files.

Implication: duplicated setup is a maintenance liability. Changes to the app bootstrap (new DOM elements, changed mock requirements) must be updated in four places. Extracting shared setup into a helper would reduce drift and surface unnecessary mocks.

## Decision criteria

When to write unit vs integration vs E2E tests.

Unit tests (Vitest/jsdom) are appropriate for: custom element behaviour (DOM lifecycle, attribute propagation, event dispatch), parser logic (Ohm grammar, LilyPond AST), state helpers (bar/time conversion, URL parsing), and any function whose observable output depends only on its inputs and a simple DOM environment.

Integration tests (Vitest/jsdom, multiple elements) are appropriate for: event flow across components (`music-controls` → `index.ts` → `music-canvas`), state propagation in `main.test.ts` and `spem.test.ts`, and scenarios where the interaction between components is the thing under test rather than any one component in isolation.

E2E tests (Playwright, real browser) are appropriate for: any test that requires actual browser rendering — audio lifecycle, real keyboard navigation, visual layout, scroll behaviour. Playwright runs against a production build and is the only layer that can verify timing-dependent behaviour, CSS, and cross-browser compatibility.

What jsdom cannot reliably test:

- `getBoundingClientRect` — always returns zero in jsdom; mock values are not realistic.
- `AudioContext` — not implemented in jsdom; mock implementations test the mock, not the app.
- Canvas pixel output — the `canvas` package approximates 2D rendering; pixel-precise assertions are unreliable.
- CSS-triggered behaviour — jsdom does not apply stylesheets; assertions that depend on computed style will not behave as in a browser.

## Shared test helpers

What belongs in `src/test/helpers.ts`.

Three candidates are ready for extraction:

**`waitForEvent`** is duplicated across `score.test.ts` and `controls.test.ts`. The helper waits for a named custom event on a target element, returning a Promise that resolves with the event. Extraction is scoped by ticket #115, which should be worked before or alongside any ticket that adds to `src/test/helpers.ts`.

**Shared DOM fixture and mock setup** is duplicated across four integration test files (`darkmode.test.ts`, `feedback.test.ts`, `keyboard.test.ts`, `setbar.test.ts`). Each has a near-identical `beforeAll` block: DOM fixture construction, `requestAnimationFrame` mock, `HTMLMediaElement` prototype mocks, and custom element imports. The `matchMedia` mock present in all four is dead code — `index.ts` does not call `matchMedia` — propagated by copy-paste. It should be dropped during extraction, not promoted to the helper.

**`matchesWildcard`** exists only in `controls.test.ts` and is a candidate for `src/test/helpers.ts` alongside `waitForEvent`.

The target location is `src/test/helpers.ts`, exporting typed functions. The dead `matchMedia` mock should not be included.

## Python test coverage

Whether Python build scripts should have pytest coverage and how it integrates with `npm test`.

`postprocessSvg.py` is 140 lines of regex and XML mutation. v8 coverage reports 0% because the Python interpreter runs in a separate process from the JS test runner. The existing JS-side black-box test (`postprocessSvg.test.ts`) verifies that the script runs without error on a real SVG file but cannot verify the correctness of individual transformation steps. Any regression that does not crash the script will go undetected.

Three approaches are available:

### Option A (recommended): add pytest for `build/`, wire into `npm run test:py`, gate in CI

Add a `build/test/` directory with pytest tests for `postprocessSvg.py` at the function level. Add `"test:py": "python -m pytest build/test/ -v"` to `package.json` scripts. Add a step to `.github/workflows/` to run `npm run test:py`. This is the only approach that covers individual transformation logic and keeps CI honest about Python correctness.

### Option B (current state): keep JS black-box test only

Cannot verify correctness at the function level. The 0% v8 coverage reflects a genuine coverage gap, not a tooling limitation.

### Option C: add pytest, run manually, not wired into CI

Better than Option B, but a test suite that is not run consistently does not stay maintained.

Option A is the recommendation. Note: PR #284 (currently in Review) modifies `postprocessSvg.py`. Pytest tests for this file should be written after #284 merges, to target the post-#284 state rather than a moving target.

Whether to gate `npm run ci` on `test:py` is an open question — see Open Questions below.

## Open questions

1. **Python CI gating:** should `npm run ci` include `test:py`? Adding the step prevents Python regressions in the build pipeline from silently reaching `main`. The cost is increased CI time. The alternative is to gate only on PR-level checks without including `test:py` in the canonical `ci` script.

2. **Browser scope in CI:** E2E tests currently install and run all three browsers in CI. No change is recommended unless CI time becomes a concern.
