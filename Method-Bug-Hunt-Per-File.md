Systematically find logic errors and bugs across target files in the Spem Player codebase. The plan processes one file at a time; run it repeatedly for multiple files.

`src/test/*.ts` is excluded from the primary sequence. Test files have no user-facing impact. Incorrect tests are noted during source file investigation but not hunted independently.

**Output is tickets, not PRs.** This is the default. For each bug found: write tests, verify they fail, ticket the bug with full specification detail (including the tests), then delete the test code from the working tree and any temporary files created during investigation (draft specs, working data dumps, scratch scripts in `temp/`). Mark likes atomic tickets.

User instruction overrides this default. If the user explicitly says "fix it", "commit it", or "open a PR", switch to PR mode (see Step 7).

## Meta-instruction

Follow these instructions step by step. Do not proceed to the next step until the current step is fully completed.

At the end of each **phase**, append a structured summary to `temp/HANDOVER.md` under `## Bug Hunt Session`. Phases are:

1. Pre-flight + preparation
2. Static analysis per file
3. Bob consultation (if needed)
4. Classification + ticketing
5. Refactor report writing
6. Session wrap-up (adjustment + post-mortem + tidy)

If context compaction occurs, read `temp/HANDOVER.md` to determine which files have been processed and which phase is current.

For each target file, add a one-line summary to the session record as soon as the file is complete:

```markdown
- **File:** MusicCanvas.ts
  - Bugs: 2
  - Refactors: 3
  - Investigate: 1
  - Status: done
```

This summary survives compaction and tells a resumed session which files remain.

### HANDOVER.md structure for bug hunt sessions

```markdown
## Bug Hunt Session — YYYY-MM-DD

### Target files
- [ ] File 1: <name>
- [ ] File 2: <name>

### Pre-flight
- Branch: <name>
- Working tree: clean / dirty
- Safe to proceed: yes / no

### Per-file summary
- **File:** <name>
  - Bugs: <count>
  - Refactors: <count>
  - Investigate: <count>
  - Status: done / blocked

### Tickets created
- #NNN: <brief title>

### Bob consultation
- Topics: <list>
- Decisions: <list>

### Adjustment
- <what was learned>

### Post-mortem
- Method gaps: <list>
- Direct fixes: <list>
- Reminders: <list>

### Tidy
- Probes deleted: yes / no
- Session files deleted: yes / no
```

## Classification Principles

Every finding is sorted into one of three buckets:

1. **Bug.** Reproducible through normal user interaction, or has a failure path that manifests under realistic session duration or load, or leaks resources that accumulate without bound. Gets a full specify template and a board ticket (Type: `bug`).
2. **Refactor.** Code quality issue with no current user impact: dead code, unused variables, duplicated definitions, missing defensive checks that cannot be triggered, unexploitable latent defects. Excluded: mechanical issues Mark is handling via ESLint.
3. **Investigation item.** Anomaly that needs more research before classification. Added to the file's refactor report.

## Outputs

### Bug tickets (GitHub Project board)

- One ticket per confirmed bug.
- Full specify template: Description, Steps to Reproduce, Current state, Root cause, Scope, Recommended fix, Test plan, Dependencies.
- Open questions omitted unless a genuine blocker for Mark exists.

### Refactor reports (local markdown)

- One file per source file: `wiki/refactor-<full-file-name>.md`. Use the exact filename including extension, e.g. `refactor-music-classes.ts.md`, `refactor-common.ts.md`, `refactor-MusicCanvas.ts.md`.
- Not on the board.
- Must pass `scripts/validate_refactor_report.py` before being committed.
- Must pass markdownlint default rules.
- No pipe tables (use lists or description blocks instead, per copilot instructions).
- Header block at the top of the file, before the first section:

  ```markdown

  - **Generated:** YYYY-MM-DD HH:MM local time
  - **Updated:** YYYY-MM-DD HH:MM local time
  - **Commit:** `git rev-parse --short HEAD` (7-12 characters; the validator rejects full 40-character hashes)
  - **Target file hash:** `git hash-object <path>`

  ```

  Get the current datetime from the system before writing these fields. Do not use cached or assumed times from context. Run `[System.DateTime]::Now.ToString("yyyy-MM-dd HH:mm:ss")` for local time.

