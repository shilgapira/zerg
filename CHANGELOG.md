# Changelog

What changed in each version, newest first. After an update, the boss follows the "Upgrading" steps of every version
newer than the one the team was running, oldest first. A version without them needs nothing beyond
`/reload-plugins` and having the team re-read the rules.

## 0.5.1 (2027-01-01)

- The boss's mail waiter wakes it when a session stops reading its mail. This replaces the scheduled prompt that woke
  the boss every 30 minutes to check.
- The usage limit is checked when the boss hands out work and after each merge, instead of every 30 minutes.
- A session on another computer can send a file to a named session with `upload --to <role>`, not only to the boss.
- A closed tunnel channel no longer accepts mail or files from another computer, and a file that can't be delivered
  is deleted.

### Upgrading

1. Run `/reload-plugins` in the boss's session if you haven't yet, so that the steps below use the new version.
2. The boss deletes its 30-minute mail check: find it with CronList, remove it with CronDelete, and take any mention of
   it out of `.zerg/state/boss.md`.
3. The boss reads `references/boss.md` again, then stops its mail waiter and starts it again, so that the new one runs.
4. For each open tunnel channel, the boss stops its server's background job and starts it again with
   `zerg tunnel serve <role>`. To use `upload --to`, the other computer also needs the new client:
   `zerg tunnel open <role>` prints the prompt to paste there again.

## 0.5.0 (2026-11-16)

- `/zerg:spawn` can start a session on a given model and effort, or as a fork of the current session.
- A spawned session reports back only when the session that started it needs the result.
- Usage monitoring works on Windows, including where only Claude Desktop is used.
