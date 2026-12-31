# dw-agent-skills

David Weiss agent skills — installable for **Cursor** and **Claude Code**.

## Install

```bash
# Everywhere — Claude Code (plugin) + every other agent (Cursor, Codex, Windsurf, …) via the skills CLI
npx -y github:davidweiss2-fp/dw-agent-skills

# Just the non-Claude agents
npx -y github:davidweiss2-fp/dw-agent-skills -- --only agents

# Just Claude Code
npx -y github:davidweiss2-fp/dw-agent-skills -- --only claude
```

Or one-liner:

```bash
curl -fsSL https://raw.githubusercontent.com/davidweiss2-fp/dw-agent-skills/main/install.sh | bash
```

Installed as a Claude Code plugin, the suite's hooks (knowledge auto-recall, runbook hint,
handoff nudge) wire automatically; the POC scope-gate prompt hook ships through the plugin
install only. A non-plugin install merges the command hooks into `settings.json`
additively; pass `--no-hooks` to skip. See [INSTALL.md](INSTALL.md) for details.

## Rule

With the plugin enabled, `rules/prefer-dw-flow.mdc` is always on. A request that has not used a skill starts `dw-flow`. A direction change re-walks the flow internally, checks that reading with the user, grills an open decision, and otherwise waits for approval of the next steps. The rule lists every skill in this plugin, including the three only the user can invoke, and tells the agent to suggest those by slash command.

## Skills

| Skill | Trigger | What |
|-------|---------|------|
| `dw-flow-skill` | `/dw-flow [task]` / "run the flow" / "take RD-1234 to a PR" | Adaptive conductor — drives a substantial task from understanding to a merge-ready PR (ground, grill, plan, implement, deslop, review, ship), delegating to the other `dw-*` skills and surveying in-scope skills; pauses only at 4 gates (intent / grill / plan / post-PR) |
| `dw-pr-ready-skill` | Full PR URL + "keep ready" / babysit | Watches comments, CI, review/draft state, merge queue; does not update the branch unless asked; polls every 30s; exits with next action |
| `dw-review-prs-skill` | "review the PRs I was asked to review" / "what PRs are waiting on me" / `/dw-review-prs` | Works the queue of PRs where review is requested of you and leaves every finding as an **unsubmitted** `[dev-ai]` review — reads your existing drafts, your published comments, and every other reviewer/bot comment first, skips a PR whose head SHA is already handled, and never submits without an explicit event |
| `dw-knowledge-skill` | "how do we run X here" / "remember this" / `/dw-recall` / `/dw-remember` | Live cross-project agent memory — recall before non-trivial work, capture verified+generalizable knowledge, self-update and prune; stores the method never secrets, confirms before writing |
| `dw-skill-authoring-skill` | "help me write a skill" / "review this skill" / "why won't my skill trigger" | Principles, a checklist, and a failure-mode table for authoring reliable, well-triggered Agent Skills (naming, description, progressive disclosure, scripts-vs-prose). Invoked by name |
| `dw-handoff-skill` | "write a handoff" / "hand this off" / `/dw-handoff [focus]` | Compresses the session into a self-contained, secret-scrubbed handoff doc (state, next steps, suggested next skills) in the temp dir; redaction delegated to `km-scrub` |
| `dw-grilling-skill` | "grill me on this" / "stress-test this plan" / `/dw-grill [topic]` | Interview engine — resolves a plan's open decisions one question at a time, each led by a recommended default, ending in a resolved-design summary |
| `dw-git-ops-skill` | "commit/push/branch/PR" / "ship this" / `/dw-git-ops [task]` | The suite's single git owner — worktree-first flow (`branch`→worktree, `add`/`commit`/`push`/`cap`, `pr`/`pr-ready`/`pr-draft`, `worktree-rm`, `reap`; one worktree = one branch = one scope = one PR, reaped on merge) via `ops.sh`; destructive git (`reset --hard`, force-push, `clean -f`, `branch -D`) is run raw under a judgment rubric, not blocked |
| `dw-deslop-skill` | "deslop this" / "remove the AI slop" / `/dw-deslop [path\|--staged]` | Strips AI slop (code + prose) from the branch diff — over-commenting, defensive boilerplate, `any`-casts, dead code, needless abstraction, puffery, emoji bullets — behavior-preserving, keeping legitimate code/comments at trust boundaries |
| `dw-runbook-skill` | "run the ci/test runbook" / "cache this workflow" / "promote this to a runbook" / `/dw-runbook` | Memoizes a recurring shell workflow into one cached, queued, self-cleaning command; first run captures the method to `dw-knowledge`, then promotes it to a script; `worktree`/`shared-dir` isolation with a file-based single-flight lock so parallel agents never collide |
| `dw-env-skill` | "clone" / "set up the env" / "bootstrap" / "new machine" / `/dw-env [preflight\|bootstrap]` | Owns the canonical flat `{workspace}/{repo}` layout (never a namespace subdir) with a deterministic preflight - Docker daemon, AWS credentials shape, layout - that fails fast with remediation; a bootstrap flow for new machines and repos |
| `dw-post-merge-verification-skill` | "verify the fix landed" / "did it work in prod" / `/dw-post-merge [PR URL]` | Proves a merged PR changed prod behavior instead of trusting green CI - verifies locally, queries the plan-time success metric through read-only APM/analytics tools, hands the dev a checklist for the rest, then rules confirmed / no-effect / inconclusive; never touches prod beyond read-only queries |

