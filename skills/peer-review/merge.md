# Merge

For the **merge** mode of [SKILL.md](SKILL.md), after step 12 of [fix.md](fix.md). Starting the run is the
user's approval to merge: do not ask for another one, unless step 13 or 15 finds a reason to. If the run
stopped earlier, it does not get here.

## Non-negotiables

1. **Never bypass a protection.** No `--admin`, no changed repo setting, no dismissed review.
2. **Never merge on red or pending CI**, required check or not.
3. **Merge only the commit you verified**, with `--match-head-commit`.

## Pipeline

### 13. Look for a reason to ask

Read the PR title, labels, body and conversation, the plan file, and the full diff, fixes included.
**Halt and ask** when any of these holds:

- **A manual action named in the plan or PR** that must happen before the merge and that you cannot
  verify: a migration to run, a role to change in production, a console step.
- **A manual action nobody wrote down** that the diff needs: a new environment variable or secret, a
  permission, a migration the deploy does not run. Check how the repo deploys before deciding.
- **An irreversible change**, even an automated one: a dropped column, deleted data, anything
  reverting the PR would not undo.
- **An unmerged dependency:** a "depends on" another PR, a change that must ship first elsewhere, or a
  base branch that is itself the head of an open PR.
- **A hold signal:** "WIP" or "do not merge" in the title, a label or a comment, a merge freeze, an
  unticked pre-merge box.
- **A weakened safeguard:** the diff changes CI, removes or skips tests, or loosens permissions.
- **A check that should have run and did not**, such as a paid eval.

Ask once, listing every reason with its `file:line` or quote and what would clear it. Go on when the
user says each is done or accepted. No reason → say so in one line and go on.

A repo with no CI, or with no checks at all, is **not** a reason: the user knows their repo.

### 14. Wait for CI

1. **Look at the right commit:** [wait for GitHub to see the push](fix.md#wait-for-github-to-see-a-push).
2. **Check for conflicts.** Read `mergeable`, and read it again while it is `UNKNOWN`. GitHub does not
   run `pull_request` workflows on a conflicted PR, so waiting for them would never end. `CONFLICTING`
   → [update the branch](#update-the-branch), then start this step again.
3. **Work out which checks to expect**: only those that can run on a push to this PR.
   - CI configured in the repo: the workflows this PR triggers, path filters included. Not the ones
     that only run on a push to the base, such as a deploy.
   - CI with no config in the repo: the checks of the previous PR head or, without one, of a recently
     merged PR's head. Never the tip of the base, which carries checks no PR gets.
     `gh api --paginate repos/{owner}/{repo}/commits/<sha>/check-runs --jq '.check_runs[].name'` and
     `gh api --paginate repos/{owner}/{repo}/commits/<sha>/status --jq '.statuses[].context'`.
4. **Wait for them**, when any is expected or `gh pr checks <N>` lists any. Run
   `gh pr checks <N> --watch` in the background, then read `gh pr checks <N> --json name,bucket,link`.
   Checks register one by one, so a short or empty list means "not yet". Give a missing check ten
   minutes to appear; after that, go on without it only when something explains its absence: a path
   filter, a one-off check, a check this PR renames or removes.

   Every check must be `pass` or `skipping`. Any `fail` or `cancel`, a missing check nothing explains,
   or one that never finishes → stop and report, with links. Do not re-run or fix CI.
5. **No check passed on this commit**, whatever the reason — no CI, only push-to-base workflows, every
   workflow filtered out → the local checks are the gate. If they have not run on this commit, as when
   the fix list was empty, run them now, as in step 10. Red → stop and report. No local checks either →
   go on.

### 15. Last look

Things may have changed during the wait. Read everything again, just before merging.

**The PR:** `gh pr view <N> --json state,isDraft,mergeable,mergeStateStatus,reviewDecision,headRefOid,title,labels`,
again while `mergeable` is `UNKNOWN`. **Stop and report** when:

- it is closed or a draft;
- `headRefOid` is not your local `HEAD`: someone else pushed;
- `reviewDecision` is `REVIEW_REQUIRED` or `CHANGES_REQUESTED`. Say so when your own push is what
  dismissed an approval;
- `mergeStateStatus` is `BLOCKED`. Name what blocks it, including other reviewers' open threads when
  the repo requires them resolved;
- a verified finding is unfixed and the user did not drop it.

**The reviews.** A later comment can hide a change request from `gh pr view`, so read each reviewer's
last verdict, and stop on any `CHANGES_REQUESTED`:

```sh
gh api graphql -F owner='{owner}' -F repo='{repo}' -F n=<N> -f query='
  query($owner: String!, $repo: String!, $n: Int!) {
    repository(owner: $owner, name: $repo) { pullRequest(number: $n) {
      latestOpinionatedReviews(first: 100) { nodes { state author { login } } } } } }'
```

**What people said.** A hold signal in the title or labels, or a comment posted since step 3 that
raises a problem, asks a question or says to wait → **halt and ask**, quoting it. Skip what the user
already accepted in step 13, and the comments this run posted, matched by id: the user posts from the
same account, and may be the one saying to wait.

**The checks.** Read `gh pr checks <N> --json name,bucket,link` once more, by the rule of step 14.
`mergeStateStatus` `UNSTABLE` means a check is not passing: go back to step 14.4, and stop if it is still
`UNSTABLE` after that.

**The base.** `CONFLICTING`, or `BEHIND` in a repo that requires an up-to-date branch →
[update the branch](#update-the-branch), then go back to step 14.

### 16. Merge

Use the method the repo's instructions name. Without one, use squash when
`gh repo view --json squashMergeAllowed,mergeCommitAllowed,rebaseMergeAllowed` allows it, then a merge
commit, then rebase:

```sh
gh pr merge <N> --squash --match-head-commit <sha>
```

Never pass `--auto` or `--delete-branch`: the branch is left to the repo's own settings. If GitHub
refuses, stop and report its message.

### 17. Hand back

Check `gh pr view <N> --json state,mergeCommit`. Report a PR as merged only when its state is `MERGED`;
with a merge queue, say it is queued. Then give `fix.md`'s report, plus:

- the merge commit, or the one thing that blocked the merge and how to clear it;
- what the merge was gated on: CI, local checks because no CI check ran on the PR, or nothing at all
  because the repo has neither;
- **What's left for you**: anything to do after the merge, or "nothing".

## Update the branch

**Once per run**, whichever step sent you here. The second time, stop and report.

`git fetch origin <base>`, then "merge the base" as in `fix.md`, "Before step 3". The full review does not
run again, so when files conflicted, have `review-challenger` check the resolution **before you stage
it**. Give it the conflicted files and:

- for each, `git diff --ours -- <file>` and `git diff --theirs -- <file>`, which show what the
  resolution keeps of each side, and only work while the file is unmerged;
- plain `git diff`, which also shows any edit you made to a file that merged cleanly.

Tell it that changes coming from the base are expected. Do not use `git diff HEAD`: it shows everything
the base brought in, and buries the resolution. Then go back to the step named where you came from.
