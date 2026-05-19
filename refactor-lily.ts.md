- **Generated:** 2026-05-10 09:18 UTC
- **Updated:** 2026-05-16 17:01 local time
- **Commit:** 015f411
- **Target file hash:** 676e2cc9b7932e569a5ad55afab3362b3a86979747fa54a48366fac03fdd76b1

## File-level summary

`src/ts/lily.ts` (230 lines) parses LilyPond source into two data structures consumed by `MusicCanvas.ts`: `dict` (notes indexed by bar position) and `ranges` (singing ranges per choir/part). It uses an Ohm.js grammar (`ly-grammar.ohm`) to tokenise the LilyPond syntax and a semantics object to build `Note`, `Rest`, and `BarLine` instances from `music-classes.ts`.

**Architecture:**

- Module-level mutable globals: `dict`, `scores`, `ranges`, `barCount`, `semantics`, `lastNote`, `lastDuration`.
- `processLilypond()` is synchronous but triggers Vite `?raw` dynamic imports for SVG scores (indirectly, via `MusicCanvas.ts`).
- The parser is stateful: `lastNote` and `lastDuration` carry across semantic actions within a single parse.

**Key data structures:**

- `dict: Dictionary[][]` — sparse array (actually used with float keys) mapping bar position to arrays of `{c: choir, p: part, n: Note}`.
- `ranges: Range[][][]` — `ranges[choir][part]` = array of `{from, to}` singing ranges in bars.
- `scores: { [id: string]: Component[] }` — intermediate store mapping LilyPond variable names to parsed music arrays.

## Code character

Moderate error proneness for a parser module. The dominant risk categories are:

- **Global mutable state:** `dict`, `scores`, `ranges`, and `semantics` are module-level variables that accumulate or persist across calls.
- **Grammar fragility:** The Ohm grammar covers only a subset of LilyPond. Any syntax in the source file that falls outside this subset causes a failed match, which is logged but not handled.
- **Stateful parser closures:** `lastNote` and `lastDuration` are captured in closures. Reusing the same `semantics` object across parses risks stale state bleeding between calls.

Emotional indicators: one HACK (line 128) and one console.error (line 168). No commented-out code. One dead function (`getFile`).

## Markers and attack vectors

- **Mapped:** None.
- **Unmapped markers:** None.
- **Placeholder:** None.
- **Dict accumulation:** `processLilypond()` pushes into `dict` without clearing it first. Attack vector: call `processLilypond()` twice and observe the total entry count doubles (confirmed: 9,314 entries after first call, 18,628 after second).
- **Failed parse continuation:** `lyGrammar.match(spem)` failure is logged but execution continues to `semantics(result).parse()`, which will throw or produce garbage on a failed match. Attack vector: corrupt the `spem` string and observe the behaviour.
- **Stale parser state:** `semantics` is reused across calls. `lastNote` and `lastDuration` retain values from the end of the previous parse. Attack vector: parse a file ending with a quarter note, then parse a file whose first note has no explicit duration; observe that the stale quarter-note duration is used.
- **Repeated note undefined lastNote:** `repeatedNote` accesses `lastNote.notename` without checking whether `lastNote` has been initialised. Attack vector: parse a LilyPond snippet whose first component is a repeated note (no preceding explicit note).

## Test coverage

- **File:** `src/test/lily.test.ts`
- **Status:** 4 tests pass (~2.5s, dominated by `processLilypond`).
- **Coverage:** Statements 95.8%, Branches 85.13%, Functions 96%, Lines 95.39%.
- **Uncovered lines:** 150–152 (`getFile`, dead code), 162 (`semantics` null guard), 168 (`result.failed()` error path).

**Must test:**

