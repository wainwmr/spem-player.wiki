# Submethod: Start

Internal submethod. Called by `method-bug-hunt.md` only.

## Purpose

Preflight checks, Architecture.md lookup, architecture sub-page load, and agent
handover document initialisation. Everything the session needs to proceed safely.

## Steps

1. Check working tree state.

   ```text
   git status --short
   git branch --show-current
   ```

   - If dirty: ask the user — stash, commit, or abort. Do not proceed until clean.
   - If clean: proceed.

2. Clear stale probe files.

   ```text
   ls probes/
   ```

   Delete any probe files left from a prior session. Confirm deletion before
   proceeding.

3. Look up the target in `wiki/Architecture.md`.

   - Read the Architecture.md table.
   - Find the row(s) whose "Related files" column includes the target file(s).
   - Note the **treatment** (`per-file`, `group-*`, `manual`) and the
     **architecture page** (e.g. `Architecture-Canvas`).
   - If the target is not in the table: default to `per-file`, tell the user,
     ask for confirmation before proceeding.
   - If multiple rows match (a file can appear in more than one row): note all
     matches; use the most specific one for the architecture sub-page.

4. Read the architecture sub-page.

   - If an architecture sub-page is listed: read it now.
   - Extract and note:
     - Known bugs and fragility notes
     - DOM lifecycle constraints
     - Coverage gaps explicitly called out
     - Cross-cutting implications (other files affected by changes here)
   - If no sub-page exists: note this; fall back to Architecture.md table notes
     and the file itself. Flag to the user — absence of a sub-page is a gap
     worth recording.

5. Initialise the agent handover document.

   Write to `temp/HANDOVER-CLAUDE.md` (or the agent's own handover file):

   ```markdown
   # HANDOVER — bug-hunt <target> — <YYYY-MM-DD>

   ## Status
   Last completed submethod: start
   Next submethod: survey

   ## Target
   - File(s): <path(s)>
   - Treatment: <per-file | group-*>
   - Architecture page: <filename or "none">
   - Branch: <branch name>
   - Working tree at start: clean

   ## Architecture notes
   <Key points from the sub-page: fragility, constraints, coverage gaps>
   ```

6. Report to user.

   One sentence: target, treatment, architecture page loaded (or absent).
   Do not repeat the architecture notes — the user can read the sub-page.
