# Sub-method: Vera Assessment Guidelines

Called from `method-work.md` (after step 9, before deciding whether to pause or
continue to publish) to decide whether to invoke Vera.

Not called from `method-redo-pr.md`. In redo-pr, the presence of the `Vera`
label on the ticket is sufficient: if the label is set, Vera gate is mandatory.

## What Vera is

Vera runs the `pr-review-toolkit` against the branch diff (five specialist
agents in parallel: code-reviewer, pr-test-analyzer, silent-failure-hunter,
type-design-analyzer, comment-analyzer). The result is a numbered checklist of
critical and important findings that must be resolved or explicitly deferred
before publish.

Invoking Vera always costs time and tokens. The point of these guidelines is to
apply her where she adds value and skip her where she does not.

## The assessment

Think about the following and use your best judgement. These are indicators,
not rules.

Things that suggest invoking Vera: large change (many lines or files); touches
UI, Canvas, Controls, or Audio; introduces new user-facing behaviour; involves
async or error-handling code; crosses component or module boundaries; felt
difficult to implement.

Things that suggest skipping: single file, narrow defect fix, no TypeScript
logic changed, trivial rename or reformat confined to one module.

If in doubt, invoke her. Vera is cheap relative to a missed critical finding.

## Output

State the decision and the primary reason in one sentence. Record in the
handover document.

- If **invoking Vera**: set the `Vera` label on the ticket
  (`gh issue edit <NNN> --add-label "Vera" --repo wainwmr/spem-player`), push
  the branch, then run `pause work`.

- If **not invoking Vera**: continue directly to `method-publish.md`.
