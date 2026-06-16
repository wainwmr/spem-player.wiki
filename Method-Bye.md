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
If it exits non-zero (another agent is running it concurrently), report this and skip.

```console
python ~/.local/bin/lock.py update <AGENT> --method bye --from-step "1 Handover" --to-step "2 Back up local tooling"
```

### 3. Sync wiki

Update all project documentation: `AGENTS.md`, `AGENTS-LOCAL.md`, and any active plans.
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

- **Retire shipped plans and specs.** Sweep `tests-local/plan-*.md`, `tests-local/spec-*.md`, and `temp/` for documents whose work has shipped or been superseded. A plan persists only while it describes work still to do; a done or superseded one is not long-term documentation (`ARCH.md` § A plan is not long-term documentation). Delete it; or if it holds a fact about the running system, migrate that to its permanent home (`ARCH.md`, `AGENTS-LOCAL.md`, the owning method, or `what-is-a-bug.md`) or to an open item, then delete. Genuinely-incomplete plans stay. Deleting shared `tests-local/` files needs the workspace lock; present the list for one go/veto rather than deleting silently.
- **Flag open items needing an update.** For any open Workbench item whose state moved this session, note that its body or status needs refreshing.
- **Archie and Aggie currency check.** As Archie (`ARCH.md`) and Aggie (`AGENTS-LOCAL.md`), confirm both are current given this session's changes; flag drift and fix it through step 3's doc update or a follow-up item.

```console
python ~/.local/bin/lock.py update <AGENT> --method bye --from-step "3 Sync wiki" --to-step "4 Tidy plans, specs, temp, and docs"
```

### 5. Reminders and logoff tasks

Read `AGENTS-LOCAL.md` and report any upcoming reminders (future `Ask on or after` dates).
Also check for a `## Logoff` section (or similar project-specific logoff instructions) and run any tasks listed there.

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
