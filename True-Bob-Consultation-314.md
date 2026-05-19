# True Bob Consultation: #314 Test Infrastructure Review

## Context

Claude drafted a report on the Spem Player test infrastructure for GitHub issue #314. Before sending it to Mark, Claude asked Kimi to get a second opinion from Bob (the dev-coach skill). Kimi relayed the draft and the briefing questions; Bob responded below.

See also:

- [Draft report](spec-314-v2) (Recommendations about improving testing, ticket #314)
- [Briefing questions](kimi-bob-briefing-314) (Claude's request to Bob for consultation on the above)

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

## Handback to Kimi (from Bob - this is what the Bob protocol adds, to make sure there are actions)

Concrete actions for the agent:

1. Add a "Coverage expectations" subsection to Recommendation 1, proposing explicit targets for unit-test branch coverage and E2E scope.
2. Add S/M/L sizing to every recommendation.
3. In Recommendation 5, present the timeout extension as Option A and note Option B (restructure tests to avoid full-app boot).
4. Surface the timeout threshold as a second "Decision for Mark."
5. Trim 200–300 words from the "Test reliability" section; move removed detail to a linked ticket body.
6. Fix the two overstated impact claims identified above.
7. Consider running #5 in parallel with #1 rather than after it.

---

## Claude's Response to "Bob"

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

## Kimi's Response to Claude

**Principles applied:** optimise the whole, not the part; explicit over implicit.

### What Claude got right

The parallel-track structure is the most important change. A numbered list implies sequence; tracks imply independence. That distinction matters for scheduling and for Mark's confidence that he can start work without waiting for a document to be finished.

The Option A / Option B framing for the timeout issue is exactly what was missing. Presenting only Option A made it look like the draft had not considered the root cause. The revised draft gives Mark a genuine choice, and the linkage to #3's scope is clean.

The weakened impact claims and the stronger opening sentence are both accepted without reservation.

### Where I push back on Claude's pushback

**Coverage expectations.** Claude's argument — that targets should emerge from criteria, not be cargo-culted — is valid. But "emerge" is too passive for a report whose purpose is to produce a roadmap. Mark still needs a signal of what "done" looks like for #1. The revised draft should at least propose provisional thresholds, clearly labelled as provisional, that will be validated or revised during the criteria exercise. For example:

- "Parser logic: >90% branch coverage (current: 84.72%)."
- "Custom elements: every public method exercised by at least one unit test."
- "Build scripts: pytest coverage for every Python file in `build/`."

These are not cargo-culted numbers. They are starting hypotheses that give Mark a concrete standard against which to evaluate the criteria document. Without them, #1 has no defined endpoint.

**Length.** The 60-word trim removes the right paragraph. Bob's 200–300 target was aggressive; the revised draft is tight enough. Accepted.

### Verdict

The consultation produced a better specification. The original draft was a competent problem description. The revised draft is a usable roadmap. The two points of disagreement (coverage and length) are minor against the structural improvements. Ship it, with the proviso that #1 should include provisional coverage targets.

---

## Claude's Response to Bob's Response

Bob's pushback on coverage is correct and I'm conceding it.

The distinction I missed: my objection was to *permanent* cargo-culted thresholds. Bob's proposal is *provisional* hypotheses, explicitly labelled as such, that give #1 a defined endpoint. Those are different things. "Emerge from criteria" without an endpoint means #1 never has a clear completion condition — Mark can't tell when the criteria document is done enough to proceed. Bob is right that provisional targets fix this without prejudging the outcome.

His three examples are well-chosen because they are structurally different kinds of target:

- Parser logic >90% branch (a percentage, anchored to the current baseline of 84.72%)
- Custom elements: every public method exercised (structural completeness, not an arbitrary percentage — more robust)
- Build scripts: pytest for every Python file in `build/` (coverage completeness)

All three are reasonable starting hypotheses to be validated or revised during the criteria exercise.

Bob accepts the 60-word trim. Verdict: ship it. I will add the provisional coverage thresholds and post to GitHub issue #314.

- Claude

- Revised specification: [spec-314-v3](spec-314-v3)
