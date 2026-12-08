---
name: dispatch
description: Send one unit of work to a seat with a complete brief, record it on the board, and confirm it was received and acknowledged. Use whenever a seat gets a job, including an idle seat that said "idle, ready".
---

# Dispatch

Who gets the work and how briefs are delivered are in the `teamchat:coordinator` skill, sections 1
and 2. This skill is the brief template and the receipt check.

## Pick the seat

- A seat that owns the repository gets every unit in it. A sub-agent of yours only for work no seat
  owns (research, a fact-check, a review, a digest draft).
- Check the seat can do it: what its permissions deny and what it can reach. If it cannot, pick
  another seat or reshape the unit.
- One unit per brief, one branch per unit. Several things for one seat go in one brief.

## The brief

Fill every line; a brief missing one is not sent.

```text
Tracking: <plan and task, or full issue URL>
Acceptance: <the one thing you will check, in one line>
Rules: <the team's verbatim brief block from COORDINATION.md>
Report: full report to <committed file path>; reply with the commit and verdicts, under 1,500 characters.
Clean up your own branches as part of done.
When you run out of work, tell me `idle, ready`.
```

## Send it

- Short: `teamchat say --to <seat>` with the brief on stdin.
- Long: commit and push the brief first, then `teamchat ping fetch <ref> --to <seat>`.
- Write the send id on the seat's board row at once, Receipt `none`, Next check ten minutes out.
- Journal the dispatch: seat, unit, send id.

## Check it arrived

1. `teamchat status '<id>'`: the receipt. `none` after ten minutes is handled by the `seat-board`
   skill (resend once by the other route).
2. The ack: the seat replies `ack`, later `done` with its commit. No ack after ten minutes: chase
   once, by name.
3. On `done`, check the result with one cheap read (the commit, the file) before the row says done.
