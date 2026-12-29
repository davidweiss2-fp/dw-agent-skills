---
name: dw-flow-skill
description: >-
  Conductor that takes a substantial task from understanding through a
  merge-ready PR - grounds context, grills the plan, implements, deslops,
  reviews, ships - delegating to the other dw-* skills at each step and
  surveying in-scope skills as it goes. Use for clearly-substantial plan-to-ship
  work: "take RD-1234 to a PR", "implement this and open a PR", "run the flow
  on this", "ship this end to end", or `/dw-flow [task]`. Engages only on
  multi-phase build/ship tasks - not quick questions, edits, or lookups; on
  self-engage it asks first. A directly invoked dw-* skill still runs. A later
  change of direction re-enters this flow internally, then checks with the user.
---

# dw-flow - adaptive workflow conductor

Understand the ask, ground it, grill the plan, build, deslop, review, ship. **Adaptive,
not a rigid pipeline**: it pauses only at the four gates; between them it moves on its
own, picks the right skills, and you can redirect, reorder, or skip any phase at any time.

## Engagement

- **Explicit** `/dw-flow [task]` or "run the flow on this" - opted in; start at gate 1.
- **Model-invoked** - only on clearly-substantial plan-to-ship tasks. Gate 1 first asks
  "engage the conductor for this? y/n" before any other work.
- **Overlap** - a directly invoked `dw-*` skill runs. On a later direction change, walk
  this flow again internally, verify that reading with the user, grill only if a decision
  is still open, otherwise get approval on the next steps before continuing.

## The four gates - the only stops

1. **Intent** - only when the ask is ambiguous or scope changed: restate it plus a
   one-line **desired output**, then confirm. A clear ask with a clear output is already
   confirmed. Skip trivial steering replies (one-word answers, "go", redirects).
   Model-invoke also carries the engage y/n.
2. **Grill** - **invoke `dw-grilling`**. Only questions passing its bar, one at a time,
   inline. Zero questions = finished. Do not invent a question; the Plan gate is the
   confirm. Hold flow narration while a real question is in flight.
3. **Plan** - approve before any code. The plan carries a **traced cause** (bug tasks),
   a **placement contract**, a **cleanup list**, and a locked **success metric** (how we
   will know it worked in prod). Cheap on paper, ruinous in code - that is why it is here.
4. **Post-PR** - the draft PR is up and `dw-pr-ready` is watching it; the dev decides
   when it flips to ready.

Between gates the conductor runs autonomously and is interruptible - redirect any time.

## The spine (default, adaptive)

Reorder or skip per task. Open every phase by surveying the in-scope skills (below).

1. **Ground** - recall `dw-knowledge`; gather codebase + ticket context (ticket from the
   branch); recommend an approach. Bug tasks: establish root cause (below).
2. **Grill** - gate 2.
3. **Simplify the plan** - cut steps and scope beyond what the change needs, before the gate.
4. **Plan** - resolved-design summary with traced cause, placement contract, cleanup list,
   and success metric; write all four to the worktree context. Suggest a capture.
5. **Implement** - minimal diff, no churn. Before the first edit, call **CreateGoal** once:
   deliverable is a **draft pull request**, evidence is the PR URL, no budget. The objective
   lists the approved plan, grill record, knowledge in force, and
   `~/Documents/dw-agent-store/run-notes/<project-slug>/implement-<scope>.md`, which carries
   one checkbox per step 5-12, updated as each finishes. On resume, read that file, inspect
   tree and PR, continue the next open step - no re-plan.
6. **Ship draft, start keeping it ready** - `dw-git-ops` (draft by default). When the draft
   PR exists, call **UpdateGoal complete** (its only completion), then run **`dw-pr-ready`**
   from its directory: `node scripts/dw-pr-ready-watch.js "<full-pr-url>" --run watch-for-new
   --branch-update never`. It holds through `waiting-draft`; fold its output into steps 7-11.
7. **Simplify the diff**, then hand to Deslop.
8. **Deslop** - `dw-deslop` the diff.
9. **Review** - by the method in `references/review.md`: plan-aware conformance.
10. **Verify** *(offered)* - verify behavior; before shipping run preflight (lint/typecheck/
    test on the diff) via `dw-runbook` and `fmt` the diff. Proof is the `run.js` result
    envelope, not a claim. Recall the repo verify recipe from `dw-knowledge`.