- `processLilypond()` called twice to verify dict accumulation (#178).
- Corrupted LilyPond input to verify graceful failure handling.

**Should test:**

- `romanise()` edge cases (0, negative, very large numbers).
- `repeatedNote` as the first component in a score.

**Skip:**

- `getFile()` — dead code, unused.
- `durationScaled` with fraction multiplier — now tested (PR #275).

## Call frequency

- `setupLilypondParser()` — once at module load time, and again only if `semantics` is falsy.
- `processLilypond()` — once during application bootstrap (called from `index.ts`). Never called again in normal operation, which is why the dict accumulation bug is latent rather than user-visible.
- `romanise()` — only in tests.
- `getFile()` — never called.

## Refactor items

### 1. getFile() is dead code

**Location:** Lines 149–153.

This function is exported in `exportedForTesting` but never called in production or tests. `processLilypond()` loads LilyPond via the `?raw` import at module load time.

**Recommended fix:** delete `getFile()` and remove it from `exportedForTesting`.

### 2. dict type is misleading

**Location:** Line 13.

`dict` is declared as `Dictionary[][]` but is used with float indices. In JavaScript, array indices must be integers; float keys become string properties on the array object. `dict.length` only counts integer indices.

**Recommended fix:** change the type to `{ [position: number]: Dictionary[] }` or use a `Map<number, Dictionary[]>`.

### 3. Loose equality operators

**Location:** Lines 59, 197.

Uses `== undefined` instead of `=== undefined` or explicit null checks.

**Recommended fix:** replace `== undefined` with `=== undefined` or use explicit null checks where both null and undefined are possible.

### 4. barCount calculation is confusing

**Location:** Line 222.

```typescript
barCount = Math.floor(barCount) - 1;
```

`pos` starts at 1 and accumulates duration in bars. After parsing all notes, `barCount` holds the maximum `pos` value. Subtracting 1 converts the 1-based end position to a 0-based bar count. This is non-obvious and brittle if the intro bar duration changes.

**Recommended fix:** add a comment explaining the conversion, or initialise `pos = 0` and adjust downstream consumers to expect 0-based positions.

### 5. processLilypond() should abort on parse failure

**Location:** Lines 166–169.

If `lyGrammar.match(spem)` fails, the code logs an error but continues to call `semantics(result).parse()`, which will throw on a failed match.

**Recommended fix:** return early after logging the error, or throw a descriptive exception.

### 6. processLilypond() should clear dict before repopulating

**Location:** Lines 160–222.

`dict` is not cleared at the start of `processLilypond()`. Repeated calls double the entry count.

**Recommended fix:** add `dict.length = 0;` (or `dict = []` if the type is changed) at the top of the function.

## Investigation items

### A. barCount off-by-one for different intro bar lengths

**Investigation document:** `scripts/investigations/lily.ts-barcount-off-by-one-for-different-intro-bar-lengths.md` (status: unprocessed)

`pos` starts at 1 and the intro bar duration varies by recording. The `barCount` calculation subtracts 1 uniformly. If the score contains a full intro bar (4 beats), the final `pos` is higher than if it contains a half intro bar (2 beats). `MusicControls.ts` uses `barCount` as the max bar input, so a discrepancy could allow or disallow the final bar depending on the score edition. Current measured `barCount` is 138.

**What would confirm this:** inspect `barCount` after `processLilypond()` for both the `Hugh Keyte` and `OUP` editions. If they differ, the downstream code may handle bar 139 inconsistently.

### B. lastNote and lastDuration closure state

**Investigation document:** `scripts/investigations/lily.ts-lastnote-and-lastduration-closure-state.md` (status: unprocessed)

`setupLilypondParser()` declares `lastNote` and `lastDuration` as closure variables. If parsing is interrupted or fails mid-way, the closure variables contain stale data that affects the next parse. Because `semantics` is reused across calls, a second invocation of `processLilypond()` retains the `lastNote`/`lastDuration` values from the end of the first parse.

**What would confirm this:** write a probe that parses a snippet ending with a long note, then parses a new snippet whose first note lacks an explicit duration. If the second parse uses the long note's duration, the closure state is leaking.

## Already tracked

- **[#100](https://github.com/wainwmr/spem-player/issues/100)** — HACK: fraction denominator is ignored in LilyPond parsing. **Fixed in PR [#275](https://github.com/wainwmr/spem-player/pull/275).**
- **[#178](https://github.com/wainwmr/spem-player/issues/178)** — `processLilypond()` accumulates duplicate entries in `dict` on repeated calls.
- Workbench #54 — barCount off-by-one for different intro bar lengths
- Workbench #55 — lastNote and lastDuration closure state
