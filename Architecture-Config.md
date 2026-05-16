# Architecture — Config

- **Generated:** 2026-05-16 (stub)
- **Updated:** 2026-05-16
- **Commit:** _stub — to be populated by first bug-hunt covering these files_

This page documents the Spem Player's runtime configuration and shared application state. It is the canonical reference for any ticket touching `spem.json`, the `State` interface, or bar-time mappings.

## Overview

_(stub — populated by bug-hunt sessions)_

## Files in scope

- `public/spem.json` — runtime config: choir count, parts, tempo, `intro_beats` per recording.
- `public/site.webmanifest` — PWA manifest.
- `src/ts/common.ts` — `State` interface and shared types consumed by all custom elements.
- `src/ts/config.ts` — `bartime` / `barno` arrays mapping audio time ↔ bar number per recording; tempo calculations.

## Data flow

_(stub — populated by bug-hunt sessions)_

## Known fragility

_(stub — populated by bug-hunt sessions)_

## Cross-cutting interactions

_(stub — populated by bug-hunt sessions)_
