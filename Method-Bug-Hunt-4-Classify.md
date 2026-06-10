# Method: Bug Hunt — 4 Classify

In-line triage via `isitabug`. Routes every finding to its canonical home.
Updates HANDOVER with aggregated outcome counts.

## Steps

### 1. Triage each finding

For each finding from the analyse step:

1. Apply the **sufficiently fishy** bar (`AGENTS-LOCAL.md` § When to call
   `isitabug`). Purely stylistic, renaming, or formatting findings are
   False positives by construction — discard with a one-line note and do
   not call `isitabug`.

2. Call `isitabug` with the finding's target file, summary, and analysis
   pointer.

3. Record the outcome line (`isitabug(<target>): <outcome> — <pointer>`).

> **fixnow boundary.** `fixnow` is for local process gaps discovered
> during non-bug-hunt tasks (`AGENTS-LOCAL.md` § Fix small things now). Bug hunt
> findings are repo-tracked code or test quality issues. Route them through
> `isitabug` only: refactors to the refactor report, bugs and tooling bugs to
> board tickets. Do not route bug hunt findings through `fixnow`.

### 2. Aggregate outcomes

Count by outcome for the HANDOVER Findings block:

- **Bugs** — `new-ticket` with `Type=bug`
- **Tooling bugs** — `new-ticket` with `Type=tooling bug, Area=Tooling`
- **Refactor items** — `modify-rr` (Refactor section)
- **Investigations** — `defer` (`subtype=check`)
- **False positives** — discarded in step 1, or `modify-rr` (False
  positive note)

### 3. Update HANDOVER

Fill in counts and note any surprises.

Update Submethod timings: Classify timestamp.
