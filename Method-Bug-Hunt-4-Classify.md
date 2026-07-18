# Method: Bug Hunt — 4 Classify

In-line triage via `isitabug`. Routes every finding to its canonical home.
Writes aggregated outcome counts to the findings file.

## Steps

This method is **T18-gated**: at the **end of every step**, record the
transition under this method's own name (the bug-hunt phase is in the method
name, the step number is local):

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-4-classify --from-step "<n-1 Title>" --to-step "<n Title>"
```

The first checkpoint uses the re-init form (`--step "1 Triage"`, no
`--from-step`). This method holds **no workspace lock** — `isitabug` manages
its own claim around any commit it makes; the classify steps themselves push
nothing, so every checkpoint here is the lockless form (`--method` is required
so the call records with no lock held). On a failed step, do not checkpoint —
fix and re-run it.

### 1. Triage each finding

**Resolve `Concerns`, then validate, before any triage.** Analyse recorded
findings in the Finding record format (`method-bug-hunt-3-analyse.md` § Finding
record format) with `Concerns: ?` as a deliberate placeholder — the validator
rejects `?`, so populate every record's `Concerns` first (the mapping is below),
then gate on validation before triaging:

```console
python scripts/validate_findings.py temp/findings-<AGENT>.md
```

Exit 0 means every `### F<N>` record carries a valid `Kind` / `Location` /
`Claim` / `Qualifier` / `Concerns` / `Evidence` (or the findings file has no records, which
means the hunt found nothing — a legitimate clean-hunt pass, not a failure; do
not add a fail-on-empty). On a failure, fix the named record in the findings file
and re-run; do not triage against a malformed record.

For each `### F<N>` record from the analyse step, derive the `isitabug` call from
its fields — `Location` -> target file, `Claim` (plus `Proposed` if present) ->
finding summary, `Evidence` -> evidence pointer. For a cross-cutting design
finding (`Location: cross-cutting: ...`), use the primary area's representative
file as the `isitabug` target (its refactor report holds the note), or the group
report when the finding is genuinely group-level.

Populate the record's `Concerns` field before triage. At analyse time it is
written as `?`; classify resolves it:

- `Kind: defect` — read `Claim` and `Circumstance`; set to the harm-floor labels
  that apply (`data`, `security`, `crash`), or `none` if none apply.

- `Kind: improvement` or `Kind: design` — map `Qualifier` to its concern:
  `Q5` -> `perf`, `Q6` -> `simp`, `Q7` -> `maint`, `none` -> `none`.

Write the resolved value back into the finding record so later steps read it.
Pass the resolved `Concerns` value to `isitabug` alongside the target, summary,
and evidence pointer. Then:

1. Apply the **sufficiently fishy** bar (`AGENTS-LOCAL.md` § Finding
   classification and routing). Purely stylistic, renaming, or formatting findings are
   False positives by construction — discard with a one-line note and do
   not call `isitabug`.

2. Call `isitabug` with the finding's target file, summary, analysis pointer,
   and resolved `Concerns`. For findings classified as Bug or Tooling bug,
   `isitabug` runs the worth-it gate (`method-isitabug.md` Step 7). The gate
   either keeps the `new-ticket` outcome (and stamps the concern labels) or,
   when the fix is not worth it, classifies the finding as YeahWeKnow and
   records it in the rr's `Known / Yeah-We-Know` section (no `accepted:` tag;
   see `tests-local/what-is-a-bug.md`).

3. Record the final outcome line (`isitabug(<target>): <outcome> — <pointer>`).

