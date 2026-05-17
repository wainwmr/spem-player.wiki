# Method: Bug Hunt — 1 Start

Preflight, Architecture.md lookup, architecture sub-page read, and HANDOVER
initialisation. Called first by `method-bug-hunt.md`.

## Bob context (carry throughout this session)

Bob's user is a non-technical singer using the Spem Player in a browser. Not
a developer. Not familiar with audio APIs, SVG rendering, or LilyPond
internals. User-visible symptoms are auditory or visual; reproduction steps
require no dev tools.

## Steps

1. Check working tree.

   ```console
   git status --short; git branch --show-current
   ```

   If dirty: ask the user whether to stash, commit, or abort. Do not proceed
   until the tree is clean.

2. Clear leftover probes.

   ```console
   ls probes/
   ```

   Delete any leftover probe files from a prior session.

3. Look up target in Architecture.md.

   Read `wiki/Architecture.md`. Find the row(s) whose Related files column
   matches the target file(s).

   - If treatment is `manual`: tell the user "this file is marked manual —
     no formal method applies" and stop.
   - If not found: default to `per-file`, tell the user, ask for confirmation
     before proceeding.
   - If multiple rows with conflicting treatments: apply tiebreaker
     (per-file > group-\* > manual). Record the conflict in HANDOVER.

4. Note treatment, architecture page, and mode.

   Record:
   - Treatment: `per-file` | `group-*` | `manual`
   - Architecture page name (or "none")
   - Mode: `ticket` (default) or `PR` (if `--pr` was passed at entry)

5. Read the architecture sub-page (if it exists).

   Note known bugs, fragility notes, DOM lifecycle constraints, coverage gaps,
   and cross-cutting implications. If the sub-page is a stub, fall back to the
   Architecture.md table row notes and flag the gap to the user.

6. Write HANDOVER to `temp/HANDOVER-CLAUDE.md` (agent-scoped; no target suffix).

   Use the template below. Fill in all fields in the Target block. Leave
   Survey, Findings, Tickets, Report, and Tidy blank for now.

## HANDOVER Template

```markdown
# HANDOVER — bug-hunt <target> — <YYYY-MM-DD>
<!-- File: temp/HANDOVER-CLAUDE.md (agent-scoped, no target suffix) -->

## Status
Last completed step: start
Current step:
Next step: survey

## Target
- File(s):
- Treatment: per-file | group-*
- Mode: ticket | PR
- Architecture page: <filename or "none">
- Branch:
- Working tree at start: clean | dirty (<description>)

## Survey
- Risk level:
- Mapped markers:
- Unmapped markers:
- Open tickets:
- Existing investigations:
- Coverage: run | skipped
- Probes: run | skipped

## Findings
- Bugs:
- Tooling bugs:
- Refactor items:
- Investigations:
- False positives:

## Tickets
- Created:
- Duplicates found:
- Mode: ticket | PR

## Report
- Path:
- Validation:
- Architecture update needed:

## Tidy
- Probes deleted:
- Session files deleted:
- Working tree clean:
- Workbench items created:

## Post-mortem notes

## Submethod timings
- Start:
- Survey:
- Analyse:
- Classify:
- Ticket:
- Report:
- Tidy:
- End:
```
