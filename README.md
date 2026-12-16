# my-tech-team

**Align first, then delegate.** A Claude Code plugin that takes you from a fuzzy idea to a reviewed
PR with a tech team inside Claude Code.

LLM coding goes wrong in two places:

- **Before the code: misalignment.** The model fills the gaps with its own assumptions and never
  asks. You get the right code for the wrong feature, an architecture you didn't choose, and an
  endless review-redo loop.
- **During the code: self-validation.** The same agent writes, tests and reviews its own work, so its
  blind spots become yours. You get bugs that reach the PR, overengineered code, and the false
  confidence of "all tests pass".

`/my-tech-team:grill-me` fixes the first. `/my-tech-team:code` fixes the second.
`/my-tech-team:peer-review` runs the review half of `code` on its own, on any branch or PR.
It can also fix what it finds, and merge the PR.

## Install

This repository is both a marketplace and the plugin.

```
/plugin marketplace add madia-founders/my-tech-team
/plugin install my-tech-team@my-tech-team
```

The install asks for a scope: just you, or everyone working in the current repository.
To auto-update: `/plugin` → **Marketplaces** → **my-tech-team** → **Enable auto-update**.

## How to use

```
/my-tech-team:grill-me
/my-tech-team:code
/my-tech-team:peer-review [PR# | fix | merge]
```

Use it for features with real decisions in them, changes across several packages, anything you'd
want a second pair of eyes on. Skip it for one-line fixes: every skill here runs longer and uses
more tokens.

Nothing in the plugin is specific to one project. Everything repo-specific is read from the repo at
the start of each run (`CLAUDE.md` and the files it requires, package manifests, CI config). The more
your `CLAUDE.md` states explicitly, the better it works.

### 1. `/my-tech-team:grill-me`: align

Describe what you want, then get interviewed. The whole skill, word for word:

> Read the relevant docs and code first. Read the repo's `CLAUDE.md` and every file it requires you
> to read for the touched area. Never ask from ignorance — every question must be informed by what
> the code and docs actually say today.
>
> Interview me relentlessly about every aspect of this plan until we reach a shared understanding.
> Walk down each branch of the design tree, resolving dependencies between decisions one-by-one.

It surfaces your unspoken constraints, expected output and real outcome, plus the bugs and edge
cases you never mentioned. You end with a detailed plan built on your numbered decisions (D1, D2,
D3…): the feature you meant, the architecture you chose. In one real session, a 25-word request
became 30 questions and a 3,540-word plan. Because the code follows the plan, there is far less to
review, fix and redo.

### 2. `/my-tech-team:code`: delegate

The main session becomes the tech lead and runs five specialist agents against your plan. Every
artifact is attacked by a second agent in a fresh context before it is trusted.

![The lead runs five specialists in order: plan-challenger, commons-owner, one implementer per unit, code-reviewer, and review-challenger, which challenges the review in a loop](docs/code-team.svg)

| Agent | Effort | Job |
|---|---|---|
| `plan-challenger` | xhigh | Attacks the plan before any code exists |
| `commons-owner` | high | Lands shared packages and contracts first |
| `implementer` | high | Builds one unit's slice, one folder only |
| `code-reviewer` | xhigh | Reviews the whole branch diff |
| `review-challenger` | high | Attacks the review itself |

1. **Challenge the plan.** The plan-challenger checks the plan against the code. Objections
   compatible with your decisions are adopted; anything that is yours to decide stops the run and
   comes back to you as a question.
2. **Implement.** Shared packages land first, then one implementer per package, in parallel only
   when it helps.
3. **Gate.** The repo's own CI suite, run locally. Red halts the run; it never pushes on red.
4. **Review, challenge, adjudicate.** The code-reviewer and the native `code-review` skill review in
   parallel, the review-challenger hunts false positives, wrong fixes and missed bugs in both, and
   the lead decides on evidence. Fixes are re-verified.