**Route by `Kind`.** A `Kind: design` finding is real but not broken: route it
through the tech-debt branch exactly as an improvement finding — `isitabug`
records it as Tech Debt (RR-TD by default, Ticketable-TD if it clears #484), or
Defer to an Investigation when a one-pass classification is not possible. It is
never a Bug or Tooling bug — a broken observation is recorded as `Kind: defect`
at analyse time, not here. `Kind: defect` and `Kind: improvement` route as
before.

**Every finding reaches an outcome line — none is left as a bare verdict.** The
soft buckets are where threads dangle: a Refactor routes to the rr, an
Investigation to a filed deferred-decision item. Recording either IS the action; "leave it open" is not an
outcome.

> **fixnow boundary.** `fixnow` is for local process gaps discovered
> during non-bug-hunt tasks (`AGENTS-LOCAL.md` § Fix small things now). Bug hunt
> findings are repo-tracked code or test quality issues. Route them through
> `isitabug` only: refactors to the refactor report, bugs and tooling bugs to
> board tickets. Do not route bug hunt findings through `fixnow`.

**Do not record this step's checkpoint until `validate_findings.py` exits 0**
and every finding has reached an outcome line. The validator is the seam's only
guard, and a bell rung over an unvalidated findings file certifies nothing: on
2026-07-18 a hunt ran through classify, report and tidy with its `F0` record
still carrying the `Concerns: ?` placeholder, because the checkpoint was never
tied to the gate. This is the same tie `method-bug-hunt-5-ticket.md` step 1
already uses for its terminal dispositions.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-4-classify --step "1 Triage"
```

### 2. Aggregate outcomes

Count by outcome and write the category totals to the findings file:

- **Bugs** — `new-ticket` with `Type=bug`
- **Tooling bugs** — `new-ticket` with `Type=tooling bug, Area=Tooling`
- **YeahWeKnow** — `yeahweknow` (real + broken + not worth fixing, in the rr's Known / Yeah-We-Know section)
- **Ticketable tech debt** — a `modify-rr` Refactor finding that the analyse step (`method-bug-hunt-3-analyse.md` step 8) classified as clearing the #484 bar (`doc/CONTRIBUTING.md § Principles`: Performance / Simplify / Maintainable) and worth a standalone ticket. `isitabug` still records it as a Refactor item in the rr; `method-bug-hunt-5-ticket.md` step 1 also files it, bundled per coherent unit. List these separately so step 5 has its filing set.
- **RR-TD (refactor-report-only)** — a `modify-rr` Refactor finding that does not clear the #484 bar, or a trivial qualifier that rides along with adjacent work: it stays in the report's Refactor section, not filed.
- **Investigations** — `defer` (Spem/investigate: `--type Spem --subtype investigate`)
- **False positives** — discarded in step 1, or `modify-rr` (False
  positive note)

Design-lens findings are not a separate count — they fold into Ticketable tech
debt or RR-TD by their `Qualifier`. Note the design subset parenthetically (for
example "Ticketable tech debt: 2 (1 design)") so a re-architecture proposal is
visible, not buried among line-level refactors.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-4-classify --from-step "1 Triage" --to-step "2 Aggregate"
```

### 3. Write category totals and update HANDOVER

Write the category totals to the findings file `temp/findings-<AGENT>.md` as a
`## Findings summary` block at the end of the file, after all `isitabug` outcome
lines. Use exactly these keys and the counts from step 2:

```text
## Findings summary

- Bugs: N
- Tooling bugs: N
- YeahWeKnow: N
- Ticketable-TD: N
- RR-TD: N
- Investigations: N
- False positives: N
```

`Bugs` and `Tooling bugs` are the board tickets of those types. `Ticketable-TD`
is the count of qualifying tech-debt findings filed as board tickets. `RR-TD` is
refactor-report-only tech debt. `Investigations` is deferred-decision Workbench
items created. `False positives` is findings discarded in step 1 plus false-
positive notes added to the rr.

In the handover, note any surprises and **report PCDs:** add a
*Potentially controversial decisions* block for borderline classification calls
(bug vs tech debt vs false positive) where a competent agent could reasonably
have differed — see AGENTS-LOCAL § Potentially controversial decisions.

Update Submethod timings: Classify timestamp.

The `## Findings summary` block is the machine-readable contract for
`method-bug-hunt-6-report.md` (report Summary) and `method-bug-hunt-7-tidy.md`
(stats and list reason). Do not record the checkpoint until it is written.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-4-classify --from-step "2 Aggregate" --to-step "3 Update HANDOVER"
```
