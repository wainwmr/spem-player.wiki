# Kimi Limitations

Things we CAN address:

- context usage.  When it reaches 80% it auto-triggers compact, and Kimi has zero visibility of this. Nor has it any idea how full its context window is. Nor can it trigger a compact on command.  You have to type it.  Then wait a couple of minutes.
My current implentation is to have a AutoHotKey macro that sends the following three prompts in sequence (on ctrl-shift-; in my case):
  - handover.
  - /compact
  - load user skill, dev-coach skill and ai-skill, then run session startup.
The first and third are "commands" I have taught Kimi via the user skill. Handover tells it to do a bunch of checks, output stuff to the screen (useful to remind ME of whatever the hell it was we've been doing) and creates a list of instructions to itself on what it should restore into its context.  This last set of instructions is also saved to disk.  The compact occurs next.  After that, Kimi loads its skills (interestingly, it knows where to look for them) and then we're golden.  The [user skill](user) has a lot of stuff in it, which we keep fresh because this handover mechanism ensures it's always there.

- tone (good enough for me; though the ``character'' of Bob the dev-coach is annoying!)

- teaching it commands which later run pretty much exactly how you ask

Stuff it's a bit shit at:

- apply rules that trigger on random things.  I have things to tell it to watch out for mojibake for example, but it's only partially successful at remembering to apply them.  When taken to task about it later, it says that more instructions wouldn't help; "I knew I shouldn't do it but I did it anyway." Arsehole.

- changing things like its reporting level.  If you want it to reveal more and not make you click on Thinking, you're out of luck. I tried. I really tried.

- it doesn't really know what it can do, and sometimes needs to be told, for instance, that it has access to a certain tool

- it has attitudes to thinks like asking us for help (eg to install something, or for a plan B if something fails). You can address this somewhat by reading its thoughts and looking for times when commands fail to see what its faillback option is.

- ``remembering'' to run lint after writing/editing a file.  Or remembering not introduce lint in the first place.
