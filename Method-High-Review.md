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

Not a reason for `high`: dependency sequencing, which a native blockedBy
enforces. Within the sweep a `high` parked ticket jumps the unpark queue ahead
of board position regardless of throttle (Item #1135, "high means high"); that
is criterion 1 working, not a licence to use the label as an ordering tool.
Board position remains the tiebreaker within a tier.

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
