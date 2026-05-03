# Refactor Report: lily.ts

- **Generated:** 2026-05-02
- **Commit:** b01ef22
- **Target file hash:** 563676df86eb310b98f541a37b68531a6a6a17aa

## File Summary

`src/ts/lily.ts` (225 lines) parses LilyPond source into two data structures consumed by `MusicCanvas.ts`: `dict` (notes indexed by bar position) and `ranges` (singing ranges per choir/part). It uses an Ohm.js grammar (`ly-grammar.ohm`) to tokenise the LilyPond syntax and a semantics object to build `Note`, `Rest`, and `BarLine` instances from `music-classes.ts`.

**Architecture:**

- Module-level mutable globals: `dict`, `scores`, `ranges`, `barCount`, `semantics`, `lastNote`, `lastDuration`.
- `processLilypond()` is synchronous but triggers Vite `?raw` dynamic imports for SVG scores (indirectly, via `MusicCanvas.ts`).
- The parser is stateful: `lastNote` and `lastDuration` carry across semantic actions within a single parse.

**Key data structures:**

- `dict: Dictionary[][]` — sparse array (actually used with float keys) mapping bar position to arrays of `{c: choir, p: part, n: Note}`.
- `ranges: Range[][][]` — `ranges[choir][part]` = array of `{from, to}` singing ranges in bars.
- `scores: { [id: string]: Component[] }` — intermediate store mapping LilyPond variable names to parsed music arrays.

**Coverage:**

- 95.04% statements, 79.41% branches, 95.23% functions.
- Uncovered lines: 145-147 (`getFile`, dead code), 158 (`semantics` null guard), 164 (`result.failed()` error path).

**Test file:** `src/test/lily.test.ts` (4 tests, all pass, ~2s).

## Refactor Items

### 1. getFile() is dead code

Lines 144-148 define `getFile()`:

```typescript

async function getFile(filename: string): Promise<string> {
  const promise = await fetch(filename);
  const text = await promise.text();
  return text;
}

```

This function is exported in `exportedForTesting` but never called in production or tests. `processLilypond()` loads LilyPond via the `?raw` import at module load time (`import spem from '../lilypond/Hugh Keyte/spem.ly?raw'`).

**Recommended fix:** delete `getFile()` and remove it from `exportedForTesting`.

### 2. dict type is misleading

`dict` is declared as `Dictionary[][]` (line 13) but is used with float indices:

```typescript

dict[pos] = [];  // pos is a float like 1.5

```

In JavaScript, array indices must be integers; float keys become string properties on the array object. `dict.length` only counts integer indices, which is why the test `expect(dict.length).toBe(139)` passes even though `dict` contains entries at non-integer positions.

**Recommended fix:** change the type to `{ [position: number]: Dictionary[] }` or use a `Map<number, Dictionary[]>`.

### 3. Loose equality operators

`processLilypond()` uses loose equality in three places:

- Line 157: `if (!semantics)` — this is fine (null/undefined check).
- Line 163: `if (result.failed())` — explicit method call, fine.
- Line 189: `if (from == undefined)` — should be `=== undefined`.
- Line 193: `if (dict[pos] == undefined)` — should be `=== undefined` or `!dict[pos]`.

Loose equality can produce surprising results when `null` is involved.

**Recommended fix:** replace `== undefined` with `=== undefined` or use explicit null checks where both null and undefined are possible.

### 4. barCount calculation is confusing

Line 219:

```typescript

barCount = Math.floor(barCount) - 1;

```

`pos` starts at 1 (line 185) and accumulates duration in bars. After parsing all notes, `barCount` holds the maximum `pos` value. Subtracting 1 converts the 1-based end position to a 0-based bar count. This is non-obvious and brittle if the intro bar duration changes.

**Recommended fix:** add a comment explaining the conversion, or initialise `pos = 0` and adjust downstream consumers to expect 0-based positions.

## Investigation Items

### A. barCount off-by-one for different intro bar lengths

`pos` starts at 1 and the intro bar duration varies by recording (ALC: 2 beats = 0.5 bars; CotE: 4 beats = 1.0 bar). The `barCount` calculation subtracts 1 uniformly. If the LilyPond score contains a full intro bar (4 beats), the final `pos` is 141 and `barCount = 140`. If the score contains a half intro bar (2 beats), `pos = 140.5` and `barCount = 139`. `MusicControls.ts` uses `barCount` as the max bar input, so a discrepancy could allow or disallow the final bar depending on the score edition.

**What would confirm this:** inspect `barCount` after `processLilypond()` for both the `Hugh Keyte` and `OUP` editions. If they differ, the downstream code may handle bar 139 inconsistently.

### B. lastNote and lastDuration closure state

`setupLilypondParser()` declares `lastNote` and `lastDuration` as closure variables (line 43). If `setupLilypondParser()` is called multiple times (line 158), new closures are created, but the old `semantics` object retains the old closures. If parsing is interrupted or fails mid-way, the closure variables contain stale data that affects the next parse.

**What would confirm this:** write a probe that parses a snippet with a repeated note, then parses a different snippet starting with a repeated note (no explicit note before it). If the second parse uses the `lastNote` from the first parse, the closure state is leaking.

## Not Included

- Mechanical issues (var vs let, formatting) — Mark is handling via ESLint.
- Board ticket #100 (fraction denominator ignored) — tracked on the board.
- Bug #178 (`dict` accumulation) — tracked on the board.
