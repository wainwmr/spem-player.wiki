# PR Rejection Workflow Reference

## 1. GitHub Review States

1.1. GitHub offers three review states when someone reviews a PR: **Approve**, **Request changes**, or **Comment**.

1.2. **Approve** means the code is acceptable and can merge.

1.3. **Request changes** means the code is not acceptable in its current form. The reviewer lists what must change.

1.4. **Comment** is neutral feedback. It neither blocks nor explicitly approves.

## 2. What Request Changes Does

2.1. When a reviewer submits **Request changes**, GitHub marks the PR as `CHANGES_REQUESTED`.

2.2. The PR cannot merge until the same reviewer (or a repository admin) submits a fresh review that is **Approve** or **Comment**.

2.3. The reviewer is automatically notified when the author pushes new commits to the PR branch.

## 3. Author Responses to Request Changes

3.1. **Make the changes.** Push new commits to the same branch. The PR updates automatically. The reviewer re-reviews and either approves or requests further changes.

3.2. **Push back.** Reply to the review comment explaining why the requested change is wrong, harmful, or based on a misunderstanding. The reviewer may withdraw the request or insist.

3.3. **Partial compliance.** Make some changes, reply to others explaining why they were not made. The reviewer decides whether to accept the partial response.

3.4. **Abandon.** Close the PR unmerged. This is a last resort, not a standard response.

3.5. The key principle is that **the PR stays open**. The conversation continues on the same PR. The history of request, response, and resolution is preserved in one place.

## 4. What Mark Has Been Doing

4.1. Mark has been closing PRs when he is not satisfied. This is response 3.4 used as a default.

4.2. Of the five recent PRs (#209 to #213), only #209 had a formal `CHANGES_REQUESTED` review. The others were closed without a formal review state, some after PR comments about merge conflicts or test philosophy.

4.3. The consequence is that the conversation is destroyed. A new PR starts from zero context.

4.4. The board ticket is moved to `In Progress` manually, but the link between the original review feedback and the new work is broken.

## 5. Re-opening a Closed PR

5.1. GitHub allows reopening a closed PR if the branch still exists and has not been force-pushed with unrelated history.

5.2. If the branch was deleted after the PR closed, the PR cannot be reopened. A new PR must be created from a new branch.

5.3. For your five closed PRs, the branches still exist on `origin` (verified 2026-05-07).

5.4. Reopen via the GitHub web UI or with the command:

```console
gh pr reopen <number> --repo wainwmr/spem-player
```\r\n
5.5. If reopening fails because the branch is stale, rebase the branch onto `upstream/dev`, force-push, then reopen.

## 6. Board Workflow Mapping

6.1. In best practice, the board status should reflect the PR state automatically or semi-automatically.

6.2. Your current workflow has a gap: `CHANGES_REQUESTED` is invisible to the board unless someone checks `gh pr view`.

6.3. The ticket sits in `Review` while the PR is effectively blocked, and neither of you has a ritual for noticing this.

6.4. The intended mapping is:

- PR open, awaiting review: `Review`
- `CHANGES_REQUESTED`: `Review` (should happen automatically; currently manual)
- Author pushes fixes: `Review` (stays here until re-approved)
- PR approved and merged to `dev`: `Ready for Main`
- `dev` merged to `main`: `Done`

## 7. The gh Toolset

7.1. List open PRs and their review status:

```console
gh pr list --repo wainwmr/spem-player --state open
```\r\n
7.2. See detailed review state for one PR:

```console
gh pr view <number> --repo wainwmr/spem-player --json reviewDecision,reviews,latestReviews
```\r\n
7.3. Reopen a closed PR:

```console
gh pr reopen <number> --repo wainwmr/spem-player
```

7.4. List line-level review comments:

```console
gh api repos/wainwmr/spem-player/pulls/<number>/comments --jq ".[] | {file:.path, line:.line, body:.body}"
```\r\n
7.5. List top-level PR comments:

```console
gh api repos/wainwmr/spem-player/issues/<number>/comments --jq ".[] | {user:.user.login, body:.body}"
```\r\n
7.6. Mark must use the GitHub web UI to request changes. There is no `gh` CLI command for submitting a review.

## 8. Summary of the Core Gap

8.1. You and Mark are treating `CHANGES_REQUESTED` as a terminal state rather than a conversational one.

8.2. Mark closes PRs because he does not know what else to do.

8.3. You create new PRs because the old one is closed.

8.4. The result is lost context, duplicated work, and no clear ritual for resolving disagreements.

8.5. The fix is not a new tool. It is using the existing GitHub review workflow as designed: request changes, respond on the same PR, re-review, approve or iterate.
