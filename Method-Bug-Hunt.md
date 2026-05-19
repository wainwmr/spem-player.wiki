# Method: Bug Hunt v3

Single entry point for systematic logic-error hunts. Replaces
`method-bug-hunt-per-file.md` and `method-bug-hunt-group.md`.

Delegates to numbered step methods. The treatment (per-file, group-\*,
or manual) is determined in step 1 by reading `wiki/Architecture.md`.

## Invocation

```text
bug-hunt <target>
bug-hunt next
bug-hunt related
```

- `<target>` — a single file path or a group name (e.g. `ohm`, `sh`, `scss`)
- `next` — resolve the target automatically from `tests-local/bughunt-queue.json`
- `related` — resolve the target as the queue entry most closely related to the previous hunt

### Resolving `next`

1. Read `tests-local/bughunt-queue.json`.
2. Find the entry with the lowest `priority` value where `status` is empty.
   Skip any entries where `status` is non-empty (another agent is running them).
3. Tell the user: "Next target: `<target>` (priority <N>) — <reason>. Proceeding."
4. Use that `target` value for all subsequent steps.

If every entry has a non-empty `status`, tell the user and stop.

### Resolving `related`

**Purpose:** continue with a structurally similar file while patterns from the previous hunt are still in context. Most useful when the Survey step found cross-file patterns — those same files become the first candidates.

1. Read your agent's HANDOVER file (`temp/HANDOVER-CLAUDE.md`, etc.). Extract:
   - **Previous target:** the `File(s):` value from the `## Target` block.
   - **Pattern candidates:** file paths listed under `Cross-file patterns:` in the `## Survey` block.

   If the HANDOVER is absent or contains no completed Target block, fall back
   to `next` behaviour and tell the user.

2. Read `tests-local/bughunt-queue.json`. Collect all candidates: entries with
   empty `status` and `last_run` not equal to today's date. Files completed
   in the current session have their status cleared by tidy but `last_run` set
   to today — `last_run` is the reliable guard against re-picking them.

3. Score each candidate — first matching tier wins:

   - **Tier 1 — pattern match:** the candidate's `target` appears in the
     pattern candidates list. The Survey step already confirmed these files
     share a specific pattern with the previous target.
   - **Tier 2 — same area:** look up both the previous target and the candidate
     in `wiki/Architecture.md`. Candidates whose area row matches the previous
     target's area row qualify (e.g. both "Test", both "Canvas").
   - **Tier 3 — same directory:** the candidate path shares a directory with
     the previous target (e.g. both under `src/test/`).

4. Within each tier, prefer the lowest `priority` value. Pick the
   highest-tier, lowest-priority candidate overall.

5. Tell the user:

   ```text
   Previous target: `<prev>`.
   Related target: `<target>` (priority <N>) — <reason>.
   Proceeding.
   ```

   The reason should name the specific basis: "shares `waitForEvent` pattern"
   (tier 1), "same Test area" (tier 2), or "same directory `src/test/`" (tier 3).

6. Use that `target` for all subsequent steps. All other behaviour is identical
   to a normal bug hunt.

If no candidate qualifies at any tier, fall back to `next` behaviour and tell
the user: "No related target found — falling back to `next`."

## Flow

```text
1. method-bug-hunt-1-start.md   — preflight, Architecture.md lookup, HANDOVER init
2. method-bug-hunt-2-survey.md  — markers, tickets, tests, risk calibration
3. method-bug-hunt-3-analyse.md — static analysis, coverage, probes
4. method-bug-hunt-4-classify.md — Bob classification pass, duplicate scan
5. method-bug-hunt-5-ticket.md  — ticket/PR creation (if bugs confirmed)
6. method-bug-hunt-6-report.md  — refactor report, wiki sync
7. method-bug-hunt-7-tidy.md    — probe cleanup, post-mortem
```

Step 5 is skipped if no bugs or tooling bugs were found in step 4.

## Treatment types

| Treatment | When used | Depth |
| --- | --- | --- |
| `per-file` | Single source file | Deep — probes allowed, coverage assessed |
| `group-*` | Homogeneous file group | Shallow — no coverage, cross-file checks |
| `manual` | Short/declarative files | Hard exit — no formal method applies |

The treatment for any target is determined by `wiki/Architecture.md`. See
`method-bug-hunt-1-start.md` for lookup rules and tiebreaker.

## HANDOVER

Each session writes to your agent's handover file (`temp/HANDOVER-CLAUDE.md`,
`temp/HANDOVER-KIMI.md`, or `temp/HANDOVER-COPILOT.md`; no target suffix —
each agent runs one bug hunt at a time and has its own file).
If context compaction occurs mid-session, read the HANDOVER to resume from
the last completed step. The HANDOVER template is in
`method-bug-hunt-1-start.md`.

## Reference

- `wiki/Finding-Classification.md` — 5-bucket definitions (Bug, Tooling Bug,
  Refactor, Investigation, False Positive)
- `wiki/Architecture.md` — canonical file-to-treatment mapping
- Architecture sub-pages — analysis scope for each area
