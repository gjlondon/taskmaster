# Taskmaster

A stop hook for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) that prevents the agent from stopping prematurely. When the agent finishes a response and is about to stop, Taskmaster intercepts and prompts it to re-examine whether all work is truly done.

## How It Works

1. **Agent tries to stop** — the stop hook fires once.
2. **Transcript check** — the hook scans recent transcript for incomplete tasks or errors.
3. **Agent is prompted** to verify: original requests addressed, plan steps completed, tasks resolved, errors fixed, no loose ends.
4. **If work remains**, the agent continues working. On the next stop attempt, the hook recognizes it already fired (`stop_hook_active=true`) and allows the stop unconditionally.

The hook is **single-fire by design**. Its value is the checklist prompt — if the agent sees the checklist and still tries to stop, either the work is done or re-firing won't help. The prompt respects user intent — if the user explicitly changed their mind, withdrew a request, or said to skip something, those items are treated as resolved.

## Install

```bash
git clone https://github.com/blader/taskmaster.git
cd taskmaster
bash install.sh
```

This will:
- Copy the skill to `~/.claude/skills/taskmaster/`
- Register the stop hook in `~/.claude/settings.json`

Restart your coding agent after installing.

### Manual install

If you prefer to install manually:

1. Copy `SKILL.md` to `~/.claude/skills/taskmaster/SKILL.md`
2. Copy `check-completion.sh` to `~/.claude/skills/taskmaster/hooks/check-completion.sh`
3. Make it executable: `chmod +x ~/.claude/skills/taskmaster/hooks/check-completion.sh`
4. Add this to your `~/.claude/settings.json`:

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "$HOME/.claude/skills/taskmaster/hooks/check-completion.sh",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

## Uninstall

```bash
cd taskmaster
bash uninstall.sh
```

## Configuration

Control the maximum number of continuation cycles via the `TASKMASTER_MAX` environment variable:

```bash
# Default: 10 continuations before the hook stops blocking
export TASKMASTER_MAX=20   # allow up to 20
export TASKMASTER_MAX=0    # infinite — never cap (relies on transcript analysis only)
export TASKMASTER_MAX=1    # minimal — one review pass then allow stop
```

## How the stop logic works

The hook is single-fire with a safety-net counter:

1. **Counter guard** — if the counter reaches `TASKMASTER_MAX`, allow stop (hard cap, default 10). This is a fallback safety net that should rarely activate.
2. **Single-fire gate** — if `stop_hook_active=true` (the hook already fired this cycle), allow stop unconditionally. This is the normal exit path.
3. **Transcript analysis** — on the first fire only, scans the last 50 lines for pending/in-progress tasks or tool errors to add context to the checklist prompt.

The hook **blocks** on first fire, sending the agent a checklist prompt. On second fire, it exits immediately.

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) with hooks support
- `jq` (for the install script and the hook itself)
- `bash`

## License

MIT
