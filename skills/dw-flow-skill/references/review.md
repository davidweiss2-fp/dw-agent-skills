# Review method - plan conformance

One question: **does the implementation deliver what the plan agreed - nothing
missing, nothing added - and does the agreed behavior actually work?**

Inputs: the approved plan (agreed scope, placement contract, success metric), the diff,
and the verify evidence. Run it as a fresh reviewer given those inputs, not as the
implementer defending them.

## Check

- **Missing.** Every agreed item is present and behaves as agreed. Name the plan item
  each gap maps to ("plan: X; diff: no X").
- **Added scope.** Anything beyond the plan - extra behavior, files, options, guards for
  cases the plan never asked for - is a finding, however sensible it looks. Also defects
  in code this change did not touch: out of scope, raise, do not fix here.
- **Works.** The agreed behavior is proven, not asserted: relevant tests pass, and each
  new/changed test can fail. For each test, name the production change that would fail
  it; if none exists, or the expectation was derived from the implementation instead of
  the requirement, that is an in-plan finding. Tests asserting that text appears in a
  file, or pinning a constant/blob, prove nothing.
- **Leftovers.** In edited files, what is only still here because of this change comes
  out (SKILL.md "Cleanup while touching"). "Still referenced" is not a reason to keep it.

## Authority - who fixes, who decides

- **In-plan findings** (missing, broken, unproven agreed behavior): the implementing
  parent fixes them silently. No need to raise.
- **Added scope and open questions** (the plan does not answer it, or fixing it would
  change what was agreed): raise to the dev as a short list - finding, why it is beyond
  the plan, options. Do not fix, do not expand scope, do not start a new flow from
  review. The PR stays draft (gate 4), so nothing ships on an undecided finding.
- Each finding is one concrete instruction with its target named ("add X", "remove Y",
  "test through Z").

## Loop

Re-check after every fix or push, scoped to the plan items the fix touched plus any new
added scope it introduced. Stop when no in-plan finding remains; added-scope items stay
listed for the dev and do not block the loop.

Escalate to the dev, with the findings and fixes already tried, when:

- the same finding survives two fixes (it is misstated, or cannot land where attempted -
  say which), or
- a fix creates the next finding (the design, not the code, is wrong - reopen the
  placement contract rather than iterating).
