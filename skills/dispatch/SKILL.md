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

A dispatched agent inherits none of your context, so the brief carries everything it must keep.
Fill every line:

```text
Tracking: <plan and task, or full issue URL>
Acceptance: <the one thing you will check, in one line>
Rules: <the baseline block below, verbatim, then the team's own additions from CLAUDE/COORDINATION.md>
Report: <where the full report goes>; <the short reply wanted>
```

### The baseline block

Every brief's `Rules` carries this block verbatim, on every team, ahead of the team's own
additions. The team's layer lists only what it adds; it does not copy these lines.

```text
- Never read, print, glob, search or name a secret file, by any route. Never put a credential in
  a message, a file or a commit.
- No destructive git: no force push, reset --hard, stash, amend, history rewrite or forced
  branch delete. Commit with explicit paths; push each finished unit.
- Work is tracked in <plan and task, or issue URL>. Tick the task, journal as you go, and put
  your full report in <path>. Reply in under 1,500 characters, naming the commit.
- Never ask the human anything; ask the coordinator. Never use an interactive question tool.
- When you run out of work, tell the coordinator `idle, ready`.
- Clean up your own branches and worktrees as part of done. Issue and pull request mentions are
  full markdown links.
```

Fill the two placeholders in the third line from the brief's `Tracking` and `Report` lines.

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
