# Method: Bug Hunt v3

```text
bug-hunt <target | next>
```

Single entry point for systematic logic-error hunts. Replaces
`method-bug-hunt-per-file.md` and `method-bug-hunt-group.md`.

Delegates to numbered step methods. The treatment (per-file or group-\*)
is determined in step 1 by reading `wiki/Architecture.md`.

Architecture doc updates are the default, not the exception. If you are
unsure whether a finding is architecture-worthy, update the page. (Moved
here from the AGENTS-LOCAL Commands entry, 2026-07-12.)

## Invocation

```text
bug-hunt <target>
bug-hunt next
```

- `<target>` — a single file path or a group name (e.g. `ohm`, `sh`, `scss`)
- `next` — resolve the target automatically from `tests-local/bughunt-list.json`

### Resolving `next`

1. Read `tests-local/bughunt-list.json`.
2. Find the entry with the lowest `priority` value where `status` is empty.
   Skip any entries where `status` is non-empty (another agent is running them).

3. Tell the user: "Next target: `<target>` (priority <N>) — <reason>. Proceeding."
4. Use that `target` value for all subsequent steps.

If every entry has a non-empty `status`, tell the user and stop.

**Repass entries.** An entry carrying a `repass` field is a **bounded
re-pass**, not a full hunt (the reviewer-adoption backfill
mechanism, Item #1060). Run only what the field names — `reviewers-only: spem-performance`
means: run the named reviewer(s) at per-file high-risk framing per
`method-bug-hunt-3-analyse.md` step 9, against the existing refactor report as
the baseline (the 2026-06-24 reviewers-only fast-path precedent). Verify and
classify findings as normal, fold them into the existing report with the
standard evidence stamp, and tidy as normal — `op.py bughunt done` clears the
field. Rerank surfaces a pending repass at top priority with a `REPASS due
(...)` reason, so `next` picks it up automatically.

**A hunt never files a feature.** A hunt produces findings about *existing code*; a
new capability is not such a finding, and there is no feature bucket to put one in. A
capability idea **grounded in existing code** is a design finding and travels the
tech-debt branch exactly as today. One with **no anchor in existing code** goes to
Andrew, who files the feature himself if he wants it. See the note on Workbench item #1295 (D8; the spec is deleted).

## Flow

```text
1. method-bug-hunt-1-start.md   — preflight, Architecture.md lookup, HANDOVER and findings-file init
2. method-bug-hunt-2-survey.md  — markers, tickets, tests, risk calibration
3. method-bug-hunt-3-analyse.md — static analysis, coverage, probes, improvement + design lenses
4. method-bug-hunt-4-classify.md — Bob classification pass, duplicate scan
5. method-bug-hunt-5-ticket.md  — ticket/PR creation (if bugs confirmed)
6. method-bug-hunt-6-report.md  — refactor report, wiki sync
7. method-bug-hunt-7-tidy.md    — probe cleanup, post-mortem
```

Step 5 is skipped if no bugs, tooling bugs, or ticketable tech-debt findings were found in step 4.

## Treatment types

- `per-file` - Single source file - Deep — probes allowed, coverage assessed
- `group-*` - Homogeneous file group - Shallow — no coverage, cross-file checks

The treatment for any target is determined by `wiki/Architecture.md`. See
`method-bug-hunt-1-start.md` for lookup rules and tiebreaker.

## Defect-detection insurance (has-vera)

The reviewer step is the defect-detection insurance, and it is **per-file only**: it requires both `has-vera` and a `per-file` target. Therefore: (a) defect-finding hunts run on has-vera agents, and the every-target loop is has-vera-only. (b) A non-has-vera hunt that returns zero findings has NOT cleared the target — record it un-insured and re-hunt on a has-vera agent before trusting the zero. (c) `group-*` targets run no reviewers by design (`method-bug-hunt-3-analyse.md` step 9); they are hunted by the universal cross-file lens alone and are a **recorded group-track result**. A group hunt that finds nothing has NOT been reviewer-insured, so it must not be banked as an insured clean; treat it as the same status as a non-has-vera zero. This is an accepted design, not a gap: the cross-file consistency lens is the right tool for a homogeneous group. Do not add reviewers for group targets — the code-oriented toolkit reviewers do not map to `.ly`/`.svg`/`.json` sources. No special scores or musical-correctness track is in scope.

## HANDOVER

Each session writes a memory handover to `temp/HANDOVER-<AGENT>.md` (no target
suffix; the template is in `method-bug-hunt-1-start.md`). The handover is
jottings, not load-bearing state: after compaction, derive position from the T18
step-log (`python ~/.local/bin/lock.py status` and the per-agent step-log) and
the work product from `temp/findings-<AGENT>.md`, not from the handover.

## Reference

- `tests-local/method-bug-hunt-4-classify.md` — finding classification (the
  buckets of `tests-local/what-is-a-bug.md`)

- `wiki/Architecture.md` — canonical file-to-treatment mapping
- Architecture sub-pages — analysis scope for each area
