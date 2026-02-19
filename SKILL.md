---
name: taskmaster
description: |
  Stop hook that keeps the agent working until all plans and user requests are
  100% complete. Fires when the agent tries to stop, re-examines the plan and
  task list, and forces continuation if anything is unfinished. Prevents
  premature stopping on multi-step tasks.
author: blader
version: 1.0.0
---

# Taskmaster

A stop hook that prevents the agent from stopping prematurely. When a response
finishes and the agent is about to stop, this hook intercepts and prompts it
to re-examine whether all work is truly done.

## How It Works

1. **Agent tries to stop** — the stop hook fires once.
2. **The hook checks** for incomplete signals (pending tasks, recent errors).
3. **Agent is prompted** to verify: original requests addressed, plan steps
   completed, tasks resolved, errors fixed, no loose ends.
4. **On the next stop attempt**, the hook recognizes it already fired
   (`stop_hook_active=true`) and allows the stop unconditionally.

The hook is **single-fire by design**. Its value is the checklist prompt —
if the agent sees it and still tries to stop, either the work is done or
re-firing won't help.

## Loop Protection

`TASKMASTER_MAX` (default: 10) is a fallback safety net that caps total
continuations per session. It should rarely activate since the single-fire
gate is the normal exit path.

```bash
export TASKMASTER_MAX=20  # allow up to 20 continuations
export TASKMASTER_MAX=0   # infinite — never cap
```

## Setup

The hook must be registered in `~/.claude/settings.json`:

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

## Disabling

To temporarily disable, either:
- Remove or comment out the Stop hook in `~/.claude/settings.json`
- Set `TASKMASTER_MAX=1` to allow only one continuation check
