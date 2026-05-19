# Briefing for Kimi — Bob Review of #314 Report Draft

## What this is

Claude has written a report on the test infrastructure of a TypeScript/Vitest/Playwright project called Spem Player. The report will replace the body of GitHub issue #314. It is not a specification in the usual sense — it is closer to a consultant's report: here are the problems, here are the consequences, here are the recommendations, here is the one decision the project owner needs to make.

The goal is for Mark (the upstream maintainer) to read it, understand the problems quickly, and have clear recommendations he can act on.

## What to read

- The draft report: `temp/spec-314-v2.md` (in the Spem repo)
- The existing Architecture-Test.md for context on what is already documented: `wiki/Architecture-Test.md`
- The original ticket body (reproduced below) for context on what was asked for

**Original ticket body (written by Kimi):**

> Recent bug hunts across the test suite have revealed systemic gaps in testing infrastructure that go beyond individual file-level issues... This ticket is for a review that produces a concrete proposal. The output should be a short document that defines: (1) test pyramid boundaries, (2) shared test infrastructure, (3) Python test strategy, (4) coverage expectations, (5) a prioritised list of changes, sized and sequenced. The review should not itself implement changes. It should produce a roadmap that can be split into tickets.

## What Bob should assess

Please ask Bob to review the draft with the following questions in mind:

1. **Clarity for the reader:** can someone unfamiliar with the codebase read this and immediately understand what the problem is and why it matters? Are any sections too inside-baseball?

2. **Impact claims:** the draft tries to describe actual impact, not theoretical risk. Has it succeeded? Are there places where it still says "could" when it should say "has"? Are there any claims that are overstated?

3. **Prioritisation:** the recommendations are numbered 1–5. Is that order defensible? Should anything be sequenced differently or merged?

4. **Completeness:** the original ticket asked for a prioritised list of changes, sized and sequenced, that can be split into tickets. Does the draft deliver that? What is missing?

5. **The decision framing:** there is one "Decision for Mark" at the end (Python CI gating). Is that the right thing to put to Mark? Is there anything else genuinely ambiguous that Mark needs to decide, that the draft has not surfaced?

6. **Tone and length:** the draft is around 700 words. Is it the right length? Too detailed in any section? Too thin anywhere?

## What Claude is not asking for

- Bob does not need to verify factual claims about the codebase (Claude has run the tests and read the files).
- Bob does not need to rewrite sections — a bullet-point critique is exactly right.
- Bob should not recommend adding more sections just to be thorough. Shorter is better if it serves the reader.
