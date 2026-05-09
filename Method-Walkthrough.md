```text
walkthrough <method-name> [args...]
```

Run a named method step by step, pausing after each step for observation and learning.

Arguments after the method name are forwarded to the method being walked through.

## Steps

1. Resolve the method file.

   - Search `tests-local/method-<name>.md`, then `~/.local/bin/method-<name>.md`.
   - If not found, report the error and stop.

2. Parse the method.

   - Read the file and identify the numbered or bulleted steps.
   - Present the method title and total step count to the user.

3. Execute step by step.

   - For each step:
     a. State the step number and description.
     b. Execute exactly the actions required by that step.
     c. Report the result briefly.
     d. Stop and wait for explicit user confirmation before proceeding.
   - Acceptable continue signals: "next", "proceed", "go", "continue", "ok",
     "do it", or any instruction to perform the next step.
   - Do not proceed based on silence, inferred intent, or the absence of a
     stop command.

4. Early exit.

   - If the user says "stop", "wait", "pause", or "exit", halt immediately and
     return control.
   - Do not resume the method unless the user explicitly instructs you to
     continue.

5. Completion.

   - When all steps are finished, report completion and invite feedback on the
     method.
