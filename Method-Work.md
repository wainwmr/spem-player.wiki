# Method: Work

```text
work <issue-number>
```
WORK IN PROGRESS
Start work on a ticket.

1. Ensure sync with `upstream/dev`.
2. Create a feature branch from `upstream/dev` immediately after sync.
   - Branch naming: `fix/<issue>-<brief-description>` or `feat/<issue>-<brief-description>`.
3. Move board item Status to **In Progress**.
4. Prepare for consultation with Bob.
   - Read the full ticket specification.
   - Read refactor reports in `tests-local/` and `wiki/` for files the ticket will touch.
   - Read any closely related tickets that are also Specified or Todo.
   - Note the recommended fix, the files involved, and any refactor items that are trivial to address.
5. Consult Bob. Present:
   - The ticket summary and recommended fix.
   - The related tickets you have identified, and whether they share a root cause or files.
   - The planned testing approach: unit tests (Vitest), e2e tests (Playwright), or both.
   - Any trivial refactor items from the reports.
   Ask Bob for a view on:
   - Whether to bundle closely related tickets on this branch or keep the work atomic.
   - Whether the testing approach is adequate.
   - Whether any trivial refactor items should be included.
   Default to TDD: write the failing test first.
   If the ticket involves UI behaviour that a real browser can exercise, include at least one Playwright test.
6. Code and test on the feature branch.
   - Write failing tests first. Watch them fail. Apply the fix. Watch them pass.
   - Run the full Vitest suite before committing to catch regressions.
   - Run e2e tests if Playwright tests were added. Ensure `npm run build` has been run first and browser binaries are installed.
   - If `npm run build` fails due to pre-existing formatting issues in unrelated files, do not reformat them as part of this ticket. Use `npx vite build` to verify the production build, and handle formatting separately.
   - Commit when the unit of work is complete. A commit should be a single coherent thought: the fix, the tests, or a trivial refactor.
7. After coding and testing are complete, delete any temporary files in `temp/`.
8. Decide whether to bundle additional closely related tickets or issue the PR now.
   - Bundle only if Bob agreed, the tickets share a root cause, touch the same files, and are all Specified.
   - If bundling, repeat steps 4-7 for each additional ticket on the same branch.
   - If not bundling, proceed to publish.
9. Publish the branch as a PR to `upstream/dev`. See `method-publish.md`.