### Investigation reminders

- Items needing future research go in the refactor report, not `AGENTS-LOCAL.md`.
- `AGENTS-LOCAL.md` is only used for cross-session reminders about processes, not per-file findings.

## Context

Spem Player is a TypeScript browser application (Vite, Vitest, jsdom, Ohm.js, Canvas 2D, SVG custom elements). Target files are identified via complexity metrics, git history, comment density, and known markers.

Test suite: Vitest 3 with jsdom. Some tests timeout (`lily.test.ts`, `score.test.ts`). Coverage via `npm run coverage`.

## Methodology: Per-File Recipe

### Step 0: Pre-flight

Before starting the hunt, check the working tree:

```console
git status --short
git branch --show-current
```

- If the working tree is **dirty**, stop and ask: "Working tree has uncommitted changes on branch `<branch>`. Stash, commit, or abort?"
- If the working tree is **clean**, proceed.

Also verify no probe files from a previous session remain in `probes/`:

```console
ls probes/
```

If leftover probe files exist, delete them before proceeding.

Record in `temp/HANDOVER.md` under `## Bug Hunt Session`:

```markdown
### Pre-flight
- Branch: <name>
- Working tree: clean / dirty
- Leftover probes: <none / list>
- Safe to proceed: yes / no
```

### Step 1: Pre-file report (before reading code)

Query these data sources in parallel:

- `scripts/marker_registry.json` for HACK/TODO/BUG/ARGH markers in the target file.
- GitHub Project board for open tickets related to the target file (filter by area or title keywords).
- Existing test files: existence, current status (passing, failing, skipped, missing).
- Existing investigations for the target file in `scripts/investigations/<file>-*.md`.

Report concisely:

- **Mapped items:** count and brief list of markers/tickets already mapped. These are out of scope; do not re-explore.
- **Unmapped markers:** any marker not yet mapped to a ticket. These are attack vectors.
- **Existing investigations:** count and brief list. These must be carried forward into the new refactor report and validated against current code.
- **Code character:** error proneness, dominant bug categories expected, emotional indicators (console.log density, dead code, commented-out attempts).
- **Test files:** which test files exist for this source file.
- **Architecture docs:** after completing the pre-file report, check `wiki/Architecture.md` for architecture pages related to the target file. If one exists, read it before proceeding with static analysis. Architecture pages contain cross-cutting knowledge that refactor reports do not cover.

### Step 2: Test coverage assessment

Run `npm run coverage` (or targeted `npx vitest run src/test/<file>.test.ts`).
Report:

- Test status: which tests pass, fail, or are skipped.
- Coverage percentages: statements, branches, functions, lines.
- Which branches/paths are untested.

#### Browser-rendering check

If the target file involves any of the following, explicitly consider whether an e2e test is needed and whether the existing Playwright suite covers it:

- Viewport width, DPI, or CSS scaling
- Canvas or SVG rendering
- Touch gestures or mouse coordinates
- Animations or transitions
- Audio or video synchronisation

If yes, note this in the test plan when ticketing.

#### Prioritising coverage gaps

Not every uncovered branch deserves a test. For each gap, apply the coaching questions used for the Python scripts:

1. **Is the failure silent or loud?**

   - Silent (no exception, no error, just wrong state or rendering): these need tests.
   - Loud (TypeError, obvious visual glitch, console error): lower priority because the user sees it.

2. **Is the failure reversible or easy to notice?**

   - A crash is loud and obvious. A stale pulse value or incorrect bar highlight is silent and may persist unnoticed.

3. **What is the maintenance cost of the test?**

   - High cost: tests mocking Canvas 2D pixel values or exact SVG coordinates. Brittle.
   - Low cost: tests verifying state transitions, event dispatch, or return values. Valuable.

