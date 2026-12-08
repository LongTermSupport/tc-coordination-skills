---
name: dispatch
description: Send one unit of work to a seat with a complete brief, record it on the board, and confirm it was received and acknowledged. Use whenever a seat gets a job, including an idle seat that said "idle, ready".
---

# Dispatch

This skill is the procedure only. The rules live in the coordination repository (paths from its
root): `CLAUDE/coordination/dispatch-and-briefs.md` (who gets the work, what every brief carries,
when a unit is done), `CLAUDE/coordination/seat-board-and-liveness.md` (acks and chasing), and
`CLAUDE/COORDINATION.md` (the seats, and the team's verbatim brief block). Read them first; where
this skill and they differ, they win.

## Pick the seat

Read `CLAUDE/COORDINATION.md`'s seat table and `BOARD.md`, then pick the seat by the rules in
`dispatch-and-briefs.md`.

## Write the brief

Fill every line:

```text
Tracking: <plan and task, or full issue URL>
Acceptance: <the one thing you will check, in one line>
Rules: <the verbatim brief block from CLAUDE/COORDINATION.md>
Report: <where the full report goes>; <the short reply wanted>
```

## Send it

1. Short: `teamchat say --to <seat>` with the brief on stdin. Long: commit and push the brief
   first, then `teamchat ping fetch <ref> --to <seat>`.
2. Write the send's event id on the seat's `BOARD.md` row at once, with its next check.
3. Journal the dispatch with `CLAUDE/Plan/mkplan.bash --journal`.

## Check it arrived

1. `teamchat status '<event-id>'` (the `seat-board` skill says which id and what the states mean).
2. Watch for the seat's ack, then its `done` with a commit. Chase as `seat-board-and-liveness.md`
   says.
3. On `done`, check the four things `dispatch-and-briefs.md` ("Done") names before the row says
   done.
