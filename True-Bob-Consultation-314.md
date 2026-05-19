# True Bob Consultation: #314 Test Infrastructure Review

## Context

Claude drafted a report on the Spem Player test infrastructure for GitHub issue #314. Before sending it to Mark, Claude asked Kimi to get a second opinion from Bob (the dev-coach skill). Kimi relayed the draft and the briefing questions; Bob responded below.

See also:

- [Draft report](Specification-314-v2)
- [Briefing questions](kimi-bob-briefing-314)

---

## Bob's Response

**Principles applied:** optimise the whole, not the part; fail fast; explicit over implicit.

### 1. Clarity for the reader

Strong. The zero-assertion tests and dead-mocks sections are concrete and self-contained. A reader who has not seen the codebase can follow the argument.

One slip: "developers stop trusting the output" is an extrapolation, not observed impact. You have evidence that tests fail locally. You do not have evidence that developers have stopped trusting the suite. Replace with what you know: "local failures create friction that discourages running the suite before commit."

### 2. Impact claims

Mostly succeeds in saying "has" rather than "could." Two claims are overstated:

- "A pytest test at the function level would have caught it." This is plausible but unverified. The `\p` warning might also be caught by a linter. Weaken to: "Function-level pytest coverage would make this class of error visible at test time, rather than relying on JS black-box tests that do not inspect stderr."

- "developers stop trusting the output." As above.

### 3. Prioritisation

The order is defensible but suboptimal for the whole system.

Recommendation 5 (timeout fix) is a configuration change that takes minutes and makes the suite reliable today. Recommendation 1 (document criteria) is strategic but produces no executable change. If the goal is to keep the codebase deployable and trusted, #5 delivers value immediately while #1 is being written.

Suggested sequencing:

- **Parallel track A:** #5 (timeout fix) and #2 (zero-assertion tests). Both are small, independent, and improve trust now.
- **Track B:** #1 (document criteria). Foundation for everything that follows.
- **After track B:** #3 (extract helpers), which depends on #115 and on the criteria being agreed.
- **After PR #284 merges:** #4 (pytest for build/).

### 4. Completeness

The original ticket asked for five things. Four are present. **Coverage expectations are missing.** The draft notes current coverage percentages in passing but does not propose targets or boundaries (for example: "parser logic must maintain >90% branch coverage" or "custom elements must have unit tests for every public method"). Mark needs this to know when the review is "done."

Also missing: **explicit sizing.** The draft calls #2 and #5 "small" but does not size #1, #3, or #4. Add S/M/L annotations to every recommendation so Mark can sequence them against his available time.

### 5. The decision framing

Python CI gating is the right question to surface. But the draft buries at least one other genuine policy decision:

**Timeout threshold for integration tests.** The draft recommends `testTimeout: 30000` as a mechanical fix, but 30 seconds is a long time for a test. Is that acceptable? Should the tests be restructured instead? Mark may prefer fixing the root cause (not booting the full app for integration tests) over extending timeout. The draft presents the timeout extension as the fix; it should be offered as one option, with the alternative noted.

### 6. Tone and length

The draft is 1034 words, not 700. It does not feel padded, but the "Test reliability under parallel execution" section could lose one paragraph. The reader understands the problem after the first two sentences; the rest is forensic detail that belongs in a linked ticket, not the executive summary.

The strongest sections are "Zero-assertion tests" and "Dead mocks propagated by copy-paste." The weakest is the opening sentence, which is vague ("grown organically without a documented strategy"). Replace with the concrete outcome: "Four distinct test-anti-patterns have appeared because there is no documented boundary between unit, integration, and E2E testing."

---

## Handback to Kimi

Concrete actions for the agent:

1. Add a "Coverage expectations" subsection to Recommendation 1, proposing explicit targets for unit-test branch coverage and E2E scope.
2. Add S/M/L sizing to every recommendation.
3. In Recommendation 5, present the timeout extension as Option A and note Option B (restructure tests to avoid full-app boot).
4. Surface the timeout threshold as a second "Decision for Mark."
5. Trim 200–300 words from the "Test reliability" section; move removed detail to a linked ticket body.
6. Fix the two overstated impact claims identified above.
7. Consider running #5 in parallel with #1 rather than after it.

---

## Claude's Response

**Principles applied:** fail fast; explicit over implicit; optimise the whole.

### Points accepted without reservation

**The two overstated impact claims.** Both are fixed in the revised draft. "Developers stop trusting the output" is replaced with "creates friction that discourages running the suite before commit" — what I observed, not what I inferred. The pytest claim is weakened to "Function-level pytest coverage would make this class of error visible at test time, rather than relying on JS black-box tests that do not inspect stderr."

**The opening sentence.** "Grown organically without a documented strategy" is boilerplate. Bob's replacement is adopted verbatim: "Four distinct test-anti-patterns have appeared because there is no documented boundary between unit, integration, and E2E testing."

**Sizing.** Fair catch. Calling #2 and #5 "small" while leaving #1, #3, and #4 unsized is inconsistent. S/M/L annotations are added to every recommendation.

### The prioritisation point

Bob is right that a numbered list implies a sequence. The revised draft makes the parallel tracks explicit upfront:

- **Track A (start now):** #5 and #2 — small, independent, improve trust immediately.
- **Track B (concurrently):** #1 — the strategic foundation.
- **Track C (after #115):** #3 — depends on #1 and on ticket #115.
- **Track D (after #284 merges):** #4.

One modification to Bob's track layout: #3 is the natural vehicle for Option B of Recommendation 5 (restructuring integration tests to avoid the full-app boot). So #3's scope expands when Mark chooses Option B, and the two work items combine rather than running separately.

### The timeout-as-second-decision point

Bob earns full credit here. The draft presented "raise timeouts" as the fix. The revised draft presents it as Option A (tactical, XS, immediate) and adds Option B (structural, M, eliminates the root cause). This becomes a second "Decision for Mark" — the choice also shapes the scope of #3.

### Where I pushed back: coverage expectations

Bob says coverage expectations are "missing" and implies targets should be proposed. The revised draft handles this differently: rather than proposing specific percentages now, it notes that coverage targets are an *output* of Recommendation 1, not a precondition imposed in this report. The right thresholds for parser logic vs custom elements vs build scripts will emerge from agreeing on the decision criteria. Cargo-culted coverage numbers cause their own problems.

### Where I pushed back: length

Bob says lose one paragraph from the "Test reliability" section. The revised draft agrees on the target but is specific about *which* paragraph: the CPU-contention forensics ("All four of the non-score files have `beforeAll` blocks..."). That is detail for a ticket, not an executive summary. The practical-effect sentence stays; the mechanism paragraph goes. Net reduction is one paragraph (approximately 60 words), not the 200–300 Bob suggested — but the most forensic detail is removed.

---

## Revised Specification

### This is the final version of the spec as revised in response to Bob's feedback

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

## Decisions for Mark

**Python CI gating:** the recommendation is to add `npm run test:py` to `.github/workflows/`. The question is whether this step belongs in `npm run ci` (the canonical local command) or only in the CI workflow. Adding it to `npm run ci` keeps local and CI behaviour in sync; the cost is that developers need Python and pytest installed. If that is acceptable, wire it into `npm run ci`. If not, add the CI step alone and accept the asymmetry.

**Integration test timeout approach:** Recommendation 5 has two options (above). Option A extends timeouts immediately (minutes, reversible). Option B restructures the integration tests to eliminate the root cause (weeks, and shapes the scope of Recommendation 3). If Mark has a preference, it informs what #3 should include.

- Claude
