# Refactor Report — scripts/apply_board_status.py

- **Generated:** 2026-05-18 17:10 UTC
- **Updated:** 2026-05-18 17:10 UTC
- **Commit:** c0b846e
- **Scope:** scripts/apply_board_status.py
- **Target file hash:** 0a3ba71639428f0acecd8d1d0c86b59712885bbbc8e2b633d820fe93048c1d1c

## Summary

- Refactor items: 6
- Investigation items: 0
- Bugs filed: N/A
- Audited: 2026-05-18

## 1. File-level summary

`apply_board_status.py` is a local-only Python CLI tool that appends current board ticket status to the "Already tracked" sections of wiki refactor reports. It scans `wiki/refactor-*.md` for ticket links, queries the live GitHub Project board and issue state, and inserts status annotations (for example, `(Todo)`, `(Review)`, `closed — not_planned`) after each link.

Consumption path: run manually by agents after board status changes, or periodically to keep refactor reports current. Not invoked by CI or npm scripts. Documented in AGENTS-LOCAL.md.

## 2. Code character

Straightforward imperative style. Four pure-ish helper functions (`fetch_board_status`, `fetch_issue_states`, `find_tickets`, `get_status`) and one mutating function (`update_report`) plus `main`. Regex-driven text substitution is the core mechanism. No classes, minimal abstractions. Clean docstrings and type-annotated intentions (though no actual type hints).

## 3. Markers and attack vectors

No audit markers (AUDIT, BUG, HACK, TODO, FIXME, XXX) found.

Attack vectors:

- Regex replacement logic (lines 104-110) is the only non-trivial code path.
- `json.loads` on subprocess output with no validation of shape.
- File mutation in place with no backup.

## 4. Test coverage

No tests exist. Coverage: 0%.

Untested branches:

- `gh_project_helper.py` failure path (non-zero exit or malformed JSON).
- Ticket status change (the primary purpose of the script).
- Closed ticket with and without `state_reason`.
- Ticket not on board.
- No matching ticket links in wiki.
- Multiple status annotations on the same line.

Must: status change replacement logic (the core feature).
Should: error handling for external tool failures.
Skip: formatting edge cases (covered by Must tests).

## 5. Call frequency

Entry point: manual invocation by agents. Called at most once per session, typically after board status changes or during periodic maintenance. Not on any hot path.

Event listener: none.

Handler: none.

## 6. Static analysis findings

Confirmed logic error in `update_report` (lines 96-102): the `repl` function checks whether the new status text is already present in the rest of the line, but does not remove an existing status annotation from a previous run. When a ticket's status changes (for example, from Todo to Review), the old annotation remains and the new one is prepended, producing `(Review) (Todo) some text`.

Reproduced by probe `probes/probe_status_accumulation.py`.

## 7. Refactor items

1. `apply_board_status.py:96-102` — Status annotations accumulate when a ticket's status changes. The `repl` function checks if the new status is already present (`if f"({status_text})" in rest:`) but does not strip the old one. Fix: detect and remove any existing `(...)` status annotation before inserting the new one.

2. `apply_board_status.py:39-53` — `fetch_issue_states` makes sequential `gh api` calls with no rate limiting or batching. For many tickets this is slow and may hit the 5,000-point GraphQL hourly limit. Fix: use `gh api` batch endpoint or add a small delay between calls.

3. `apply_board_status.py:21-25` — `fetch_board_status` has no error handling for `gh_project_helper.py` failure. A non-zero exit code or invalid JSON will crash the script with an unhelpful traceback. Fix: check `result.returncode` and wrap `json.loads` in a try/except.

4. `apply_board_status.py:57-66` — `find_tickets` regex `github\.com/wainwmr/spem-player/issues/(\d+)` matches ticket links anywhere in the wiki, not just in "Already tracked" sections, causing unnecessary API calls for tickets mentioned in prose or code blocks. Fix: scope the regex to list items or the "Already tracked" section.

5. `apply_board_status.py:98` — Double-space formatting bug: suffix ` — ` plus `(status)` produces two spaces before the opening parenthesis. Fix: strip trailing space from suffix before appending `(status)`.

6. Missing tests: no `test_apply_board_status.py` exists despite the script mutating files. Per AGENTS-LOCAL.md, every Python script that mutates state must have pytest coverage. Fix: add tests for status replacement, closed tickets, missing tickets, and error paths.

## 8. Investigation items

None identified.

## 9. Already tracked

No open tickets for this file.
