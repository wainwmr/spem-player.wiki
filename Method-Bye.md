# Method: Bye

```text
bye
```

Run logoff checks before ending the session.

## Steps

### 1. Handover

Run the `handover` command to summarise the current state and pending items.
If this agent holds the workspace lock, `handover` releases it (step 1 of
that method) before writing the notes.

```console
python ~/.local/bin/lock.py update <AGENT> --method bye --step "1 Handover"
```

### 2. Back up local tooling

Run `python C:/Users/Andrew/Spem/spem-tools/sync_tools.py --auto-commit --agent <AGENT> --called-from bye`.
If sync exits nonzero, read and report its actual error. A two-sided conflict needs reconciliation before the backup can be trusted; a lock timeout can be retried after the holder finishes. Do not describe every failure as concurrent use or mark backup complete.

```console
python ~/.local/bin/lock.py update <AGENT> --method bye --from-step "1 Handover" --to-step "2 Back up local tooling"
```

### 3. Sync wiki

Update project documentation made stale by this session: the worktree's `AGENTS.md`, `C:/Users/Andrew/Spem/AGENTS-LOCAL.md`, and any active plans. The worktree's one-line `AGENTS.md` is only the boot router.
Then sync the wiki: `python scripts/update_wiki.py --agent <AGENT> --called-from bye`.

```console
python ~/.local/bin/lock.py update <AGENT> --method bye --from-step "2 Back up local tooling" --to-step "3 Sync wiki"
```

### 4. Tidy plans, specs, temp, and docs

For each plan, state which project or folder it belongs to (from its content or path context).
Report the project, plan title, and status.
Look for loose ends, stale items, or new reminders that need setting.
Ask the user about anything unclear.

Then, as end-of-session housekeeping:

- **Sweep your own temp.** Run `python scripts/temp_tidy.py temp --agent <AGENT> --apply` to clear stale scratch from this worktree's `temp/`. The rule is mechanical: it deletes bulky artifacts (`.dmp`, `.pml`, `.exe`, `.zip`, `.vsix`) and anything older than 7 days, while keeping your own `HANDOVER-<AGENT>.md`, `work-stack.json`, and `compaction-state.json`. Because it is age-gated (recent scratch is never touched) it needs **no go/veto gate**, unlike plan retirement below, so apply it directly and report the one-line summary. It touches only this worktree's `temp/`, never a peer's.

- **Retire shipped plans and specs.** Sweep `tests-local/plan-*.md`, `tests-local/spec-*.md`, and `temp/` for documents whose work has shipped or been superseded. A plan persists only while it describes work still to do; a done or superseded one is not long-term documentation. A plan must not be skimmed and deleted while an unactioned section or a dangling ARCH reference survives. Before deleting any shared `tests-local/` plan, run this guard (classify and migrate lock-free; claim the workspace lock only for the actual deletion after approval):

  1. **Classify every section.** Read the plan end-to-end and tag each section as exactly one of `actioned`, `running-system-fact`, or `work-to-do`.
  2. **Migrate before deletion.** Move every `running-system-fact` to its permanent home (`ARCH.md`, `AGENTS-LOCAL.md`, the owning method, or `what-is-a-bug.md`) or to an open item. Turn every `work-to-do` into a Workbench item, a board ticket, or an update to an existing open item. `actioned` sections need no migration.
  3. **Grep for dangling references.** Before and after migration, search for the plan basename (with and without `.md`) across `tests-local/`, `~/.local/bin/`, `ARCH.md`, `AGENTS-LOCAL.md`, and `tests-local/what-is-a-bug.md` (use the Grep tool with `head_limit: 0`, or `grep -R` from the project root). Repair any surviving link before deletion.
  4. **Record the classification in the handover.** Add a `Plan retirement: <filename>` block to `temp/HANDOVER-<AGENT>.md` listing each section tag and where any migrated facts or items landed.
  5. **Go/veto hard gate.** Present the classification, migration destinations, and grep result, then ask for an explicit `go`. Any other response, silence, or ambiguity is a veto: leave the plan in place and record the veto reason in the handover. Do not delete silently and do not skip the gate because the plan looks small or obvious.

  Genuinely-incomplete plans stay in place.

- **Flag open items needing an update.** For any open Workbench item whose state moved this session, note that its body or status needs refreshing.
- **Archie and Aggie currency check.** If this session changed shared tooling, a method, or `ARCH.md`/`AGENTS-LOCAL.md` themselves, judge from your own changes whether `ARCH.md` (Archie) or `AGENTS-LOCAL.md` (Aggie) is now stale — you need not re-load ARCH to do this. Flag any drift and fix it through step 3's doc update or a follow-up item.

```console
python ~/.local/bin/lock.py update <AGENT> --method bye --from-step "3 Sync wiki" --to-step "4 Tidy plans, specs, temp, and docs"
```

### 5. Reminders and logoff tasks

Read `C:/Users/Andrew/Spem/AGENTS-LOCAL.md` and report any upcoming reminders (future `Ask on or after` dates).
Also check for a `## Logoff` section (or similar project-specific logoff instructions) and run any tasks listed there.
Run Andrea's six questions against the logoff report before sending it.

```console
python ~/.local/bin/lock.py update <AGENT> --method bye --from-step "4 Tidy plans, specs, temp, and docs" --to-step "5 Reminders and logoff tasks"
```

### 6. Offer session error review

Ask the user: 'Shall I run review-session-errors to capture any process gaps from this session?'
If yes, run `tests-local/method-review-session-errors.md`.
If no, skip.

```console
python ~/.local/bin/lock.py update <AGENT> --method bye --from-step "5 Reminders and logoff tasks" --to-step "6 Offer session error review"
```
