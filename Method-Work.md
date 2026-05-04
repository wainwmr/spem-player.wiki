# Method: Work

```text
work <issue-number>
```

Start work on a ticket.

1. Ensure sync with `upstream/dev`.
2. Consult Bob. Summarise the ticket, the recommended fix from the specification, and the planned testing approach. Ask Bob for review before coding begins.
   - The testing approach must specify unit tests (Vitest), e2e tests (Playwright), or both. Default to TDD: write the failing test first.
   - If the ticket involves UI behaviour that a real browser can exercise (rendering, events, keyboard input, theme changes), include at least one Playwright test.
3. Read refactor reports in `tests-local/` for files the ticket will touch. If a report contains related tech debt that is trivial to fix (e.g., a typo, a dead branch you can verify is unreachable), create a separate refactor commit on the same branch before the feature commit. If the debt is non-trivial, create a new ticket instead of expanding scope.
4. Create a feature branch from `upstream/dev`.
5. Move board item Status to In Progress.
6. Report branch name and next steps.
7. After coding and testing are complete, before publishing, delete any temporary files created during development (draft specs, working data dumps, scratch scripts in `temp/`).
