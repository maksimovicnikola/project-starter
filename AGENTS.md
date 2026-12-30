# [FILL: project name]

[FILL: one sentence, who it is for and what problem it solves]

## Where things are

- `docs/01-brief.md`: purpose and what is out of scope. Read before a new feature.
- `docs/02-flows.md`: main flows.
- `docs/03-design.md`: design rules. Read before any interface change.
- `docs/04-architecture.md`: stack, data, boundaries. Read before a structural change.
- `docs/features/`: the spec of the feature in progress.
- `docs/decisions/`: why things were decided. Don't reverse a decision without agreement.

## Procedures

If your tool hasn't loaded these as skills, open the file and follow it.

- Building a feature: `.claude/skills/new-feature/SKILL.md`
- Reviewing a screen: `.claude/skills/design-review/SKILL.md`

This repository's process takes priority over workflows from plugins or your tool. Specs, plans and progress go in `docs/features/`, decisions in `docs/decisions/`. Don't create parallel spec or plan files elsewhere.

## Working across tools

This repository is used in both Cursor and Claude Code, and the result should be the same in either. The repository is the shared memory: neither tool sees the other's conversations.

- Before continuing a feature, read "Progress" in its file in `docs/features/` and the recent commits.
- Before stopping, update "Progress" and suggest a commit.
- Put lasting rules in this file or in `docs/`, not only in one tool's own memory or settings.

## Commands

- Run the app: `[FILL]`
- All checks (linter, types, tests): `[FILL]`
- Single test: `[FILL]`
- Database migration: `[FILL]`

## How we work

- For work that touches more than one file, propose a short plan first and wait for approval.
- Do only what was asked. List anything else you notice at the end; don't fix it along the way.
- If the spec doesn't cover a case, ask. Don't invent business rules.
- If you need something still marked `[FILL: ...]`, ask for it.
- Choose the simplest solution. Add an abstraction only when something repeats a third time.
- Before adding a library, explain why what we have isn't enough.
- Before using a library's API, check its current documentation for the version in this project, through Context7 if it is available. If you couldn't check, say so.
- Business logic has tests. For a bug, first write a test that reproduces it.
- Don't change or delete a test just to make it pass.

## When work is done

- All checks pass. Say what you ran and the result. If you didn't check something, say so.
- Interface changes work at phone width and cover the states in `docs/03-design.md`.
- Important decisions are recorded in `docs/decisions/`.

## Always ask before

- deleting data or running a migration that changes it
- changing sign-in, permissions or billing
- sending messages to real users
- deploying to production

## Never

- Never put keys or passwords in code. Variable names go in `.env.example`, without values.
- Never put real personal data in tests or examples.

## Language

- Everything in the repository is in English: code, names, comments, commit messages, documentation.
- Only the text users see in the app may differ: [FILL: language and tone]. Keep it apart from the code, in translation files.
- Reply to the developer in the language they write in.

## Project pitfalls

When an agent makes the same mistake twice, add one line here. Delete it when it no longer applies.
