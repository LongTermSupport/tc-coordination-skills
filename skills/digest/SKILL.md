---
name: digest
description: Write and send the status digest to the human in the reports room - the teamchat coordinator digest shape plus the seat board. Use when the human asks for status, at least daily while anything waits on a human, before and after an unattended window.
---

# Digest

This skill is the procedure only. The digest's shape, size and link rules are in the
`teamchat:coordinator` skill, section 4; how to write for the human is in the coordination
repository's `CLAUDE/coordination/human-surface.md` ("Writing"); checking each claim is
`CLAUDE/coordination/truth-and-verification.md`; the windows that need a digest are
`CLAUDE/coordination/unattended-runs.md`. Read them first; where this skill and they differ, they
win.

## Gather

1. Refresh the board (`seat-board` skill).
2. `teamchat questions --waiting` for what waits on the human; `teamchat questions --digest` posts
   their thread links.
3. The tracker: what landed, what is in flight.
4. Each "done" you will report: one cheap read of the commit or file, or label the line
   unchecked.

## Write it

In the shape the coordinator skill's section 4 gives, with a **Seats** part: one line per board
row, the seat in words and its job (linked) or its reason for having none. Add the branches
deleted on an agent's judgement since the last digest, if any.

## Send it

`teamchat report` with the headline then the body on stdin. Refused as too long (exit 10): split
into numbered parts at line ends; never drop items.