4. **Is this a decision branch or a trivial path?**

   - Decision branches (if/else/switch selecting different behaviours): high value.
   - Early returns for null guards: lower value if the null case is obvious.
   - Default cases in switches: high value (silent fallback risk).

#### Categories

- Must test: silent decision branches with low test maintenance cost.
- Should test: error handling paths that might swallow exceptions, async timing paths.
- Skip: trivial getters, loud failure paths, logging-only branches.

### Step 3: Static analysis with checklist

Read the file end to end. Apply categories:

- **Silent fallbacks:** switch defaults, catch blocks, error handlers that return default values.
- **Null/undefined gaps:** places where null checks are inconsistent between sibling functions (attack vectors).
- **Arithmetic:** fractions, exponents, floating-point accumulation, off-by-one.
  - **Exponent arithmetic with fractional bases:** verify formulas against
    references; write probe tests for maxima even if unused.

- **Async races:** callback timing, requestAnimationFrame loops, event ordering.
- **Resource leaks:** timers, event listeners, requestAnimationFrame loops, or growing data structures that are not cleaned up on disconnect or navigation. Classify as bug if they fire or grow without bound. Classify as refactor if they are bounded and cleaned up on the next interaction.
- **State sync:** attribute propagation, event listener duplication, stale closures.
- **DOM lifecycle:** connectedCallback/disconnectedCallback pairing, memory leaks.
- **Placeholder values:** strings like "huh", 0, -1 that suggest incomplete logic. These are attack vectors: incomplete defensive logic that a probe test can force.
- **Type assertions:** `as any`, `as unknown`, non-null assertions.
- **Integration/orchestration:** shared mutable state, global variable dependencies, event sequencing between components, configuration drift. TypeScript displaces local runtime risk upward to these boundaries.

Only report actual problems. Redundant assignments and dead code are only relevant if they indicate or lead to a bug. Placeholders are targets for closer examination.

For each confirmed finding, document before moving on:

- **Category** (from the list above).
- **Location** (line number and function name).
- **Description** (what the code does now).
- **Circumstance** (exact conditions — inputs, state, timing — under which the failure occurs).
- **User-reproducible?** (yes, no, or only programmatically).

This analysis is part of Step 3, not a separate step. Do it while the file is fresh in memory.

### Step 4: Consult Bob

**When to consult:** After static analysis (Step 3) is complete for the current file. If findings are unambiguous (all markers map to tickets, no new attack vectors), skip Bob and proceed to Step 5.

**When to skip:** If the file has zero unmapped markers and zero new attack vectors, Bob adds no value. Proceed directly.

Bob gives recommendations on:

- Whether an attack vector justifies a probe test (Step 5).
- Whether a finding should be classified as bug or refactor (Step 6).
- Whether coverage gaps are Must/Should/Skip (Step 2).
- Whether findings should be bundled into one ticket or split.
- Whether the refactor report needs structural changes.

Kimi translates Bob's recommendations into concrete actions mapped to subsequent steps:

- Attack vectors → which probes to write (feeds Step 5).
- Classification → bug vs refactor for each finding (feeds Step 6).
- Coverage gaps → Must/Should/Skip reclassification (feeds Step 2, if revisited).
- Bundling → single vs multiple tickets (feeds Step 7d).
- Report structure → sections to add or modify (feeds Step 8).

Kimi verifies that every topic Bob advised on has a corresponding concrete action. She records the mapping in `temp/HANDOVER.md` under the current file's section.

The user must never be asked to answer Bob's questions.

#### Verification gate before edge forcing

Before writing probe tests (Step 5), verify:

- [ ] Static analysis findings are documented with category, location, description, and circumstance.
- [ ] Bob consultation is recorded (if conducted).
- [ ] Pre-file report is complete (markers, tickets, test files listed).

If any are missing, return to the missing step. Do not write probes until the analysis is solid.

### Step 5: Test-driven edge forcing

