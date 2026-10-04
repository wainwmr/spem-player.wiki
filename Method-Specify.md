```text
specify <issue-number-or-title>
specify all
```

## End-of-step checkpoints (T18)

`specify` is a T18 method but holds **no workspace lock**. It reads through
Perseus and edits the ticket, its board fields, and its labels (all
item-scoped), never the shared local tree, so every numbered step ends with
a lockless checkpoint:

```console
python ~/.local/bin/lock.py update <AGENT> --method specify --from-step "<n-1 Title>" --to-step "<n Title>"
```

The first checkpoint uses the re-init form (`--step "1 Verify ticket"`, no
`--from-step`). Any genuinely shared-state work is delegated to a sub-method
(`ensure-board-fields`, `sub-update-architecture`); each manages its own
locking need (a board field write goes through the runner and needs no
workspace lock; an ARCH edit claims it).

## Meta-instruction

Follow these instructions step by step. Do not proceed to the next step until the current step is fully completed.

At the end of each **phase**, append a structured summary to the handover document under `## Specify Session`. Phases are:

1. Investigation complete (after Step 4)
2. Evaluation complete (after Step 5)
3. Bob consultation complete (after Step 7)
4. Specification posted (after Step 8)
5. Session wrap-up (after Step 13)

If context compaction occurs, re-derive the current step from your T18 step-log (the per-step checkpoints below) and the ticket/board state, not from the handover -- the handover is compaction memory, not load-bearing state.

### Handover document structure for specify sessions

Get the current date from the system: `date +%F` (bash, the project default
shell). Do not use cached or assumed times.

```markdown
## Specify Session — YYYY-MM-DD

### Ticket
- #NNN: <title>

### Investigation
- Refactor reports consulted: <list>
- Key findings: <brief>

### Evaluation
- Ticket claims accurate: yes / no
- Stale references: <list>
- Contradictions: <list>

### Bob consultation
- Topics: <list>
- Decisions: <list>

### Specification
- Template used: <XS-S / M-L / Architectural>
- Posted to: <body / comment>

### Lesson
- <what was learned>

### Tidy
- Temp files deleted: yes / no
- Working tree clean: yes / no
```

## Steps

Assess and specify a ticket.

### 1. Verify the ticket exists

Read the ticket and the board through Perseus. Raw `gh` reads are flaky and have hit 401s, so all reads go through the gateway:

```console
python scripts/op.py --agent <AGENT> perseus issue <number>
python scripts/op.py --agent <AGENT> perseus board-items
```

`perseus issue` returns the normalised issue as a JSON object (`number`, `title`, `body`, `state`, `labels`, `author`, `url`, and `comments` -- each comment `{author, body, createdAt, url}`). Use it wherever a later step needs the issue body, title, labels, or comments; it replaces `gh issue view`.

**Read the `comments`, not just the `body`.** A maintainer or the user answers open questions, supersedes claims, and changes scope in comments -- Mark's decisions land there, not in the body. Scan the `comments` array now, and never carry a body question forward as unresolved, or re-ask it, without first checking whether a comment already answers it. Reading the body alone and re-pinging Mark on a question he had already answered was the #703 misfire.

Perseus paginates internally and returns the complete board, so there is no
partial-page check to make. Do not trust `refactor-*.md` for issue numbers. These files may contain stale,
invented, or locally-assigned references that collide with real issue numbers.
If the number does not resolve to an existing ticket, stop and report the
discrepancy to the user.

**Open PR checks.** Read the repo's open PRs once through Perseus, then run both checks below against the returned array:

```console
python scripts/op.py --agent <AGENT> perseus prs --repo wainwmr/spem-player --state open
```

This returns a JSON array of the open PRs (`number`, `title`, `body`, `headRefName`, `baseRefName`, `author`, `labels`, `headSha`, `url`). A PR's touched paths are fetched per PR via `perseus pr-files` (below), keyed on `headSha` for exact freshness (#628).

**Overlap check:** for each open PR in the array, fetch its touched paths and test for intersection with this ticket's files:

```console
python scripts/op.py --agent <AGENT> perseus pr-files <pr-number> --repo wainwmr/spem-player --head-sha <pr.headSha>
```

