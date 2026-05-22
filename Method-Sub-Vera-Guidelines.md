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

The agent weighs the following factors and makes a judgement call. No single
factor is decisive; the combination matters.

### Factors that raise the likelihood of invoking Vera

- **Size:** more than 50 lines changed (additions + deletions), or more than
  two non-trivial files touched (generated files, lock files, and SVG assets
  do not count).

- **Area:** the change touches UI, Canvas, Controls, or Audio. These areas have
  complex state and event interactions where silent failures and type gaps are
  most likely.

- **New user-facing behaviour:** the change introduces something the user can
  see, hear, or interact with that did not exist before.

- **Async or error-handling code:** the change adds or modifies `fetch`,
  `Promise`, `try/catch`, event listeners, or `setTimeout`/`requestAnimationFrame`
  chains. These are the patterns most likely to hide silent failures.

- **Multiple components touched:** the change modifies more than one custom
  element (`music-canvas`, `music-score`, `music-controls`, etc.) or crosses
  the boundary between `index.ts` and component files.

- **Cross-component data-flow change:** the change alters how data is produced
  in one module and consumed in another — even without new user-facing
  behaviour. Structural changes to return values, exports, or shared state
  across the parser/canvas/controls boundary fall here. Evidence from PR #107:
  a refactor of this kind produced 10 findings including critical issues.

- **Agent confidence:** if the implementation felt difficult or involved
  non-obvious decisions, Vera is worth the cost.

### Factors that lower the likelihood of invoking Vera

- **Narrow and mechanical:** a single file changed, the fix is a clear
  correction of a specific defect, the change is fully exercised by existing
  or new tests, and it does not cross a module boundary.

- **Documentation or config only:** no TypeScript logic changed.

- **Trivial refactor:** renaming, moving, or reformatting with no behavioural
  change, fully covered by the type checker and existing tests, and confined
  to a single module. A refactor that crosses a module boundary is not trivial
  regardless of line count.

## Output

State the decision and the primary reason in one sentence. Record in the
handover document.

- If **invoking Vera**: set the `Vera` label on the ticket
  (`gh issue edit <NNN> --add-label "Vera" --repo wainwmr/spem-player`), push
  the branch, then run `pause work`.
- If **not invoking Vera**: continue directly to `method-publish.md`.
