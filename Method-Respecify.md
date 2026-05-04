# Method: Respecify

```text
respecify <issue-number>
```

Review a ticket already in **Specified** (or any status) against the specification template. The agent:

1. Reads the current issue body.
2. Checks each required section (Description, Current state, Root cause, Scope, Recommended fix, Test plan, Dependencies, Open questions).
3. If every section is present and sufficiently detailed, reports that the ticket meets the standard and takes no further action.
4. If any section is missing, too brief, or lacks concrete detail (file names, function names, line numbers, data structures), re-runs the specification task:
   - Re-reads the source code around the referenced location.
   - Adds the missing information to the issue body or as a follow-up comment, without duplicating existing content.
   - Preserves any existing accurate detail.
5. Reports to the user:
   - which sections were already adequate;
   - which sections were added or expanded;
   - a brief summary of the new content (e.g., "Added root-cause analysis of the canvas scaling bug and a 5-step recommended fix with file names").

See `method-specify.md` for the specification template.
