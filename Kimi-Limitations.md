Things we CAN address:
- context usage.  When it reaches 80% it auto-triggers compact, and Kimi has zero visibility of this. Nor has it any idea how full its context window is. Nor can it trigger a compact on command.  You have to type it.  Then wait a couple of minutes.
My current implentation is to have a AutoHotKey macro that sends the following three prompts in sequence (on ctrl-shift-; in my case):
  - handover.
  - /compact
  - load user skill, dev-coach skill and ai-skill, then run session startup.
The first and third are "commands" I have taught Kimi via the user skill. Handover tells it to do a bunch of checks, output stuff to the screen (useful to remind ME of whatever the hell it was we've been doing) and creates a list of instructions to itself on what it should restore into its context.  This last set of instructions is also saved to disk.  The compact occurs next.  After that, Kimi loads its skills (interestingly, it knows where to look for them) and then we're golden.  The [user skill](user-md)