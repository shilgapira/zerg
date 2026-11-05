# TODO009 Show when each session was last active

- **Priority**: Low
- **Status**: Needs decision
- **Risk**: a session with a running waiter that is stuck (on a permission prompt, in a loop, stalled after a
  compaction or a usage reset) looks the same in `mail.py status` as one that is working, so nobody notices until
  its work is missed.

`mail.py status` flags CHECK only for unread mail with nobody listening. A session whose waiter runs shows
"listening" whether it is working, idle on purpose, or blocked.

The idle-on-purpose case can't come from the sessions' own files: in eight swarms checked on 2026-11-04, the state
files' Now sections are free-form ("HOLDING (boss 12:35) ...", "idle, no task; waiting for boss mail", "stopped:
run complete"), and several were stale (a finished backlog still listed as current). The boss knows who has work:
its state file records what it handed out and what is in flight.

A session's transcript (`~/.claude/projects/<folder>/<session id>.jsonl`) grows on every turn and stops when the
session is blocked or gone. Claude Code sets `CLAUDE_CODE_SESSION_ID` in the Bash tool's environment, so the waiter
can record it in its heartbeat. The transcript's location is not a documented interface.

## Options

1. The waiter records its session id; `mail.py status` adds "active <age> ago" from the transcript's last write,
   blank when the transcript can't be found (never a false alarm). The health check in `references/boss.md` compares
   it with the work the boss handed out and asks a session that has a task but has been quiet too long.
2. A STALE flag computed by `mail.py` from the state file's Now section: unreliable, since sessions don't keep that
   section in a fixed form.
3. Leave it.

## Recommendation

Option 1: a fact in the status line, the judgment with the boss, checked with a team run where a session is left
on a permission prompt.
