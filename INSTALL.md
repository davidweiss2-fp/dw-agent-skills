# Install dw-agent-skills

## Requirements

- Node.js >= 18
- GitHub CLI (`gh`) authenticated - required by `dw-pr-ready-skill`

## Quick install

**macOS / Linux / WSL**

```bash
curl -fsSL https://raw.githubusercontent.com/davidweiss2-fp/dw-agent-skills/main/install.sh | bash
```

**Windows (PowerShell)**

```powershell
irm https://raw.githubusercontent.com/davidweiss2-fp/dw-agent-skills/main/install.ps1 | iex
```

## Targets

| Target | Command |
|-------|---------|
| **Everywhere** | `npx -y github:davidweiss2-fp/dw-agent-skills` |
| **Other agents** (Cursor, Codex, Windsurf, …) | `npx -y github:davidweiss2-fp/dw-agent-skills -- --only agents` |
| **Claude Code** | `npx -y github:davidweiss2-fp/dw-agent-skills -- --only claude` |

Under the hood:

- **Other agents** - `npx -y skills add davidweiss2-fp/dw-agent-skills --all`, then the claude-code copy is removed (Claude uses the plugin below)
- **Claude Code** - `claude plugin marketplace add davidweiss2-fp/dw-agent-skills` then `claude plugin install dw-agent-skills@dw-agent-skills`

## Flags

| Flag | What |
|------|------|
| `--dry-run` | Print commands, write nothing |
| `--force` | Reinstall even if present |
| `--only <id>` | `claude` or `agents` (`cursor` accepted as an alias for `agents`) |
| `--hooks` / `--no-hooks` | Wire agent hooks (default: on) |
| `--list` | Show providers and skills |
| `--uninstall` | Remove Claude plugin and dw hook entries |

## Hooks

The plugin ships one hook dispatcher (`bin/dw-hook.js`) wired to two events in
`hooks/hooks.json`: SessionStart and PreCompact. SessionStart injects the knowledge
indexes once per session. PreCompact injects a handoff nudge only when the session is
about to be summarized. A POC scope-gate prompt hook also registers on PreToolUse
(`Edit|Write|MultiEdit`, timeout 10): an isolated side-call judges each edit before it
lands and blocks only high-confidence protected-configuration or check-weakening edits,
feeding the reason back so the agent asks whose call it is. Prompt recall, runbook
hints, and per-tool recall stay in the dispatcher for a hand-wired hook, and are not
registered, because firing them on every prompt or tool call burns tokens; the scope
gate accepts that cost on edits only, as the POC question. PreCompact has no
`hookSpecificOutput` branch, so its nudge travels as `systemMessage` alone.

- **Claude Code as a plugin** - the plugin registers these itself on enable; the installer
  changes no settings.
- **Claude Code without the plugin** - the installer merges the same entries into
  `~/.claude/settings.json` additively: it appends to each event array, dedupes by hook
  identity (exact command string, or exact prompt text for prompt hooks), and never
  touches foreign entries.
- **Cursor / Codex / Windsurf** - the installer writes no hook settings for these
  tools; it prints the manual wiring docs (`dw-knowledge-skill/references/recall-hook.md`,
  `dw-runbook-skill/references/hook.md`, and the nudge script path). Cursor also loads
  Claude hooks from `~/.claude/settings.json` when third-party imports are enabled
  (Settings → Agents → Third-Party Imports); hooks from both files run (priority only
  settles conflicting responses), so a settings-merged scope gate already runs in
  Cursor - do not hand-wire it there as well. Hand-wire a `preToolUse` prompt hook (matcher `Write`, `timeout: 10`,
  `failClosed: false`) only when imports are off or the entry is absent, with the same
  policy text as the `PreToolUse` entry in `hooks/hooks.json`; Cursor prompt hooks
  return the same `{ok, reason}` decision and a block arrives as deny-with-reason.
  Crashes and timeouts allow the edit, but a malformed model response blocks it:
  permission hooks fail closed on invalid output even with `failClosed: false`. Keep
  the prompt texts in sync.

Pass `--no-hooks` to skip wiring. `--uninstall` removes exactly the entries the installer added.

## Verify

```bash
node bin/install.js --list
node bin/install.js --dry-run --only agents
```

After install, invoke `dw-pr-ready-skill` with a full PR URL.

## Uninstall

```bash
npx -y github:davidweiss2-fp/dw-agent-skills -- --uninstall
```

Removes the Claude Code plugin. Skills installed via `npx skills add` are managed by the skills CLI / Cursor skill manager.
