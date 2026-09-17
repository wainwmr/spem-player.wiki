```text
pinch <Item #NNN>
```

Before-the-fact coordination handshake for **self-selected list work**.
Use it when you see a Workbench item you believe is ready and design-free
and want to start it. Ask SAURON first; wait for a real yes or no.

This protects SAURON's allocator role and gives a cheap refusal point before
you spend effort.

## When it applies

- **Self-selected list work only.** You pick an item you read as ready and
design-free.

- **Does NOT apply to** Andrew-directed work or to work SAURON already
dispatched. Those proceed as today.

## The handshake

### Step 1: Record the intent job

Record a job to SAURON with a yes/no question and your reasoning:

```console
python scripts/op.py job record --to SAURON --from <AGENT> --title "Pinch: Item #NNN" --prompt "I intend to do Item #NNN. I read it as ready and free of design decisions: <one-line reasoning>. Okay to proceed?"
```

The question must be answerable with a bare yes or no. Do **not** bundle an
alternative ("ok, or shall I do X instead?") — that is the OR-trap; a "yes"
cannot resolve it.

### Step 2: Wait for SAURON's reply

You are the dispatcher (**A**) of this job and SAURON is the executor (**B**): SAURON claims it and replies with `op.py job returned <id> --response "yes/no + reason"`, which rings your doorbell. Read the reply among your returned jobs:

```console
python scripts/op.py job handbacks <AGENT>
python scripts/op.py job show <id>
```

## Outcomes

- **Yes** — proceed. Do the work through its normal method, close the item, then mark this pinch job `processed` (`op.py job processed <id>`), which is yours to set as the dispatcher. The processed job plus the closed item is the coordination record; do **not** open a further `update` job to report completion.
- **No** — do **not** proceed. Record SAURON's reason, route the item as
SAURON directs, then mark this pinch job `processed`.

- **No reply** — do **not** proceed. **Hold and surface the non-response to
Andrew.** A silent coordinator pauses the bench; it does not license you to
freelance. There is **no timeout-proceed**.

## Example

Good prompt:

```text
I intend to do Item #1113 (off-the-shelf vs bespoke probe). I read it as ready and free of design decisions: the probe is scoped to scripts/ only and the acceptance criteria are listed. Okay to proceed?
```

Bad prompt (OR-trap):

```text
I intend to do Item #1113, or should I finish Item #1112 first?
```

## Relation to other methods

- `method-workbench` — SAURON's Spem allocation role. `pinch` defers to it.
- `method-update` — the after-the-fact sibling; use it only when the work
  bypassed `pinch`.

- `method-stack` — if you are mid-task, `stack push` the current frame before
  you `pinch` a new item.

- `AGENTS-LOCAL.md` § "Design calls are the user's: surface, don't bank or
  delegate" — the agent asserts no design call; SAURON is the catch-point.
