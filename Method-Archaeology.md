# Method: Archaeology

One engine: turn "what does history say?" into classified, dated evidence plus a
short interpretation. The design of record is the note on Workbench item #1272
(the spec it replaced, `spec-archaeology.md`, was deleted on 18 September 2026);
this file is the operator's procedure. It generalised the incidence-lens spec,
its first client, whose pilot facts the same note keeps.

## Invocation

```text
archaeology <question>
```

The question chooses the **shape**, not a fixed script. Two shapes:

- **Rate-shaped** (how often did X happen, when, did it stop): the full pipeline
  with a denominator. Serves incidence (nugget disposition), postmortem (Fred),
  bug evidence (`specify` / `isitabug` Q2), method reality-check (`scrutinise`),
  and judge tuning.
- **Provenance / audit** (what was said, when, why): narrative reconstruction, no
  denominator. Serves the provenance spotlight question, Andrew-direct ("when did
  we decide X, and why?"), and `audit` (one agent's run). These reuse T1 and T3
  but not the rate pipeline, because their unit of output is a thread, not a
  classified hit count.

Pick the shape from the question before touching a tool.

## Workspace

Read-mostly and **lockless**. A dispatched researcher writes the machine layer to
its OWN worktree scratch (`temp/archaeo/<job-id>.jsonl`) and attaches it with
`op.py job returned <id> --artefact <path>`; the dispatcher (TELE for the standing
research queue) verifies and homes both layers beside the note. A research job
makes no shared-file writes and inlines nothing (job 105 inlined 212 bites into a
handback because no transport existed; that does not scale).

## The toolkit

All three live in `~/.local/bin/` (cross-project); corpus paths are configured
locally. Run `--help` on each for the full flag set.

- **T1 `archaeo_extract.py`** -- producer-paired candidate extractor, with the T2
  echo-suppression pass inside it. Takes any term or pattern set (`--term`,
  repeatable, OR-ed; or `--terms-file`), an entry-kind scope (`--kind-scope
  tool_result` for incidence, `prompt-response` for provenance, `both`), and date
  bounds (`--since` / `--until`). Emits one JSONL hit per match plus a denominator
  sidecar (`<slug>.denominator.json`, carrying `at_risk_sessions`). Use
  `--fts-shortlist` to deep-read only the sessions the #1086 index shortlists
  (much cheaper; superset-safe for plain-literal terms).

  ```console
  python ~/.local/bin/archaeo_extract.py --term "<signature>" \
    --kind-scope tool_result --fts-shortlist --since <YYYY-MM-DD> --until <YYYY-MM-DD> \
    --nugget <name> --failure-mode <hard-exit|masked-error|conduct|rare-external> \
    --out temp/archaeo --slug <slug>
  ```

- **T3 `archaeo_dates.py`** -- landing dates from git, one per **distinct
  phrasing** (a reworded rule silently erases its earlier in-force period if you
  date only the current wording; job 105's rule had 169 of 212 bites before its
  rewording). Returns first- and last-touch per phrasing, a `predates_corpus`
  flag, and a `confidence` note (documented date vs runtime switch). Dating a
  phrase's first or last appearance in **conversation** is not a separate tool: it
  is the min and max `ts_epoch` in T1's output with `--kind-scope prompt-response`.

  ```console
  python ~/.local/bin/archaeo_dates.py --phrase "<wording>" [--phrase "<older wording>"] \
    --fix-phrase "<fix wording>" --repo spem-tools --json
  ```

- **T4 `archaeo_denom.py`** -- windowed session-count denominators from the FTS
  index (`search_index.py`, canonical), which is what turns a raw count into a
  rate. Per ISO-week (or `month` / `day`, UTC) bucket it reports the **fleet**
  (every distinct session active in the bucket) and, given T1's sidecar via
  `--at-risk-file`, the **at-risk** producer-bound set, both labelled. It
  reconciles T1's session hashes against the index and reports any it cannot place
  (`at_risk_unmatched`); the raw store over-includes by ~2.5x and is not read.

  T1 currently enumerates Claude and Kimi sessions only. T4's search-index
  fleet denominator also includes Kimi Code, Copilot and Codex. Until T1 can scan
  those formats, do not describe T1 hits divided by T4's fleet count as
  a fleet rate. Report the numerator's format scope and the at-risk
  denominator, and mark any all-agent rate unmeasured.

  ```console
  python ~/.local/bin/archaeo_denom.py --since <YYYY-MM-DD> --until <YYYY-MM-DD> \
    --bucket week --at-risk-file temp/archaeo/<slug>.denominator.json [--json]
  ```

## Shape 1: the rate-shaped pipeline

Judgement lives in steps 2 and 4; everything else is mechanical.

### 1. Scout

Cheap index queries first. Write the search plan (variants, terms, exclusions,
date bounds) and record a hit count that sizes the job: a low-hit target is a
minutes-long job. The window you record here is the default for every later step.

### 2. Extract (T1)

Run T1 over the corpora for the planned terms and kind-scope, to `temp/archaeo`.
Keep both outputs: the hits JSONL and the `.denominator.json` sidecar. The header
row records the corpora scanned AND skipped, the failure mode, and the toolkit
version: read it, and name in your note anything the scan could not see.

### 3. Classify

A mechanical pre-class plus a judged pass over the residue. The
mechanical/judged split follows the **failure mode**: a hard-exit signature
(non-zero exit, error in output) pre-classes cleanly with a small residue; a
masked error (clean exit, wrong content) is mostly judge work; a conduct rule with
no signature is judge-only. Keep both the machine class (`pre_class`) and the
final class (`class`) so the overrule rate stays measurable. T2's re-print
suppression is not optional: the estate's own audit and archaeology tools
re-surface historical bite strings as tool output, so without it every run mints
phantom live bites (seven of job 105's eight citations were exactly this).

### 4. Aggregate and interpret (T3 + T4)

Date the rule's landings with T3 (every distinct phrasing, plus any fix phrase).
Get the per-bucket denominators with T4, passing T1's sidecar as `--at-risk-file`
so the at-risk rate is available alongside the fleet rate. Split the counts around
the landing and fix dates, and run the plus-or-minus-a-day boundary sensitivity
check. Then write the verdict: the researcher's window holds conclusions, not
corpora. History counts **bites** well and **saves** poorly (silent compliance
leaves no marker), so rule on incidence, never on obedience.

## Shape 2: provenance / audit (the cousins)

No denominator, so no T4. Provenance reconstructs the thread: T1 with
`--kind-scope prompt-response` over the phrase gives the conversation's min/max
timestamps and the turns; T3 gives the git landing. Assemble the originating
conversation, its refinements, and the decisions worth arguing to reopen. You may
argue that case as hard as the evidence supports; you may not settle it, because
the record changes only on Andrew's ruling. `audit` scopes T1 to a single session
for per-run judgement.

## Output

- **Machine layer**: the classified-hits JSONL, every hit, led by the run-metadata
  header row (the no-silent-caps manifest).
- **Denominator sidecar**: T1's per-run sidecar for the at-risk set, plus T4's
  windowed fleet/at-risk table. Without it a consumer rebuilds counts but not
  rates, and rates are the headline.
- **Human layer**: the interpretation note,
  `tests-local/research-<question>-<slug>.md`.
- **Transport**: the § Workspace artefact hand-off; TELE homes both layers beside
  the note.

## Known limits

- Silent failures and redirected-never-read bites are invisible to tool-result
  scans; each run says what its scan cannot see.
- Historical agent identity is weak (old Kimi sessions collapse to
  `kimi-family`); the JSONL stores the session hash and resolver version so a
  future hash-to-agent map re-attributes without re-searching.
- Every run names its unscanned corpora, in the header row and the note.

## Worked shake-out (2026-07-15, the toolkit-completion runs)

- **Incidence**: the amp-separator signature (`is not a valid statement
  separator`, `--kind-scope tool_result`, June-to-mid-July) returned 12 live
  bites, 6 citations, 3 ambiguous over 124 sessions. Feeding T1's sidecar to T4
  reconciled all 11 at-risk hashes against the index (`at_risk_unmatched` 0) and
  placed them in the W23 (4) and W28 (7) buckets. T1's raw fleet (836) and T4's
  canonical index fleet (761) diverged ~10% over the same window, which is why the
  toolkit designates T4 canonical.
- **Provenance**: T3 dated `sharpen-then-run` to a first touch of 2026-06-18
  (documented confidence, 295 touches). An absent phrase returns a clean
  `found: false`. T3's git pickaxe cost scales with phrase count and history
  depth, so bound the phrase set or raise the caller's timeout on a wide run.