For each attack vector identified in Step 1, write a test that deliberately forces the edge condition. Treat the test as a probe, not a validation. We do not assume the code handles the boundary correctly.

#### Principles

- One probe per attack vector. Do not batch edge conditions.
- Force extremes: zero, negative, maximum, null, empty, rapid repetition, re-entrant calls.
- Use the simplest possible assertion: `not.toThrow()`, bounds checks, or state verification.
- If jsdom cannot force the condition (e.g., DPI scaling, actual touch gestures), test the state transition or event dispatch instead.
- When probing custom elements, register the element class before instantiating it with `new`. Use `ClassName.define("tag-name")` or `document.createElement("tag-name")`. jsdom throws `TypeError: Invalid constructor` if the custom element is not in the registry.

#### Memory quantification for suspected leaks

When an attack vector suggests a memory leak (e.g., missing `removeEventListener`, accumulating rAF loops, growing arrays), write a one-off probe to quantify the leak. Use Chrome DevTools Memory profiler or `performance.memory` (Chrome-only) to measure heap growth. Simulate a typical session duration (e.g., 100 connect/disconnect cycles or 10 minutes of playback).

Before ticketing, apply three criteria:

1. **Magnitude:** Does the leak exceed a few megabytes over a typical session? A 4 KB timer reference is noise; an unbounded array of event listeners is not.
2. **Growth pattern:** Is it bounded (leaks once, then stable) or unbounded (grows with every interaction)?
3. **User impact:** Does it cause jank, freeze, or crash during normal use?

A bounded, small leak is a refactor. An unbounded leak or one that causes visible degradation is a bug. Ticket bugs with measured numbers.

#### Categories (see I)

- One-off probe: most edge-forcing tests are disposable. Their purpose is to confirm or deny the attack vector.
- CI candidate: if a test documents a non-obvious boundary that the code handles correctly, note it for the permanent suite.

#### Probe location and cleanup

- **Probes live in `probes/`, never in `src/test/`**. The `src/test/` directory is for the permanent test suite only. Do not add failing probe tests to existing test files.
- **Delete probes after ticketing.** Once a probe has confirmed or denied an attack vector and the finding has been ticketed or recorded in the refactor report, delete the probe file from `probes/`. Do not leave disposable tests in the working tree.

#### Output

For each probe, record: attack vector targeted, test code, result (pass or fail), and if fail, the candidate ticket and failure mode.

### Step 6: Classify findings

For each confirmed finding, decide:

- **Bug:** reproducible through normal user interaction or clear user-facing failure path. Ticket it (see Step 7).
- **Refactor:** code quality issue with no current user impact. Add to the file's refactor report.
- **Investigation item:** suspicious but unconfirmed. Add to the file's refactor report with a note on what would be needed to confirm it.
- **False positive:** discard with a one-line note in the working data file.

### Step 7: Specify and ticket bugs

For each confirmed bug, do not create the ticket immediately. Work locally until the specification is complete and duplication checks have passed.

#### Workflow mode

The bug hunt has two output modes. The method default is ticket-only mode; user instruction overrides it.

1. **Ticket-only mode (default).** Agent finds bug, writes probe tests, tickets it, deletes tests from working tree. Used when the user has not directed a fix.
2. **PR mode.** User explicitly directs the agent to fix the bug (for example, "fix it", "commit it", "open a PR"). Agent tickets the bug, fixes it, commits the code, and opens a PR. Tests stay in the PR.

In PR mode, test code lives in the PR and does not need to be duplicated in the ticket body. The ticket still gets a full specification, but the Test plan section can reference the PR branch rather than inline code.

The agent must not guess which mode applies. If the user instruction is ambiguous, ask: "Shall I ticket this bug only, or fix it and open a PR?"

#### Step 7a: Early duplicate scan (before specification)

Search open board items (status not Done, not Ready for Main) for matches on:

- same target file name in title or body, **and**
- same function or method name in title or body, **and**
- same symptom keywords (crash, silent failure, freeze, etc.).

Threshold: **highly conservative**. Only flag as an obvious duplicate if the title and described symptom are materially the same. A shared file name alone is not enough.

