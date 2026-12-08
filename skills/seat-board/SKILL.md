---
name: seat-board
description: Keep BOARD.md, the coordinator's record of which seat or sub-agent holds which job, its send's receipt, whether it acked, when it was last heard from and when to look again. Use at every dispatch, every seat reply and every checkpoint, and after a compaction or resume.
---

# Seat board

This skill is the procedure only. The rules it carries out live in the coordination repository
(paths from its root): `CLAUDE/coordination/seat-board-and-liveness.md` (the board, silence, idle
and absent seats, restarts), and `CLAUDE/COORDINATION.md` (the team's seats, and who can read a
seat's screen). Read them first; where this skill and they differ, they win.

## The file

`BOARD.md` at the root of the coordination repository. Keep its tables and columns as the file
defines them; write a send's receipt state beside its id in the "Sent" column.

## Receipts

`teamchat help status` defines the receipt record and its states (`none`, `delivered`, `held`,
`bounced`, `recorded`).

**Needs teamchat v0.1.0 or later** (lts-agentic-teamchat). Check first: `teamchat help status`
must show `teamchat status [<event-id>] [--all-open]`. An older kit takes no argument and exits
64; ask the seat that installs the kit to upgrade it. Until then, the only receipt signal is the
STATUS section of your next delivery, and a seat whose kit posts no receipts never shows one: a
silent seat can only be asked.

- One send: `teamchat status '<event-id>'`, where the id is the send's Matrix event id (`$` and
  43 characters) as the send printed it. Anything else is refused as a usage error (exit 64).
- Every send not yet settled: `teamchat status --all-open`.
- Receipts also arrive beside items in `teamchat recv`.

## Refresh

1. Run `teamchat status`. Every seated member has a row; a member not seated is marked absent.
2. Run `teamchat status --all-open` and write each open send's state on its row.
3. Act on each row by its state, as `seat-board-and-liveness.md` directs: chase silence, recover a
   stuck seat, give an idle seat its next unit (`dispatch` skill).
4. Give every row a new next check.
5. Commit and push `BOARD.md`.
