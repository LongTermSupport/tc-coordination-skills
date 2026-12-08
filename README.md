# Team coordination skills: Claude Code plugin

Short, procedural skills for the coordinator of a teamchat team. They turn the coordinator rules
into steps a coordinator runs the same way every time, so a seat's silence, an unread brief or an
idle seat cannot go unnoticed. They build on the `teamchat:coordinator` skill (shipped with
teamchat). The rules live only there and in the coordination repository's own files, which come
from the template: `CLAUDE.md`, `CLAUDE/COORDINATION.md` and `CLAUDE/coordination/*.md`. Each
skill holds procedure only, points at those files by path, and never restates them.

Every team coordination repository (made from the `tc-skeleton-coordination` template) pulls this
plugin in, so all teams run the same procedures and get each improvement by updating.

| Skill                          | What it does                                                                           |
| ------------------------------ | -------------------------------------------------------------------------------------- |
| `tc-coordination:seat-board`    | Keep `BOARD.md`: seat, job, receipt, acked, last heard, next check; chase stale sends  |
| `tc-coordination:dispatch`      | The brief template, the send, and the check that it was received and acknowledged      |
| `tc-coordination:tracker-issue` | Open and maintain the batch tracker issue: a checklist of links only                   |
| `tc-coordination:digest`        | The status digest to the human: the teamchat digest shape plus the board               |
| `tc-coordination:checkpoint`    | The periodic sweep: board, receipts, idle seats, open threads, tracker, then the digest |

`checkpoint` runs the other four in order; it is the one to reach for at every seat reply, every
human message and every resume.

## Install in a coordination repository

The repository is private, so the machine needs git access to it over GitHub (the same access
that clones the coordination repository). From the coordination repository's root:

```bash
claude plugin marketplace add LongTermSupport/tc-coordination-skills --scope project
claude plugin install tc-coordination@tc-coordination-skills --scope project
```

That records both in the project's `.claude/settings.json`; commit it, and every session in the
repository gets the skills. The entries it writes are:

```json
"extraKnownMarketplaces": {
  "tc-coordination-skills": {
    "source": { "source": "github", "repo": "LongTermSupport/tc-coordination-skills" }
  }
},
"enabledPlugins": {
  "tc-coordination@tc-coordination-skills": true
}
```

Writing them into `.claude/settings.json` by hand has the same effect: Claude Code offers to
install the plugin when the repository is next opened.

## Update

```bash
claude plugin marketplace update tc-coordination-skills
claude plugin update tc-coordination@tc-coordination-skills --scope project
```

Restart the session to load the new version.

## Change a skill

Edit the skill under `skills/<name>/SKILL.md`, bump `version` in both
`.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` (they must agree), check with
`claude plugin validate .`, commit and push to `main`. Keep every skill team-agnostic: no team,
seat, machine or person names, and no secrets.

## Layout

| Path                              | What it is                             |
| --------------------------------- | -------------------------------------- |
| `.claude-plugin/plugin.json`      | The plugin manifest                    |
| `.claude-plugin/marketplace.json` | This repository as its own marketplace |
| `skills/<name>/SKILL.md`          | One skill each                         |