If an obvious duplicate is found:

- **Do not create a ticket.**
- Add a concise comment to the existing ticket summarising the new reproduction path or additional detail discovered.
- Record the finding locally in the bug hunt working notes with a reference to the original ticket number.
- Stop.

If no obvious duplicate is found: proceed to Step 7b.

#### Step 7b: Specify locally

Draft the full specification following the template below. **Do not create a GitHub issue yet.** All work is local: reading code, writing notes, drafting the specification in working files.

If a refactor report exists for the target file in `wiki/`, consult it during investigation and update it with any new findings.

#### Step 7c: Late duplicate and relationship scan (after specification)

With the full technical detail now available, search open board items again.

1. **Same bug (duplicate):** The root cause, function, and fix are identical to an existing ticket. The existing ticket would be resolved by the exact same code change.
   - **Do not create a ticket.**
   - Post the full drafted specification as a comment on the existing ticket. This enriches the original with the additional investigation detail.
   - Record locally that the candidate was subsumed by the existing ticket.
   - Stop.

2. **Highly related:** The same function or data structure is involved, but the symptom or boundary condition is distinct. Fixing one may touch the same lines as fixing the other, or the root causes are adjacent.
   - Proceed to Step 7d.
   - In the specification, add a Dependencies note (or inline mention) referencing the related ticket and explaining the relationship (e.g., "Same function as #173, different boundary condition").

3. **No significant relationship:** Proceed to Step 7d.

#### Step 7d: Create ticket

Create the board ticket using `tests-local/method-ticket.md`. The body is the
fully drafted specification. No further revision of the body is expected.

The method creates the ticket with Status **Todo**. Immediately move it to
**Specified** using `gh project item-edit` (or equivalent) since the
specification is already complete.

Set Type, Area, and Difficulty.

Include the test code in the ticket description or comment. Delete the test code from the working tree (do not commit fixes or tests).

#### Specification template

Every bug ticket must contain all of the following sections. Do not omit sections because they seem obvious.

- **Title.** One sentence, twelve words or less. Distinctive, not generic. Say what IS happening, not what is not happening. Put the actual problem at the beginning so it is scannable in a list. Bad: "setBar is not working correctly." Good: "ArrowRight from bar 139 stops at 140 instead of wrapping to 0."
- **Description.** User-visible symptom first, in the first paragraph. Answer: what does a singer using the app see, hear, or experience? Use concrete sensory language ("the bar highlight disappears", "the score scrolls to a blank area", "audio and canvas fall out of sync"). If the failure is silent, state that explicitly and describe the latent risk. Only after the user impact is clear should you mention the technical mechanism.
- **Steps to Reproduce.** Exact user actions in a numbered list, not test code or function calls. Include prerequisites. The final step must draw attention to the incorrect outcome. Example: "1. Load the page. 2. Press the Right Arrow key repeatedly from bar 138. 3. Observe that the bar indicator shows 140 instead of returning to 0."
- **Expected result.** What should happen from the user's perspective.
- **Actual result.** What actually happens from the user's perspective.
- **Current state.** Exact files, functions, line numbers, data structures. The technical detail that a developer needs once they understand the user impact.
- **Root cause.** Underlying reason, not just the throw site. If uncertain after reasonable investigation, say so and list hypotheses.
- **Scope.** What is in scope and what is explicitly deferred.
- **Recommended fix.** Step by step, with file names and short code snippets. A developer should be able to start implementing from this section alone.
- **Test plan.** Specific test cases, inputs, and expected outputs.
- **Dependencies.** Other tickets this blocks or is blocked by. Include "None" if there are none.

#### Writing guidance

- Be objective. No "I think", "I believe", "this is terrible."
- Do not speculate on root causes in the Description; reserve that for the Root cause section.
- If the bug is obvious (e.g., "pressing Enter crashes the page"), keep the description short.
- If the bug is silent or subtle, explain why it matters to the user.

### Step 8: Write refactor report

