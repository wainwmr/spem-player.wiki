# Specification: Test Infrastructure Review (#314)

The test suite has grown organically without a documented strategy for what should be unit-tested, what should be integration-tested, and what should be E2E-tested. This report identifies the concrete problems that have resulted, and recommends changes. The output of working this ticket is a set of further tickets, sized and sequenced, not code changes.

## Problems

### No test strategy — and what it has produced

The absence of documented decision criteria has left four visible traces:

**Zero-assertion tests.** `musicelement.test.ts` contains four tests with no `expect()` calls. They pass regardless of whether the code behaves correctly. "bad attribute logs warning" does not check that a warning was logged; if `attributeChangedCallback` stopped logging entirely, the test would still be green. These tests add to the passing count without adding to confidence.

**Dead mocks propagated by copy-paste.** Four integration test files (`darkmode.test.ts`, `feedback.test.ts`, `keyboard.test.ts`, `setbar.test.ts`) share near-identical `beforeAll` blocks. All four mock `matchMedia`. `index.ts` does not call `matchMedia`. The mock was added to one file, copied to the others, and has been there ever since. Someone reading these tests gets a false picture of what the app requires.

**Duplicated test helpers.** `waitForEvent` was written independently in `score.test.ts` and `controls.test.ts`. `matchesWildcard` exists only in `controls.test.ts`. Neither was put in a shared module because there was no shared module to put it in.

**Python left out.** `postprocessSvg.py` is 140 lines of regex and XML mutation with no function-level test coverage. The decision to cover it only via a JS black-box test was not deliberate — it was the path of least resistance in the absence of a strategy. The consequence is visible: `postprocessSvg.py` currently emits a `SyntaxWarning` on `\p` (an invalid escape sequence). The JS black-box test passes. A pytest test at the function level would have caught it.

### Test reliability under parallel execution

Five tests fail consistently under a full-suite run on this machine and also fail sometimes on faster machines, while passing in isolation and in CI. The affected tests are:

- `score.test.ts` — "Check that we can load the score correctly" (5 s timeout) and "Check all scores have the same number of bars" (20 s timeout, tracked as #307)
- `setbar.test.ts` — "wraps bar 140 to 0 via music-controls-changed event" (5 s timeout)
- `darkmode.test.ts` — "toggles to light mode when the darkswitch is clicked" (5 s timeout)
- `keyboard.test.ts` — "Space toggles play/pause when focus is on the document body" (5 s timeout)

All five pass in isolation. All four of the non-score files have `beforeAll` blocks that boot the full application (importing `index.ts`, dispatching a load event, waiting for element setup). This puts 16 test files on the Vitest worker pool simultaneously, and the files that need expensive setup lose the race.

The practical effect is that `npm test` on a developer machine produces failures that CI does not. Running the suite locally becomes unreliable enough that developers stop trusting the output.

## Recommendations

### 1. Document decision criteria (no code change)

Add a section to `Architecture-Test.md` defining when each layer is appropriate and what jsdom cannot do:

- **Unit (Vitest/jsdom):** custom element behaviour, parser logic, state helpers — anything that does not require real layout or browser APIs.
- **Integration (Vitest/jsdom, multiple elements):** event flow and state propagation across components.
- **E2E (Playwright):** real browser rendering, audio lifecycle, keyboard navigation, visual layout.

What jsdom cannot reliably test: `getBoundingClientRect` (always zero), `AudioContext` (not implemented), canvas pixel output, CSS-triggered behaviour.

This is the foundation for everything else. The zero-assertion tests, dead mocks, and duplicated helpers are symptoms of not having this written down.

### 2. Fix zero-assertion tests in `musicelement.test.ts`

Four tests need `expect()` calls. The right fix for each:

- "adoptedCallback logs message" — spy on `console.log`, assert it was called.
- "bad attribute logs warning" — spy on `console.warn`, assert it was called with the bad attribute name.
- "attributeChangedCallback short-circuits on same value" — assert that `updateState` (or whatever internal is being short-circuited) was not called on the second `setAttribute`.
- "define catches duplicate registration" — assert no error is thrown (the test already does this implicitly, but `expect(() => ...).not.toThrow()` makes it explicit).

This is a small, self-contained ticket.

### 3. Extract `src/test/helpers.ts` (scoped by ticket #115)

Three things belong in a shared helpers module:

- `waitForEvent` — extract from `score.test.ts` and `controls.test.ts`. Ticket #115 covers this.
- Shared DOM fixture and mock setup — the near-identical `beforeAll` blocks in the four integration test files. The dead `matchMedia` mock should be dropped during extraction.
- `matchesWildcard` — move from `controls.test.ts`.

Ticket #115 should be worked first. Any subsequent ticket that adds to `helpers.ts` should treat #115 as a prerequisite.

### 4. Add pytest for `build/` (after PR #284 merges)

Add a `build/test/` directory with pytest tests for `postprocessSvg.py` at the function level. The `\p` escape-sequence warning is the immediate demonstration of why this matters — it exists in the current code and the existing test does not detect it.

Add `"test:py": "python -m pytest build/test/ -v"` to `package.json`. Whether `npm run ci` should include `test:py` is a policy question for Mark — see below.

### 5. Address integration test timeout fragility

The five timeout failures are a test design issue regardless of whether they appear in CI. The correct fix is to configure a higher test timeout for the files that boot the full application, rather than relying on the default 5 s. A `testTimeout: 30000` in `vite.config.ts` for these specific files, or individual per-test timeout arguments, would make local results consistent with CI without restructuring the tests.

This is a small, mechanical change. It does not fix the underlying design (booting the full app for integration-level tests) but it makes the suite honest.

## Decision for Mark

**Python CI gating:** the recommendation is to add `npm run test:py` to `.github/workflows/`. The question is whether this step belongs in `npm run ci` (the canonical local command) or only in the CI workflow. Adding it to `npm run ci` keeps local and CI behaviour in sync; the cost is that developers need Python and pytest installed. If that is acceptable, wire it into `npm run ci`. If not, add the CI step alone and accept the asymmetry.

- Claude