11. **Simplify before ship** - final pass so the PR is the smallest correct change.
12. **Ready** - propose a layer-split if large; preflight green and `fmt` applied. The PR
    stays draft; the dev flips it (gate 4). The watcher keeps running.
13. **Post-merge verify** *(offered)* - delegate to `dw-post-merge-verification`, which
    reads the plan-time success metric and rules confirmed / no-effect / inconclusive.
14. **Capture** *(mandatory)* - `dw-knowledge`, especially the git/verify/ship flow worked
    out this task. Auto-captured through the write gate, no confirm; runs every task.

## Skill discovery (every step)

The plugin's closed skill set, who runs each, and when to suggest it, lives in
`rules/prefer-dw-flow.mdc`. Survey skills outside that table the same way. Run an
agent-invoked skill that is a genuinely good call and narrate it ("running `dw-deslop`
on the diff"). Suggest a user-invoked match by slash command; never call it. Flag a
notable skip in one line.

## Root cause (bug tasks)

Evidence first: search our APM (Coralogix) for the real error/stack trace; if none is
there, **ask the dev for the specific trace**. Then trace past the error to the mechanism:
the path from the real input to the *exact* code that governs the behavior, the true
source of truth - and reproduce it where you can. Confirm the traced cause at the Plan
gate. A fix at the wrong source of truth passes review and dies on staging.

## Placement contract (before code)

Approving the plan approves one paragraph: **which unit owns the state, who writes it,
who reads it, and its lifecycle.** Editing it is free; reverting it in code is costly.
What is gated vs deferred: dw-knowledge `david-grill-defers-architecture-to-specialist`.

## Cleanup while touching

For every file this change edits, the plan lists what it removes. Ask: what is only here
because of this change, or checks a case the product never wanted? Starting points, not
a ceiling: leftovers, duplication, unused code this change created, guards for cases
never asked for. Cover the happy flow. Files this change does not edit stay alone; an
empty list is valid; behavior the product asked for stays. *Done when* every edited file
has been asked and the list names each removal or says that file is clean.
When a reviewer asks whether something here is still needed, treat it the same way:
remove the leftover and reply in an unsubmitted draft naming what was removed - a
remaining read is often there only because the new code sits beside the old.

| Excuse | Reality |
|---|---|
| "The task did not ask to delete it" / "something still reads it" | Editing the file is the moment to remove what this change made leftover; a mention is not a reason to keep it. |

## Bot nits

- Easy nit, any bot: fix it in a commit. No reply, no resolve. Easy = one-commit fix that
  does not change the design.
- Complex nit from Bugbot: reply with a short reason and resolve. Complex = wrong, or the
  fix would change the design.
- Complex nit, any other bot: leave unanswered and unresolved.

## Operating principles

Canonical source is `dw-knowledge`'s `david-working-rules` - on divergence it wins.

## State / resume

At each gate, write a few lines to the worktree context dir: phase, approved plan, gate
decisions. During steps 5-12 the `implement-<scope>.md` progress file carries the
checklist; the goal ends at step 6 and the watcher has no goal. A replacement agent reads
the progress file and the goal-objective paths, inspects tree and PR, and continues the
next open checkbox - no re-grill, no re-plan. Full handoff: `dw-handoff`.

## Hard rules

- Only the four gates stop the flow; everything else runs and stays interruptible.
- At the Grill gate, follow gate 2.
- Edit only on a proven cause, traced to the true source of truth.
- Review follows `references/review.md`: in-plan findings are fixed by the implementing
  parent without raising; added scope and open questions go to the dev. `dw-pr-ready`
  mirrors this boundary with its product-impact trigger.
- Commit messages, PR title/body, and code comments are professional prose.
- Delegate to the skills; lean on each as-is.
- Restate intent and confirm before changing scope.
- Claim a phase done only with artifact proof (runbook envelope, PR URL, file path,
  pasted output). Empty delegated output is a failure to surface, not a pass.
