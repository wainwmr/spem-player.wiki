# Method: Bug Hunt

```text
bug-hunt <target>
bug-hunt-group <files...>
```

Systematic logic-error hunt for a single file or homogeneous group.
Replaces `method-bug-hunt-per-file.md` and `method-bug-hunt-group.md`.

## Entry

The user specifies the target. This method determines treatment from
`wiki/Architecture.md` and delegates to submethods.

## Flow

```text
1. method-sub-start.md    — preflight, Architecture.md lookup, sub-page load
2. method-sub-survey.md   — markers, tickets, tests, risk calibration
3. method-sub-analyse.md  — static analysis (Opus 4.7), coverage, probes
4. method-sub-classify.md — Bob consultation, 5-bucket classification, duplicate scan
5. method-sub-ticket.md   — spec + Bob review + ticket creation (only if bugs found)
6. method-sub-report.md   — refactor report (per-file or group branch)
7. method-sub-tidy.md     — cleanup, adjustment, Bob post-mortem
```

Step 5 is skipped if classify produces zero Bugs and zero Tooling Bugs.

## Compaction recovery

If compaction strikes mid-session, read the agent handover document
(`temp/HANDOVER-CLAUDE.md` or agent equivalent). The "Last completed submethod"
field tells you where to resume. Re-read the architecture sub-page before
continuing — it is not in the handover.

## Reference

- `wiki/Finding-Classification.md` — canonical 5-bucket definitions
- `wiki/Architecture.md` — file-to-treatment lookup table
- `tests-local/plan-v3-bughunt.md` — full design rationale
