# Sub-method: `isitabug` — In-line findings triage

```text
isitabug <finding>
```

Called inline by any finding-producing method (vera-gate, bug-hunt classify,
work, redo-pr, investigate). Routes a single finding to one of six outcomes.
Eliminates duplicated disposition logic across callers.

`specify` runs its own parallel cold `defect-verifier` gate in Step 5 (Bit 1),
so a specified ticket is cold-verified by construction. This is separate from
the inline `isitabug` calls above; the earlier grep-confusion cannot recur.

This method is lockless — it performs only read-only evidence gathering and
issue filing. The caller claims the lock around any write the outcome requires.

## Principle — every finding terminates in an action

This method exists so no finding dangles: each routes to exactly one of the six
outcomes, and **none of the six is "leave it open".** Recording a Refactor item
in the rr, or filing a deferred-decision item, is itself the committed action — a
dead thread closed, not abandoned. The outcome line is the deliverable, not the
classification: do not stop at a verdict without executing its outcome. (ARCH
§ Dispose, don't assess.)

## Inputs

The caller supplies, in prose:

- **Target file path** — repo-tracked file the finding concerns
  (e.g. `packages/pwa/src/ts/MusicCanvas.ts:574`).

- **Finding summary** — one-paragraph description of the suspected problem
  and proposed fix shape if known.

- **Evidence pointer** — Vera report line, static-analysis hit, observation
  during work, scrutinise audit entry, probe output.

- **Concerns** (optional) — comma-separated board concern labels already
  resolved by the caller (e.g. `perf,maint`). Use these when filing a new board
  ticket; if omitted, derive them from the harm-floor checks in Step 7.

## Procedure

### Step 1: Identify the target's refactor report

For target file `packages/pwa/src/ts/X.ts`, the rr lives at `wiki/refactor-X.ts.md`.
For grouped reports, consult `wiki/Architecture.md`'s file→treatment mapping.
When the target is a **test file**, also identify the rr of the module under
test (`wiki/refactor-<module>.md`) and run the step-2 match against **both**:
a module-located finding surfaced by a test-file hunt is often already
recorded there (three such entries in the 2026-07-04 monitor hunt).

If no rr exists:

- **Bug-hunt scope** (`bughunt-list.json`) → recommend running `bug-hunt <target>`
  first; defer this call.

- **Repo-tracked but genuinely cross-cutting (no single file or group fits)**
  → route to `wiki/refactor-cross-cutting.md`. Use this safety-valve only
  when a per-file or group report is not meaningful; create the proper RR as
  the default.

- **Repo-tracked but outside bug-hunt scope, with a clear file or group** →
  this is a canonical gap. Create the rr using the appropriate template
  (per-file or group). Check `wiki/Architecture.md` for an architecture page
  mapping; if none exists, create the mapping and, where warranted, extend the
  architecture page using `method-sub-update-architecture.md`. This is the
  canonical-home obligation: every repo-tracked finding must have both an
  architecture page (intent) and a refactor report (reality). Once created,
  re-enter step 2.

- **Generated files, binary content, local-only directories** → rr-lookup is a
  no-op; proceed to step 2.

### Step 2: Match against the rr

Scan the rr's Tech Debt and Investigations sections for existing
entries that cover the same evidence gap or proposed action.

The bar is **exact match** — same location, same root cause, same fix shape.
A related entry on a neighbouring topic is not a match.

If matched:

- Existing entry is correct → outcome (4) **Nothing-matched**.
- Existing entry needs refinement → outcome (1) **Modify rr**.
- Existing entry is now resolved → outcome (1) **Modify rr**; annotate
  `*(Fixed in [#NNN](url).)*` or `(Resolved YYYY-MM-DD: …)`.

### Step 3: Match against open board tickets

If no rr match, scan open tickets on `wainwmr/spem-player` for the same
file + function + symptom combination:

```console
gh issue list --repo wainwmr/spem-player --state open --search "<file-path>"
```

Read candidates. The bar is exact match. If matched and the finding adds new
evidence, outcome (3) **Comment existing ticket**. If matched and nothing to
add, outcome (4) **Nothing-matched**.

**Borderline cases** — same file or similar symptom but not exact match:
consult Bob. Bob decides: comment existing, file new, or proceed to step 4.
Record Bob's reasoning in the outcome line.

### Step 4: Match against open Workbench Spem items

If no rr or board match, scan open Workbench items:

```console
python scripts/workbench.py list --type Spem
```

If matched and the item already captures the finding, outcome (4)
**Nothing-matched**. Optionally close the WB item if its disposition is now
decided.

### Step 5: Reachability verification (Bug candidates only)

If the tentative classification is Bug, verify the following. Write the answers
explicitly; a vague or missing answer is a gate failure.

1. **Trigger** — the exact user action that causes the failure.
2. **Reachability** — confirm that action is possible in the production
   configuration. Fails if the failure only occurs under developer error,
   corrupted builds, or theoretical states.

3. **Execution trace** — for async, race, or DOM-lifecycle issues, trace the
   actual execution order and confirm the interleaving occurs as described.

If any check fails, downgrade to **Refactor** or **False positive** and record
the specific gate failure. Do not file a Bug ticket for a finding that fails
reachability.

### Step 6: Classify if no match

If no existing tracker captures the finding, classify on the spot per
`tests-local/what-is-a-bug.md`. The on-the-spot working outcomes are
**Bug / Tooling bug / Refactor / False positive / Defer**, which resolve into
the six terminal buckets.

**Features are never classified here, and this method cannot emit one.** It routes
findings about *existing code*; a new capability has no bucket, and the filing call
below is `--type <bug|tooling bug>` by design. Never force a capability idea down the
tech-debt branch to make it fit. The boundary: a capability idea **grounded in existing
code** is a design finding and travels the tech-debt branch exactly as today; one with
**no anchor in existing code** is not a finding at all, so tell Andrew, who files the
feature himself if he wants it. See the note on Workbench item #1295 (D8; the spec is deleted).

**Guard trace for input-validation and invariant findings.** If the finding is
about a missing input check, an assumed invariant, or a value that looks unsafe
in isolation, trace the value to its consumer before choosing a working outcome. A finding
is not a defect if an existing guard already defends the value: a runtime
consumer that validates or handles the input, a TypeScript type that prevents
the bad value from reaching the consumer, or a test that pins the accepted
behaviour. Record the guarding evidence and classify as **False positive**
(outcome 1, modify rr). If no guard is found, classify on the spot.

- **Bug** — reproducible user-facing failure, reachability passed → tentative
  **Bug**; proceed to Step 7.

- **Tooling bug** — a build / test / CI step **broken now** (not a latent
  weakness that still passes) → tentative **Tooling bug**; proceed to Step 7.

- **Refactor** — code-quality issue with no user-facing impact, or reachability
  failed → outcome (1) **Modify rr**. Add a new Refactor item.

- **False positive** — not a problem on closer inspection, reachability failed,
  or a guard defends the value → outcome (1) **Modify rr**. Add a brief False
  positive note.

- **Genuinely uncertain after one pass** → outcome (5) **Defer**.

Step 6 is where the evidence budget bites; Step 7 is where fix cost is weighed
against harm. If a one-pass read does not yield a confident classification,
defer — do not guess. Defer is the fuzzy third prong, and it is itself a
committed action: it files the deferred-decision item in 8.5 (with mandatory
fields, refused if empty), it does not leave the finding open.

### Step 6a: Cold classification gates (Item #1289 — DV1 and DV3 decide; DV2 retired)

For each finding you classify in Step 6, run the cold `defect-verifier` (DV1), then
the one weigher DV1's verdict selects. **Both surviving gates DECIDE.**

The pilot is over. `defect-verifier` (DV1) settles whether a finding is real and
broken; `smell-weigher` (DV3) settles whether a not-broken finding earns a board
ticket. Neither is advisory any more, and there is no longer a third weigher: the
cold worth-it weigher (DV2) was **retired** on 2026-07-14. The worth-it call is
yours, and Step 7 now makes you show your working for it.

**Correct a stale architecture page BEFORE you spawn, not after.** Both personas
are told to read the target's architecture page, so a wrong line in it no longer
merely misleads a reader: it decides the verdict, in a fresh context that cannot
know the line is old. If this session produced a measurement the page
contradicts, fix the page first, then run the gate.

That gives the escalation duty below its named tell: **a verdict whose `reason`
cites a document you hold a measurement against is a verdict to escalate, even
when it agrees with you. Especially then.** On 2026-07-31 a hunt filed a Q5
ticket on a magnitude the weigher had derived from an architecture line the
caller's own probe already refuted; three other verdicts were escalated that day
and this one was not, because it was the one the caller wanted.

1. **Spawn cold, on raw pointers only.** Resolve the spawn with the recipe
   helper (Item #1379) and make ONE Agent tool call with exactly what it
   prints:

   ```console
   python scripts/op.py spawn-recipe --need verify --persona tests-local/reviewers/vendored/defect-verifier.md
   ```

   A named recipe carries its pointer fallback in `on_spawn_failure`: on a
   spawn error, retry once with that recipe verbatim, no re-resolution. A
   non-zero exit stops this step in front of you; never improvise a spawn.
   The helper pins the cheap tier and, on a pointer route, emits the fixed
   template; add no framing of your own.
   Pass no `timeout` and no `run_in_background` on the Agent call: the gate's
   verdict is deciding, so it runs uncapped (a foreground spawn has no
   default timeout; a background one without the parameter gets the
   config's 900s `agent_task_timeout_s`). A spawn that returns timed out or
   interrupted counts as a malformed verdict: re-spawn once with no
   timeout, then escalate per step 2 (#1431: a 120s cap on the call killed
   the gate mid-read).
   Either route passes ONLY the raw pointers: the target `file:line`, a neutral
   one-line finding summary, the evidence pointer, and the target's
   architecture-page path. Never pass your own classification or leaning; a
   context-cold ruling is the whole point.
2. **Parse-and-reject the verdict.** It returns a JSON object with a `verdict`
   field. If the output is not valid JSON carrying `verdict`, re-spawn once; if it
   fails again, log `"cold": "malformed"` and **escalate to Andrew** rather than
   proceeding on your own verdict, because this gate now decides. A malformed
   verdict never silently passes and never blocks.
3. **Act on the cold verdict.** DV1 decides Q1/Q2, so route on ITS verdict, not
   yours: `defect` goes to the broken branch (Step 7), `refactor` to the
   not-broken branch (run DV3), `false-positive` to an RR note (8.1), `uncertain`
   to Defer / Investigation (8.5). If you think the verdict is wrong, say so in
   the finding's outcome line and escalate to Andrew. Your stake in the finding
   is exactly the bias this gate exists to remove.

**Then the matching weigher.** Run the weigher DV1's cold fork selects, on the
same raw pointers.

#### What decides what, and on what evidence

- **`defect-verifier` (DV1) DECIDES Q1/Q2** — is the finding real, and is it broken?
  Promoted from shadow by Andrew on **2026-07-14**. Evidence: **3 disagreements in 23
  shadow verdicts, correcting in BOTH directions**, and in two of the three the cold
  verifier caught a defect the hot agent had waved through as a mere refactor. That is
  precisely the motivated-reasoning bias this gate exists to remove: the agent who found
  the finding has a stake in it being real. And unlike the worth-it call, "is this claim
  true of the code?" is **checkable from the artefact**, which is what a context-cold
  agent does well.
  - `defect` -> the broken branch. Proceed to Step 7.
  - `refactor` -> the not-broken branch. Run DV3.
  - `false-positive` -> RR note (8.1). Stop.
  - `uncertain` -> Defer / Investigation (8.5).

- **`smell-weigher` (DV3) DECIDES ticketability** — does a not-broken finding match
  Q5, Q6 or Q7? Promoted by Andrew on 2026-07-12, on a sweep of every open board ticket:
  it disagreed with the human call on **11 of 25** open tech-debt tickets, and every one
  of the eleven was a real, qualifying finding that simply did not deserve a standalone
  ticket. **That stated reason was wrong and is withdrawn (Andrew, 2026-07-21):** the
  eleven were recorded as real, qualifying findings that did not deserve a standalone
  ticket, which the corrected Q5-Q7 test says cannot occur. They matched one of the
  three, so they were ticketable and should have been filed. The gate keeps its
  authority to decide whether a finding matches Q5-Q7; it never had authority to
  decline a match on size. Item #1414.
  - `ticketable` -> it may be filed as a Tech Debt ticket (8.2).
  - `rr-only` -> **refactor-report note only (8.1). Do NOT file a ticket.** The finding
    is real but matches none of Q5-Q7, so it rides along with adjacent work.
  - `insufficient-evidence` -> Defer (8.5).

- **You may not overrule either of them.** If you think a verdict is wrong, say so in
  the finding's outcome line and **escalate to Andrew**. Do not quietly file the ticket
  anyway, and do not quietly downgrade a defect: your stake in the finding is exactly
  the bias these gates exist to remove.

- **`defect-weigher` (DV2) is RETIRED.** Do not spawn it.

#### Why DV2 went, stated so the next agent can check it

Retired by Andrew on 2026-07-14, on two independent analyses that reached the same
conclusion. The evidence is checkable in `tests-local/defect-verifier-shadow.jsonl`:

**The hot verdict was `fix` 24 times out of 24.** Not a judgement, a constant. The agent
never once declined a finding on worth-it grounds. So the "4% disagreement" that made
DV2 look redundant measured nothing about DV2 at all: an agreement rate against a
constant function tells you only how often the *cold* agent said `fix`. The experiment
had no discriminating power, and the number everyone quoted was an artefact of it.

DV2 was retired on the doctrine instead, which had been there all along.
`AGENTS-LOCAL.md` § Using subagents: *"A call that needs the whole context (worth-it,
which fix, merge or not, the next TDD cycle) stays with the parent... delegate the check
that context corrupts, keep the judgement that context informs."* Worth-it is named
there explicitly. DV2's single dissent across 24 findings argued to accept
[#792](https://github.com/wainwmr/spem-player/issues/792), which the team then went and
fixed anyway.

**A retracted argument, and both it and its rebuttal are now superseded.** It was argued
that DV3 should go too, on the grounds that a cold agent cannot see what adjacent work is
in flight and so defaults to a ride-along. That argument was withdrawn at the time, and
the rebuttal given was that ride-along meant a judgement about the improvement's own
size, which a cold agent reads off the artefact.

**Both are moot as of 2026-07-21 (Item #1414).** There is no ride-along verdict for a
finding that matches Q5, Q6 or Q7, so a cold agent cannot default to one. DV3 stays, for
a cleaner reason than the rebuttal gave: it decides whether the finding matches one of
the three, and that is exactly the kind of claim a context-cold agent checks well,
because it is answerable from the artefact alone. Do not weaken it while editing around
it.

**The open question this decision rests on, and its disproof.** The hot agent's action
bias is visible on **both** branches: `fix` 24/24, and `ticketable` 29/34. If that bias
is miscalibration rather than correctness, retiring DV2 removed the only brake on it.
Item [#1318](https://github.com/wainwright1000/spem-tools/issues/1318) carries the
falsifier: audit the tickets those 24 `fix` verdicts produced, and if a material number
were closed as not-worth-doing or should plainly have been YeahWeKnow, this decision was
wrong and DV2 should come back.

#### Running the gates

1. **Spawn cold, on raw pointers only.** Resolve each gate's spawn with the
   recipe helper and make one Agent tool call with exactly what it prints
   (`defect-verifier.md` or `smell-weigher.md` as the persona):

   ```console
   python scripts/op.py spawn-recipe --need verify --persona tests-local/reviewers/vendored/smell-weigher.md
   ```

   A named recipe carries its pointer fallback in `on_spawn_failure` (on a
   spawn error, retry once with it, no re-resolution); a non-zero exit stops
   the step. The pointer template is fixed by the helper; add no framing of
   your own.

   Pass ONLY raw pointers: the target `file:line`, a neutral one-line finding summary,
   the evidence pointer, the target's architecture-page path, and (for DV3) the
   finding's **Area**. Never pass your own classification or leaning; a context-cold
   ruling is the whole point. Run the gate on **every** finding; do not pre-scope the
   "obvious" ones, because that is exactly where your stake bites.

   **The helper pins the spawn tier** (the `verify` need takes the family's
   cheap model from the tier config), so an unpinned inherit-the-parent
   spawn cannot recur; do not pass `--tier` here.

2. **Parse-and-reject.** Each returns JSON with a `verdict` field. Not valid JSON
   carrying `verdict` -> re-spawn once; still bad -> log `"cold": "malformed"` and
   **escalate to Andrew** rather than proceeding on your own verdict, because these
   gates now decide. A malformed verdict never silently passes and never blocks.

3. **Record the verdict artefact (the filing key, Item #1340).** Write the parsed
   verdict to `temp/verdict-<target-basename>-<slug>.json` (`<slug>`: two to five
   hyphenated words from the finding summary, for example
   `verdict-MusicScore.ts-clef-overlay-clone.json`) as a JSON object with fields
   `target` (the finding's file path, exactly as you will pass `--target` when
   filing), `finding` (the neutral one-line summary), `judge` (`defect-verifier`
   or `smell-weigher`), `verdict` (the judge's verdict string), and `timestamp`
   (ISO UTC, now). `ticket_helper.py` refuses a classified filing (`--type bug`,
   `tooling bug`, or `tech debt`) without a matching, fresh (24h or fresher) artefact,
   so skipping this step makes outcome 8.2 impossible. One artefact per finding:
   the per-finding path keeps each finding's verdict on disk between filings
   instead of the next verdict overwriting it (Item #1447).

(The 81 historical rows in `tests-local/defect-verifier-shadow.jsonl` — including the 24
on the retired `weigh` branch — are **kept**. They are the evidence for this decision and
the input to #1318. Readers must go on tolerating a `weigh` branch; only the writer
refuses it.)

### Step 7: Worth-it gate (Bug and Tooling bug only)

Only findings classified as **Bug** or **Tooling bug** in Step 6 reach this
gate. Refactors, False positives, and Defer outcomes skip it.

Apply the fix-worthiness principles in `doc/CONTRIBUTING.md § Principles`.
Weigh the cost of the fix (new abstraction, infrastructure, complexity,
ongoing maintenance, build-minute impact, risk of forcing expensive rebuilds)
against the harm of the bug (likelihood × severity). The reason recorded for an
Accept-it verdict must cite the principle that makes the cost disproportionate.

**This call is yours alone.** The cold worth-it weigher (DV2) was retired on
2026-07-14 (Step 6a), so nothing checks you here. That is deliberate: worth-it needs
the whole context, and a context-cold agent was the wrong instrument for it. What
replaces the weigher is not another agent, it is a record.

**Show your working. Every worth-it verdict records three things, in the finding's
outcome line, before the verdict:**

1. **Fix cost** — what the fix would actually cost, in this codebase, named concretely
   (a new abstraction, a migration, an expensive rebuild, or simply "a two-line change
   in a file already under edit").
2. **Harm** — likelihood times severity, both named. Not "low"; *who* hits it, *how
   often*, and *what they lose*.
3. **The verdict, and the principle it rests on.**

This is not paperwork. Across the 24 worth-it verdicts of the DV2 shadow pilot, the
agent said **`fix` 24 times out of 24** and never once declined a finding. That is either
correct or it is a miscalibration, and **nobody can tell which, because the reasoning was
never written down.** A recorded cost-and-harm makes the next such run visible while it is
happening rather than a year later. If you find yourself writing "fix" without being able
to state the harm concretely, that is the finding talking, not the evidence: stop and
weigh it properly. Item [#1318](https://github.com/wainwright1000/spem-tools/issues/1318)
audits whether that 24/24 was bias.

<!-- BEGIN guard_defer_unclear_accept -->

**Guard (b) — direct-accept only when the disproportion is obvious without
designing the fix**

- Direct-accept (classify the finding as YeahWeKnow) only when the harm is
  clearly low **and** the fix cost is obviously disproportionate on its face,
  with no need to design the fix.

- If deciding worth-it requires scoping or designing the fix to know its cost,
  do **not** accept it here. File it as a Bug or Tooling bug ticket and let
  `specify` make the worth-it call once the fix cost is known.

<!-- END guard_defer_unclear_accept -->

#### Harm-floor — never accepted (an explicit checklist, not a judgement)

The floor is a **rule, not a weighing**, and it **overrides the cost-versus-harm call
entirely**. Answer all three, explicitly, and record the answers. You may not skip them,
and you may not fold them into the weigh: a floor defect is fixed however expensive it is.

- **Q8. Data loss?** Would the user lose work or state that cannot be recovered?
  → yes / no. Concern `data`.
- **Q9. Security?** An exposure, injection, auth/credential, or privacy defect?
  → yes / no. Concern `security`.
- **Q10. Crash on a common path?** An unhandled failure on an action a typical user
  performs in normal use — reachable **and** on a mainstream flow, not an edge or
  developer-only path? → yes / no. Concern `crash`.

**Any yes** → the finding is **never** a YeahWeKnow, whatever the fix costs. It rejoins
the must-fix path and is classified by Q4 (user-facing → Bug; contributor-facing →
Tooling bug).

**All three no** → proceed to the worth-it verdicts below.

Three recorded answers, not a model. The floor fired exactly **once** in the 81 rows of
the shadow pilot (a `data-loss` case, which hot and cold both called correctly), so it is
rare — and rare is precisely why it must be a checklist you cannot skip rather than a
judgement you might not make. It is also the one place on this branch where a hot agent's
bias runs the wrong way: an agent who has just talked itself into "not worth fixing" has
a live motive not to look hard at the floor.

A harm-floor defect that looks expensive to fix is escalated to Andrew: file it as a Bug
or Tooling bug ticket and flag it for Andrew's decision. This escalation is the one
deliberate human touchpoint in the gate; all other worth-it verdicts are applied by the
agent without a human round-trip.

#### Worth-it verdicts

- **Fix it** → proceed to Step 8 and execute as a **New board ticket** (8.2).
- **Accept it** → execute as **Record as YeahWeKnow** (8.6): write the finding
  into the `## Known / Yeah-We-Know` section of the rr. The classification
  becomes YeahWeKnow (a known defect we ship); record the cost/benefit reason
  inline. No `accepted:` tag (see `tests-local/what-is-a-bug.md`).

Example YeahWeKnow reason:

```text
The failure only surfaces on a legacy import path used once per release; the
fix would introduce a new abstraction across the score parser. C3, cost
disproportionate to harm.
```

### Step 8: Execute the outcome

#### 8.1 Modify rr

Write directly to `wiki/refactor-<target>.md`.

- New Refactor item — numbered list entry, file + line, short imperative
  description, optional fix sketch. Number as `max(existing) + 1`.

- False positive — brief annotation so future scans do not re-flag.
- Refinement — edit in place; append `(Updated YYYY-MM-DD: …)` if substantial.
- Resolved entry — annotate `*(Fixed in [#NNN](url).)*`.

Before committing, validate the report you just wrote. This is Layer 1 of
the ad-hoc-edit validation defence (Item #518): the Modify-rr write is the
common ad-hoc path, so validating here catches a malformed entry at write
time.

```console
python scripts/validate_refactor_report.py wiki/refactor-<target>.md
```

Fix any validation failure before committing.

Commit + push the wiki change in the same step the caller commits its own
artifacts. No separate `isitabug` commit.

#### 8.2 New board ticket

**Coherent-unit bundling gate.** Qualifying under `doc/CONTRIBUTING.md §
Principles` is per finding, but tracking is per coherent unit of work. Before
creating a new ticket, check whether this finding and other recent or untracked
findings in the same area share a root cause and fix shape. If so, bundle
them into one ticket. Bundle, too, **same-file same-class RR tech-debt findings**
(for example two Simplify findings in one file) into a single ticket rather than
one each (the #716/#717 lesson). De-duplicate against open tickets and Workbench
items first, and run the parked-branch overlap guard
(`python scripts/work_preflight.py --paths <finding-file>`) when the finding
names a file: a parked branch's content has no open PR, so an open-PR check
cannot see it (the #887 class). When bundling, the ticket's `Concerns` is the union of each bundled
finding's concerns.

File via `python scripts/ticket_helper.py "<title>" --type <bug|tooling bug|tech debt> --body-file <path> --concerns <concerns> --target <finding-file> --agent <AGENT> --verdict temp/verdict-<target-basename>-<slug>.json`,
where `<concerns>` is the union of the bundled findings' concerns, the set
passed by the caller, or the harm-floor-derived set for a single finding. The
`--verdict` artefact is the one recorded at Step 6a (Running the gates, step 3);
the script refuses a classified filing without it (Item #1340). For a bundled
ticket, pass the lead finding's artefact and make `--target` that finding's file.
Use the `Specification-Template-XS-S` or `Specification-Template-M-L` template.
For Tooling bug, set `Type=tooling bug` and `Area=Tooling`. Omit `--concerns`
when the concern set is `none`.

**Write the fix in when it is known (create specified).** When the finding
arrives with a concrete fix -- its approach, the files to change, and the test
that would pin it -- it is specified at ticket creation: write Recommended fix
and Test plan into the body from the finding, and set `.WS1` (via `ws set`). The
Step 6a cold gates have already verified the finding, which is the same bar
`specify` applies, so creation is the specification. Do not write a placeholder
deferring to Specification over a fix you already hold; that leaves the body
reading unspecified while the label reads specified. A finding that still needs
an approach worked out is created raw (`.WS0`) for `specify`. The test is whether
the finding carries a concrete fix, not whether it feels clear enough.

Record the ticket as a linked ref `[#NNN](url)` on the finding's Defect entry
in the rr (`apply_board_status` then annotates it with board status). Commit +
push the rr update in the same step.

Return the ticket number in the outcome line.

#### 8.3 Comment on existing ticket

Add a comment via `python "$USERPROFILE/.local/bin/gh_safe_post.py" issue-comment --repo wainwmr/spem-player <N> <path>` (the mandatory safe-post wrapper; issue number and body-file are positional). The comment adds new evidence, not restatement. Sign as the agent.

No rr modification needed.

#### 8.4 Nothing-matched

Return the pointer to the existing tracker. No modifications.

Optionally close a stale Workbench item that should have been resolved already.

#### 8.5 Defer

File a deferred-decision Workbench item with these mandatory body fields:

```markdown
**Question:** <one-paragraph statement of what needs to be decided>

**Evidence gathered:** <bullet list of what was looked at and what was found>

**Decision needed:** <what input would resolve the question>
```

Refuse the defer if any field is empty. Default back to step 6 and classify
with what's there.

Type/subtype routing:

- Code question (`src/`, `build/`, etc.) → `--type Spem --subtype investigate`
- Repo-tooling question (CI, build script, package config) → `--type Spem --subtype investigate`
- Local-tooling question (local script, method file, agent infra) is **not** a
  Spem investigation — it is a local process gap. Hand it to `fixnow`, which
  fixes it now or files a Local item; do not file an investigation here.

The Spem investigations are resolved later by `investigate`, which calls
`isitabug` with additional evidence.

#### 8.6 Record as YeahWeKnow

Write the finding into the `## Known / Yeah-We-Know` section of
`wiki/refactor-<target>.md`. Keep the original classification (Bug or Tooling
bug) visible and record the one-to-two-sentence cost/benefit reason, citing
the principle invoked from `doc/CONTRIBUTING.md § Principles`. No `accepted:`
tag: the YeahWeKnow classification *is* the decision (see
`tests-local/what-is-a-bug.md`).

If the section does not exist, create it at the end of the report.

Under BH v5 nothing is surfaced specially to Mark: a YeahWeKnow defect's
visibility is simply that it is listed in the rr.

Commit + push the wiki change in the same step the caller commits its own
artifacts.

## Return to caller

End every call with one line:

```text
isitabug(<target>): <outcome> — <pointer to artifact>
```

Examples:

- `isitabug(packages/pwa/src/ts/MusicCanvas.ts:574): nothing-matched — rr refactor item 13`
- `isitabug(build/buildScores.mjs): modify-rr — added Refactor item 10`
- `isitabug(packages/pwa/src/ts/MusicScore.ts:136): new-ticket — filed #412`
- `isitabug(packages/pwa/src/ts/MusicCanvas.ts:574): comment-existing — added evidence to #316`
- `isitabug(packages/pwa/src/ts/MusicCanvas.ts:574): defer — filed WB #NNN (Spem/check)`
- `isitabug(packages/pwa/src/ts/MusicScore.ts:136): yeahweknow — recorded in rr Known / Yeah-We-Know section`

The caller records this line as the finding's Resolution.
