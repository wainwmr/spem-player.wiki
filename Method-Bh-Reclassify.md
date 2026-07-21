# Method: `bh-reclassify` — Per-target BT-v2 re-classification

```text
bh-reclassify [<target>]
bh-reclassify underfiled
```

Re-bucket the findings in **one** refactor report under the ratified BH v5 classification rules,
one bughunt target at a time. This is the per-target runner of the "fruit bush"
(Workbench Item #524): the eager, resumable sweep that re-judges every existing
finding against the corrected bar now that the definitions (#619) and the
qualify-per-finding guardrail (ARCH) have shipped. Run it on one target; the
corpus-wide sweep is many runs of this method, fanned out across agents — not a
single pass.

`scripts/bh_reclassify_helper.py` owns the deterministic scaffolding (target→report
resolution, swept-detection, ranking, stamping); this method owns the judgement
the script cannot: re-classifying each finding. The classification rules are
**not restated here** — they live in `tests-local/what-is-a-bug.md` (the Q1–Q10
tree and the six buckets) and `doc/CONTRIBUTING.md § Principles` (the ratified
criteria). Read those; this method only sequences the work.

The method is **lockless** until the wiki commit (step 6): resolving, reading,
re-classifying, rewriting the report, stamping and validating all happen with no
lock held. Only the git commit+push to the shared `wiki/` claims the workspace
lock. Each numbered step ends with a lockless T18 checkpoint (`--method
bh-reclassify` is required because no lock is held):

```console
python ~/.local/bin/lock.py update <AGENT> --method bh-reclassify --from-step "<n-1 Title>" --to-step "<n Title>"
```

The opening step uses the re-init form (`--step "1 Resolve target"`, no
`--from-step`). On failure, do not checkpoint — fix and re-run the step.

## Under-filed #484 sweep (Item #1011 part 2)

`scripts/bh_reclassify_helper.py` supports a corpus-wide pass that surfaces Tech Debt
items already rated as #484-qualifying (Performance, Simplify, Maintainable) but
left unfiled:

```console
python scripts/bh_reclassify_helper.py underfiled [--wiki W]
```

This is a heuristic surfacing pass, not a filing action. Each candidate still
needs judgement through the coherent-unit gate (`method-isitabug.md` step 8.2)
before a board ticket is raised.

## Steps

### 1. Resolve the target

With no argument, take the next un-swept target by the bughunt-list ranking; with
an explicit target, resolve that one:

```console
python scripts/bh_reclassify_helper.py next            # ranked: lowest-priority un-swept
python scripts/bh_reclassify_helper.py resolve <target> # a specific target or bare filename
```

If the report is already swept (`resolve` prints `swept`), stop — it has been
done; pick another. If the target is unresolved (no report file), stop and
report it: a missing report is a canonical-home gap (`method-isitabug.md`
step 1), not something this method invents.

Read the resolved report **in full**, then read `tests-local/what-is-a-bug.md`
and `doc/CONTRIBUTING.md § Principles` if they are not already in context. The
report is almost certainly already in the v2 section shape (Defects / Tech Debt /
Investigations / False Positives / Known / Resolved); the work is re-judging the
findings inside it, not renaming sections.

Note the **run-start date** (today) now and reuse it for every dated mark in this
run -- the per-entry BH-v5 annotations (step 3) and the stamp (step 4) -- so a run
that crosses midnight stays internally consistent.

```console
python ~/.local/bin/lock.py update <AGENT> --method bh-reclassify --step "1 Resolve target"
```

### 2. Re-classify each finding

Take each existing finding in the report's classification sections (Defects, Tech
Debt, Investigations, Known, False Positives) and run it back through the Q1–Q10
tree of `tests-local/what-is-a-bug.md`, exactly as `method-isitabug.md` step 6–7
would for a fresh finding. Apply the same guards:

- **Guard-trace for input-validation / invariant findings** (`isitabug` step 6):
  if a runtime consumer, a TypeScript type, or a test already defends the value,
  the finding is a **False Positive**, not tech debt. This is the most common
  move in practice (the url.ts / config.ts precedent).
- **Reachability** (`isitabug` step 5) before calling anything a **Bug**.
- **Worth-it + harm-floor** (`isitabug` step 7) for any real, broken finding:
  not-worth-fixing + clears-the-floor → **YeahWeKnow**; clears the #484 bar →
  ticket.
- **The Q5–Q7 test** for any real-but-not-broken finding: it is **Ticket: Tech
  Debt** if it matches at least one of Performance / Simplify / Maintainable, and
  **RR-only Tech Debt** if it matches none. The size bar lives inside each of the
  three, so there is no further test after them; `tests-local/what-is-a-bug.md` § The tech-debt test
  is canonical.

**Verify "still real" against the source, not only history.** Judging Q1 (is the
finding still real on `main`?) means reading the **current source** the finding
concerns, not only `git log` / `git blame`. History confirms *whether a fix
landed* -- enough for an "is-it-still-broken?" move to Resolved -- but a
guard-defended, reachability, or invariant finding needs the **consuming source**
read to confirm the guarantee still holds. When in doubt, read the lines.

For each finding record its **old bucket → new bucket** and the one-line reason.
Most findings will stay where they are (RR-only Tech Debt re-confirmed); the
value is in the ones that move. If a finding cannot be classified in one pass,
leave it in Investigations with its Workbench item — do not guess (`isitabug`
defers rather than guesses).

```console
python ~/.local/bin/lock.py update <AGENT> --method bh-reclassify --from-step "1 Resolve target" --to-step "2 Re-classify"
```

### 3. Rewrite the report

Apply the re-buckets to the report: move each finding to the section its new
bucket dictates (the v2 sections in `method-bug-hunt-6-report.md` step 2), and
while you are touching it do the strangler-fig cleanup that report still carries —
strip any legacy `open` / `fixed` / `accepted:` / `resolved` tag, replace a bare
`#NNN` with the linked `[#NNN](url)` form, and rewrite any generated Known index
as the hand-written Known / Yeah-We-Know bucket (`method-bug-hunt-6-report.md`
step 2, "Converting a legacy report"). Then recount the `## Summary` block and
update its `Audited` date (step 3 of that method).

**Do not mass-file tickets.** A finding that re-buckets up to Bug / Tooling bug /
ticketable Tech Debt is recorded in the report's Defects / Tech Debt section and
**surfaced in the step 7 report** for the normal coherent-unit gate
(`method-isitabug.md` step 8.2); filing happens per that gate, deliberately, so a
sweep cannot flood Mark's board. The one pre-agreed exception is the
eslint.config.js bundle named in Item #524, filed when the sweep reaches that
report.

```console
python ~/.local/bin/lock.py update <AGENT> --method bh-reclassify --from-step "2 Re-classify" --to-step "3 Rewrite report"
```

### 4. Stamp

Mark the report swept so the sweep is visible and it is never redone. Pass the
**run-start date** from step 1 (not the default today), so a run crossing midnight
stamps the same date as its annotations:

```console
python scripts/bh_reclassify_helper.py stamp wiki/refactor-<name>.md --date <run-start-date>
```

The stamp lands in the `## Summary` block (`- BT-v2 reclassified: YYYY-MM-DD`);
the command errors if there is no Summary, which would mean step 3 did not write
one. It is idempotent — a re-run updates the date in place.

```console
python ~/.local/bin/lock.py update <AGENT> --method bh-reclassify --from-step "3 Rewrite report" --to-step "4 Stamp"
```

### 5. Validate and delint

```console
python scripts/validate_refactor_report.py wiki/refactor-<name>.md
delint wiki/refactor-<name>.md
```

Fix any failure and re-run until clean before checkpointing.

```console
python ~/.local/bin/lock.py update <AGENT> --method bh-reclassify --from-step "4 Stamp" --to-step "5 Validate and delint"
```

### 6. Commit to wiki

Claim the workspace lock to avoid colliding with a concurrent `update_wiki.py`,
commit the one report, and release. Mirror `method-bug-hunt-6-report.md` step 7:
check `lock.py status` first, claim synchronously (`--timeout 290`), stage **only**
the report (never `git add -A` on the shared wiki repo), run the commit guard
(`git diff --cached --name-only` lists only your report), commit, push, release.

```console
python ~/.local/bin/lock.py update <AGENT> --method bh-reclassify --from-step "5 Validate and delint" --to-step "6 Commit to wiki"
```

### 7. Report and close the loop

Report, as the deliverable:

- The report swept and its stamp date.
- A per-finding **old bucket → new bucket** line for every finding that moved,
  with the one-line reason; a count of those re-confirmed in place.
- Any finding that re-bucketed up to a ticket: name it and route it through
  `method-isitabug.md` step 8.2's coherent-unit gate (file, fold, or record why
  not). Do not leave it as a breadcrumb — close the loop (`AGENTS-LOCAL.md` §
  Close the Loop).
- **PCDs** for this run (AGENTS-LOCAL § Potentially controversial decisions):
  any borderline re-bucket where a competent agent could have judged differently.

This method does not close Item #524 (the sweep is many runs); update the item
with the report just swept and leave it open.

```console
python ~/.local/bin/lock.py update <AGENT> --method bh-reclassify --from-step "6 Commit to wiki" --to-step "7 Report and close loop"
```
