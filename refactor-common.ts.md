# Refactor Report: common.ts

- **Generated:** 2026-05-03
- **Commit:** 97a6aa2
- **Target file hash:** 9cf290c2bc979d53e5efdcc064d37f752303a53d

## File

`src/ts/common.ts` (118 lines)

## Coverage

- Statements: 95.2% (20/21)
- Branches: 54.5% (6/11)
- Functions: 100% (9/9)
- Lines: 95.2% (20/21)

## Bugs Found

0 new bugs. Boundary fallback in `getBarFromTime`/`getTimeFromBar` already ticketed as #176.

## Refactor Opportunities

### 1. `toNum()` uses truthy check on `max`

**Location:** Line 85.

```typescript

if (max) nums = Math.min(Math.max(0, nums), max);

```

If `max = 0`, the condition is falsy and no clamping occurs, even though the intended range is `[0, 0]`. Use `max !== undefined` instead.

### 2. `HDSQTIME` rounding hack

**Location:** Line 86.

```typescript

return integer ? Math.floor(nums + HDSQTIME) : nums;

```

Adding `0.05` before flooring is an unusual rounding mechanism. Document why this is needed (musical timing rounding?) or replace with standard `Math.round()` if equivalent.

### 3. `colors()` default colors incomplete

**Location:** Lines 43–48.

```typescript

const defaultColors: Colors = {
  background: "hsl(210, 65%, 100%);",
  highlight: "hsl(210, 65%, 90%);",
  scoreHighlight: "hsl(210, 65%, 90%);",
  choir: [360],
};

```

The default `choir` array has only one hue, but the app expects 8. If CSS custom properties are missing (e.g., in tests), `colors().choir[c]` returns `undefined` for `c > 0`. Provide a full array of 8 default hues.

### 4. `colors()` reads fixed number of hues

**Location:** Lines 63–72.

The function manually reads 8 CSS custom properties (`--color-c1` through `--color-c8`). This is brittle if the number of choirs changes. Use a loop based on `config.choirs[0].length`.

### 5. `getBarFromTime()` uses loose equality

**Location:** Line 91.

Already covered by #176. The boundary fallback at exact boundary times returns 0 instead of the correct bar.
