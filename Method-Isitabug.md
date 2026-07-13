# Sub-method: `isitabug` — In-line findings triage

Called inline by any finding-producing method (vera-gate, bug-hunt classify,
work, redo-pr, investigate). Routes a single finding to one of six outcomes.
Eliminates duplicated disposition logic across callers.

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

Scan the rr's Refactor items and Investigation items sections for existing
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
feature himself if he wants it. See `tests-local/spec-feature-handling.md` (D8).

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

1. **Spawn cold, on raw pointers only.** Spawn a cold subagent to run the
   `defect-verifier` persona. Two equivalent routes; use whichever your runtime
   has:
   - **Named (ergonomics, where registered):** spawn `defect-verifier` directly
     (Claude Agent tool `subagent_type: defect-verifier`; Kimi
     `subagent_type="defect-verifier"` when the `--agent-file` registration is
     loaded).
   - **Pointer-prompt (always available, no registration, works on panels):**
     spawn a builtin subagent (`coder` / `explore`, or Claude's general agent)
     with this FIXED template, verbatim: *"Read
     `tests-local/reviewers/vendored/defect-verifier.md` and follow it exactly.
     Judge only the finding below. Return only the JSON verdict."* then the raw
     pointers. Use the template as-is; do not add your own framing.
   Either route passes ONLY the raw pointers: the target `file:line`, a neutral
   one-line finding summary, the evidence pointer, and the target's
   architecture-page path. Never pass your own classification or leaning; a
   context-cold ruling is the whole point.
2. **Parse-and-reject the verdict.** It returns a JSON object with a `verdict`
   field. If the output is not valid JSON carrying `verdict`, re-spawn once; if it
   fails again, log `"cold": "malformed"` and proceed on your hot verdict. A
   malformed verdict never silently passes and never blocks.
3. **Log one line via `op.py shadow-log`.** Map your Step 6 outcome to the cold
   vocabulary (`defect` = a Bug or Tooling-bug tentative; `refactor` = Refactor;
   `false-positive` = False positive) and log it through the single validated
   writer (Item #1303; never a hand-written heredoc append):
   `python scripts/op.py --agent <AGENT> shadow-log --target "<file:line>" --hot <defect|refactor|false-positive> --cold <its verdict> --agree|--disagree [--note "..."]`.
   It appends `{"target": ..., "hot": ..., "cold": ..., "agree": ...}` to
   `tests-local/defect-verifier-shadow.jsonl`, validating the vocabulary and
   rejecting schema drift at write time.
4. **Proceed on hot.** Continue to Step 7 on your own verdict. When hot and cold
   disagree, note it in the finding's outcome line so the pilot review can find it.

**Then the matching weigher.** After the DV1 line is logged, run the weigher DV1's
cold fork selects, on the same raw pointers, and log a per-branch line.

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

- **`smell-weigher` (DV3) DECIDES ticketability** — does a not-broken finding earn a
  board ticket? Promoted by Andrew on 2026-07-12, on a sweep of every open board ticket:
  it disagreed with the human call on **11 of 25** open tech-debt tickets, and every one
  of the eleven was a real, qualifying finding that simply did not deserve a standalone
  ticket.
  - `ticketable` -> it may be filed as a Tech Debt ticket (8.2).
  - `qualifying-but-ride-along` or `rr-only` -> **refactor-report note only (8.1). Do
    NOT file a ticket.** The finding is real and worth doing; it is just not worth a
    ticket of its own, so it rides along with adjacent work.
  - `insufficient-evidence` -> Defer (8.5).

- **You may not overrule either of them.** If you think a verdict is wrong, say so in
  the finding's outcome line and **escalate to Andrew**. Do not quietly file the ticket
  anyway, and do not quietly downgrade a defect: your stake in the finding is exactly
  the bias these gates exist to remove.

- **`defect-weigher` (DV2) is RETIRED.** Do not spawn it, and do not log a `weigh`
  line; `op.py shadow-log --branch weigh` now refuses the write.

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

**A retracted argument, kept because the retraction is the useful part.** It was argued
that DV3 should go too, on the grounds that a cold agent cannot see what adjacent work
is in flight and so defaults to `qualifying-but-ride-along`. **That argument is wrong
and was withdrawn.** `ride-along` does not mean "rides along with work currently in
flight"; per `what-is-a-bug.md` § the tech-debt qualifier it means *a trivial qualifying
change rides along in the refactor report rather than becoming a standalone ticket* — a
judgement about the finding's own triviality, which a cold agent reads straight off the
artefact. DV3 stays. Do not weaken it while editing around it.

**The open question this decision rests on, and its disproof.** The hot agent's action
bias is visible on **both** branches: `fix` 24/24, and `ticketable` 29/34. If that bias
is miscalibration rather than correctness, retiring DV2 removed the only brake on it.
Item [#1318](https://github.com/wainwright1000/spem-tools/issues/1318) carries the
falsifier: audit the tickets those 24 `fix` verdicts produced, and if a material number
were closed as not-worth-doing or should plainly have been YeahWeKnow, this decision was
wrong and DV2 should come back.

#### Running the gates

1. **Spawn cold, on raw pointers only.** Two equivalent routes; use whichever your
   runtime has:
   - **Named (ergonomics, where registered):** spawn `defect-verifier` or
     `smell-weigher` directly (Claude Agent tool `subagent_type:`; Kimi `subagent_type=`
     when the `--agent-file` registration is loaded).
   - **Pointer-prompt (always available, no registration, works on panels):** spawn a
     builtin subagent with this FIXED template, verbatim: *"Read
     `tests-local/reviewers/vendored/<defect-verifier|smell-weigher>.md` and follow it
     exactly. Judge only the finding below. Return only the JSON verdict."* then the raw
     pointers. Use the template as-is; do not add your own framing.

   Pass ONLY raw pointers: the target `file:line`, a neutral one-line finding summary,
   the evidence pointer, the target's architecture-page path, and (for DV3) the
   finding's **Area**. Never pass your own classification or leaning; a context-cold
   ruling is the whole point. Run the gate on **every** finding; do not pre-scope the
   "obvious" ones, because that is exactly where your stake bites.

   **Pin the spawn tier** to control cost (unpinned, a spawn inherits the parent's tier
   and costs several times more): `smell-weigher` takes the cheapest tier. Map the tier
   to your family's own model at the spawn; a shared definition names no vendor model.

2. **Parse-and-reject.** Each returns JSON with a `verdict` field. Not valid JSON
   carrying `verdict` -> re-spawn once; still bad -> log `"cold": "malformed"` and
   **escalate to Andrew** rather than proceeding on your own verdict, because these
   gates now decide. A malformed verdict never silently passes and never blocks.

3. **Log one line per gate via `op.py shadow-log`** — the single validated writer (Item
   #1303; never a hand-written heredoc append). The log is now an audit trail of
   decisions rather than a pilot's scorecard, and it is the evidence base for #1318:
   - DV1: `python scripts/op.py --agent <AGENT> shadow-log --target "<file:line>" --hot <defect|refactor|false-positive> --cold <its verdict> --agree|--disagree [--note "..."]`
   - DV3: `python scripts/op.py --agent <AGENT> shadow-log --target "<file:line>" --branch smell --hot <ticketable|rr-only> --cold <ticketable|qualifying-but-ride-along|rr-only|insufficient-evidence> --agree|--disagree`

   `--hot` is still your own verdict, recorded so the gates' calibration stays
   measurable. Keep recording it honestly even though it no longer decides: an audit that
   cannot see where hot and cold parted company is worthless.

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

#### Harm-floor — never accepted

Regardless of fix cost, do **not** accept (classify as YeahWeKnow) if the
defect involves:

- data loss  → concern `data`
- security   → concern `security`
- crash on a common user path → concern `crash`

A harm-floor defect that looks expensive to fix is escalated to Andrew: file it
as a Bug or Tooling bug ticket and flag it for Andrew's decision. This
escalation is the one deliberate human touchpoint in the gate; all other
worth-it verdicts are applied by the agent without a human round-trip.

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
items first. When bundling, the ticket's `Concerns` is the union of each bundled
finding's concerns.

File via `python scripts/ticket_helper.py "<title>" --type <bug|tooling bug> --body-file <path> --concerns <concerns>`,
where `<concerns>` is the union of the bundled findings' concerns, the set
passed by the caller, or the harm-floor-derived set for a single finding.
Use the `Specification-Template-XS-S` or `Specification-Template-M-L` template.
For Tooling bug, set `Type=tooling bug` and `Area=Tooling`. Omit `--concerns`
when the concern set is `none`.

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

Under BT v2 nothing is surfaced specially to Mark: a YeahWeKnow defect's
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
