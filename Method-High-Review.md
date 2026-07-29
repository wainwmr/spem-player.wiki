# Method: High Review

```text
high-review
```

Review the board's `high` labels against the ratified criteria, so the label
stays scarce and meaningful. Criteria ratified by Andrew (Telegram DM,
2026-07-16); first applied that evening (highs went from four to three).

## Criteria

A ticket earns `high` if it meets either:

1. **Wanted out fast.** A user, Mark, or Andrew really wants it released
   quickly, for any reason or none. Normally a very small subset.
2. **Makes our life easier.** It fixes a bug that hurts us, or improves our
   automation. The severity classes (security, data loss, crash) are not
   automatic highs: they are rare here, criterion 1 covers one when it
   matters, and with few users, easing our own work counts for a lot.

`high` does affect order: a `high` parked ticket jumps the unpark queue ahead
of board position, regardless of throttle (Item #1135). That is criterion 1 in
action, and it is fine.

What `high` is not the tool for is **sequencing a dependency**. If ticket A
must land before ticket B, do not reach for `high` to force it: set
`op.py block B --by A`, which the publish gate enforces. `high` is an urgency
signal, not an order, so it cannot express "A before B" and using it that way
neither guarantees the sequence nor leaves the label scarce. A plain preference
between two independent tickets is board position, not `high`.

Scarcity is load-bearing: the publish likelihood gate compares a `high`
candidate only against in-review and other `high` tickets, so every extra
`high` weakens that comparison.

## Steps

1. List open tickets carrying `high` (a perseus board read).
2. Judge each against the two criteria: keep or drop, one line of reason.
3. Scan the rest of the board for add-candidates, criterion 2 especially
   (tooling bugs that hurt us).
4. Propose the full change set to Andrew, one line per ticket. A thumb
   applies all of it; he may differ per line. Apply via `op.py issue-label`.
5. Report the final `high` set.

## Notes

- Read-mostly; no workspace lock (label edits go through `issue-label`,
  which clears the board cache itself).
- Run when the label set looks stale, when criteria change, or roughly
  whenever the board's priorities have visibly moved.