Create or update `wiki/refactor-<FileName>.md`. When writing the file, use LF line endings (`newline="\n"` in Python, or ensure the editor saves LF). The wiki has `*.md text eol=lf` in `.gitattributes`; CRLF will cause spurious diffs.

1. **File-level summary.** Architecture, key data structures, quirks.

2. **Code character.** Error proneness, dominant bug categories expected, emotional indicators (console.log density, dead code, commented-out attempts, complexity metrics).

3. **Markers and attack vectors.**
   - Mapped markers (already ticketed, with ticket numbers).
   - Unmapped markers (HACK/TODO/BUG/ARGH with no ticket).
   - Placeholders (strings like "huh", magic numbers, incomplete switches).
   - Defensive inconsistencies (null checks in one sibling but not another).
   Each attack vector gets a one-line description of what test would force it.

4. **Test coverage.** Which test files exist, coverage percentages, untested branches categorised as Must/Should/Skip.

5. **Call frequency.** Where and how often the file is invoked in the running application (entry points, event handlers, import graph).

6. **Refactor items.** Brief description (2-3 sentences) plus recommended fix.

7. **Investigation items.** Suspicious but unconfirmed. Note what would be needed to confirm or rule them out.
   Before adding a new investigation, check `scripts/investigations/<file>-*.md` for duplicates.
   Read candidate titles and suspicion sections. Use fuzzy matching on the symptom description and function name.
   If an existing investigation covers the same attack vector, reference it instead of creating a new one.
   If the code has changed and the suspicion no longer applies, mark the existing investigation as stale.
   Consult Bob on whether the new attack vector matches an existing investigation.

   Each investigation item in the refactor report must include:

   - The investigation document reference: `scripts/investigations/<file>-<slug>.md` and its current status.
   - The full suspicion descriptor (what the code looks like and why it is suspicious).
   - The confirmation steps (exact experiment, probe, or inspection needed to confirm or rule it out).

   This ensures the refactor report remains a self-contained canonical record even when the investigation document is updated or processed.

8. **Already tracked.** Bugs already ticketed for this file, with ticket numbers and brief descriptions. Populated from the live board query.

If a section has no content, write "None identified." Do not omit sections.

**Ticket references:** In wiki reports, bare `#NNN` does not auto-link. Write ticket numbers as explicit markdown links: `[#NNN](https://github.com/wainwmr/spem-player/issues/NNN)`.

After writing the report, check `wiki/Home.md`. Find the Refactor Reports section. If the new report is not listed, add it as a markdown link. Then commit and push both files to the wiki:

```console
cd wiki
git add refactor-<FileName>.md Home.md
git commit -m "Update refactor report for <FileName>"
git push origin master
```

If push fails, stop and ask the user.

Probe results live in working data files (not the report) and are deleted after ticketing. Only confirmed findings go into the report.

After writing and pushing the refactor report, review whether the session revealed cross-cutting architectural knowledge. If so, run `method-update-architecture-doc.md` to capture it. Record in `temp/HANDOVER.md` whether architecture docs were updated.

### Step 9: Record adjustment

After all target files have been processed, capture local adjustments:

1. Write to `temp/HANDOVER.md` for session continuity:

   ```markdown
   ### Adjustment

   - **Patterns discovered:** <recurring bug patterns>
   - **Probes that worked:** <which attack vectors yielded confirmed bugs>
   - **Probes that did not:** <which attack vectors were false positives>
   - **Classification surprises:** <findings that were harder to classify than expected>
   - **Method gaps:** <where the checklist missed something>
   ```

2. Consult Bob on whether any cross-cutting finding warrants retooling.

   **Decision gate:** Create an adjustment **only** if the session reveals a tool, script, or method that needs retooling. An adjustment is a todo, not a historical record. The goal is zero open adjustments.

   If retooling is needed, write a persistent adjustment document to `scripts/adjustments/YYYY-MM-DD-<file>-bug-hunt.md` for cross-cutting local findings (checklist gaps, probe effectiveness, tool misuse, method fixes). Use the template in `tests-local/method-adjustment.md`. Set status to `unprocessed`. Append one line to `scripts/ADJUSTMENTS.md`.

   Repo findings (bugs, refactors) stay in tickets and refactor reports; do not duplicate them as adjustments.

