# Commands

This page lists every natural-language command the agent understands, organised by purpose. Each command links to its full method file.

Commands are invoked by typing the command name in chat, optionally followed by arguments.

## Workflow Commands

These are the primary actions for moving work through the board.

### ticket

Create a new ticket on the GitHub Project board. See [Method-Ticket](Method-Ticket).

```text
ticket <title> [--type bug|feature|tech debt] [--area <area>] [--body <text>]
```

### specify

Assess and specify a ticket in Todo. See [Method-Specify](Method-Specify).

```text
specify <issue-number-or-title>
specify all
```

### work

Start work on a ticket. See [Method-Work](Method-Work).

```text
work <issue-number>
```

### publish

Publish a feature branch as a pull request to upstream. See [Method-Publish](Method-Publish).

```text
publish <branch-name>
```

### redo-pr

Reopen and rework a rejected PR. See [Method-Redo-Pr](Method-Redo-Pr).

```text
redo-pr <issue-number>
```

### bug-hunt

Run a systematic logic-error hunt. See [Method-Bug-Hunt-Per-File](Method-Bug-Hunt-Per-File) and [Method-Bug-Hunt-Group](Method-Bug-Hunt-Group).

## Operational Commands

These commands check state and synchronise data. They do not mutate code.

### report

Fetch upstream and report repository state. No mutation. Part of the sync workflow; see [Method-Sync](Method-Sync).

### sync

Report, then stash, rebase onto origin/main, force-push to fork, and restore stash. See [Method-Sync](Method-Sync).

### ticket-status

Fetch fresh board data and produce a grouped ticket summary. See [Method-Ticket-Status](Method-Ticket-Status).

### update-wiki

Sync method files and documentation to the wiki repository.

### assigned

List all board items assigned to you that are not Done.

### mark

Report Mark's recent activity in detail. See [Method-Mark](Method-Mark).

## Session Lifecycle Commands

These commands manage the session itself.

### boot

Run session startup checks. See [Method-Boot](Method-Boot) and [Method-Project-Startup](Method-Project-Startup).

### handover

Write a mid-session checkpoint. See [Method-Handover](Method-Handover).

### bye

Run logoff checks before ending the session. See [Method-Bye](Method-Bye).

## Utility Commands

### delint

Run the appropriate linter and fixer for a given file. See [Method-Delint](Method-Delint).

### item

Manage local Workbench items. See [Method-Item](Method-Item).

```text
item
item show <topic-or-date>
item add <topic> [--type Spem|Meta] [--source <method>] [--embargo YYYY-MM-DD]
item process <topic-or-date>
reminder <title> [--embargo YYYY-MM-DD]
```

### syn

Provide approximately ten synonyms for a given word or phrase.

### walkthrough

Run a named method step by step, pausing after each step for observation and learning. Arguments are forwarded to the inner method. See [Method-Walkthrough](Method-Walkthrough).

```text
walkthrough <method-name> [args...]
```

### training

Show current training theme, next topic, and overall progress.
