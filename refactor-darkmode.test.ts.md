- **Generated:** 2026-05-18 02:20 UTC
- **Updated:** 2026-05-18 02:20 UTC
- **Commit:** c0b846e
- **Scope:** src/test/darkmode.test.ts
- **Target file hash:** 1fea99673456944f518b47e99813f3d5733dba23c5d7c1372b7ac8de935c314e

## File-level summary

`src/test/darkmode.test.ts` is an integration-level Vitest test that verifies dark/light mode toggling via the `darkswitch` element. It bootstraps the full application by importing `index.ts`, constructs a complete DOM tree with all custom elements, and dispatches click events to verify classList and SVG icon state changes.

Consumption path: executed by Vitest as part of `npm test`.

## Code character

- Well-structured integration test with 4 meaningful assertions
- Sets up a comprehensive DOM fixture before importing the app
- Uses async `beforeAll` with a 30s timeout
- Contains a misleading type cast in `afterAll`
- Shares setup patterns with `feedback.test.ts`, `keyboard.test.ts`, and `setbar.test.ts`

## Markers and attack vectors

No BUG/HACK/TODO/FIXME/XXX markers in the file.

Attack vectors:

- Slow full-app bootstrap (~19s) may mask flakiness under CPU contention
- Fragile timing via `setTimeout(resolve, 0)` instead of explicit wait utilities
- Missing coverage for URL dark mode parameter (`?dark=0`)

## Test coverage

When run in isolation:

- `index.ts`: 36.5% statements, 14.36% branch, 26.19% functions
- `MusicCanvas.ts`: 67.07% statements, 48.91% branch
- `MusicScore.ts`: 58.64% statements, 35.86% branch
- `MusicElement.ts`: 83.33% statements, 52.94% branch
- `MusicControls.ts`: 54.59% statements, 16.25% branch
- `MusicCanvasWatcher.ts`: 56.66% statements, 0% branch
- `common.ts`: 57.69% statements, 66.66% branch
- `config.ts`: 0% (object literal export not instrumented by v8)
- `lily.ts`: 84.37% statements, 69.44% branch
- `music-classes.ts`: 51.51% statements, 48.64% branch

Must test:

- URL `?dark=0` parameter parsing (currently untested; ticket #236)
- System `prefers-color-scheme` media query path (if index.ts adds it)

Should test:

- Direct `toggleDark()` function call via `exportedForTesting`

Skip:

- Build-time logic (version injection, PWA manifest)
- Audio playback paths (out of scope for dark mode)

## Call frequency

Run once per `npm test` invocation. Slow in isolation (~19s) due to full app bootstrap including LilyPond parsing. Imported by Vitest via standard test discovery (`src/test/*.test.ts`). The test file imports `MusicCanvas`, `MusicScore`, `MusicControls`, `MusicCanvasWatcher` from `../ts/`, then imports `../../index.ts` and dispatches a `load` event.

## Static analysis findings

1. afterAll casts `music-controls` to `HTMLMediaElement` — wrong type; `music-controls` is a custom element extending `MusicElement` / `HTMLElement`, not `HTMLMediaElement`. The call to `pause()` works only because `MusicControls` defines its own `pause()` method.
2. Magic delay timeouts — `await new Promise((resolve) => setTimeout(resolve, 0))` in three tests and `await new Promise((resolve) => setTimeout(resolve, 100))` in `afterAll`. These are fragile; `vi.waitFor` or a `flushPromises` helper would be more explicit.
3. Unnecessary `matchMedia` mock — `window.matchMedia` is mocked in `beforeAll` but `index.ts` does not use it. This is a copied pattern from `feedback.test.ts`, `keyboard.test.ts`, and `setbar.test.ts`.
4. Test is slow (~19s) due to full app bootstrap including LilyPond parsing via `index.ts`. This is a known full-suite CPU contention issue (see Architecture-Test.md).
5. No test for `?dark=0` URL parameter — ticket #236 documents that this parameter has no effect. The test verifies click-toggle behaviour but not URL-driven initial state.

## Refactor items

1. Fix afterAll type cast from `HTMLMediaElement` to `MusicControls` or `HTMLElement`
2. Replace `setTimeout(resolve, 0)` with `vi.waitFor` or an explicit `flushPromises` helper
3. Remove unnecessary `matchMedia` mock unless index.ts gains dark mode system preference detection
4. Consider extracting shared test setup (DOM fixture, mock definitions, module imports) into a helper to reduce duplication across `darkmode.test.ts`, `feedback.test.ts`, `keyboard.test.ts`, and `setbar.test.ts`
5. Add a test for `?dark=0` URL parameter behaviour once ticket #236 is fixed

## Investigation items

1. Is the 30s `beforeAll` timeout still necessary? The test currently runs in ~19s. Reducing the timeout would surface slowdown regressions earlier.

## Already tracked

- [#236](https://github.com/wainwmr/spem-player/issues/236) — (closed — completed) `?dark=0` URL parameter has no effect; page always loads in dark mode (Todo)
- [#115](https://github.com/wainwmr/spem-player/issues/115) — (closed — completed) Extract duplicated waitForEvent test helper to `src/test/helpers.ts` (Todo)
- [#314](https://github.com/wainwmr/spem-player/issues/314) — (closed — completed) Review test infrastructure: coverage gaps, Python/JS boundary, and shared helpers (Todo)
- Item [#90](https://github.com/wainwright1000/spem-tools/issues/90) — (closed — completed) Investigate `score.test.ts` timeout under full Vitest suite load (Spem, Todo)
