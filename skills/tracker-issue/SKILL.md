---
name: tracker-issue
description: Open and maintain the GitHub tracker issue for the team's current work batch - a checklist of links only - and update it at every checkpoint. Use when a work batch opens, when a unit lands, moves or is dropped, and at each checkpoint.
---

# Tracker issue

A work batch (one coordination plan, `work-batch-N`) has exactly one tracker the human can follow.
Where the team uses an issue for it, this is the procedure. The questions-room `Tracker:` thread
form is in the `teamchat:coordinator` skill, section 3.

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

## Rules for the body

- **Links only.** Every item is a link to where the work is tracked: the issue or pull request by
  its full URL. No prose status, no logs, no pasted output. Detail lives behind the link.
- One checkbox per unit. The unit's text is plain words, no internal ids.
- An issue or PR in another repository is linked as `[repo#N](<full URL>)`, never a bare `#N`.
- No secrets, and in a public repository no names the team keeps private.

## Update it

At every checkpoint, and whenever a unit changes:

- Tick a box only after checking the result yourself (the merged commit, the closed issue).
- A unit moved to the next batch: strike it through and link its new place.
- A unit dropped: strike it through and link the human's word for it.
- A new unit: add its line.

## Close it

When every box is ticked, moved or dropped, close the issue with a link to the next batch's
tracker, opened in the same turn.
