# peer-review-fix and peer-review-merge

## Context

`/my-tech-team:peer-review` reviews and posts, and never fixes. We want two more user commands built on
it: `peer-review-fix` runs the same review, then fixes the findings on the branch; `peer-review-merge`
does all of that, then merges the PR. Each layer invokes the one below, so the review exists once.

## Decisions ledger

1. **Reuse through the Skill tool.** `peer-review-merge` invokes `peer-review-fix`, which invokes
   `peer-review`. A skill with `disable-model-invocation: true` cannot be invoked by another, so
   `peer-review` and `peer-review-fix` lose that flag. `peer-review-merge` keeps it: only the user
   starts a merge.
2. **None of the three changes the permission mode** (supersedes decision 2 of the peer-review plan).
   `peer-review` started in plan mode asks through `ExitPlanMode`, and approval exits plan mode; in any
   other mode it asks in chat. The other two stop at once in plan mode and ask the user to switch.
3. **Plain `peer-review` always waits for approval.** The other two wait only when a finding needs the
   user's call, never when all are accepted or rejected.
4. **The other two also post** their findings to the PR, then reply to each comment once it is fixed.
5. **Other reviewers' open comments** are a third list (`T1`, `T2`…) in those two skills, challenged
   and adjudicated like our own findings, then fixed or answered. Their authors resolve the threads.
   Plain `peer-review` still drops what a thread already raises.
6. **Current branch only.** A PR number is refused. No open PR: both stop.
7. **Fork and non-member PRs are refused**, with a pointer to `peer-review`.
8. **Uncommitted changes:** stop and ask for a commit first.
9. **Conflicts with the base are resolved first, by a merge, never a rebase**: no force-push, so no
   commit of anyone else's is lost and review comments keep their anchors. Checked and pushed before
   the review, so the review covers the resolution. Unclear intent: ask.
10. **The lead fixes; `review-challenger` checks the fix diff**, two rounds at most. Local checks are
    green before any push. One commit for all the fixes, pushed normally.
11. **`peer-review-merge` merges without asking**, unless one of these holds: a manual action named in
    the plan or PR; one the diff needs but nobody wrote down; an irreversible change; an unmerged
    dependency; a hold signal; a weakened safeguard; a check that should have run and did not.
12. **These block the merge:** a draft PR, conflicts that come back twice, a missing required approval,
    a "changes requested" review, a verified finding left unfixed that the user did not drop, commits
    by someone else since the review. Never an admin bypass.
13. **CI:** wait for it. Every check must pass, required or not; checks CI skips on purpose do not
    count. A repo with no CI merges on green local checks.
14. **Merge method:** the repo's instructions, else squash when allowed. The branch is left to the
    repo's own settings.
15. **`code` keeps its "never merge" rule.**

## Project profile (this repo)

1. Units: one, the whole repo. 2–3. Checks and gate: `claude plugin validate .`;
   `node --check scripts/watch-agents.mjs`. No CI. 4. Base `main`, `gh`. 5. Hazards: none.
   6. Plans: `plans/`. 7. Mandates: the README describes every skill; the plugin stays
   project-agnostic; no internal names; `plugin.json` pins no `version`.

## Changes

1. `skills/peer-review/SKILL.md`: runs in the current mode; a **Fix run** section holds every
   difference that applies when `peer-review-fix` invokes it.
2. `skills/peer-review-fix/SKILL.md` and `skills/peer-review-merge/SKILL.md`: new.
3. `agents/review-challenger.md`: accepts the `T` list and the fix-diff check.
4. `README.md` and `.claude-plugin/plugin.json`: describe the two new commands.

## Verification

- `claude plugin validate .` and `node --check scripts/watch-agents.mjs` are green.
- In a session loaded with `--plugin-dir .`, the model can invoke `peer-review` and `peer-review-fix`,
  and cannot invoke `peer-review-merge`.
- On a throwaway PR: a fix run posts, fixes, pushes and replies; a merge run stops on a draft PR.
