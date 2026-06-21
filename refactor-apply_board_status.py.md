# Refactor Report — scripts/apply_board_status.py

- **Generated:** 2026-05-18 17:10 UTC
- **Updated:** 2026-06-17
- **Commit:** c0b846e
- **Scope:** scripts/apply_board_status.py
- **Target file hash:** 0a3ba71639428f0acecd8d1d0c86b59712885bbbc8e2b633d820fe93048c1d1c

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 4
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Audited: 2026-06-17
- BT-v2 reclassified: 2026-06-17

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

## Defects

None identified.

## Tech Debt

### 2. `fetch_issue_states` makes sequential unbatched `gh api` calls

**Location:** `scripts/apply_board_status.py`, lines 63-81.

`fetch_issue_states` makes sequential `gh api` calls with no rate limiting or batching. For many tickets this is slow and may hit the 5,000-point GraphQL hourly limit.

**Recommended fix:** use `gh api` batch endpoint or add a small delay between calls.

**BT-v2 classification:** Tech Debt, but **not board-eligible**: `apply_board_status.py` is local tooling (`scripts/`, git-excluded, backed up to spem-tools), not tracked Spem source, so the #484 board-ticket bar does not apply (the board is `wainwmr/spem-player`). A local-script perf change is a Workbench Meta item at most. **Triage 2026-06-21 (under-filed-#484 sweep): not filed.** The script runs occasionally over a bounded ticket set, so the rate-limit risk is low in practice and a Workbench item is not worth opening now. Re-raise if a large batch ever hits the limit.

### 4. `find_tickets` regex matches ticket links anywhere in the wiki

**Location:** `scripts/apply_board_status.py`, lines 118-127.

`find_tickets` regex `github\.com/wainwmr/spem-player/issues/(\d+)` matches ticket links anywhere in the wiki, not just in "Already tracked" sections, causing unnecessary API calls for tickets mentioned in prose or code blocks.

**Recommended fix:** scope the regex to list items or the "Already tracked" section.

**BT-v2 classification:** Tech Debt, RR-only. A small optimisation with no active harm; the extra API calls are bounded by the number of reports.

### 5. Double-space formatting before status annotations

**Location:** `scripts/apply_board_status.py`, line 191.

The replacement builds `f"{suffix} ({status_text}){rest_stripped}"`. When `suffix` is the captured em-dash token ` — ` (space-em-dash-space), the result is " —  (status)" with two spaces before the opening parenthesis.

**Recommended fix:** strip trailing whitespace from `suffix` before appending the status prefix, or build the separator explicitly.

**BT-v2 classification:** Tech Debt, RR-only. A minor formatting defect that does not affect readability or functionality.

### 6. Missing tests for a file-mutating script

**Location:** `scripts/apply_board_status.py`.

No `test_apply_board_status.py` exists despite the script mutating files. Per AGENTS-LOCAL.md, every Python script that mutates state must have pytest coverage.

**Recommended fix:** add tests for status replacement, closed tickets, missing tickets, and error paths.

**BT-v2 classification:** Tech Debt, ticketable under Q7 (Maintenance): pins the behavior of a file-mutating tool and guards the regex-heavy replacement paths.

## Investigations

None identified.

## False Positives

None.

## Known / Yeah-We-Know

None.

## Resolved

### Reclassified to Resolved

- **Tech Debt 1 → Resolved:** Status annotations no longer accumulate. Current source strips the existing `(...)` annotation before prepending the new one (`rest_stripped = re.sub(r"^\s*\([^)]+\)", "", rest)` at `scripts/apply_board_status.py` line 187). Verified against current local source, 2026-06-17.
- **Tech Debt 3 → Resolved:** `fetch_board_status` now delegates to `_fetch_project_items`, which checks `returncode`, validates stdout, and wraps `json.loads` in a try/except (`scripts/apply_board_status.py` lines 10-47). Verified against current local source, 2026-06-17.

### Previously tracked

No open tickets for this file.
