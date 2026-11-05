# TODO008 A model per session

- **Priority**: Low
- **Status**: Needs decision
- **Risk**: every session runs on the user's default model, so a narrow area that a cheaper model could handle costs
  as much as the hardest one, and Reviewer reads changes with the same model that wrote them.

A session's state file carries an `Autocompact:` line that `task.py open` reads and prints for `/zerg:spawn`
(`scripts/task.py`, `cmd_open`), and `task.py open <role> --autocompact` sets it when the session is created. There
is no equivalent for the model. `/zerg:spawn` already takes one: `launch.sh --model <alias or name>`, and on Claude
Desktop `start_session`'s `model`, which applies to fresh sessions only and never above the caller's
model.

## Options

1. A `Model:` line in the state file, set by `task.py open <role> --model <alias>` and printed with the rest for
   spawn's `--model`; the boss passes it on (references/boss.md); setup suggests a model per area in Product
   areas where one fits (a docs or data area on a cheaper model, Reviewer on a different one than the code's
   authors).
2. Leave the model to the user's default and let them change it in a session with `/model`.

## Recommendation

Option 1, with the default unchanged (no `Model:` line means the user's default), checked with a team run that a
session on a cheaper model still follows the zerg rules after a compaction.
