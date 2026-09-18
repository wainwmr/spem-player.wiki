# Method: Ensure Board Fields

Sub-method: ensure a board item has Type, Area, and Difficulty populated.
Called by `method-work`, `method-specify`, and `method-ticket`; not a user command.

**Writing `Type: X` in the issue body does not set the field.** The Project
field is separate metadata; this step sets and verifies the actual field.

## Steps

1. Check current fields.

   ```console
   python scripts/populate_board_fields.py <issue-number> --dry-run
   ```

   Note which of Type, Area, Difficulty are missing.

2. If all fields are set, stop.

3. Infer missing values from context.

   Read the ticket title, body, specification comment, and affected files.
   Use these heuristics:

   - **Type**
     - `bug` — user-facing defect, broken now: crash, incorrect behaviour, performance problem
     - `tooling bug` — defect in repo-tracked build scripts, test harness, CI, or dev tooling, broken now; not user-facing
     - `feature` — new capability, user-facing enhancement. **Set this only for a
       ticket filed through the approval flow** (`ticket --type feature`, then Andrew's
       `approved` label). Re-Typing an existing ticket to `feature` switches off the
       six-bucket gate that would otherwise recommend closing it when stale, so it can
       never be worked *and* never be recommended-closed. See the note on Workbench item #1295 (D0, D12; the spec is deleted).
     - `tech debt` — structural or maintenance improvement; works but suboptimal. Not a bug, not a tooling bug

   - **Area**
     - Map from files affected (the list below is the file->Area heuristic):
       - UI components, icons, SVG → UI
       - MusicScore, score rendering → Score
       - MusicCanvas, canvas rendering → Canvas
       - MusicControls, audio playback → Controls
       - LilyPond parsing, grammar → Lily
       - config.ts, spem.json → Config
       - Test files, test infrastructure → Test
       - Build scripts, CI, linting → Tooling
       - Audio files, sync logic → Audio
       - Documentation, markdown → Docs
       - None of the above → Other

   - **Difficulty**
     - `XS` — text fix, config change, single-line correction, no tests needed
     - `S` — single-file fix with tests, or small multi-file change with clear boundaries
     - `M` — architectural change, cross-component coordination, or significant test expansion
     - `L` — new subsystem, large refactor, or extensive e2e coverage

4. Consult Bob if uncertain.

   If two areas seem equally valid, or the scope straddles S/M, Bob gives a recommendation on the most appropriate field values.

   The agent translates Bob's recommendations into concrete actions mapped to subsequent steps:
   - Field value recommendation → exact values for Type, Area, or Difficulty (feeds Step 5: apply values).

   The agent verifies that every topic Bob advised on has a corresponding concrete action, optionally jotting the mapping as a continuity note (the handover is optional jotting, never required state), and then proceeds with Step 5.

5. Apply values.

   ```console
   python scripts/populate_board_fields.py <issue-number> --type <bug|tooling bug|feature|tech debt> --area <area> --difficulty <XS|S|M|L>
   ```

   Only pass flags for fields that are actually missing. The script leaves already-populated fields unchanged.

6. Verify the fields are actually set (gate).

   ```console
   python scripts/populate_board_fields.py <issue-number> --verify
   ```

   This is a read-only assertion on the Project fields, not the issue body. A
   non-zero exit is a **gate failure**: the script prints `missing: <fields>`.
   Do **not** report this method complete while it fails — return to Step 3,
   set the named field(s) via Step 5, and re-run `--verify` until it exits 0.
   Verifying the field rather than the paperwork is the point: an issue body
   that says `Type: bug` can coexist with an unset Type field.

7. Report what was set and why.
