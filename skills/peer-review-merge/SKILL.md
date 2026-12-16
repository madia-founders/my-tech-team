---
name: peer-review-merge
description: "Run peer-review-fix on the current branch's open PR, wait for CI, then merge the PR — stopping only when something needs the user. Use when the user types /my-tech-team:peer-review-merge."
disable-model-invocation: true
---

# Peer Review Merge

`my-tech-team:peer-review-fix`, then the merge. Typing the command is the user's approval to merge:
do not ask for another one, unless step 3 finds a reason to.

Invocation: `/my-tech-team:peer-review-merge`, on the current branch, which must have an open PR.

## Non-negotiables

1. **Never bypass a protection.** No `--admin`, no changed repo setting, no dismissed review.
2. **Never merge on red or pending CI**, required check or not.
3. **Merge only the commit you verified**, with `--match-head-commit`.
4. Every non-negotiable of `peer-review-fix` holds, except its "never merge".

## Pipeline

### 1. Preflight

**Stop** if plan mode is active, if given a PR number, or if the PR is a draft
(`gh pr view --json isDraft`), and say what to change. These would stop the run later anyway.

### 2. Review and fix

Invoke `my-tech-team:peer-review-fix` and follow it to its step 7. If it stopped, stop too. If it
halted with a question, go on once the user has answered.

### 3. Look for a reason to ask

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

Ask **once**, listing every reason with its `file:line` or quote and what would clear it. Go on when
the user says each is done or accepted. No reason → say so in one line and go on.

### 4. Wait for CI

**Does the repo have CI for this PR?** It does when a workflow or CI config triggers on it, or when
`gh pr checks <N>` lists anything. Checks take a moment to appear after a push: when the config says
they should run, an empty list means "not yet", never "no CI".

- **No CI:** the local checks of `peer-review-fix` step 5 are the gate. If the fix list was empty they
  have not run yet: run them now. Red → stop and report.
- **CI:** run `gh pr checks <N> --watch` in the background, then read
  `gh pr checks <N> --json name,bucket,link`. Every check must be `pass`, or `skipping`. Any `fail` or
  `cancel`, or checks that never appear or never finish → stop and report, with links. Do not re-run
  or fix CI.

### 5. Merge

Read the PR again:
`gh pr view <N> --json state,isDraft,mergeable,mergeStateStatus,reviewDecision,latestReviews,headRefOid`.
While `mergeable` is `UNKNOWN`, GitHub is still computing it: wait and read again.

**Stop and report** when:

- the PR is closed or a draft;
- `headRefOid` is not your local `HEAD`: someone else pushed;
- `reviewDecision` is `REVIEW_REQUIRED` or `CHANGES_REQUESTED`, or a review in `latestReviews` is
  `CHANGES_REQUESTED`. Say when your own push is what dismissed an approval;
- a verified finding is unfixed and the user did not drop it;
- `mergeStateStatus` is `BLOCKED`.

**New conflicts** (`mergeable` is `CONFLICTING`), or a repo that requires an up-to-date branch
(`BEHIND`): `git fetch origin <base>` and merge it as in `peer-review-fix` step 2, have
`review-challenger` check the resolution, push, and go back to step 4. Do this **once**; the second
time, stop and report.

Otherwise merge, with the method the repo's instructions name. Without one, use squash when
`gh repo view --json squashMergeAllowed,mergeCommitAllowed,rebaseMergeAllowed` allows it, then a merge
commit, then rebase:

```sh
gh pr merge <N> --squash --match-head-commit <sha>
```

Never pass `--auto` or `--delete-branch`: the branch is left to the repo's own settings. If GitHub
refuses, stop and report its message.

### 6. Hand back

Check `gh pr view <N> --json state,mergeCommit`. Report a PR as merged only when its state is `MERGED`;
with a merge queue, say it is queued. Then give `peer-review-fix`'s report, plus:

- the merge commit, or the one thing that blocked the merge and how to clear it;
- what the merge was gated on: CI, or local checks only because the repo has no CI;
- **What's left for you**: anything to do after the merge, or "nothing".