5. **Open the PR**, ready for review, with a **"What's left for you"** list: the merge, local files
   not to commit, known bugs left out of scope, trade-offs you accepted.

Guardrails: `code` **never merges**, not when CI is green, not when asked mid-run, not when it looks
trivial. Every agent that writes or reviews code follows the
[Karpathy guidelines](skills/karpathy-guidelines/SKILL.md): think before coding, simplicity first,
surgical changes, goal-driven execution. If no clear plan exists, `code` runs `grill-me` first.

### `/my-tech-team:peer-review`: review, fix, merge

| Command | What it does |
|---|---|
| `/my-tech-team:peer-review` | Reviews the current branch, asks you, posts |
| `/my-tech-team:peer-review 42` | The same for PR 42, without checking it out |
| `/my-tech-team:peer-review fix` | Reviews the current branch's PR, posts, fixes, pushes, replies |
| `/my-tech-team:peer-review merge` | Everything `fix` does, then merges the PR |

Only you can start it, in any mode: Claude cannot invoke it on its own.

#### Review

The review half of `code` on its own, for your current branch or any open PR. It never edits
code, and runs in whatever permission mode you are in.

1. **Set up.** It works out what to review, where to read the code from, whether code may run, and
   where findings go, and prints that before it starts. A PR number is reviewed without checking it
   out. A PR from a fork or a non-member never runs on your machine, and is judged by the base
   branch's rules, not by its own edits to them.
2. **Review, challenge, adjudicate.** The lead reviews the diff while a parallel agent runs the
   native `code-review` skill, the review-challenger attacks both reviews, and the lead decides on
   evidence. A check with an external cost (metered queries, LLM calls, paid APIs) never runs
   without your go-ahead.
3. **Approve.** Findings come back ranked, each with a severity, a likelihood and a fix, split into
   verified ones to post and unverified ones that need your call. Drop, reword or add findings
   before you approve.
4. **Post.** Exactly what you approved, as one PR review submitted as a comment. Without an open
   PR, findings go to Conductor diff comments when available, or stay a list.

Guardrails: it **never approves or blocks** a PR, never fixes code, and posts nothing you did not
approve.

#### Fix

The same review, on the current branch's open PR, followed by the fixes. Start it outside plan mode,
with everything committed.

1. **Resolve conflicts** with the base branch, by a merge. It never rebases or force-pushes.
2. **Review**, as above. Open comments from other reviewers are challenged and adjudicated the same
   way as its own findings, except that their small style requests are applied when correct.
3. **Post** the findings, without waiting for you unless one needs your call.
4. **Fix and verify.** The lead writes the fixes, the repo's checks run locally, and the
   review-challenger checks the fix diff.
5. **Push and reply** to each comment: what fixed it, or why it was not changed. It resolves your
   own threads once they are fixed; other reviewers close theirs.

Guardrails: it never pushes on red, never merges, commits only the files it changed, and refuses PRs
from forks and non-members.

#### Merge

Everything `fix` does, then it waits for CI and merges. Every CI check must pass, required or not.

**It merges without asking you again**, unless it finds a reason to: a manual step before the merge
(written down or not), an irreversible change, an unmerged dependency, a "do not merge" signal, a
weakened safeguard, a check that should have run and did not, or a new comment raising a problem. When no
CI check runs on the PR, it merges on the repo's local checks, and with no checks at all it merges with
nothing run: typing
`merge` is your approval. It stops on a missing approval, requested changes or a draft PR, and never
bypasses a protection.

## Watch a run

From the root of the project the pipeline is working in:

```
node ~/.claude/plugins/marketplaces/my-tech-team/scripts/watch-agents.mjs
```

It is read-only. It tails the session transcripts under `~/.claude/projects/` and shows each agent as
working, quiet, or done.

## License

MIT. See [LICENSE](LICENSE). `skills/karpathy-guidelines` is MIT-licensed by its own authors.