3. If any investigation was processed during the session, update its status and result in `scripts/investigations/`.
   Update the file's refactor report (`wiki/refactor-<File>.md`) to state the conclusion.
   Do not auto-create an adjustment unless the user explicitly asks.

Include enough detail to survive compaction. A future session must be able to read this and adjust the hunt strategy.

### Step 10: Post-mortem process review

For the session as a whole, consult Bob. The agent plays both roles.

Bob gives recommendations on:

- Whether the checklist caught everything or missed a category.
- Whether any probes found bugs the checklist missed.
- Whether classification buckets (bug/refactor/investigation) need revision.
- Whether the method itself has gaps.

Kimi translates Bob's recommendations into concrete actions:

- Checklist gaps → update the static analysis checklist in Step 3.
- Probe vs checklist → note which probe types are more effective than checklist items.
- Classification buckets → update definitions in "Classification Principles".
- Method gaps → fix directly (if low-risk) or add reminder to `AGENTS-LOCAL.md` (if requires discussion).

Record in `temp/HANDOVER.md`:

```markdown
### Post-mortem

- **Checklist gaps:** <list>
- **Probe effectiveness:** <which probe types found bugs checklist missed>
- **Classification revisions:** <list>
- **Method fixes applied:** <list>
- **Reminders added:** <list>
```

**Decision gate:** Create an adjustment **only** if the session reveals a tool, script, or method that needs retooling. An adjustment is a todo, not a historical record. The goal is zero open adjustments.

If retooling is needed, write a persistent adjustment document to `scripts/adjustments/YYYY-MM-DD-bug-hunt-post-mortem.md` for any post-mortem insights that apply beyond this session (method gaps, classification revisions, tool misuse). Use the template in `tests-local/method-adjustment.md`. Set status to `unprocessed`. Append one line to `scripts/ADJUSTMENTS.md`.

### Step 11: Tidy

1. Delete all probe files in `probes/`.
2. Delete all session files (coverage dumps, working notes, scratch scripts) in `temp/`.
3. Do not delete refactor reports or method files.
4. Verify `git status --short` shows no unexpected changes.
5. Record in `temp/HANDOVER.md`:

```markdown
### Tidy
- Probes deleted: yes / no
- Session files deleted: yes / no
- Working tree clean: yes / no
```

### Session files and working notes

Any file created during a bug hunt session (working notes, findings summaries, coverage dumps, scratch scripts) is ephemeral. After the session ends, every finding must be in one of three canonical places:

1. **Board ticket** — confirmed bugs (Type: `bug`).
2. **Wiki refactor report** — refactors and investigation items.
3. **Deleted** — false positives, probe tests, and working data.

Session files must not persist as parallel records. If a finding in a session file is not captured in a ticket or the refactor report, merge it there before deleting the session file. The refactor report and the board are the only sources of truth.

## Background Research

Web search findings:

- TypeScript: strictNullChecks, noImplicitAny, type assertions, async flow handling are primary bug sources.
- Canvas 2D: DPI scaling (devicePixelRatio`), coordinate math, half-pixel problems, stale context.
- Custom elements: connectedCallback timing, attributeChangedCallback loops, disconnectedCallback leaks.
- State sync: stale closures, event listener leaks, shared mutable state, race conditions.

Tools available locally: Vitest, jsdom, Playwright (Chromium/Firefox/WebKit at `C:\Users\Andrew\AppData\Local\ms-playwright\`).

## Constraints

- Do not modify the Ohm grammar or add new features.
- Do not introduce new dependencies without explicit approval.
- Tests must pass before any changes are committed.
- Output is tickets, not PRs.
- Mechanical issues (dead code, unused variables, formatting) are out of scope; Mark is handling via ESLint.
