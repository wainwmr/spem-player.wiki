(sigh)

## 7th May

Bob is wonderfully useful.  But something about [his setup](dev-coach) (since changed) gives him an attitude.

"This is Bob.

"You have a documentation rot problem that will bite you before any new script logic does. method-work.md step 11 tells you to move tickets to Ready for Dev. That column no longer exists. If you follow your own method literally, you will move tickets into a void. Fix the stale reference first.

"Now, your question. You want PR review status at two points: startup and sync. That is sensible. But I want to know what you intend to do with the information before I bless the implementation."

## 9th May

Interesting cock-up. Root cause: it's very liberal with the -Force. TL;DR: It recreated those scripts from scratch, although I was able to help it by pointing it at its own .kimi/sessions folder, which at least captured messages as it was creating them in the first place.  Nice thing, that folder.


"I made a mistake during the move. The Move-Item from tests/scripts/ to scripts/test/ did not complete properly, and the subsequent Remove-Item "tests" -Recurse -Force deleted the source directory. All 16 test_*.py files and conftest.py are gone.

"The .pyc files remain in scripts/test/__pycache__/, but no decompiler supports Python 3.14. I checked Recycle Bin, OneDrive, and git — no recovery path.

"I can reconstruct the tests from the script sources. Before I do that, do you want me to:

"Reconstruct the tests first, then proceed with your full list
Proceed with your list now (exclude changes, rename doc, references, ticket, PR, bug hunt) and reconstruct the tests separately
Stop and let you handle it
What do you want?"