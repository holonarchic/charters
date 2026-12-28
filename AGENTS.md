# Project instructions

These instructions apply to every AI agent and every person who works in this
repository. Put shared rules here, never in a file that only one agent reads.
`CLAUDE.md` only imports this file.

## Where to start

Read the following before you change content:

- The glossary in `site/content/` is authoritative. `kernel.md` isn't.
- [`research/handoff.md`](research/handoff.md) describes where the work stands
  and what's open. It gives the date of its status, so check newer records in
  `research/` as well.
- [`site/README.md`](site/README.md) explains how to edit and build the
  glossary site.

## Writing style

All user-facing text in this project, including documents such as
`kernel.md`, must follow the
[Google developer documentation style guide](https://developers.google.com/style).
Before writing, editing, or reviewing any user-facing content, read
[`.agents/skills/google-style/SKILL.md`](.agents/skills/google-style/SKILL.md)
and apply its checklist. If your agent supports skills, the skill is named
`google-style`.

## Working conventions

Follow these conventions in this project:

- Leave choices that have an established range of options to each charter's
  design. The framework states only that the choice exists.
- Record the author's positions, but don't write premise elaborations for
  them. Offer the literature and the reassessment, then wait for their
  answer.
- Work through open items one at a time.
- Commit and push straight to `main`, with no feature branches.
- After glossary edits, run `npx astro build` in `site/` and check the output
  for warnings. A YAML value that contains a colon followed by a space needs
  quotes.