## Usage — dw-pr-ready-skill

Attach or invoke the skill with a full PR link:

```
https://github.com/org/repo/pull/123
```

The skill runs `node scripts/dw-pr-ready-watch.js "<url>" --run watch-for-new` and polls every 30 seconds until the PR needs attention or is ready. It does not update the branch from base.

## Usage — dw-knowledge-skill

A live, file-based agent memory that travels across sessions and projects. Recall before
non-trivial work; capture what worked.

```
/dw-recall [query]      # surface saved knowledge that may apply (advisory, read-only)
/dw-remember [what]     # capture a verified, generalizable fact or procedure
```

It recalls (`node scripts/km-recall.js <query>`), ranks hits by relevance × recency ×
confidence, and treats them as advisory — verify before relying. Capture runs automatically
once the gate passes — gate → genericize → scrub → dedup → write+index, storing the
**method, never secrets**, with no confirmation prompt and no user notification. Memories live globally in
`~/Documents/dw-agent-store/knowledge/` or project-locally in `~/Documents/dw-agent-store/projects/<slug>/memory/`.

All durable stores (knowledge, runbooks, deslop rules, run notes, handoffs) live under the
**dw-agent store** - `DW_STORE_ROOT` or `~/Documents/dw-agent-store/` - so they survive a
machine or Claude Code reinstall. `node bin/dw.js migrate` moves a legacy `~/.claude` layout
there once and leaves symlinks behind; `node bin/dw.js paths` prints the resolved locations.
The plugin's command hooks (`bin/dw-hook.js`, one dispatcher for every event) auto-recall knowledge
on each prompt and on tool failures, surface runbook hints on Bash commands, and inject the
knowledge indexes at session start - see `skills/dw-knowledge-skill/references/recall-hook.md`.

## CI

[`.github/workflows/verify.yml`](.github/workflows/verify.yml) runs on every push and pull
request to `main` (syntax check → unit tests → git-ops self-test → packaging smoke). You
can also run the same job locally with [`act`](https://github.com/nektos/act), which executes
the workflow inside Docker exactly as GitHub Actions would — useful for checking a change
before pushing.

```bash
# one-time (needs Docker running)
brew install act

# run the `verify` job
act push -j verify -e .github/act-event.json
```

Why the flags:

- The workflow only triggers on push/PR to `main`, so [`.github/act-event.json`](.github/act-event.json)
  pins the event ref to `main` — otherwise `act` skips the job on a feature branch.
- [`.actrc`](.actrc) pins the runner image (`catthehacker/ubuntu:act-latest`) so the first
  run doesn't prompt for an image size.
- On Apple Silicon, if a step hits an architecture issue, append
  `--container-architecture linux/amd64`.

## License

Copyright (c) 2026 David Weiss. All Rights Reserved. See [LICENSE](LICENSE).

Some skills are derived from MIT-licensed projects; their upstream notices are
reproduced in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
