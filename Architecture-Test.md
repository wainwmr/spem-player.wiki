# Architecture — Test

- **Area(s):** Test
- **Related files:** `packages/pwa/src/test/*.test.ts`, `packages/pwa/e2e/*.spec.ts`
- **Verified against:** origin/main@01ec2cdfb115a80fdba26f1dab8c7c2d32508b9f (2026-06-30)

This page documents the test architecture — unit tests via Vitest, end-to-end tests via Playwright, and shared dependencies. It is the canonical reference for any ticket touching `packages/pwa/src/test/`, `packages/pwa/e2e/`, or the test configuration.

## Overview

Unit tests run in Vitest with jsdom. E2E tests run in Playwright with Chromium, Firefox, and WebKit. The test suite is medium-sized: ~16 test files, ~136 tests total.

## Files in scope

- `packages/pwa/src/test/*.test.ts` — Vitest unit tests (jsdom environment). Run via `npm run test:unit`.
- `packages/scores/test/buildScores.integration.test.ts` — Subprocess-heavy Vitest integration test for the `buildScores` pipeline. Run via `pnpm --filter @spem/scores test:integration`. Gated in CI by `dorny/paths-filter` on pull requests; see `doc/CI.md` § integration job for the canonical path list.
- `packages/pwa/e2e/*.spec.ts` — Playwright end-to-end tests (real browser).
- See `Architecture-Tooling` for test configuration details (packages/pwa/vite.config.ts, packages/pwa/playwright.config.ts).

## Test pyramid

Unit tests cover:

- Parser logic (`lily.test.ts`) — Ohm grammar matching, note pitch classes, false-relation detection.
- Custom elements (`score.test.ts`, `canvas.test.ts`, `controls.test.ts`, etc.) — DOM lifecycle, attribute changes, event dispatch.
- State helpers (`common.test.ts`, `config.test.ts`) — bar/time conversion, URL parsing.
- Integration (`spem.test.ts`) — event wiring, global state.

E2E tests cover:

- Smoke tests (`smoke.spec.ts`) — page loads, basic interaction.
- Bar navigation (`bar-navigation.spec.ts`) — keyboard and click navigation.
- Keyboard shortcuts (`keyboard-bar-jump.spec.ts`) — jump-to-bar behaviour.

jsdom limitations matter for custom-element tests. `music-canvas` requires the `canvas` package. `music-score` requires SVG parsing and `getBoundingClientRect` mocking.

## Shared test helpers

