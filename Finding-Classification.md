# Finding Classification

Canonical 5-bucket definitions for the v3 bug hunt method. Referenced by
`method-bug-hunt-4-classify.md`. All classification decisions map to exactly one bucket.

## The 5 Buckets

### Bug

A reproducible failure that a user can encounter during normal use of the
application. The symptom is observable without reading source code.

**Canonical definition:** See `AGENTS-LOCAL.md`, Issues vs Tickets > Bug definition.

**Disposition:** Create a board ticket. Use the 11-section specification template.

**Examples:**

- Audio does not start when the user clicks Play
- The wrong bar is highlighted after seeking
- A choir label displays as `undefined`

### Tooling Bug

A current breakage in the build pipeline, test runner, or CI workflow. The
application itself may work, but the development process is broken right now.

**Disposition:** Create a board ticket.

**Examples:**

- `npm run build` fails on a clean checkout
- A Playwright test hangs indefinitely on CI
- `build/buildScores.mjs` produces malformed SVG output

### Refactor

A code quality issue with no current user-visible impact. The code works as
intended but is fragile, unclear, or inconsistent with project conventions.

**Disposition:** Add to the refactor report (`wiki/refactor-<file>.md`), section
"Refactor items". Do not ticket unless scope warrants it.

**Examples:**

- A function is 200 lines and could be split
- A magic number with no explanatory name
- Inconsistent naming convention within a module

### Investigation

A finding that is suspicious but unconfirmed. The code might be wrong, or there
might be a constraint that makes it correct. Resolution requires further evidence.

**Disposition:** Add to the refactor report, section "Investigation items". Create
a Workbench item (Spem type) to track it across sessions.

**Examples:**

- An off-by-one that appears wrong but could be intentional
- A timeout value with no documented rationale
- An event listener that appears to be registered multiple times

### False Positive

A finding that on closer inspection is not a problem. This includes all
mechanical style issues caught by automated tooling (see ESLint/Prettier rule
below).

**Disposition:** Discard with a one-line note. Do not add to the report.

## ESLint and Prettier Exclusion

Mechanical style issues flagged by ESLint or Prettier are **always** false
positives, regardless of file type or severity level reported by the linter.

This rule applies to:

- Unused variable warnings where the variable is intentionally present
  (e.g. `exportedForTesting`)
- Import order violations
- Line length, trailing whitespace, quote style
- Any finding that `npm run lint:fix` or `npm run format` would auto-correct

**Rationale:** The zero-warnings ESLint policy and format-check in `npm run build`
mean that any linter issue either (a) already has a ticket, or (b) is suppressed
intentionally. Re-reporting them as findings adds noise without value.

**Exception:** If ESLint reports a *logic* error (e.g. a rule that detects
unreachable code or incorrect async usage), classify it as Bug or Refactor on
its merits, not as a linter finding.

## Decision Guide

```text
Is it currently breaking something the user can observe?
  Yes → Bug

Is it currently breaking the build, tests, or CI?
  Yes → Tooling Bug

Is it wrong but works for now, and you are confident?
  Yes → Refactor

Is it suspicious but you cannot confirm without more evidence?
  Yes → Investigation

Is it a linter/formatter complaint, or is it actually fine on reflection?
  Yes → False Positive
```

## Bob Consultation

Classification disputes go to Bob. The developer presents the finding and
proposed bucket; Bob challenges from the user perspective. If Bob cannot
reproduce a symptom from the description, it is not a Bug. If Bob would not
notice it, it is Refactor or lower.

See `method-bug-hunt-4-classify.md` for the full Bob dialogue protocol.
