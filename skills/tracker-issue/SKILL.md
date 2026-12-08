---
name: tracker-issue
description: Open and maintain the GitHub tracker issue for the team's current work batch - a checklist of links only - and update it at every checkpoint. Use when a work batch opens, when a unit lands, moves or is dropped, and at each checkpoint.
---

# Tracker issue

This skill is the procedure only. That each batch has one tracker, and where it is linked, are
rules in the coordination repository's `CLAUDE/coordination/planning-and-journalling.md` ("Work
batches"); link and naming rules are in `CLAUDE/coordination/human-surface.md` ("Writing") and
`CLAUDE/coordination/authority-and-security.md`; the team's tracker choice is in
`CLAUDE/COORDINATION.md`. The questions-room `Tracker:` thread form is the `teamchat:coordinator`
skill, section 3. Read them first; where this skill and they differ, they win.

## Open it

When the batch opens:

1. Create the issue in the coordination repository, titled `Tracker: work-batch-N - <the human's
   goal in plain words>`.
2. Body, in this shape and nothing more:

   ```markdown
   Priorities, in the human's words (<day>): "<verbatim>"

   Plan: [work-batch-N](<link to the plan>)

   - [ ] [<unit in plain words>](<full URL of its issue or PR>) - <seat in words>
   - [ ] ...
   ```

3. Put the issue's link on the plan's first line and in the human's `Tracker:` thread.

## Update it

At every checkpoint, and whenever a unit changes:

- Tick a box only after checking the result yourself (the merged commit, the closed issue).
- A unit moved to the next batch: strike it through and link its new place.
- A unit dropped: strike it through and link the human's word for it.
- A new unit: add its line.

## Close it

When every box is ticked, moved or dropped, close the issue with a link to the next batch's
tracker, opened in the same turn.
