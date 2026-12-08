---
name: checkpoint
description: The coordinator's periodic sweep - board, receipts, idle seats, open threads, tracker, branches - running the seat-board, dispatch, tracker-issue and digest skills in order. Use on every seat reply, every human message, every resume after a stop or compaction, and before stopping.
---

# Checkpoint

This skill is the procedure only. When a checkpoint falls due, and when a stop is allowed, are
rules in the coordination repository: `CLAUDE/coordination/seat-board-and-liveness.md`
("Checkpoints"), with `CLAUDE.md` for the launch steps. Load the `teamchat:coordinator` skill and
read those first; where this skill and they differ, they win.

Run the steps in order; each names the skill or file that holds its detail.

1. **Re-read.** `BOARD.md`, the open `work-batch-N` plan, and `CLAUDE/open-work.md` if present.
2. **Board and receipts** (`seat-board` skill): `teamchat status`, then
   `teamchat status --all-open`; act on every overdue next check.
3. **Idle seats** (`dispatch` skill): every seat with no job and no recorded reason gets its next
   unit.
4. **Open threads**: `teamchat recv`, then `teamchat questions --waiting`. Act on each as the
   `teamchat:coordinator` skill's section 6 says.
5. **Tracker** (`tracker-issue` skill).
6. **Branches**: run the branch sweep in each repository you can see, by
   `CLAUDE/coordination/landing-and-branches.md` ("Branches").
7. **Digest** (`digest` skill), when one is due.
8. **Commit and push** `BOARD.md`, the plan and the journal entries for what changed.
9. **Before stopping**, check the stop condition in `seat-board-and-liveness.md`; if it does not
   hold, dispatch first.