`packages/pwa/src/test/helpers.ts` is the canonical home for shared Vitest infrastructure. Introduced by PR [#343](https://github.com/wainwmr/spem-player/pull/343) (ticket [#115](https://github.com/wainwmr/spem-player/issues/115)) to consolidate two duplicated copies that previously lived in `controls.test.ts` and `score.test.ts`. Exports:

- `waitForEvent(element, eventName, handler, c?, p?, b?)` — Promise-based event-wait helper used by ~30 call sites across `controls.test.ts` and `score.test.ts`. Resolves with the handler's return value, removes the listener on resolve/reject.
- `expectedBar`, `expectedChoir`, `expectedPart` — module-level vars set as a side-effect of every `waitForEvent` call and read by callers' event handlers.
- `setupIntegrationFixture(configure?)` — shared jsdom fixture + app bootstrap for the four integration suites (`darkmode.test.ts`, `feedback.test.ts`, `keyboard.test.ts`, `setbar.test.ts`). Introduced by PR [#740](https://github.com/wainwmr/spem-player/pull/740) (ticket [#694](https://github.com/wainwmr/spem-player/issues/694)). The optional `configure()` hook lets a suite inject file-specific markup (for example, the feedback modal) before the app boots.

The mutable-globals pattern is fragile (two overlapping `waitForEvent` calls race on the `expected*` vars) but matches the pre-extraction behaviour. Item [#270](https://github.com/wainwright1000/spem-tools/issues/270) tracks the redesign to closure-based expectations; the extraction by itself does not fix it.

`packages/pwa/src/test/helpers.test.ts` provides a single direct test of the happy path. The branch coverage for `waitForEvent` is almost entirely indirect, via the consuming test files.

## Shared Vitest setup (`packages/pwa/src/test/setup.ts`)

`packages/pwa/src/test/setup.ts` runs before every Vitest suite (wired via the test config) and installs two pieces of global test infrastructure:

- `globalThis.__SPEM_TEST_SVG_LOADER` — fixture SVG loader consulted by `MusicScore.#loadSvg()` as a fallback after the `MusicScore.testSvgLoader` static. Installed as a global rather than the static because `vi.resetModules()` re-imports would lose a static property; the global survives. Typed by the ambient `declare global` in `packages/pwa/src/ts/common.ts`.
- A global `vi.mock("virtual:pwa-register", ...)` stub (PR [#540](https://github.com/wainwmr/spem-player/pull/540), ticket [#530](https://github.com/wainwmr/spem-player/issues/530)). `virtual:pwa-register` is supplied by vite-plugin-pwa at build time only; without the stub, any suite that transitively imports `packages/pwa/index.ts` (which imports `pwa-update.ts`) fails at import under Vitest on Windows, where Node rejects the unresolved virtual id. The stub returns a no-op `registerSW`.

Per-file overrides take precedence: `pwa-update-toast.test.ts` hoists its own `vi.mock("virtual:pwa-register", ...)` where it needs access to the registration callbacks. New suites needing different behaviour from a setup-level mock should follow that pattern rather than editing the shared setup.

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

`lily.ts` exports `scores` and `barCount` as module-level mutable globals. `notesByQuant` and `ranges` were previously module-level but are now local to `processLilypond()` and returned in `LilypondData` (PRs #105/#106). `MusicCanvas.ts` caches the returned Maps in instance fields during `#init()`.

The `setupLilypondParser` test previously asserted `dict.length === 0`; since `dict` no longer exists as a module-level export, that assertion has been removed or updated. Vitest module isolation remains relevant for `scores` and `barCount`.

Implication: tests of modules with mutable globals are silently dependent on Vitest's default isolation behaviour. Disabling isolation (e.g. for performance) would break tests in `lily.test.ts`, `canvas.test.ts`, `controls.test.ts`, and `spem.test.ts`.

### Full-suite CPU contention

Parser-intensive tests slow down ~3× under full suite load compared to isolation:

- `lily.test.ts` / `processLilypond`: ~0.7s isolated, ~2.3s full suite.
- `score.test.ts` / all-bars SVG load: ~7s isolated, ~20s full suite before the fix (ticket #307). **Resolved** by PR #345 (2026-05-24, commit `ecbfa12`), which restored `maxWorkers: 4` and `testTimeout: 10000` in `packages/pwa/vite.config.ts`. Current full-suite run: ~700 ms.

The slowdown is CPU contention from parallel test file initialisation, not a code defect.

### Ohm bundle staleness

Any test importing `lily.ts` or the Ohm grammar bundle will fail if `npm run build:ohm` has not been run after a grammar change. The error is typically a module-not-found or parse failure on the bundled grammar file.

### Coverage instrumentation gaps

v8 coverage (via `@vitest/coverage-v8`) does not instrument plain object literal exports as executable code. Modules such as `config.ts` that export `export default { ... }` show 0% coverage even when tests actively read from the object. This is a known instrumentation limitation, not a test gap.

Implication: 0% coverage on data-only modules should not trigger alarm. Verify by checking whether the test file imports and asserts against the module's values before treating it as uncovered.

### Playwright flakiness

E2E tests require a production build (`npm run build`). Running against a stale build is a known risk (ticket #239).

### Shared test setup drift

**Resolved by PR [#740](https://github.com/wainwmr/spem-player/pull/740) (ticket [#694](https://github.com/wainwmr/spem-player/issues/694)).** The four integration test files (`darkmode.test.ts`, `feedback.test.ts`, `keyboard.test.ts`, `setbar.test.ts`) now call `setupIntegrationFixture()` from `helpers.ts` instead of duplicating `beforeAll` bootstrap code. The helper constructs the DOM fixture, mocks `requestAnimationFrame` and `HTMLMediaElement`, imports the custom elements, and boots the app; an optional `configure()` hook injects file-specific markup before bootstrap. Net -85 lines; behaviour unchanged.

The `matchMedia` mock was removed from all four files in #683 (2026-06-22) before the extraction; the helper carries no `matchMedia` mock.
