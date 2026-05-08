- **Generated:** 2026-05-03
- **Commit:** 2e55307be43d97e459a308f36b9c404cd839261c
- **Target file hash:** 33eef7b5f2ad28449853d963a0fd5086bf1fce1f94f7c762d5399167963259a9

## File

`src/ts/music-classes.ts` (161 lines)

## Coverage

- Statements: 96.4% (53/55)
- Branches: 75% (15/20)
- Functions: 100% (12/12)
- Lines: 96.4% (53/55)

## Bugs Found

0 bugs.

## Refactor Opportunities

### 1. `Note` constructor sets `duration` twice

**Location:** Lines 118 and 122.

```typescript

super(duration);       // sets this.duration = duration
this.duration = duration;  // redundant

```

Remove the redundant assignment.

### 2. `Duration` default case is a silent fallback

**Location:** Lines 39–41.

```typescript

default:
  this.sfths = 0; // How did you get here??
  break;

```

An unknown duration string silently sets `sfths = 0`, which could cause notes to have zero length. Consider throwing an error or logging a warning.

### 3. `Component.toString()` is a placeholder

**Location:** Lines 89–91.

```typescript

toString() {
  return "huh";
}

```

This default implementation is unhelpful if called on a base `Component`. Consider making it abstract or returning the class name.

### 4. `Duration` constructor parameters lack types

**Location:** Line 7.

```typescript

constructor(duration = "", dotted = "", multiplier = 1) {

```

Parameters are implicitly typed as `string` and `number`, but explicit types would improve readability.
