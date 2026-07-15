# Refactor Report: Cross-cutting Concerns

- **Generated:** 2026-06-22 21:00 UTC
- **Updated:** 2026-06-22
- **Commit:** c2ad87f
- **Scope:** Concerns that span multiple files or groups and have no natural per-file or per-group home.

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 1
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0

## Group-level summary

This report is the narrow fallback home for genuinely cross-cutting findings that do not fit a per-file or group refactor report. It is not a dumping ground: create or extend the proper `wiki/refactor-*.md` report when a file or group can carry the finding. Use this report only when no such home exists.

## File inventory

This report does not map to a single file or group. Findings here concern repo-wide patterns, conventions, or infrastructure that touch multiple areas. No specific entry points or call sites are implied.

## Static errors

- None identified.

## Cross-file inconsistencies

- None identified.

## Defects

None identified.

## Tech Debt

### 1. Mark's #630 maintainability criterion is in `what-is-a-bug.md`, not `doc/CONTRIBUTING.md`

Mark's ratified [#630](https://github.com/wainwmr/spem-player/issues/630) criterion (maintainability weighted down in build/tooling code) is stated in `tests-local/what-is-a-bug.md` (Q7) but not in `doc/CONTRIBUTING.md` Principles, where the ratified criteria are documented. `tests-local/` is git-excluded, so anything reading the tree through a git ref (including the Vera-gate reviewers) cannot see the criterion. **BT-v2:** Tech Debt, RR-only. Cold-verified (defect-verifier: refactor, real but not broken; smell-weigher: qualifying-but-ride-along, Q7 maintainability). Was ticket [#855](https://github.com/wainwmr/spem-player/issues/855), closed as rr-only by the 2026-07-15 cold-verify sweep. Fix: copy the #630 criterion into `doc/CONTRIBUTING.md` Principles (ride along with adjacent doc work).

## Investigations

None identified.

## False Positives

None identified.

## Known / Yeah-We-Know

None identified.
