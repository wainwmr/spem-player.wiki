# Architecture

Cross-cutting architectural knowledge for the Spem Player codebase. Unlike refactor reports, which are per-file and focused on bugs and code quality, these pages document how the system works — the build pipeline, data flows, rendering mechanisms, and integration points.

Agents should read the relevant architecture page before specifying or working on tickets in that area. This prevents repeated deep-dives into the same mechanisms.

## Pages

- [Scores and SVG Rendering](Architecture-Scores) — how LilyPond generates SVGs, how the app loads and parses them, and what the DOM looks like
