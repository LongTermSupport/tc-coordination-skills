---
name: seat-board
description: Keep BOARD.md, the coordinator's record of which seat holds which job, whether it acked, when it was last heard from and when to look again. Use at every dispatch, every seat reply and every checkpoint, and after a compaction or resume.
---

# Seat board

The rules behind this procedure are the `teamchat:coordinator` skill, section 1 (sending is not
delivering, chase silence, an idle seat gets its next job). Load that skill first; this one says
how to keep the record that makes those rules checkable.

## The file

`BOARD.md` at the root of the coordination repository, committed at every checkpoint. One row per
seat, and one per running sub-agent in its own table.

| Column     | Holds                                                         |
| ---------- | ------------------------------------------------------------- |
| Seat       | the name `teamchat status` prints, and what it is in words    |
| Job        | the one unit it holds now, with its plan task or issue link   |
| Sent       | the send or ping id                                           |
| Receipt    | none / delivered / read, from `teamchat status '<id>'`        |
| Acked      | no / yes / done (with the commit)                             |
| Last heard | when the seat last spoke                                      |
| Next check | when you look again, and what you expect to see by then       |

A seat with no job carries a recorded reason instead (absent, out of tokens, waiting on a named
seat). "Nothing assigned" is never a reason.

## Refresh

1. Run `teamchat status`. Every seated member has a row; a member not seated is marked absent,
   and its work waits (say so in the human's thread if the human is waiting on it).
2. For every row whose receipt is not `read`, run `teamchat status '<id>'` and write what it shows.
3. Act on each row by its state:
   - **Receipt `none` for 10 minutes or more:** the seat has not got it. Confirm it is present,
     resend once by the other route (`say` instead of `ping fetch`, or the reverse), record the new
     id, and tell the seat that owns teamchat. Never send a third copy blind.
   - **Delivered, no ack for 10 minutes:** chase once, by name. Still nothing at the next check:
     ask a seat that can see its session to look, read-only.
   - **Acked, but no commit, branch or report by its next check:** chase the same way.
   - **`idle, ready`:** give it its next unit now (`dispatch` skill).
4. Every row gets a new `Next check`. A row not refreshed this checkpoint is unknown, not fine.
5. Commit `BOARD.md`.

## Before taking a unit yourself

Read the board. If any seat is idle or under-used, the unit is theirs.
