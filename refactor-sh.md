<!-- markdownlint-disable MD041 -->

- **Generated:** 2026-05-10 09:18 UTC
- **Updated:** 2026-05-19 22:15 UTC
- **Commit:** c0b846e
- **Scope:** `build/buildScore.sh`, `build/buildAllScores.sh` (deleted in #94)

## Summary

- Refactor items: 0
- Investigation items: 0
- Bugs filed: 0
- Audited: 2026-05-19

## Group-level summary

**Status: ARCHIVED.** The shell scripts originally covered by this report
(`build/buildAllScores.sh` and `build/buildScore.sh`) were deleted as part of
Ticket #94 and replaced by `build/buildScores.mjs`, a cross-platform Node.js
script.

The only remaining `.sh` file in the repository is `.husky/_/husky.sh`, a
generated husky deprecation warning. It is not maintained source code.

## File inventory

- `build/buildAllScores.sh` — **DELETED** in #94. Was invoked by `npm run build:scores`.
- `build/buildScore.sh` — **DELETED** in #94. Was called by `buildAllScores.sh` for each LilyPond file.
- `.husky/_/husky.sh` — Generated husky file. Contains a deprecation warning
  about v10.0.0. Not maintained by this project. Imported by `.husky/pre-commit`.

## Static errors

- None identified. Target files no longer exist.
- No syntax errors detected (files deleted).

## Cross-file inconsistencies

- None identified. Target files no longer exist.
- No variant drift between scripts (both deleted).

## Shell compatibility

- None identified. Target files no longer exist.
- Call frequency: N/A (files deleted).

## Refactor items

None identified. Target files no longer exist.

## Investigation items

None identified. Target files no longer exist.

## Already tracked

- Ticket #94 — "build: generate SVG from lilypond as part of build process"
  (Done). Replaced both shell scripts with `build/buildScores.mjs`.
- Workbench #59 — "sed -i cross-platform behaviour". **Superseded by #94.**
  The replacement Node.js script does not use `sed`.
