# Sub-method: Vera Gate

Called from `method-publish.md` step 3 when the `vera...` trust label is owed
on the ticket. Vera reviews the branch diff with the in-housed reviewer set,
vendored verbatim from the pr-review-toolkit (`tests-local/reviewers/vendored/`,
Item #1060) — five specialist agents in parallel: `spem-code-reviewer`,
`spem-pr-test-analyzer`, `spem-silent-failure-hunter`,
`spem-type-design-analyzer`, `spem-comment-analyzer` — and produces a
numbered checklist of findings, plus our two adopted additions as standing
members of the same parallel batch (Item #245 Phase 2, 2026-07-04):
`spem-performance` (Performance lens) and `spem-domain` (the project-invariant
correctness lens) — seven agents in all. The gate iterates until every
critical and important finding is resolved or explicitly deferred.

**Executor modes (Item #245 Phase 1; spawn resolution via the recipe helper
since 2026-07-17, Item #1379).** For each persona in the batch, resolve the
spawn with the recipe helper and make one call through the tool it
returns, one call per persona. Resolve all seven recipes before
launching reviewers. If this runtime has no recipe, stop without marking
`vera done` and hand the owed gate to a supported executor. Kimi Code is
currently unsupported by `spawn_helper.py` despite some agents carrying
`has-vera`; the capability flag alone does not establish a launch.

```console
python scripts/op.py --agent <AGENT> spawn-recipe --need review --persona tests-local/reviewers/vendored/<file>.md
```

Pass the vendored **filename**, not its registered frontmatter name:
`code-reviewer.md`, `pr-test-analyzer.md`, `silent-failure-hunter.md`,
`type-design-analyzer.md`, `comment-analyzer.md`, `spem-performance.md`,
and `spem-domain.md`. Resolve each path before spawning; the recipe reads
the `name:` field from the file.

A named recipe carries its pointer fallback in `on_spawn_failure` (on a
spawn error, retry once with it); a pointer recipe is the read-only builtin
at the cheap tier with the fixed template. The reviewers are read-only by
contract, and the helper never routes a `review` need to a write-capable
builtin. A reviewer that needs probes returns the probe spec and the parent
writes it. Five in parallel worked on a panel harness (job #41).
Historical Kimi CLI fan-out does not establish Kimi Code support.
Supported runtimes need no re-emitted spec format.

The gate holds **no workspace lock**: it reviews the diff, commits to the
feature branch, and posts ticket comments, all in its own per-agent worktree,
and never pushes (publish pushes, after the gate). A shared-file fix a finding
needs is delegated to `fixnow`, which self-locks. The gate works on the
feature branch and returns the worktree detached at `origin/main` at close-out
(step 8), as publish expects.

**End-of-step checkpoints (T18).** Every numbered step ends with a checkpoint —
its last action records that you have **completed** the step:

```console
python ~/.local/bin/lock.py update <AGENT> --method sub-vera-gate --from-step "<n-1 Title>" --to-step "<n Title>"
```

`--method sub-vera-gate` is required (the call records with no lock held). The
opening step (1) and skip branches use the **re-init form** (`--step "<n
Title>"`, no `--from-step`/`--to-step`), which skips the adjacency check. If you
try to advance past a step you never recorded, the gate is FATAL (exit 3/4):
stop and reconcile, do not plough on. **On failure, do not checkpoint** — fix
and re-run the still-unrecorded step. No step claims the workspace lock; every checkpoint is lockless, appending to
the per-agent step-log directly.

## Commit guard (run before every commit in this method)

Before every `git commit` in this method, run:

```console
git diff --cached --name-only
```

If the staged set contains anything beyond the file(s) you just
`git add`'d, **abort the commit**. Run `git status --short`,
investigate the unexpected modification, and restore the intended
state before retrying.

This guards against any silent workspace modification — another
process, an IDE re-save of a stale buffer, a sub-agent's stray Edit,
or a pre-commit hook (`lint-staged`) re-staging files it auto-formatted
— becoming part of a Vera commit. A bad commit here cascades: a
follow-up reset destroys downstream work, and the gate has to restart.

## Two files, two comments per cycle

A Vera **cycle** is one invocation of the gate — once during initial work
(`Mode: work`), and once more per PR rework (`Mode: redo-pr`). Each cycle
produces two files on the branch and two comments on the ticket/PR:

- **`VERA-NNN-ORIGINAL.md`** — verbatim raw output from the first pass of
  agents. Created once per cycle, immediately after pass 1 completes. Posted
  to the ticket as a comment titled `VERA-NNN Original Report (cycle K)`.

- **`VERA-NNN.md`** — the running synthesis. Grows through the cycle as
  Bob triages findings, the agent addresses or defers, and re-runs of the
  toolkit add new findings inline. Posted at close-out as
  `VERA-NNN Final Synthesis (cycle K)`.

Both files live at the branch root and are deleted at close-out (the
comments are the durable record). Their presence signals the gate is in
progress; their absence signals Vera is satisfied (or was never invoked).

## Cycle counter

`K` is determined at the start of the gate by counting prior
`VERA-NNN Original Report` comments on the ticket:

```console
K=$(gh issue view <NNN> --repo wainwmr/spem-player --json comments \
    --jq '[.comments[] | select(.body | test("^# VERA-<NNN> Original Report"))] | length')
K=$((K + 1))
```

First gate invocation: `K=1`. After a redo-pr rework that re-runs the gate:
`K=2`. And so on.

## File formats

### `VERA-NNN-ORIGINAL.md`

```markdown
# VERA-NNN Original Report (cycle K)

Mode: work (Vera ran during initial development, before PR open)
Cycle: K
Generated: YYYY-MM-DD HH:MM

See also: [Final Synthesis (cycle K)](LINK_TO_BE_ADDED_AT_CLOSE_OUT)
(Earlier cycles: [Synthesis (cycle K-1)](...), ...)

## Raw agent reports (pass 1)

### code-reviewer

> [verbatim agent prose, block-quoted in full]

### pr-test-analyzer

> [verbatim agent prose]

### silent-failure-hunter

> [verbatim agent prose]

### type-design-analyzer

> [verbatim agent prose]

### comment-analyzer

> [verbatim agent prose]

### spem-performance

> [verbatim agent prose]

### spem-domain

> [verbatim agent prose]
```

`Mode:` parenthetical wording:

- `work (Vera ran during initial development, before PR open)`
- `redo-pr (Vera re-ran after PR rework, before re-publish)`

If `K > 1`, list cross-links to all earlier cycles' Final Syntheses in the
"Earlier cycles" line. The Final Synthesis link is left as
`LINK_TO_BE_ADDED_AT_CLOSE_OUT` until step 7 fills it in.

### `VERA-NNN.md`

```markdown
# VERA-NNN Final Synthesis (cycle K)

Mode: work (Vera ran during initial development, before PR open)
Cycle: K
Generated: YYYY-MM-DD HH:MM
Last run:  YYYY-MM-DD HH:MM
Gated at base: <origin/main sha the reviewed diff sat on>

See also: [Original Report (cycle K)](LINK_TO_BE_FILLED_AFTER_ORIGINAL_POSTED)
(Earlier cycles: [Synthesis (cycle K-1)](...), ...)

## Summary

[One short paragraph — at most a few sentences. Be candid about what you
didn't expect, or what you otherwise find noteworthy. Mention how many
passes the cycle took, and whether a final re-run was skipped (and why).]

## Findings

### NNN-01 — [severity] Short title

> **agent-name, file:line:**
> [Vera's finding, verbatim or close-paraphrased, quoted]

**Bob's triage:** [verdict in one sentence — real defect / defensive nit /
pre-existing / false positive / post-merge doc-staleness / **existence objection on an
approved feature**, plus fix here / not fix here (bucket: RR-TD / ticket / YeahWeKnow /
False positive)]

**Existence objections on an approved feature are out of gate scope.** Approval settled
the *existence* question, so a design finding on an approved feature's diff is scoped to
the **implementation**. A reviewer arguing the capability should not exist at all is not
raising a Q1-Q10 candidate and must not be routed through `isitabug`, which would push it
down the tech-debt branch. Post it as a **ticket comment to Andrew** and carry on. See the note on Workbench item #1295 (D9; the spec is deleted).

**Resolution:** [final state — addressed (commit hash) / bucket outcome with
pointer (RR item, ticket #NNN, WB post-merge doc item, or FP note)]
```

Severity values: critical, important, suggestion. Only critical and
important findings require resolution or deferral; suggestions are noted
but do not delay the gate.

Cross-link discipline:

- The "Earlier cycles" line lists Synthesis comments from cycles 1..K-1
  (none on the first cycle).

- The Original Report's "See also: Final Synthesis" link is filled in at
  close-out by PATCHing the comment through `gh api`, not by editing the issue.

## Steps

### 1. Detect session state

```console
git status --short -- VERA-NNN.md VERA-NNN-ORIGINAL.md
```

Inspect worktree existence and Git status for both files, including
untracked files. If either exists, read and reconcile its contents
with posted comments and commits before deciding whether to resume
at step 4/6 or start a cycle. If both are absent, determine cycle
counter `K` and proceed to step 2. `git ls-files` alone is
insufficient.

Checkpoint step 1 (re-init):

```console
python ~/.local/bin/lock.py update <AGENT> --method sub-vera-gate --step "1 Detect session state"
```

If skipping to step 4 or 6, record the jump with the re-init form:

```console
python ~/.local/bin/lock.py update <AGENT> --method sub-vera-gate --step "4 Evaluate findings"
```

or

```console
python ~/.local/bin/lock.py update <AGENT> --method sub-vera-gate --step "6 Re-run the toolkit"
```

### 2. Run the toolkit (pass 1)

Launch all seven reviewers in parallel against the branch diff, **spawned with
`run_in_background`** so a single runaway reviewer cannot hang the gate. The gate
reviews the **local branch tip** — the code about to be published — so each
reviewer reads it via a **ref-based local diff**: `git diff origin/main...<branch>`
and `git show <branch>:<file>`. **Do not use `gh pr diff`**: in redo-pr mode the
fixes are not pushed until publish-merge (after the gate), so `gh pr diff` reflects
the stale PR head and the gate would review the wrong code. The ref-based form is
correct whether the workspace is at its detached rest point or the branch.

**A ref-based read cannot see our local tooling, so tell the reviewers what to do about
it.** `scripts/`, `tests-local/`, `probes/`, `wiki/` and `AGENTS-LOCAL.md` are
git-excluded (`.gitignore` / `.git/info/exclude`) and therefore **untracked**, so
`git show <branch>:<path>` finds nothing there, however plainly the file exists on disk.
Two instructions, and put both in the invocation prompt:

- **Read those paths from the working tree**, not from the ref. They are present in every
  worktree; only the ref cannot reach them.
- **An absence is not a negative.** A file you cannot find is a file you *cannot see*, and
  that is what you report. Never report it as not existing. This is the rule that matters,
  and it holds for tracked paths too: a reviewer on Ticket #762 reported that
  `scripts/sweep_publish.py` "does not exist anywhere in the repo" when it is 24KB and has
  been there for weeks (TELE, 2026-07-14). A confident wrong finding of that shape invites
  the next agent to go and create a second copy of a file we already have.

- **Our rules are in that invisible half, so name them to the reviewers.** The blast radius
  is not only missing code. On Ticket #785 the next day, a reviewer told the working agent
  that Mark's #630 build/tooling steer "is not codified", was "a rule with no author", and
  that reviewers should stop citing it. It is codified, in Q7 of
  `tests-local/what-is-a-bug.md`, and that file is untracked like the rest. An instrument
  that cannot see our governance had concluded the governance did not exist and was telling
  an agent to stop applying it. So state the authorities in the invocation prompt, with
  their paths, and say they are read from the **working tree**:

  - `doc/CONTRIBUTING.md` § Principles -- the **ratified criteria**. Tracked, so a
    ref-read already reaches it. This is the permanent one.
  - `tests-local/what-is-a-bug.md` -- the classification gloss (Q1-Q10, the six terminal
    buckets). Untracked. **TEMPORARY: cut this line when Ticket #855 merges.** It is named
    here only because Mark's #630 build/tooling steer is currently *misfiled* into it, and
    a reviewer that cannot see it keeps concluding the steer does not exist. #855 moves the
    steer back into CONTRIBUTING, where a ratified criterion belongs and where reviewers
    already read it. When it lands, this naming is dead weight and goes.

  `AGENTS-LOCAL.md` is deliberately **not** given to them, and neither is anything else.
  It is our operating manual, and a reviewer judging what a finding *is* has no use for how
  we hold locks or move board columns; handing it over invites reasoning about our workflow,
  which is scope a reviewer should not have.

  **The test, when someone next says the reviewers need file X.** Do not ask "is X useful":
  everything is useful, and that question *is* the wedge (Andrew, 2026-07-14). Ask **"is the
  rule misfiled?"** If it is a ratified criterion, its home is CONTRIBUTING and they already
  read it, so fix the filing rather than widen the access. If it is genuinely ours (locking,
  methods, the board, dispatch), they do not need it, because none of it changes what a
  finding IS. Useful is unbounded; well-formed is bounded.

  A reviewer that cannot find one of these has not discovered that we lack a rule. It has
  discovered the limit of its own read. **That honesty rule is permanent and survives #855**,
  because it is about truthfulness rather than access, and it holds for tracked files too.

(This is framing, so it belongs here at the call site. Do **not** edit the vendored
persona definitions: `tests-local/reviewers/README.md` § The adoption rule.)

Reviewers must also **write no files to disk — return prose only**, and never create worktrees, run installs, or delete `node_modules`; ref-based reads only for tracked source. Under pnpm, `node_modules` contains junctions and links into the shared global store, and a recursive delete can follow them out of the worktree (pnpm #10707); the gate has no need to touch dependency trees at all.

**Computed-CSS findings need a real-browser proof.** Cue the reviewers (pr-test-analyzer especially): when a finding or fix turns on a *computed* CSS property or the cascade (cursor, `display`/`opacity` visibility, specificity, `!important`, inheritance), a jsdom `style.*`-string assertion does **not** prove it. jsdom stores the inline string and does not compute the cascade, so it is falsely green (#709). The proof of record is a real-browser read; see step 4's *test of record*.

Collect each reviewer as it returns, and apply the **15-minute batch cap**
(`AGENTS-LOCAL.md` § Cap parallel subagent batches): `TaskStop` any reviewer still
running at ~15 min and re-run that one once; if it stalls again, proceed and record
the missing reviewer in the synthesis. Do **not** foreground-block on the bare
batch — a single stalled reviewer would otherwise freeze the gate for hours (one
stalled ~2h18m on a trivial diff, Item #359).

```console
python ~/.local/bin/lock.py update <AGENT> --method sub-vera-gate --from-step "1 Detect session state" --to-step "2 Run the toolkit"
```

#### Post the Original Report (within step 2)

Compile all seven reviewers' verbatim prose into `VERA-NNN-ORIGINAL.md` using
the format above. Post it as a ticket comment, then commit the file:

```console
python "$USERPROFILE/.local/bin/gh_safe_post.py" issue-comment \
    --repo wainwmr/spem-player <NNN> VERA-NNN-ORIGINAL.md
git checkout <branch>
git add VERA-NNN-ORIGINAL.md
git commit -m "chore: add Vera original report for #NNN (cycle K)"
```

Pulse the step label (same-number re-entry — this is still step 2, so no
transition check fires):

```console
python ~/.local/bin/lock.py update <AGENT> --method sub-vera-gate --step "2 Original Report"
```

Note the comment URL — the synthesis will link back to it at close-out.

### 3. Generate VERA-NNN.md synthesis stub

Collect every critical and important finding from all seven reviewers into the
synthesis format above. Number them NNN-01, NNN-02, and so on. Record
suggestions too, marked as such. Leave the Summary paragraph as a
placeholder; it is finalised at close-out when you know how the cycle
actually went. Fill **`Gated at base`** with `git rev-parse origin/main` (the
base commit `git diff origin/main...<branch>` was reviewed against): it is the
datum a later unpark uses to detect that `main` has since moved through the
branch's footprint, so a clean rebase and green suite cannot hide semantic rot
(Item #1342). One line, recorded now so the expiry check has its datum whenever
that design lands.

```console
git checkout <branch>
git add VERA-NNN.md
git commit -m "chore: add Vera synthesis stub for #NNN (cycle K)"
```

Checkpoint step 3 complete:

```console
python ~/.local/bin/lock.py update <AGENT> --method sub-vera-gate --from-step "2 Original Report" --to-step "3 Generate VERA-NNN.md"
```

The `git checkout <branch>` re-enters the feature branch (the calling method
leaves the workspace detached at `origin/main`). The gate then works on the
branch through to close-out; only step 8 returns the worktree to detached
`origin/main` before handing back to publish. Each `git checkout <branch>` is
idempotent when already on the branch, so it also re-enters cleanly on a
resumed session.

Report a summary to the user: total findings by severity.

### 4. Evaluate findings

For each finding with status `open`, one at a time, labelled NNN-NN:

1. Present the finding to the user verbatim (title, severity, file, the
   quoted agent text) so the user sees what Vera actually said.

2. Consult Bob to evaluate the finding. Bob plays a sceptic, not a
   rubber-stamp. He does not accept Vera's classification at face value.
   For each finding Bob considers, explicitly:

   - **Real defect, or defensive nit?** A real defect is a **bug or tooling
     bug** per the project's definition: a detectably wrong result, broken now
     and realistically reachable (user-facing → bug; developer-/CI-facing →
     tooling bug). A defensive nit is a class-of-bug worry with no current
     manifestation.
     File defensive nits as a Workbench item or refactor report entry;
     do not fix them here.

   - **Caused by this diff, or merely exposed by it?** If the finding
     describes a pre-existing failure mode this diff did not introduce,
     it is out of scope for this PR. It belongs in the refactor report
     for the affected file and, if actionable, a separate ticket.

   - **Proportionate fix?** Vera sometimes proposes refactors larger than
     the defect warrants. Bob considers the minimal change that makes the
     finding go away without expanding scope.

   - **Reversal under pressure?** If the user pushes back on Bob's
     evaluation, Bob restates the criteria he is applying and surfaces
     any new information from the user. He does NOT flip his position on
     the next turn with a bare "on reflection..." That pattern is a known
     agent failure mode; name it explicitly when it would otherwise
     happen.

   Bob's verdict per finding:

   - **Real defect, fix here** — a bug or tooling bug worth fixing in this
     PR.

   - **Real defect, not fix here** — real, but out of scope or too large
     for this PR; route to its terminal bucket via `isitabug`.

   - **Defensive nit** — class-of-bug worry with no current manifestation;
     route via `isitabug`.

   - **Pre-existing** — failure mode this diff exposed but did not introduce;
     route via `isitabug`.

   - **False positive** — not a problem on closer inspection. The old
     `reject` verdict is narrowed to this case only, and it still routes via
     `isitabug` to an RR note so the finding is not re-flagged.

   - **Post-merge doc-staleness** — this diff makes repo docs or archidocs
     stale; do not fix the doc here, queue the publish step-5 post-merge doc
     item.

3. Route every finding to a terminal bucket and outcome.

   **Bucket-complete rule:** no finding leaves step 4 without both a
   `Bob's triage` verdict and a `Resolution` outcome line pointing to the
   bucket.

   - **Fix here** — for repo-tracked findings, call `isitabug` first so the
     RR/ticket state is consistent; for local-only findings, call `fixnow`.
     Then proceed to step 5 (RGR). Record the outcome line as the finding's
     Resolution.

   - **Not fix here** — call `isitabug`. Record the outcome line as the
     finding's Resolution. The outcome determines the terminal bucket:

     - `modify-rr`, `nothing-matched`, `update-doc` → RR-TD recorded in
       the refactor report.

     - `new-ticket` → Bug / Tooling bug / Ticketable-TD filed as a board
       ticket.

     - `yeahweknow` → recorded in the RR `## Known / Yeah-We-Know`
       section.

     - `false-positive` → RR note so it is not re-flagged.

   - **Post-merge doc-staleness** — find or create the publish step-5
     Workbench item "Post-merge: update docs for #NNN" and record the
     intended update. The Resolution line names the Workbench item. Do not
     edit the wiki here; archidocs update post-merge.

   **Ride-along folds are recorded in the ticket, at decision time.** When a fix-here finding, or any deliberate ride-along, fixes a finding that already lives in a refactor report, name the folded item in the ticket (a body edit or a comment) before moving on. Publish flips the report entry to Resolved only at merge, so until then the ticket is the only machine-readable record of the fold; without it the under-filed sweep files the finding again (the #887 duplicate).

     **Coverage gap this diff introduced (fix here, always RGR).** If
     Bob said **fix here** and the finding is a missing or removed test
     for behaviour this diff changed or added, proceed to step 5 (RGR) and
     write the test in-gate, whatever `isitabug` returned, overriding the
     skip rule below. A missing test classifies as `modify-rr` (no
     user-facing impact), but a diff must not ship reducing coverage of the
     code it touches, so deferring it to the refactor report is the wrong
     outcome. (For a pure coverage gap, the 5a test pins the now-correct
     behaviour and passes on first run; the value is the regression it
     catches later. A pre-existing gap the diff merely exposed still takes
     `modify-rr` and skips RGR.)

     **Test of record (computed CSS).** When the fix-here finding turns on a *computed* CSS property or the cascade (cursor, `display`/`opacity` visibility, specificity, `!important`, inheritance), the 5a/5b proof is a real-browser computed-style assertion: Playwright `getComputedStyle`, `elementFromPoint` (the element under the pointer), or `toHaveCSS`. A jsdom `style.*`-string assertion is **not** sufficient and must not be accepted as green; it reads the inline write, not the rendered result, and was falsely green for this class (#709). A jsdom *wiring* test (an inline-`style`/`classList` toggle) is a fine complement but does not stand in for the cascade proof.

     If the outcome is `nothing-matched`, `comment-existing`,
     `modify-rr`, `update-doc`, `file-meta`, or `defer` — skip step 5
     (RGR).

     If Bob said **fix here** and the outcome is `new-ticket` or
     `apply-now` — file or fix as appropriate, then proceed to step 5
     (RGR).

     If Bob said **not fix here** and the outcome is `new-ticket` or
     `apply-now` — file or fix as appropriate and skip RGR.

4. Update the finding's **Bob's triage** and **Resolution** lines in
   `VERA-NNN.md`, and commit the update so the state survives compaction:

   ```console
   git checkout <branch>
   git add VERA-NNN.md
   git commit -m "chore: update Vera synthesis for #NNN (cycle K)"
   ```

5. **Close-out check.** Before recording the step 4 checkpoint, scan every
   open finding in `VERA-NNN.md`. Each must carry a `Bob's triage` verdict
   and a `Resolution` outcome line that names its bucket. If any finding is
   missing either, route it now; do not advance past step 4 with a drifting
   finding.

Checkpoint step 4 complete:

```console
python ~/.local/bin/lock.py update <AGENT> --method sub-vera-gate --from-step "3 Generate VERA-NNN.md" --to-step "4 Evaluate findings"
```

### 5. Address the finding (RGR)

For each finding being addressed:

### 5a. Red

```console
git checkout <branch>
```

Write a failing test that catches the defect.

```console
python ~/.local/bin/lock.py update <AGENT> --method sub-vera-gate --from-step "4 Evaluate findings" --to-step "5a Red"
```

### 5b. Green

Write the minimal fix and run the full test suite for regressions.

**An e2e negative control proves nothing until you rebuild.** Playwright's
`webServer` runs `npm run preview`, and `vite preview` serves the previously-built
`dist/` without building it, so a mutation you make to app source is simply absent
from the browser under test and the run reports on the OLD bundle. Any negative
control that mutates `packages/pwa/src/**` or `packages/pwa/index.ts` must run
`pnpm --filter @spem/pwa build` first, and again after reverting the mutation. A
spec-only change needs no rebuild (Playwright compiles spec files itself). This bit
the #794 gate on 2026-07-12: a mutation appeared to leave the suite green, which
read as a proven defect and was in fact a stale bundle. See
`wiki/refactor-playwright.config.ts.md` Tech Debt 7.

```console
python ~/.local/bin/lock.py update <AGENT> --method sub-vera-gate --from-step "5a Red" --to-step "5b Green"
```

### 5c. Commit fix

Commit the fix:

```console
git add <changed-files>
git commit -m "fix: <short description> (Vera NNN-NN)"
```

Checkpoint:

```console
python ~/.local/bin/lock.py update <AGENT> --method sub-vera-gate --from-step "5b Green" --to-step "5c Commit fix"
```

### 5d. Update synthesis

Set the finding's Resolution to `addressed (commit <hash>)` in
`VERA-NNN.md`.

```console
git checkout <branch>
git add VERA-NNN.md
git commit -m "chore: update Vera synthesis for #NNN (cycle K)"
```

Checkpoint:

```console
python ~/.local/bin/lock.py update <AGENT> --method sub-vera-gate --from-step "5c Commit fix" --to-step "5d Update synthesis"
```

If a finding needs a non-trivial refactor or reveals scope beyond the
ticket, create a Workbench item and defer rather than expanding scope
here.

**More fix-here findings?** Batching several findings through one 5a-5d
pass is fine — and is how recent gates actually ran — provided each
finding still gets its own failing test and its own `fix: ... (Vera
NNN-NN)` commit. To run a second full RGR pass instead, re-enter with the
re-init form (`--step "5a Red"`, no `--from-step`), the same shape step
6's loop back to step 4 uses.

### 6. Re-run the toolkit (pass 2, 3, ...)

Once every open finding is addressed or deferred, re-run all seven reviewers
on the current branch tip.

- Clean (no new critical or important findings): proceed to step 7.
- New findings: add them to `VERA-NNN.md` (numbered on from the last),
  using the same format. **Do NOT modify `VERA-NNN-ORIGINAL.md`** — that
  file is locked to pass 1's raw output. Commit the synthesis update
  and loop back to step 4:

  ```console
  git checkout <branch>
  git add VERA-NNN.md
  git commit -m "chore: update Vera synthesis for #NNN (cycle K)"
  ```

  Re-enter step 4 with the re-init form (`--step "4 Evaluate findings"`,
  no `--from-step`/`--to-step`).

If you decide to **skip a final re-run** (e.g. the changes since the last
clean pass are documentation-only), record that decision in the synthesis
Summary at close-out so the absence of a final pass is on the record.

A finding that reappears unchanged after a fix attempt is a sign the fix
was insufficient — treat it as still open.

Checkpoint step 6 complete:

```console
python ~/.local/bin/lock.py update <AGENT> --method sub-vera-gate --from-step "5d Update synthesis" --to-step "6 Re-run the toolkit"
```

### 7. Close out

1. **Finalise the synthesis Summary.** One short paragraph in
   `VERA-NNN.md`. Be candid about what you didn't expect, or what you
   otherwise find noteworthy. Mention how many passes the cycle took,
   and whether a final re-run was skipped (and why).

2. **Post the Final Synthesis comment.** Append a blank line and
   `- Claude` (or whichever agent), then post:

   ```console
   python "$USERPROFILE/.local/bin/gh_safe_post.py" issue-comment \
       --repo wainwmr/spem-player <NNN> VERA-NNN.md
   ```

   Note the comment URL.

3. **Edit the Original Report comment** to fill in the forward link to
   the just-posted Final Synthesis. Fetch the Original Report comment ID
   and current body. Write a JSON request file whose `body` replaces
   only `LINK_TO_BE_ADDED_AT_CLOSE_OUT` with the Synthesis URL. PATCH
   `repos/wainwmr/spem-player/issues/comments/<comment-id>` with
   `gh api --method PATCH --input <json-file>`. Read the comment back
   by ID and verify the link and unchanged remainder. Never use
   `gh issue edit` for a comment.

4. **Delete both files and commit.** This is the only "Vera gate passed"
   commit:

   ```console
   git checkout <branch>
   git rm -f VERA-NNN.md VERA-NNN-ORIGINAL.md
   git commit -m "chore: Vera gate passed for #NNN (cycle K)"
   ```

   `-f` is required: step 1 of this close-out edits the Summary in the
   working tree without committing it (the posted comment is the durable
   record), so a plain `git rm` always refuses on the modified file.

   **Reconcile concern labels (Item #1052).** The ticket carries the union of the concerns of all findings synthesised in this cycle. For each finding in `VERA-NNN.md`, read its `Bob's triage` and `Resolution` to determine its bucket and concerns:

   - A finding routed to a **tech-debt** outcome contributes {`perf`, `simp`, `maint`} matching its qualifier.
   - A finding routed to a **bug** or **tooling-bug** outcome contributes {`data`, `security`, `crash`} matching any harm-floor hit.
   - False positives, pre-existing findings with no new ticket, and post-merge doc items contribute nothing.

   Take the union, then use `op.py issue-label` to add the corresponding `~` labels to the ticket. Preserve existing concern labels that are not contradicted; the union rule says a ticket accumulates concerns from every component. If the cycle produced no findings with identifiable concerns, leave the labels unchanged.

   ```console
   python scripts/op.py issue-label <NNN> --repo wainwmr/spem-player --add "~<concern>" ...
   ```

   Checkpoint step 7 complete — the label reconcile above is part of the
   step, so do not record this until it is done:

   ```console
   python ~/.local/bin/lock.py update <AGENT> --method sub-vera-gate --from-step "6 Re-run the toolkit" --to-step "7 Close out"
   ```

### 8. Squash the gate's scaffolding

The cycle's `chore: add Vera ...` commits, the per-finding synthesis-update
commits, and the `chore: Vera gate passed` commit exist only to carry the
transient `VERA-NNN*.md` files across compaction. The files are gone by now, so
those commits are pure noise that would otherwise reach Mark's PR. Collapse the
branch so it carries only its real work.

First, sweep for stray untracked files. A reviewer can leave debris in the
worktree (a dumped source copy, a scratch file): it never enters a commit, but
the post-squash CI fails on it late (`knip`/`check`). The gate removed its own
`VERA-NNN*.md` files at step 7, so any untracked file here is stray.

```console
git status --porcelain --untracked-files=all
```

Remove the stray files before squashing. If a listed file looks like real work
rather than reviewer debris, stop and investigate rather than deleting it.

```console
git checkout <branch>
git reset --soft "$(git merge-base origin/main HEAD)"
git commit -m "<clean conventional-commit message for the ticket>"
```

Stay on the branch for the CI run below; the detach to origin/main comes after
it (running CI detached would test the wrong tree).

Reset to the **merge-base**, not `origin/main`: the branch has not been rebased
here, so resetting to `origin/main` would fold in reversals of every upstream
commit merged since the branch diverged. The merge-base captures only the
branch's own net work. The `VERA-NNN*.md` files net to nothing across the cycle,
so they vanish from history; the `fix: ... (Vera NNN-NN)` changes fold into the
feature commit. Default to one commit (describe the change as the original
feature commit did); keep a pre-existing commit separate only if it is genuinely
a distinct coherent change.

The **commit guard** above does not apply to this commit: `reset --soft`
deliberately stages the branch's whole diff, so `git diff --cached --name-only`
lists every changed file by design.

This is deterministic cleanup of the gate's own commits, so it needs no user
approval. It is also best-effort: if you skip it, the branch still publishes;
the only cost is noisier PR history.

After the squash, run `pnpm run ci` on the squashed tip and fix any failure
before returning (amending the squashed commit is fine — it is unpushed). The
gate's RGR cycles run vitest only, so `work`'s CI green predates every gate
fix; lint, types, and knip can all be invalidated by gate-cycle edits. Once CI
is green, `git checkout --detach origin/main` to restore the rest point.

The gate has passed: flip the owed Vera trust label to `vera done`:

```console
python scripts/op.py issue-label <NNN> --repo wainwmr/spem-player --add "vera done" --remove "vera..."
```

This replaces the old permanent-`Vera`-label handling.

Checkpoint step 8 complete — the CI run, the detach, and the label flip
above are all part of the step, so do not record this until the flip has
landed:

```console
python ~/.local/bin/lock.py update <AGENT> --method sub-vera-gate --from-step "7 Close out" --to-step "8 Squash scaffolding"
```

Return to `method-publish.md`.
