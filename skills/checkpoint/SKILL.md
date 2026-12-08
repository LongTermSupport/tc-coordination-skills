---
name: checkpoint
description: The coordinator's periodic sweep - board, receipts, idle seats, open threads, tracker - running the seat-board, dispatch, tracker-issue and digest skills in order. Use on every seat reply, every human message, every resume after a stop or compaction, and before stopping.
---

# Checkpoint

A checkpoint is every reply from a seat, every human message, and every resume after a stop or a
compaction. Run the steps in order; each names the skill that holds its procedure. The rules
behind them are the `teamchat:coordinator` skill; load it first.

1. **Re-read, do not remember.** After a compaction or a gap, read `BOARD.md`, the open batch plan
   and its open-work file before anything else.
2. **Board and receipts** (`seat-board`): `teamchat status`, then `teamchat status '<id>'` for every
   unread send. Act on every overdue next-check: resend a receipt still `none` after ten minutes,
   chase a missing ack.
3. **Idle seats** (`dispatch`): every seat that said `idle, ready`, or has no job and no recorded
   reason, gets its next unit now, with a full brief and its send id on the board.
4. **Open threads**: `teamchat recv`, then `teamchat questions --waiting`. Pass on every human
   answer not yet acted on; close every thread whose work is done (coordinator skill, section 6).
5. **Tracker** (`tracker-issue`): tick what you checked as landed, move or strike what changed, add
   new units.
6. **Branches**: run the branch sweep in each repository you can see. Merged or proven lossless:
   delete. No value: an agent verdict, checked by a second review agent, logged and listed in the
   next digest.
7. **Digest** (`digest`): if the human asked, or a day has passed with anything waiting on them.
8. **Commit and push** `BOARD.md`, the plan and the journal entries for what changed.

## Before you stop

A stop is fine only when every seat has a job or a recorded reason, and every wait is armed (a
next check on its row, a background wait or a cron). Otherwise dispatch before stopping.
