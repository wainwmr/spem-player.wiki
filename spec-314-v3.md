# Specification: Test Infrastructure Review (#314) — Revised

## Revised in response to Bob's consultation. See [True-Bob-Consultation-314](True-Bob-Consultation-314) for the original draft, Bob's critique, and Claude's response

---

Four distinct test-anti-patterns have appeared because there is no documented boundary between unit, integration, and E2E testing. This report identifies the concrete problems and recommends changes. The output of working this ticket is a set of further tickets, sized and sequenced, not code changes.

## Problems

### No test strategy — and what it has produced

The absence of documented decision criteria has left four visible traces:

**Zero-assertion tests.** `musicelement.test.ts` contains four tests with no `expect()` calls. They pass regardless of whether the code behaves correctly. "bad attribute logs warning" does not check that a warning was logged; if `attributeChangedCallback` stopped logging entirely, the test would still be green. These tests add to the passing count without adding to confidence.

**Dead mocks propagated by copy-paste.** Four integration test files (`darkmode.test.ts`, `feedback.test.ts`, `keyboard.test.ts`, `setbar.test.ts`) share near-identical `beforeAll` blocks. All four mock `matchMedia`. `index.ts` does not call `matchMedia`. The mock was added to one file, copied to the others, and has been there ever since. Someone reading these tests gets a false picture of what the app requires.

**Duplicated test helpers.** `waitForEvent` was written independently in `score.test.ts` and `controls.test.ts`. `matchesWildcard` exists only in `controls.test.ts`. Neither was put in a shared module because there was no shared module to put it in.

**Python left out.** `postprocessSvg.py` is 140 lines of regex and XML mutation with no function-level test coverage. The decision to cover it only via a JS black-box test was not deliberate — it was the path of least resistance in the absence of a strategy. The consequence is visible: `postprocessSvg.py` currently emits a `SyntaxWarning` on `\p` (an invalid escape sequence). The JS black-box test passes. Function-level pytest coverage would make this class of error visible at test time, rather than relying on JS black-box tests that do not inspect stderr.

### Test reliability under parallel execution

Five tests fail consistently under a full-suite run on this machine and also fail sometimes on faster machines, while passing in isolation and in CI. The affected tests are:

