Use this template for architectural and design-decision tickets of any Difficulty (**XS** through **L**). These include repository restructuring, build pipeline changes, technology choices, dependency migrations, configuration overhauls, and editorial decisions about data ownership. The template is sized to the decision: an XS config change needs a brief Options Considered section; an L repository split needs full detail.

**Platform note (GitHub issues):** Use the Title section to update the issue title field (`gh issue edit --title`). If the title was changed during specification, add a `1. Original title` section in the body quoting the original title. If the title is unchanged, omit section 1 entirely and start with section 2.

## Required Sections

1. **Title.** One sentence, twelve words or less. Distinctive. Say what IS being decided or changed.

2. **Description** — the architectural tension or design question. Why does this decision matter? Include the maintainer-visible symptom or risk first, in the first paragraph.

3. **Current State Evidence** — concrete facts that demonstrate the problem. This replaces the bug-report "Steps to Reproduce" section. Include:
   - Exact file paths, directory sizes, or repository metrics.
   - Dependency counts, build times, or CI step durations where relevant.
   - Excerpts from configuration files or documentation that show the outdated or risky pattern.
   - For small decisions, a single directory listing or config excerpt is enough. For large decisions, include a full inventory.

4. **Root Cause** — why the current state is problematic. If the root cause is uncertain after reasonable investigation, say so and list the hypotheses. Distinguish between "this is broken" (a bug) and "this creates risk or friction" (an architectural tension).

5. **Scope** — what is in scope for this decision and what is explicitly deferred to a follow-up. Be specific about boundaries. For example, if the ticket is about splitting a repository, state whether CI migration, documentation updates, and consumer notification are in scope or out of scope.

6. **Options Considered** — list the plausible approaches, even the ones you rejected. For each option, state:
   - **Approach:** one-sentence description.
   - **Pros:** what this option achieves.
   - **Cons:** what this option costs or risks.
   - **Verdict:** accepted, rejected, or deferred. If rejected, state why.

   For an **XS** decision, two or three options with one-line pros and cons are sufficient. For an **L** decision, include every plausible alternative and explain the trade-offs in depth.

7. **Recommended Fix** — the chosen option, described step by step with file names, commands, and configuration changes. A developer should be able to start implementing from this section alone. If the decision is complex, break this into phases (e.g., Phase 1: create new repo; Phase 2: migrate source; Phase 3: update consumers).

8. **Test Plan** — how to verify that the decision is correct and that the implementation works. For architectural tickets, include two layers:
   - **Automated verification:** build passes, CI succeeds, existing tests pass, new tests if applicable.
   - **Browser verification (UI/Controls/Audio only):** If the architectural decision affects keyboard handling, focus management, or playback state, describe how the behaviour will be verified in a real browser. jsdom cannot test browser chrome shortcuts, focus persistence during rAF loops, or cross-browser differences. Include at least one Playwright test case for these.
   - **Pilot verification:** a time-boxed or usage-based check that the decision works in practice. For example: "After one week of normal development, check whether submodule updates cause friction" or "Monitor build times for two CI runs and confirm no regression."

   If the ticket is **XS** and the change is purely mechanical (e.g., updating a config value), the pilot verification can be as simple as: "Confirm the new value is active in the next CI run."

9. **Dependencies** — other tickets or refactorings this blocks or is blocked by. Include "None" if there are none. Note any tickets that become moot if this decision proceeds.

10. **Open Questions** — anything that needs Mark's input before work can start. Include "None" if there are none. Be explicit about what blocks implementation.

## Omitted Sections

Do not write **Steps to Reproduce**, **Expected result**, or **Actual result**. Architectural tickets are not bugs. If the ticket has a user-visible symptom, describe it in the Description and Current State Evidence sections.

## Preserving Investigation Detail

Information developed during investigation (directory listings, dependency graphs, build timings, copyright research, platform compatibility matrices) must be captured in the specification. Do not discard it because it feels like "too much detail". A specification that is too long can be skimmed; one that is too short forces the developer to re-discover the analysis.

For repository-structure decisions, include:

- File counts and sizes per directory.
- Git history excerpts showing when files were last modified.
- Build command output or timing data.
- Dependency trees or import graphs.

For technology-choice decisions, include:

- Version matrices (e.g., Node.js version compatibility).
- Migration guides or breaking-change lists from upstream documentation.
- Performance benchmarks if available.

For copyright or licensing decisions, include:

- Exact license texts or copyright notices found in source files.
- Links to relevant legal resources or project policies.
- The rationale for the chosen licence or disposition.
