# Submethod: Classify

Internal submethod. Called by `method-bug-hunt.md` only.

## Purpose

Assign each finding from analyse to one of the five canonical buckets, using
Bob consultation to resolve disputes. Scan for duplicates before ticketing.

## Steps

1. Read `wiki/Finding-Classification.md`.

2. Bob consultation — classification pass.

   Play developer and user (Bob) in alternating turns. For each finding:

   - **Developer:** presents the finding, proposed bucket, and reasoning.
   - **Bob:** challenges from the user perspective.
     - "What would I see if this happened?"
     - "Can I reproduce this from the description?"
     - "Is this actually affecting anything I care about right now?"
   - **Resolve:** agree on bucket, or escalate to Investigation if evidence
     is insufficient to confirm.

   Bob's veto rules:
   - If Bob cannot reproduce a symptom from the description → not a Bug.
     Downgrade to Investigation.
   - If Bob would not notice it → not a Bug. Consider Refactor.
   - If ESLint or Prettier would auto-fix it → always False Positive.

3. Final classification for each finding:

   | Bucket | Disposition |
   | --- | --- |
   | Bug | Proceed to method-sub-ticket |
   | Tooling Bug | Proceed to method-sub-ticket |
   | Refactor | Add to refactor report |
   | Investigation | Add to refactor report + create investigation file |
   | False Positive | Discard with one-line note |

4. Duplicate scan (before ticketing).

   For each Bug or Tooling Bug:
   - Search open board items for same file + function + symptom
   - Be conservative: only flag obvious duplicates (same function, same failure mode)
   - If duplicate found: note it; method-sub-ticket will post to existing ticket

5. Update agent handover document.

   ```markdown
   ## Classification
   - Bugs: <count> (<titles>)
   - Tooling bugs: <count> (<titles>)
   - Refactor items: <count>
   - Investigation items: <count>
   - False positives: <count> (<brief reason for each>)
   - Duplicates found: <count> (<existing ticket numbers>)
   - Classification surprises: <any unexpected outcomes worth noting>
   ```