- `score.test.ts` — "Check that we can load the score correctly" (5 s timeout) and "Check all scores have the same number of bars" (20 s timeout, tracked as #307)
- `setbar.test.ts` — "wraps bar 140 to 0 via music-controls-changed event" (5 s timeout)
- `darkmode.test.ts` — "toggles to light mode when the darkswitch is clicked" (5 s timeout)
- `keyboard.test.ts` — "Space toggles play/pause when focus is on the document body" (5 s timeout)

The practical effect is that `npm test` on a developer machine produces failures that CI does not, creating friction that discourages running the suite before commit.

## Recommendations

The recommendations fall into four tracks that can be started in parallel. Track A (#5 and #2) delivers immediate trust in the suite; Track B (#1) runs concurrently and provides the strategic foundation; Track C (#3) follows once the criteria are agreed and #115 is done; Track D (#4) unblocks after PR #284 merges.

Coverage targets are an output of #1, not pre-decided here: the right thresholds will emerge from agreeing on the decision criteria.

### 1. Document decision criteria (no code change) — Track B

Add a section to `Architecture-Test.md` defining when each layer is appropriate and what jsdom cannot do:

- **Unit (Vitest/jsdom):** custom element behaviour, parser logic, state helpers — anything that does not require real layout or browser APIs.
- **Integration (Vitest/jsdom, multiple elements):** event flow and state propagation across components.
- **E2E (Playwright):** real browser rendering, audio lifecycle, keyboard navigation, visual layout.

What jsdom cannot reliably test: `getBoundingClientRect` (always zero), `AudioContext` (not implemented), canvas pixel output, CSS-triggered behaviour.

This is the foundation for everything else. The zero-assertion tests, dead mocks, and duplicated helpers are symptoms of not having this written down.

As an output of this work, propose provisional coverage thresholds to give the criteria document a defined endpoint. These are starting hypotheses to be validated or revised during the criteria exercise, not permanent targets:

- Parser logic: >90% branch coverage (current baseline: 84.72%).
- Custom elements: every public method exercised by at least one unit test.
- Build scripts: pytest coverage for every Python file in `build/`.

Size: **M.**

### 2. Fix zero-assertion tests in `musicelement.test.ts` — Track A

Four tests need `expect()` calls. The right fix for each:

- "adoptedCallback logs message" → spy on `console.log`, assert it was called.
- "bad attribute logs warning" → spy on `console.warn`, assert it was called with the bad attribute name.
- "attributeChangedCallback short-circuits on same value" → assert that `updateState` (or whatever internal is being short-circuited) was not called on the second `setAttribute`.
- "define catches duplicate registration" → assert no error is thrown (the test already does this implicitly, but `expect(() => ...).not.toThrow()` makes it explicit).

Size: **S.**

### 3. Extract `src/test/helpers.ts` (scoped by ticket #115) — Track C

Three things belong in a shared helpers module:

- `waitForEvent` — extract from `score.test.ts` and `controls.test.ts`. Ticket #115 covers this.
- Shared DOM fixture and mock setup — the near-identical `beforeAll` blocks in the four integration test files. The dead `matchMedia` mock should be dropped during extraction.
- `matchesWildcard` — move from `controls.test.ts`.

Ticket #115 should be worked first. Any subsequent ticket that adds to `helpers.ts` should treat #115 as a prerequisite.

Size: **M–L**, depending on whether the integration-test restructure (Option B from Recommendation 5) is included in scope.

### 4. Add pytest for `build/` (after PR #284 merges) — Track D

Add a `build/test/` directory with pytest tests for `postprocessSvg.py` at the function level. The `\p` escape-sequence warning is the immediate demonstration of why this matters — it exists in the current code and the existing test does not detect it.

Add `"test:py": "python -m pytest build/test/ -v"` to `package.json`. Whether `npm run ci` should include `test:py` is a policy question for Mark — see below.

Size: **S.**

### 5. Address integration test timeout fragility — Track A

The five timeout failures are a test design issue regardless of whether they appear in CI. Two options:

**Option A (tactical, XS):** Raise the per-test timeout for the files that boot the full application. A `testTimeout: 30000` in `vite.config.ts` for these specific files would make local results consistent with CI today. It does not fix the underlying design but makes the suite honest immediately.

**Option B (structural, M):** Restructure the integration tests to not boot the full application in `beforeAll`. This eliminates the timeout fragility at its root and combines naturally with Recommendation 3 (extracting shared helpers). It is the right long-term answer.

Option A can start now. Option B is scoped as part of #3 once the criteria from #1 are agreed. The choice between them is a decision for Mark — see below.

#### Implementation tracks

```text
         ┌── A: #2  zero-assertion tests   (S)  ──────────────────────────────────►
         │
now ─────┤
         │
         └── A: #5  timeout fix            (XS) ──────────────────────────────────►

         ┌── B: #1  decision criteria      (M)  ───────────────────┐
         │                                                         ├── C: #3  helpers.ts  (M–L) ──►
now ─────┤                                                         │
         └───────── #115  (existing ticket) ───────────────────────┘

 #284 merges
      │
      └── D: #4  pytest for build/         (S)  ──────────────────────────────────►
```

## Decisions for Mark

**Python CI gating:** the recommendation is to add `npm run test:py` to `.github/workflows/`. The question is whether this step belongs in `npm run ci` (the canonical local command) or only in the CI workflow. Adding it to `npm run ci` keeps local and CI behaviour in sync; the cost is that developers need Python and pytest installed. If that is acceptable, wire it into `npm run ci`. If not, add the CI step alone and accept the asymmetry.

**Integration test timeout approach:** Recommendation 5 has two options (above). Option A extends timeouts immediately (minutes, reversible). Option B restructures the integration tests to eliminate the root cause (weeks, and shapes the scope of Recommendation 3). If Mark has a preference, it informs what #3 should include.

- Claude
