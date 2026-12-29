---
name: dw-flow
description: Drive a substantial task from understanding to a merge-ready PR as one adaptive flow - ground, grill, build, deslop, review, ship - pausing only at four gates.
---

# /dw-flow

Run the workflow conductor over a substantial plan-to-ship task. It grounds context,
grills the plan, implements, deslops, reviews, and ships a draft PR, delegating to the
other `dw-*` skills and surveying in-scope skills as it goes. Adaptive, not rigid -
every phase is reorderable and skippable; only four gates stop it.

## Invocation

`/dw-flow [optional task or ticket]` - with one, drive that; without, drive what is in
context. Nothing substantial in scope: say so in one line rather than engaging.

## Gates (the only stops)

1. **Intent** - ambiguous ask or scope change only: restate plus one-line desired
   output, then confirm. A clear ask counts as confirmed.
2. **Grill** - invoke `dw-grilling`; only questions passing its bar. Zero = finished.
   The Plan gate is the confirm.
3. **Plan** - approve before code: traced cause (bugs), placement contract, cleanup
   list, locked success metric.
4. **Post-PR** - draft PR up, `dw-pr-ready` watching; the dev flips it to ready.

Full engine: this skill's `SKILL.md`; review method in `references/review.md`.