Pass `--head-sha` (from the PR's `headSha`) so the path list is exact; do not pass `--refresh`. If any open PR's paths intersect the ticket's files, an in-flight fix for the same area likely exists: flag it to Bob in Step 7 (PR number, title, and the overlapping paths). The Review queue is WIP-capped (~2-3 PRs), so this is a couple of cheap calls.

**Same-ticket PR check:** in the same Perseus array, look for an open PR specifically against the ticket being specified: a `headRefName` matching `^[^/]+/<NNN>-`, or a `body` matching `(?i)\b(?:fixes|closes|resolves)\s+#<NNN>(?!\d)` (case-insensitive). The issue number must end there; `#12` does not match `#123`.

If a same-ticket PR is found, **stop and report** to the user before
proceeding. A same-ticket PR is a stronger "stop the line" signal than
file overlap, because re-specifying mid-PR can invalidate the PR's
premise. The user confirms whether the re-spec is intended (typically:
responding to Mark's feedback, or revising scope after discovery) before
the agent continues to Step 2.

**Epic-parent check.** An epic parent (a ticket with native sub-issues) is an
umbrella that scopes its children; it is not specified as a unit. Query its
sub-issue count (the native summary, not a label). This one read stays raw `gh api graphql`, not Perseus, because Perseus is flat and does not expose sub-issue summaries:

```console
gh api graphql -f query='query { repository(owner:"wainwmr", name:"spem-player") { issue(number:<NNN>) { subIssuesSummary { total } } } }' --jq '.data.repository.issue.subIssuesSummary.total'
```

If the total is greater than 0, this is an epic parent: do **not** write a
specification for it — its children are specified individually. For a direct
`specify <NNN>`, stop and report. For `specify all`, skip the epic parent and
continue to the next ticket.

```console
python ~/.local/bin/lock.py update <AGENT> --method specify --step "1 Verify ticket"
```

### 2. Determine spec vs re-spec

**The spine label is decisive.** Whether this is a fresh specification or a re-specification is read from the wait-state spine, not from how rich the body looks. Only `specify` paints `.WS1` (step 13), and only a prior `specify` posts a **Re-specification** comment — so those are the durable records that specify has run before.

- **`.WS1` (or a prior `Re-specification` comment) → re-specification.** Read the existing specification; you will later post a delta comment showing only what is new, corrected, or withdrawn.
- **`.WS0`, or no spine label and no posted specification → fresh specification** — *regardless of how rich the creation body is*. A ticket filed with a draft Description, Recommended fix, or Test plan in its body has still never been specified; the fresh-spec path (step 8) verifies and integrates that creation body. Routing it as a re-spec would post a delta against a specification that does not exist (the #656 trap).

**Fallback (legacy only).** If the ticket carries *no* spine label at all (a pre-wait-state ticket), fall back to body content: a body with Description, Recommended fix, Test plan, or Notes at specification depth reads as a re-spec; an empty or title-only body reads as fresh.

> **Form-created issues:** A ticket created via a GitHub issue form carries creation-level detail (Description, Steps to Reproduce, Expected result, Actual result) and a spine label (`.WS0`, often with `needs-triage`). By the spine rule it is a **fresh specification**; the fresh-spec path verifies and integrates that detail. A rich creation body does not make it a re-spec.

```console
python ~/.local/bin/lock.py update <AGENT> --method specify --from-step "1 Verify ticket" --to-step "2 Spec vs re-spec"
```

### 3. Read prior investigation and source code

- For every file the ticket touches, consult [File Mappings](File-Mappings) to find the group's refactor report, then read that report first. The refactor report is the canonical prior investigation. Do not re-discover what is already documented.
- **Fold candidates (RR-fold Pass 1).** From that report, also note its open tech-debt (Refactor) items for the files the ticket will touch — not False Positives or YeahWeKnows. These are candidates to **fold** into this ticket, so adjacent tech debt rides along with the fix (`doc/CONTRIBUTING.md` Principles: tech debt "rides along with adjacent real work"). You decide each at step 7 with Bob via the fold rule there, and record folds at step 8.
- **Open investigations (live, not just documented).** The report lists investigations with Workbench back-links, but those can be stale. Query the **live** open Workbench Spem `investigate` items overlapping this ticket's files (`python scripts/op.py --agent <AGENT> perseus workbench-items`, keep open `subtype == investigate` items matching the touched files or Area). For each: resolve it now if this spec settles it (close it, citing the spec), fold its evidence into the Recommended fix / Test plan, or record why it stays open. Confirm the disposition at step 12 (Close the Loop).
- After reading refactor reports, check `wiki/Architecture.md` for architecture pages relevant to the ticket's Area. If an architecture page exists for the Area, read it before proceeding with source code analysis. Architecture pages contain cross-cutting knowledge that refactor reports do not cover.
- **Reuse-survey gate.** Before inventing a new mechanism, pattern, or infrastructure in the Recommended fix, survey the repository for an existing reusable solution framework. For CI, notification, scheduling, or automation tickets, read `packages/monitor/` and `.github/workflows/` (for example, `monitor-resources.mjs` already provides `sendTelegram`, `openIssue`, and `dispatchAlert`). For tooling or workflow tickets, read `scripts/` and `~/.local/bin/`. Prefer reuse; if no existing pattern fits, record the survey and the reason reuse was not viable in the handover document. Do not propose a new mechanism without first checking what already exists.
- Then read the ticket, any existing comments, and the relevant source files. Do not skim; read enough to understand the context:
  - For **application areas** (UI, Score, Canvas, Controls, Lily, Config): understand data structures, control flow, and rendering behaviour.
  - For **Tooling or Test areas**: understand the build pipeline, CI setup, existing tool configuration, and any relevant external tool documentation. Deep application logic is usually not required.
  - **Working tree freshness (temporary).** The resting working tree does not fast-forward. Before relying on content read from it, verify currency with `git diff origin/main -- <file>` or read directly from `origin/main` via `git show origin/main:<file>`.

```console
python ~/.local/bin/lock.py update <AGENT> --method specify --from-step "2 Spec vs re-spec" --to-step "3 Read investigation"
```

### 4. Late duplicate scan

With the technical detail now available, search open board items again. If the root cause, function, and fix are identical to an existing ticket, report the duplicate to the user. Draft the specification and post it as a comment on the original ticket, then recommend closing the current ticket as a duplicate. Stop. If highly related but distinct, note the relationship in Dependencies and proceed.

```console
python ~/.local/bin/lock.py update <AGENT> --method specify --from-step "3 Read investigation" --to-step "4 Duplicate scan"
```

### 5. Evaluate ticket claims and re-classify the finding

Specify now holds richer evidence than ticket creation did: the deep code read (step 3), the refactor report, and the imminent Bob consult (step 7). Use it to do two things: re-classify the finding through the full *What is a Bug* gate, and check the ticket's claims against the source.

**Skip this gate entirely when `Type` is `feature`** (including under `specify all`). Features are approved, not classified: there is no feature bucket, so the gate would push a legitimate new capability down the tech-debt branch and can emit a "recommend close". Three things this does **not** mean. (a) Skip **only** the six-bucket re-classification: the claims-against-source check below, the design-call gate, and the ordering-dependency gate all still run, and they matter *more* for a feature, because a new capability is exactly where the design-call gate fires. (b) **Still set the Vera and UI trust labels.** `.WS1` is inferred from a trust label's presence, so a feature carrying none can never paint `.WS1`; one painted anyway trips the audit on every run. (c) You may **still** recommend close for ordinary reasons (stale, superseded, Mark declined); what you may never do is recommend close *because the gate has no feature bucket*. See the note on Workbench item #1295 (D4; the spec is deleted).

**Re-classify from scratch (the six-bucket gate).** Re-run Q1 real?, then Q2 broken?, then Q3 worth-it? (with the #484 Q5-7 tech-debt qualifier and the Q8-10 harm-floor), then Q4 user-facing?, reaching one of the six buckets. Do **not** treat the creation-time bucket as a baseline to adjust: that judgement may have been made under the old disposition bias (#1010), and re-testing it is the point. The verdict is bidirectional. It can **downgrade** (a ticket now stale, unreal, or over-filed, so recommend close, or re-bucket to rr-only / YeahWeKnow / False Positive) and it can **upgrade** (a real fix the creation step under-valued, so confirm it is a ticketable Bug, Tooling bug, or #484 tech debt). These calls matter; do not scrimp on the evidence.

**Re-classify, then act on the verdict.** The richer evidence can confirm the bucket, upgrade an under-valued finding, or downgrade a stale or over-filed one. Carry the verdict into the work: set Type, Area, and labels to match (steps 6, 13) and write the spec accordingly; where it means the ticket should be closed or materially re-scoped, act on that too, flagging a PCD when the call is a genuine judgement one, and not closing or re-scoping silently. Bob (step 7) cross-checks a borderline verdict.

**Cold-verify Q1/Q2 with the `defect-verifier` (the deciding gate; Item #1289).** The re-run above gathers the evidence; it does not decide. Because `specify` produced the ticket's framing, its own Q1/Q2 verdict is the warm, motivated one the cold gate exists to remove, so delegate the real/broken call exactly as `isitabug` Step 6a does. Skip this gate for `Type: feature` (as the six-bucket gate above is skipped). Assemble a raw-pointer packet: a neutral one-line summary of the CLAIM (a symptom, never a verdict), the `file:line`, the code region, the target's architecture page, the refactor report, and any repro output, and NOTHING of your leaning. Because `specify` runs solo, with no second agent to check its packet, run the mechanical VERDICT-LEAK scan before dispatch: grep the packet for verdict and leaning words (real, broken, false-positive, rr-only, recommend, cost, investment); a hit means rewrite the summary as a plain symptom. Then spawn the cold `defect-verifier` on the packet (the Step 6a spawn: named where registered, the vendored pointer-prompt otherwise), parse-and-reject its JSON, and on a malformed verdict after one retry escalate to Andrew. Pass no `timeout` on the spawn (isitabug Step 6a says why); a timed-out or interrupted spawn counts as a malformed verdict. **DV1 decides Q1/Q2**: if it downgrades the finding (not real, or not broken), re-bucket or recommend-close on the COLD verdict, not the warm one, before `.WS1` is set; `specify` keeps only Q3 worth-it and the claims-check below.

Then check the ticket's claims against the actual source code (the evidence the re-classification rests on):

- **Source references:** Are the claimed file names and line numbers still correct? If the code has shifted, note the current locations.
- **Assumptions:** Does the ticket assume a behaviour that the code no longer exhibits? (e.g., a function was renamed, a constant was moved to config, an API was removed.)
- **Contradictions:** Does the ticket's recommended fix conflict with the refactor report or established conventions?
- **Scope accuracy:** Does the ticket's stated scope match what the code actually touches? Flag any undocumented files that would need to change.
- **Browser behaviour (UI/Controls/Audio only):** If the ticket involves keyboard shortcuts, focus management, or playback state, does the specification describe how this will be verified in a real browser? jsdom cannot test browser chrome shortcuts, focus persistence during rAF loops, or cross-browser differences. Flag if a Playwright case is missing.
- **Title quality:** Does the title describe the problem or the desired outcome?
  Does it mention all files or areas affected? Is it distinctive enough to avoid
  confusion with related tickets? Does it read as a complete sentence rather than
  a fragment?

- **Description quality:** Does the description contain enough context for a
  developer who has not seen the code? Are the claimed line numbers and file
  paths still correct?

- **Coupled state:** If the ticket identifies a duplicated function, check whether
  the function depends on module-level variables, types, or constants that are
  also duplicated. Flag any coupled duplicated state that must move with the
  function.

Record findings, **and the re-classification verdict** (the bucket kept, or the upgrade/downgrade and its reason), in the handover document. If stale references, contradictions, or
poor title quality exist, correct them in the specification. Do not propagate
inaccuracies. For a poor title, update the issue title via `gh issue edit`
before writing the specification.

```console
python ~/.local/bin/lock.py update <AGENT> --method specify --from-step "4 Duplicate scan" --to-step "5 Evaluate claims"
```

### 6. Ensure board fields are populated

Run `method-ensure-board-fields.md` for the ticket. If Type, Area, or Difficulty are missing, infer them from the context gathered in steps 1-5 and set them before proceeding.

**Reconcile concern labels.** Concern labels surface the ticket's classification onto the issue itself (Item #1052). Derive the set from the ticket Type and the assessment in Step 5:

- **tech-debt** → 1-3 of {`perf`, `simp`, `maint`} (the #484 qualifiers that justify the ticket).
- **bug | tooling bug** → 0-3 of {`data`, `security`, `crash`} (the harm-floor hits; most bugs carry none).
- **feature** → none by default; add `data`/`security`/`crash` only if one genuinely applies.

Read the current labels with `python scripts/op.py --agent <AGENT> perseus issue <number>`, then use `op.py issue-label` to add missing `~` labels and remove any mis-set ones. A mis-set label is one the Type does not permit (for example, a tech-debt ticket carrying `~data`, or a bug carrying `~perf`). Do not remove a label just because its concern is not obvious from the title; Step 5's assessment is the source of truth. If the assessment leaves a concern genuinely unclear, leave the ticket as-is and note it for review.

```console
python scripts/op.py issue-label <number> --repo wainwmr/spem-player --add "~<concern>" [--remove "~<concern>" ...]
```

```console
python ~/.local/bin/lock.py update <AGENT> --method specify --from-step "5 Evaluate claims" --to-step "6 Board fields"
```

### 7. Consult Bob

The agent plays both roles. Bob's assessment is internal: the agent evaluates the ticket against Bob's criteria, records the resulting concrete actions in the handover, and presents them to the user as a decision. No user input is sought at this step.

Bob gives recommendations on:

- Whether the root cause is well-supported or speculative.
- Whether the test plan is specific enough to verify the fix.
- Whether the test plan tests **observable outcomes** (behaviour, state, rendering) rather than **implementation details** (internal flags, method calls, file content).
- Whether the test plan is over-broad, duplicates existing tests, or tests behaviour that is already covered elsewhere (overtesting).
- Whether the scope prevents scope creep.
- Whether the recommended fix is the minimal change.
- Whether the Difficulty rating matches the test and implementation effort.
- If an open PR overlap was found in Step 1, whether the tickets should be bundled or sequenced.
- **RR-fold:** for each fold candidate from step 3, whether it folds into this ticket (rides along) or defers — via the fold rule below.

The agent translates Bob's recommendations into concrete actions mapped to subsequent steps:

- Root cause assessment → whether to strengthen or revise the root cause section (feeds Step 8: write specification).
- Test plan specificity → which tests to add, remove, or rephrase (feeds Step 8: write specification).
- Observable outcomes → whether to replace implementation-detail tests with behaviour tests (feeds Step 8: write specification).
- Scope assessment → whether to expand, shrink, or split scope (feeds Step 8: write specification).
- Minimal change → whether the recommended fix should be simplified (feeds Step 8: write specification).
- Bundling/sequencing → whether this ticket should wait for or include another (feeds Step 8: Dependencies section).
- RR-fold decisions → which candidates fold (into the Recommended fix and Test plan) and which defer with a one-line why (feeds Step 8).

**The fold rule (RR-fold, Item #620).** A candidate folds when it is **adjacent** to the change: it lies in the smallest enclosing unit a reviewer would read as one coherent change — the function/method for structured source; the contiguous block or keyed subtree for a flat config/data file; the whole file only when it is small and single-purpose. At specify, judge against the code the Recommended fix will touch; this excludes an unrelated function elsewhere in a big source file. Adjacent → fold; else defer (it stays in the refactor report; if it independently merits its own ticket, that is a separate `isitabug` call). One criterion only — no "cheap" test and no cap: the report already made the size/pattern judgment, and the ambient "report scope creep" principle covers the rest. The #484 categories gate a tech-debt *ticket*, never a fold — gating folds on #484 would re-suppress RR-only tech debt (which clears no #484 category), the very thing the fold exists to move. A folded item is RGR'd like any change at `work` step 10a.5 (specify only plans it); a fold whose test then fails is not an automatic back-out — RR items are defect-candidates, so investigate (the refactor is wrong, or it exposed a genuine defect → `isitabug`).

The agent verifies that every topic Bob advised on has a corresponding concrete action, records the mapping in the handover document under `## Step 7 — Consult Bob`, and then proceeds with Step 8.

The user must never be asked to answer Bob's questions.

```console
python ~/.local/bin/lock.py update <AGENT> --method specify --from-step "6 Board fields" --to-step "7 Consult Bob"
```

### Verification gate before writing specification

Before writing the specification (Step 8), verify:

- [ ] Board fields are populated (Type, Area, Difficulty).
- [ ] Duplicate scan is complete (no unhandled duplicates).
- [ ] Ticket claims are evaluated (no stale references or contradictions).
- [ ] Bob consultation is recorded in the handover document (if conducted).
- [ ] Title was updated via `gh issue edit` if Step 5 flagged it as poor.
- [ ] Design-call gate passed. The Recommended fix does not create or change a mechanism, interface, convention, protocol, or data shape that others follow or depend on without surfacing the choice to Andrew first. If it does, stop and **surface** the design call to Andrew — raise it with the user (one question is cheap; a baked-in mechanism that cut against the aim is not), per `AGENTS-LOCAL.md` § "Design calls are the user's: surface, don't bank or delegate". Do not embed the chosen mechanism in the specification.
- [ ] Ordering-dependency gate passed. Does this fix **unmask a masked defect** (remove a behaviour that currently hides a latent bug) or otherwise depend on another ticket landing first? If so, record the ordering as a native blocked-by, not prose: `op.py block <this> --by <blocker>` (`AGENTS-LOCAL.md` § Concurrent-action rules), so the publish blocked-by gate parks this ticket until the blocker merges. (The #757 case: fixing `isSameAudio` removed the reload that masked the #762 bar-seek bug.)

If any are missing, return to the missing step. Do not write the specification until the analysis is solid.

### 8. Write the specification

Before posting the finished specification, run Andrea's six questions
against it.

Use the template matched to the ticket's type and Difficulty:

#### Template options

- **XS / S bugs and features:** use [Specification Template — XS / S](Specification-Template-XS-S). For small fixes, clean-ups, configuration changes, and single-file refactors.
- **M / L bugs and features:** use [Specification Template — M / L](Specification-Template-M-L). For structural changes, new features, cross-file refactors, or bugs with non-obvious root causes.
- **Architectural decisions (all sizes):** use [Specification Template — Architectural](Specification-Template-Architectural). For repository restructuring, build pipeline changes, technology choices, dependency migrations, and decisions about data ownership or copyright.

#### How to decide

1. If the ticket's primary output is a decision (where should code live, what tool to use, how to structure a pipeline), use the Architectural template regardless of Difficulty.
2. If the ticket's primary output is code changes to fix a bug or implement a feature, use XS/S or M/L based on the Difficulty field.
3. If unsure, default to the more detailed template (M/L or Architectural) rather than the concise one.

If the issue was created via a GitHub issue form, the body may already contain Description, Steps to Reproduce, Expected result, Actual result, or Current context. Do not duplicate these sections. Verify them against the source code, correct any stale references, and integrate them into the specification. Write only the sections the template requires that are not already present.

#### Fold-through (RR-fold Pass 1)

Write each candidate folded at step 7 into the **Recommended fix** and **Test plan** as part of this ticket's scope, and give each deferred candidate a one-line why. Naming the folded items in the ticket is the record that matters: it is what a later bug-hunt's `isitabug` dedups against, so the item is not re-flagged while the fold is in flight. The same duty applies to a fold decided outside specify (the Vera gate's ride-alongs, `work`, `redo-pr`): record it in the ticket at decision time, for the same reason. Do **not** edit the refactor report here — `specify` holds no lock and touches no shared tree, and the report describes `main`; the folded items are flipped to Resolved in the report **post-merge** by `publish` step 5. If the folds materially grow the ticket's scope, re-assess **Difficulty** now (it was set at step 6, before the folds were decided). If there are no adjacent candidates, record `fold: none` and move on.

#### Posting a fresh specification

Edit permission is confirmed: `gh issue edit` succeeds on Mark's repository.
Update the ticket body in place, preserving any original questions or context
from Mark at the top. Do not rely on the issue title alone; the developer who
picks up the ticket needs the context you built. If the specification is so
long that it would bury the original description, post it as a top-level
comment instead and add a summary to the issue body.

**Write the body once, signature included.** Compose the whole body -- the
specification and your `- <Agent>` signature -- into a single file and post
it with one validated call:

```console
python ~/.local/bin/gh_safe_post.py issue-edit <number> --repo wainwmr/spem-player --body-file <path>
```

Do **not** post the body and then
re-post to append the signature: a second body write can clobber the first.
In #726 a `cat >> file <<'EOF' ... - ZIMI ... EOF` append-and-repost reduced
the body to just the signature, and the whole specification was lost.

**Then read the body back (gate).** After posting, read it back with
`op.py --agent <AGENT> perseus issue <number>` and confirm the `body`
carries the full specification -- not empty, not a bare signature. A failed
or clobbered issue-body edit is silent, so this read-back is the only thing
that catches it. Do not proceed to the trust labels and `.WS1` (step 13)
until the body is verified present: a `.WS1` painted over a spec-less body
is the #726 false "ready to work".

**Title handling:** The template's section 1 (Title) is for the GitHub issue title field, not the body. Before posting the specification:

1. Write the specification title as one UTF-8 line and update it with
   `python ~/.local/bin/gh_safe_post.py issue-edit <number> --repo wainwmr/spem-player --title-file <path>`.
2. If the title was changed:
   - In the body, add `### 1. Original title` and quote the original issue title.
   - Keep the remaining sections numbered as in the template (2, 3, ...).
3. If the title is unchanged, omit section 1 entirely and start with section 2.

This avoids redundant title information in both the issue title and the body.

#### Posting a re-specification

Do not overwrite the original body. Post a comment titled
**Re-specification** containing only the delta: new findings, corrected root
cause, revised scope, withdrawn recommendations, and updated test plan. Quote
brief excerpts from the old specification where context is needed. Do not
repost unchanged sections. Post the delta with
`python ~/.local/bin/gh_safe_post.py issue-comment <number> --repo wainwmr/spem-player --body-file <path>`.

```console
python ~/.local/bin/lock.py update <AGENT> --method specify --from-step "7 Consult Bob" --to-step "8 Write spec"
```

### 9. Architecture knowledge capture

Review the specification for cross-cutting architectural knowledge:

- Does the specification reveal system-level mechanisms, data flows, or integration patterns not already documented in an architecture page?
- Would a future agent working on a different ticket in the same area need to know this?

Only invoke `method-sub-update-architecture.md` for knowledge that describes the current system on `main`. Do not document proposed fixes or future changes; those are handled in later methods. Record in the handover document whether architecture docs were updated.

If no, record "No architecture update needed" and proceed.

```console
python ~/.local/bin/lock.py update <AGENT> --method specify --from-step "8 Write spec" --to-step "9 Architecture capture"
```

### 10. Post-mortem and item capture

**Report PCDs.** In your handback, include a *Potentially controversial
decisions* block for the specification calls you made (scope, test-plan choices,
ambiguities resolved by judgement) — see AGENTS-LOCAL § Potentially controversial
decisions.

After the specification is posted and the label is applied, review the session for process gaps before deciding whether any item is needed.

#### Consult Bob

The agent plays both roles.

Bob gives recommendations on:

- Whether anything went wrong during the session: tool failures, script errors, method ambiguities, or unexpected behaviour.
- Whether any errors were one-off glitches or indicate a repeatable process gap.
- Whether the specify method itself has gaps: unclear steps, missing verification gates, or inadequate guidance.
- Whether any finding warrants retooling a script, method, or skill.

The agent translates Bob's recommendations into concrete actions:

- One-off glitches → record in the handover document only; no persistent item.
- Repeatable process gaps or method gaps → create a Workbench item via `python scripts/workbench.py add "<title>" --type Local --source method-specify`.

#### Decision gate

Create a Workbench item **only** if the session reveals a tool, script, or method that needs retooling. An item is a todo, not a historical record. The goal is zero open items.

If no retooling is needed, write session continuity notes to the handover document only and skip the persistent item.

If a persistent item is needed:

1. Run `python scripts/workbench.py add "<title>" --type Local --source method-specify --body <body>`. See `tests-local/method-item.md` for the procedure.
2. Also write session continuity notes to the handover document.

#### Session continuity notes

Write to the handover document:

```markdown
### Lesson

- **File insight:** <what was learned about the file or pattern>
- **Specification surprise:** <anything that deviated from the ticket's original claims>
- **Method gap:** <where the specify method was unclear or inadequate>
- **Retooling needed:** yes / no
```

Include enough detail to survive compaction. Link the lesson to the ticket number so future `work` or `bug-hunt` sessions can trace the context.

```console
python ~/.local/bin/lock.py update <AGENT> --method specify --from-step "9 Architecture capture" --to-step "10 Post-mortem"
```

### 11. Tidy

1. Delete all temporary files created during specification (draft specs in `temp/`, working data dumps, scratch scripts).
2. Verify `git status --short` shows no unexpected changes. Specify does not modify source code; any changes indicate an error.
3. Record in the handover document:

```markdown
### Tidy
- Temp files deleted: yes / no
- Working tree clean: yes / no
```

If the ticket is assigned to Mark, still assess and specify it unless Mark has explicitly asked you not to. Do not claim it or move it to In Progress.

```console
python ~/.local/bin/lock.py update <AGENT> --method specify --from-step "10 Post-mortem" --to-step "11 Tidy"
```

### 12. Close the Loop

Before declaring the session complete, scan the specification for implicit actions — any additional work, risk, or dependency not covered by the Recommended fix or Test plan. Resolve each into Folded, Filed, or Rejected before ending the session. Record the resolution in the ticket body or a comment. If none are found, record nothing.

```console
python ~/.local/bin/lock.py update <AGENT> --method specify --from-step "11 Tidy" --to-step "12 Close the Loop"
```

### 13. Set the wait-state and trust labels

This is deliberately the **final** step of `specify`. The spine label `.WS1` is the
"specify complete, ready for work" signal, and `ws.py set` **computes** it from the
presence of the trust labels -- so writing the trust labels (and setting the spine) is
the **last thing specify does**. Set them any earlier and `.WS1` asserts readiness
before the specification is finished, which lets a watcher hand the ticket to `work`
mid-specify (the failure behind Item #1130). Making the **Vera** and **UI** decisions
here, after Close the Loop (step 12), also keeps a late fold or re-scope from leaving
the decision stale. Both decisions used to live in `publish`; they are decided at
specify now and `publish` only reads them and obeys.

**Precondition:** the trust labels assert the ticket is specified, and `.WS1`
computes from them -- so do not set them unless step 8's read-back confirmed
the body carries the spec. A false `.WS1` over an empty body sends `work` at
a ticket with nothing to build (#726).

**Vera decision (code-review gate).** Choose `vera...` (a gate is owed) or
`vera skip` (deliberately not gated). **Default: `vera...`.** Vera has caught
critical defects on changes every heuristic said to skip, and the gate costs
about five minutes against an unbounded latent-defect cost. Choose `vera skip`
only when the change will be a pure docs / comment / formatting edit (no
executable code touched), a single-line value tweak (a config constant or CSS
variable, with no logic change, no new dependency, no new exported surface), or
a mechanical IDE / `git mv` rename with no semantic edit. In every other case
choose `vera...`; the indicators that push hardest toward it are Area
UI/Canvas/Controls/Audio, higher Difficulty, new user-facing behaviour, and
async or error-handling code.

**UI decision (human visual sign-off).** Independent of the Vera decision: a
ticket can be `vera skip` with `UI...` (trivial code, visible change), or
`vera...` with `UI skip` (gnarly logic, nothing visible). Choose `UI...` (a sign-off is owed)
when the change alters what a user sees or hears (Area UI/Score/Canvas/Controls/
Audio, or any new or changed visual or playback behaviour). Choose `UI skip`
when nothing user-visible changes.

**Set the labels.** The two trust labels are explicit decisions, so set them with
`gh issue edit`; if the ticket carries `needs-triage` (form-created), remove it
in the same call:

```console
python scripts/op.py issue-label <number> --repo wainwmr/spem-player \
  --add "<vera... | vera skip>" --add "<UI... | UI skip>"
```

Then set the spine with `ws.py set`, which **computes** it from ground truth and
clears any prior spine label: the trust labels you just set are the signal that
specify has run, so a fresh `.WS0` advances to `.WS1`.

```console
python scripts/ws.py set <number>
```

Never hardcode the spine to `.WS1`: a re-spec of a ticket already In Progress or
Review must keep its real spine (`.WS2`/`.WS3`), not be stamped back. This is the
same ground-truth recompute that work step 6 and publish step 10 use.

Do **not** change the board status. The ticket stays in whatever status it was
in (Todo, In Progress, or Review), because `specify` can be invoked on a ticket
whose work has already begun (e.g. a ticket worked without a spec, or a spec
revised mid-PR after Mark's feedback).

**Exception: a reopened ticket in Done/`.WS9`.** A ticket closed as `not_planned`
or `duplicate` and later reopened carries `.WS9` and a stale **Done** board status.
Move it to **Todo** (`python scripts/op.py board-move <NNN> --to Todo`) before
recomputing the spine. This is a board-status fix only; the spec type is unchanged
(a `.WS9` ticket with a prior spec is a re-specification per step 2, not fresh).

```console
python ~/.local/bin/lock.py update <AGENT> --method specify --from-step "12 Close the Loop" --to-step "13 Set wait-state and trust labels"
```

## Specification Quality Feedback Loop

A specification is a hypothesis. If a PR based on it is later rejected because the specification was incomplete, wrong, or led to poor tests, update the specification comment with a delta (see Step 8, re-specification) and record the lesson in the handover document. Link the lesson to the ticket so future `redo-pr` sessions can trace the root cause.

If blocked by a question for Mark:

- **First confirm it is not already answered.** Re-read the `comments` from the step-1 `perseus issue` read; if Mark (or the user) has already answered, act on that answer and do not post the question (#703).
- Post a comment with the question. End it with a blank line followed by your agent signature (`- <Agent>`).
- Add "question" label (`python scripts/op.py issue-label <NNN> --add question`).
- At-mention Mark (`@wainwmr`).
- Leave Status as **Todo**.

## Templates

The canonical templates live in the wiki. Do not copy them into the specification comment; the agent reads the template, writes the specification, and posts the result.

- [XS / S template](Specification-Template-XS-S)
- [M / L template](Specification-Template-M-L)
