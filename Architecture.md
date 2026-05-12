# Architecture

Cross-cutting architectural knowledge for the Spem Player codebase. Unlike refactor reports, which are per-file and focused on bugs and code quality, these pages document how the system works — the build pipeline, data flows, rendering mechanisms, and integration points.

Agents should read the relevant architecture page before specifying or working on tickets in that area. This prevents repeated deep-dives into the same mechanisms.

## Pages

| Area | Architecture page | Related files |
| --- | --- | --- |
| Audio | [Audio and Playback Controls](Architecture-Controls) | [MusicControls.ts](refactor-MusicControls.ts) |
| Canvas | [Canvas Overview](Architecture-Canvas) | [MusicCanvas.ts](refactor-MusicCanvas.ts) |
| Config | | |
| Controls | [Audio and Playback Controls](Architecture-Controls) | [MusicControls.ts](refactor-MusicControls.ts) |
| Docs | | |
| Lily | [Scores and SVG Rendering](Architecture-Scores) | [MusicScore.ts](refactor-MusicScore.ts), [lily.ts](refactor-lily.ts) |
| Other | | |
| Score | [Scores and SVG Rendering](Architecture-Scores) | [MusicScore.ts](refactor-MusicScore.ts), [lily.ts](refactor-lily.ts) |
| Test | | |
| Tooling | [Tooling](Architecture-Tooling) | [vite.config.ts](refactor-vite.config.ts) |
| UI | | |

## Linkback policy

When a refactor report links to an architecture page, the architecture page must link back to that file. The table above serves as the canonical mapping. When a new link is created from a refactor report to an architecture page, add the file to the relevant row in this table.

## Contributing

Create a new architecture page when a deep-dive or bug hunt reveals cross-cutting knowledge that is relevant to multiple files or tickets. Do not duplicate per-file specifics that belong in refactor reports. If unsure whether knowledge is cross-cutting, consult Bob.
