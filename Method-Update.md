```text
update
```

After-the-fact coordination report for **completed work that bypassed SAURON's
allocation but bears on what he is coordinating**. You have already done the
work; `update` tells SAURON so he can fold it into his lists and assess
follow-ups. It is **non-blocking**: fire it and move on; SAURON processes it
asynchronously.

It is the after-the-fact sibling of `pinch`. Where `pinch` asks **before**
self-selected work and waits, `update` reports **after** work that never went
through allocation at all.

## When it applies

Use `update` when the work legitimately never passed through `pinch`:

- **Andrew-directed work.** His allocation outranks SAURON's, so you did not
  pinch — but the work touches SAURON's domain and he needs to know.
- **Emergent, apply-now, or discovery** done in-flight. You took no list item, so
  there was nothing to pinch, but the result bears on coordination.

It does **not** apply to:

- **Self-selected list work** — that is `pinch`, before the fact.
- **Work SAURON already dispatched** — the normal hand-back
  (`op.py job returned`) covers it; do not double-report.

## The pair

- `pinch` — ask **before**, **blocking**. Wait for a real yes or no; a
  no-reply holds, it does not license you to proceed.
- `update` — tell **after**, **non-blocking**. The work is done; report it and
  carry on.

Together they channel the AGENTS-LOCAL rule "surface the decision before,
report the judgement after": `pinch` is the surface-before, `update` is the
report-after (the PCD made into a channel).

## How to report

One command records the report and rings SAURON's wake doorbell:

```console
python scripts/op.py job update --coordinator SAURON --from <AGENT> --prompt "<what I did, and why it bears on you>" --response "<result / evidence / suggested follow-ups>"
```

- `--prompt` is what you did and why it touches SAURON's coordination;
  `--response` carries the result, the evidence, and any follow-ups you see.
- Under the hood the report is a job born straight to `returned` — there is no
  fresh or running state, because there is no work for SAURON to run — so it
  lands in `op.py job handbacks SAURON` as read-and-process, not as a fresh job
  to allocate.
- It writes **no `job_stats` row**: an update has no runway cost to sample, so
  it must not pollute the cost-calibration table.

## The noise bar

The test is **"would this change what SAURON does next?"** Report only work that
bears on his coordination — a finding that reshuffles the backlog, a fix that
unblocks another item, a discovery that changes an allocation. Routine progress
is not an update. A channel that fills with chatter gets ignored, and the
signal is lost with the noise.

## What SAURON does with it

He reads the report from `op.py job handbacks SAURON`, updates his lists,
assesses any follow-ups, and marks it `processed`. You do not wait for any of
this; `update` is fire-and-forget.

## Relation to other methods

- `tests-local/method-pinch.md` — the before-the-fact, blocking sibling.
- `tests-local/method-workbench.md` — SAURON's Spem allocation role, which both
  methods serve.
- `AGENTS-LOCAL.md` § "Working a dispatched job" — for work SAURON **did**
  dispatch, use the normal hand-back, not `update`.
- `AGENTS-LOCAL.md` § "Design calls are the user's: surface, don't bank or
  delegate" — `update` is the report-after half; `pinch` the surface-before
  half.
