<!-- authoritative: true -->
<!-- canonical_source: wiki -->
<!-- last_reviewed: 2026-05-03 -->

> [!CAUTION]
> **Authoritative source.** This refactor report is maintained in the wiki. The agent reads this page directly. Edits here affect how the agent investigates and specifies tickets.

<div style="background-color: #fff8dc; padding: 12px; border-left: 4px solid #f0ad4e;">

**Why this matters:** If you find a bug, attack vector, or stale observation in this file, edit it here. The agent will see your changes on the next `specify` or `bug-hunt` session.

</div>

- **Generated:** 2026-05-10 09:18 local time
- **Updated:** 2026-05-16 17:01 local time
- **Commit:** 015f411
- **Target file hash:** 4ed669e206b985f333cfb115cf5559037a67e8a187e0fea8ab6f2641c7f7c473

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

**Location:** Lines 39--41.

```typescript

default:
  this.sfths = 0; // How did you get here??
  break;

```

An unknown duration string silently sets `sfths = 0`, which could cause notes to have zero length. Consider throwing an error or logging a warning.

### 3. `Component.toString()` is a placeholder

**Location:** Lines 89--91.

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
