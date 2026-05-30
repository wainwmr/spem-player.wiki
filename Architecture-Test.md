# Architecture — Test

- **Generated:** 2026-05-18 16:13 UTC
- **Updated:** 2026-05-18 23:40 UTC
- **Commit:** c0b846e

This page documents the test architecture — unit tests via Vitest, end-to-end tests via Playwright, and shared dependencies. It is the canonical reference for any ticket touching `src/test/`, `e2e/`, or the test configuration.

## Overview

Unit tests run in Vitest with jsdom. E2E tests run in Playwright with Chromium, Firefox, and WebKit. The test suite is medium-sized: ~16 test files, ~136 tests total.

## Files in scope

- `src/test/*.test.ts` (excluding `src/test/integration/`) — Vitest unit tests (jsdom environment). Run via `npm run test:unit`.
- `src/test/integration/*.test.ts` — Subprocess-heavy Vitest integration tests (e.g. the `buildScores` pipeline). Run via `npm run test:integration`. Gated in CI by `dorny/paths-filter` on pull requests; see `doc/CI.md` § integration job for the canonical path list.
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

### Layer decision criteria

`doc/TESTING.md` is the canonical reference for choosing which layer a new test belongs in. Summary: unit (Vitest + jsdom) for pure functions and custom-element lifecycle that jsdom can simulate; integration (Vitest, no jsdom) for subprocess-heavy or file-system-touching flows (e.g. `buildScores`); E2E (Playwright) for full-browser behaviour jsdom cannot fake (audio, real layout, multi-page navigation). If a unit test needs to mock more of the DOM than the assertion is actually verifying, promote it.

### Probes excluded from eslint

`probes/` holds transient bug-hunt scripts (`.cjs`) and is excluded from `eslint . --max-warnings 0` via `eslint.config.js`. Probes are intentionally short-lived and should not block CI on style issues.

### CI duration budget

`.github/workflows/ci.yml` logs per-phase duration in a step-summary block ("## CI duration (measured phases)") and emits `::warning::` annotations when individual phases exceed soft budgets (the integration job's 120s/360s tiers from PR [#403](https://github.com/wainwmr/spem-player/pull/403), ticket [#379](https://github.com/wainwmr/spem-player/issues/379)). The warnings are advisory — they do not fail the build — but rising durations should be investigated before they become a sustained regression.

## Shared test helpers

`src/test/helpers.ts` is the canonical home for shared Vitest infrastructure. Introduced by PR [#343](https://github.com/wainwmr/spem-player/pull/343) (ticket [#115](https://github.com/wainwmr/spem-player/issues/115)) to consolidate two duplicated copies that previously lived in `controls.test.ts` and `score.test.ts`. Exports:

- `waitForEvent(element, eventName, handler, c?, p?, b?)` — Promise-based event-wait helper used by ~30 call sites across `controls.test.ts` and `score.test.ts`. Resolves with the handler's return value, removes the listener on resolve/reject.
- `expectedBar`, `expectedChoir`, `expectedPart` — module-level vars set as a side-effect of every `waitForEvent` call and read by callers' event handlers.

The mutable-globals pattern is fragile (two overlapping `waitForEvent` calls race on the `expected*` vars) but matches the pre-extraction behaviour. Item [#270](https://github.com/wainwright1000/spem-tools/issues/270) tracks the redesign to closure-based expectations; the extraction by itself does not fix it.

`src/test/helpers.test.ts` provides a single direct test of the happy path. The branch coverage for `waitForEvent` is almost entirely indirect, via the consuming test files.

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

### Shared test setup drift

Four integration test files (`darkmode.test.ts`, `feedback.test.ts`, `keyboard.test.ts`, `setbar.test.ts`) share near-identical `beforeAll` blocks: DOM fixture construction, `matchMedia` mock, `requestAnimationFrame` mock, `HTMLMediaElement` prototype mocks, and custom element imports. The `matchMedia` mock is dead code — `index.ts` does not use it — propagated by copy-paste across all four files.

Implication: duplicated setup is a maintenance liability. Changes to the app bootstrap (new DOM elements, changed mock requirements) must be updated in four places. Extracting shared setup into a helper would reduce drift and surface unnecessary mocks.
