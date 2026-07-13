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

### Step 6a: Cold defect-verifier (shadow pilot — Item #1289, time-boxed)

**Shadow pilot (time-boxed; remove when the 20-finding pilot concludes).** For
each finding you classify on the spot in Step 6, also run the cold
`defect-verifier` subagent and log the comparison. This is **shadow-only**: the
cold verdict does **not** override your Step 6 classification during the pilot;
you proceed on your own (hot) verdict.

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

**Then the matching weigher (Item #1293).** After the DV1 line is logged, run the ONE
weigher DV1's cold fork selects, on the same raw pointers, and log a per-branch line.

**The ticketability gate is LIVE. The other two branches stay in shadow.** Promoted by
Andrew on 2026-07-12, on the evidence of a sweep of every open board ticket: the
**smell** branch (DV3, *does this deserve a board ticket?*) disagreed with the human
call on **11 of 25** open tech-debt tickets, and every one of the eleven was a real,
qualifying finding that simply did not deserve a standalone ticket. The **broken**
branch (DV2) agreed on 14 of 15, and DV1 on 9 of 10, so promoting those would add risk
while changing almost no outcomes.

- **`smell-weigher` (DV3) DECIDES.** Its verdict, not yours, settles whether a
  not-broken finding earns a board ticket:
  - `ticketable` -> it may be filed as a Tech Debt ticket (8.2).
  - `qualifying-but-ride-along` or `rr-only` -> **refactor-report note only (8.1). Do
    NOT file a ticket.** The finding is real and worth doing; it is just not worth a
    ticket of its own, so it rides along with adjacent work.
  - `insufficient-evidence` -> Defer (8.5).
- **You may not overrule it.** If you think a verdict is wrong, say so in the outcome
  line and **escalate to Andrew**. Do not quietly file the ticket anyway: your stake in
  the finding is precisely the bias this gate exists to remove, and it is the bias that
  produced the eleven.
- **`defect-verifier` (DV1) and `defect-weigher` (DV2) remain shadow.** Log them, and
  proceed on your own verdict.

1. **Pick the weigher by DV1's cold verdict** (never both):
   - `defect` -> **`defect-weigher`** (DV2): the broken branch -- the harm-floor
     (Q8-Q10) floor-first, then the Q3 cost-vs-harm weigh and the Q4 Bug/Tooling-Bug
     route.
   - `refactor` -> **`smell-weigher`** (DV3): the not-broken branch -- the #484
     Q5-Q7 ticketability.
   - `false-positive` or `uncertain` -> run neither (nothing to weigh; `uncertain`
     already routes to Defer/Investigation).
   Run the weigher on **every** such finding; do not pre-scope "obvious" ones. That
   is exactly where the parent's stake bites, and it is the whole reason the gate
   exists.
2. **Spawn cold, raw pointers only, tier pinned per family.** Same two routes as DV1 (named
   where registered, else the fixed pointer-prompt template: *"Read
   `tests-local/reviewers/vendored/<defect-weigher|smell-weigher>.md` and follow it
   exactly. Judge only the finding below. Return only the JSON verdict."* then the
   raw pointers). Pass ONLY raw pointers -- the target `file:line`, a neutral finding
   summary, the evidence pointer, the arch-page path, and the finding's **Area** --
   never a value or a leaning; the weigher re-derives every value itself. **Pin the
   spawn tier** to control cost (unpinned, a spawn can inherit the parent's tier and
   cost triples): `defect-weigher` a stronger reasoning tier, `smell-weigher` the
   cheapest. Map the tier to your family's own model at the spawn (a shared def names
   no vendor model): a Claude spawn sets the Agent tool `model`, a Kimi spawn uses the
   worker's configured model.
3. **Parse-and-reject.** The weigher returns JSON with a `verdict` field. Not valid
   JSON carrying `verdict` -> re-spawn once; still bad -> log `"cold": "malformed"`
   and proceed. Never a silent pass, never a block.
4. **Log one per-branch line via `op.py shadow-log --branch`** to
   `tests-local/defect-verifier-shadow.jsonl`. The branch label must separate
   them (a Q3 disagreement is fixed by sharpening a preference, a Q5-Q7
   disagreement by sharpening policy text):
   - DV2: `python scripts/op.py --agent <AGENT> shadow-log --target "<file:line>" --branch weigh --hot <fix|accept|none> --cold <fix|accept|insufficient-evidence> --agree|--disagree --floor <none|data-loss|security|crash>` appends `{"target": ..., "branch": "weigh", "hot": ..., "cold": ..., "agree": ..., "floor": ...}` -- `hot` is your Step 7 verdict (Fix-it->`fix`, Accept-it->`accept`), or `none` if your hot classification never reached Step 7. Record the floor status on every DV2 line, even when a floor short-circuits the weigh.
   - DV3: `python scripts/op.py --agent <AGENT> shadow-log --target "<file:line>" --branch smell --hot <ticketable|rr-only> --cold <ticketable|qualifying-but-ride-along|rr-only|insufficient-evidence> --agree|--disagree` appends `{"target": ..., "branch": "smell", "hot": ..., "cold": ..., "agree": ...}` -- `hot` is `rr-only` (the default refactor disposition) unless you filed or bundled a ticket for it (`ticketable`).
   A weigher `insufficient-evidence` or `escalate` is a pilot signal, not an
   instruction to re-route during the pilot; proceed on your hot disposition.

(**The pilot concluded on 2026-07-12** with 54 rows in
`tests-local/defect-verifier-shadow.jsonl`. Its measure was never hot==cold; it was
whether cold catches hot's misfiles. It did. The **ticketability** branch is promoted
to a live gate, above. The **real/broken** and **worth-fixing** branches agreed with
the human call almost always, so they stay in shadow: they cost little, and they keep
measuring. Items #1289 / #1293.)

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
