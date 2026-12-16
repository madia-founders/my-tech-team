# peer-review: fix and merge modes

## Context

`/my-tech-team:peer-review` reviews and posts, and never fixes. We want it to also fix what it finds, and
to merge the PR. The first version added two skills, `peer-review-fix` and `peer-review-merge`, each
invoking the one below. Its peer review showed that one skill then had to override another's rules, so it
became one skill with modes: `/my-tech-team:peer-review [PR# | fix | merge]`.

## Decisions ledger

1. ~~**Reuse through the Skill tool**, which made `peer-review` and `peer-review-fix` invocable by the
   model.~~ Superseded by 16 and 17.
2. **No mode changes the permission mode** (supersedes decision 2 of the peer-review plan). A review
   started in plan mode asks through `ExitPlanMode`, and approval exits plan mode; in any other mode it
   asks in chat. `fix` and `merge` stop at once in plan mode and ask the user to switch.
3. **A plain review always waits for approval.** `fix` and `merge` wait only when a finding needs the
   user's call, never when all are accepted or rejected.
4. **`fix` and `merge` also post** their findings to the PR, then reply to each comment once it is fixed.
5. **Other reviewers' open comments** are a third list (`T1`, `T2`…) in `fix` and `merge`, challenged and
   adjudicated like our own findings, then fixed or answered. Their authors resolve the threads. A plain
   review still drops what a thread already raises.
6. **Current branch only** for `fix` and `merge`. A PR number is refused. No open PR: both stop.
7. **Fork and non-member PRs are refused** there, with a pointer to the plain review.
8. **Uncommitted changes:** stop and ask for a commit first.
9. **Conflicts with the base are resolved first, by a merge, never a rebase**: no force-push, so no
   commit of anyone else's is lost and review comments keep their anchors. Checked and pushed before
   the review, so the review covers the resolution. Unclear intent: ask.
10. **The lead fixes; `review-challenger` checks the fix diff**, two rounds at most. Local checks are
    green before any push. One commit for all the fixes, pushed normally.
11. **`merge` merges without asking**, unless one of these holds: a manual action named in the plan or
    PR; one the diff needs but nobody wrote down; an irreversible change; an unmerged dependency; a hold
    signal; a weakened safeguard; a check that should have run and did not.
12. **These block the merge:** a draft PR, conflicts that come back twice, a missing required approval,
    a "changes requested" review, a verified finding left unfixed that the user did not drop, commits
    by someone else since the review. Never an admin bypass.
13. **CI:** wait for it. Every check must pass, required or not; checks CI skips on purpose do not
    count. A repo with no CI merges on its local checks.
14. **Merge method:** the repo's instructions, else squash when allowed. The branch is left to the
    repo's own settings.
15. **`code` keeps its "never merge" rule.**
16. **One skill, three modes** (supersedes 1). No argument or a PR number reviews; `fix` and `merge` go
    further. Each rule says which modes it covers, so nothing is overridden from another file. `fix.md`
    and `merge.md` sit next to `SKILL.md` and are read only when the mode needs them. They are outside
    the reviewed project, so `allowed-tools` pre-approves reading this skill's own folder.
17. **Only the user starts it**, in any mode: `disable-model-invocation: true` is back.
18. **No CI and no local checks is not a reason to ask.** Starting `merge` is the approval: the user
    knows their repo. The hand-back says that nothing was run.
19. **Peer review of the first version, adjudicated.** Commit by file name, never the user's untracked
    files. Check a base merge before committing it, and offer to abort it. Check for conflicts before
    waiting for CI. Wait for checks that register late, and read them again, with the labels, the
    comments and each reviewer's last verdict, just before merging. Answer reviewers' questions. A
    settled thread's decision stands. ~~Resolve the threads this run opened and fixed, no others.~~
    (Superseded by 21.) Every posted comment gets a reply, fixed or not.
20. **A reviewer's small style request is applied** when it is correct and local (an exception to 5).
    Otherwise it is answered as style only, not as rejected.
21. **Resolve the user's own threads once fixed**, including those opened by an earlier review. Other
    reviewers' threads stay theirs to close.
22. **Second peer review, adjudicated.** The local checks are the gate whenever no CI check ran on the
    PR, not only when the repo has no CI. Expect only checks that can run on a PR. Tell GitHub's lag
    from someone else's push with `git ls-remote`. The challenger sees a conflict resolution before it
    is staged. A finding whose fix needs the user's decision waits for it, verified or not. A run that
    ends early names its uncommitted edits and its unanswered comments. The native reviewer is always
    told not to edit.

## Project profile (this repo)

1. Units: one, the whole repo. 2–3. Checks and gate: `claude plugin validate .`;
   `node --check scripts/watch-agents.mjs`. No CI. 4. Base `main`, `gh`. 5. Hazards: none.
   6. Plans: `plans/`. 7. Mandates: the README describes every skill; the plugin stays
   project-agnostic; no internal names; `plugin.json` pins no `version`.

## Changes

1. `skills/peer-review/SKILL.md`: the modes, and the review that all of them share.
2. `skills/peer-review/fix.md` and `skills/peer-review/merge.md`: new.
3. `agents/review-challenger.md`: accepts the `T` list and the fix-diff check.
4. `README.md` and `.claude-plugin/plugin.json`: describe the modes.

## Verification

- `claude plugin validate .` and `node --check scripts/watch-agents.mjs` are green.
- In a repo with no PR, loaded with `--plugin-dir`: `fix` and `merge` read their files, then stop; `fix`
  in plan mode stops; `fix 16` stops with the usage; the model cannot start the skill.
- On a throwaway PR: a fix run posts, fixes, pushes and replies; a merge run stops on a draft PR.
