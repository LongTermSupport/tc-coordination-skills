---
name: digest
description: Write and send the status digest to the human in the reports room - the teamchat coordinator digest shape plus the seat board. Use when the human asks for status, at least daily while anything waits on a human, before and after an unattended window.
---

# Digest

The digest's shape, size limit and link rules are in the `teamchat:coordinator` skill, section 4
("Status digests to the human"). Follow it exactly; this skill adds the board and the checks.

## Gather (do not report from memory)

1. Refresh the board (`seat-board` skill).
2. `teamchat questions --waiting`: what waits on the human, with links (`teamchat questions
   --digest` for thread links that open inside the thread).
3. The tracker issue: what landed, what is in flight.
4. Each "done" you report: one cheap read of the commit or file, or label the line unchecked.

## Write it

- The point first, one bold line. Answer the question the human asked, if any.
- Parts, each under its heading: decisions waiting on the human, done, in flight, can wait. One
  line per item: status emoji, plain words, link.
- **Seats**: one line per seat from the board, as the human's tools name it and what it is in
  words, with its job (linked) or its reason for having none. No send ids, receipts or ids.
- Branches deleted on an agent's judgement since the last digest, if any.
- The last line: what the human must do, or "Nothing for you to do".
- One screen. Detail goes in a file, linked.

## Send it

`teamchat report` with the headline then the body on stdin. Refused as too long (exit 10): split
into numbered parts at line ends; never drop items. Never ask anything in the digest: questions
go in their own threads.
