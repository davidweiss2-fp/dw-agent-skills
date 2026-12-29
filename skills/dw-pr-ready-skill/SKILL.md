---
name: dw-pr-ready-skill
description: >-
  Keep a single GitHub pull request ready for review by watching comments, CI,
  review state, draft state, merge queue, and safe branch updates. Use when the
  user provides a full PR URL and asks to babysit, keep green, keep ready for
  review, or maintain a PR until mergeable.
---

# Keep PR Ready for Review

Keep one PR merge-ready. User gives a **full PR URL** (e.g. `https://github.com/org/repo/pull/123`).

An agent with a goal waits on CI by running this watcher (`--run watch-for-new`): one
call holds until a real event (comment, CI failure, conflict), including while the PR is
a draft. It does not merge and does not mark the PR ready.

## Start

From this skill directory (`gh` authenticated; `--run` required, `--branch-update`
defaults to `never`, polls every 30s unless `--poll-ms`/`DW_PR_READY_POLL_MS`):

```bash
node scripts/dw-pr-ready-watch.js "<full-pr-url>" --run watch-for-new   # loop until an event
node scripts/dw-pr-ready-watch.js "<full-pr-url>" --run get-all        # one poll, waits out current checks
```

- `--run` - `get-all`: single call that waits until the current check run finishes.
  `watch-for-new`: keep polling for new events.
- `--branch-update` - `never`: never update from base. `on-conflicts`: only when
  conflicting/not-mergeable. `when-behind`: whenever behind base.

Directive author: **unsigned** comments from the gh-authenticated user are agent
directives. Both agents post under that account, so login alone would read the agent's
own `[dev-author-ai]` replies as instructions; the human signs nothing. Override with
`DW_PR_DIRECTIVE_LOGINS` (comma-separated) to widen or change the set.

## When watcher exits

Read stdout and the `artifact` JSON. Any row whose fix hits the product-impact trigger
below follows the trigger instead of an inline fix.

| reason | Action |
|---|---|
| `new-comment` (bot) | Report and stop. Do not reply or resolve; `dw-flow` owns nit rules. |
| `new-comment` (human) / `user-directive` | Triage unresolved threads. Fix valid issues. Reply as an **unsubmitted draft** (below). Never resolve someone else's thread. |
| `ci-failure` | Fix scoped failures, keeping every check as strict. Push, **drift-capture** (below) if CI caught what local missed, re-run watcher. `repeated` = stop and report; no further fix for that check. |
| `merge-conflict` | Resolve in a worktree, preserving branch intent. Push, re-run watcher. |
| `update-branch-failed` | Inspect `updateError`; may need manual merge from base. |
| `waiting-review` / `waiting-checks` | Leave as-is; in `watch-for-new` the watcher holds and polls. |
| `pr-ready` | Green and triaged. Report status. |
| `auth-api-failed` | Fix `gh auth`. |

## Product-impact trigger - start a new dw-flow

If the fix a Bugbot comment or failing test/CI demands would change the product, do not
fix it inline here. **Trigger:** the fix changes user-visible behavior, an API/data
contract, or anything beyond the PR's agreed plan.

On trigger, the same agent re-enters **`dw-flow`** on that product change: stop inline
fixing, state the proposed change in one paragraph, and let the flow's Intent gate
confirm it with the user. Not a trigger, fix inline as today: an in-plan bugfix that
makes agreed behavior work, and test-, lint-, or CI-only fixes.

## Branch updates (watcher enforces)

Draft PR, review required/changes-requested, or merge queue on base: no base update.
Otherwise update per `--branch-update` above.

## Start early, on the draft

Launch the watcher the moment the branch is pushed, still draft, before local quality
passes: waiting states hold (announced once per state change, only a real event exits),
so CI and review bots work in parallel with simplify/deslop/review instead of after them.

## Agent work loop

1. Run watcher. 2. On interrupt (exit 2): fix or trigger, push if needed, run again.
3. On `pr-ready` (exit 0): report and stop. 4. Stop without another fix when the same
check or thread returns after a push, or after three Bugbot rounds; report and wait.
Repeat until merged, that stop, or the user stops. Interrupt comment text is already
shortened (codecov/dependabot/Actions/clean scans dropped; Bugbot reduced to its
description markers).

## CI-drift capture

When CI fails what local preflight passed or never ran (e.g. a test for a changed source
file that was not selected), feed it back via `dw-knowledge` so local verify catches it
next time, and recall the map before selecting tests. Coverage-**adding** (map source to
the test CI ran, broaden a check): auto-apply and note the CI run. Coverage-**reducing**:
propose first, apply only on approval.

## Hard rules

- Directive-author comments = agent directives: implement, push, reply as unsubmitted draft.
- Add new replies; never edit existing PR comments. Fix only failures in this PR's scope.
- Merge only when the user explicitly asks.

## Replying is drafting, never publishing

Every reply goes on the PR as an **unsubmitted draft** signed `[dev-author-ai]`; the user
submits it. Use the suite's one drafting script (one pending review per user per PR):

```bash
node <dw-review-prs-skill>/scripts/review-prs.js reply <pr> --thread <id> --body-file <f>
```

When the exchange is over and neither side has an action left, the author's own comments
can be cleared under `<dw-review-prs-skill>/references/cleanup.md` - proposed by an agent,
deleted only when the user says so. Never another person's comment, and **never resolve a
thread you did not open**: resolving says "settled" in the reviewer's name.

| Excuse | Reality |
|---|---|
| "The fix is pushed and obviously right, so the reply is bookkeeping" | The reply claims something about someone else's finding under the user's name. Draft it. |
| "It is the user's directive, not a reviewer answer" | The thread is public to reviewers; a directive reads like any other comment. Draft it. |
