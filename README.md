# Project starter

A starting point for every new product, from idea to pilot. It is not tied to any technology: you choose the stack in step 6, once you know what you are building.

## One-time setup

1. Push this folder to GitHub. Include the files that start with a dot.
2. In the repository settings, turn on **Template repository**.

## Starting a new project

1. On GitHub, click **Use this template** and create a new repository.
2. Clone it and open it in Cursor or Claude Code.
3. Create a new Claude project for the product.
4. Open `PROCESS.md` and start at step 0.
5. Replace this README with a description of the product.

## What to fill in, and when

Everything you need to fill in is marked `[FILL: ...]`. Search the repository for `[FILL` to see what is left. Don't fill everything on day one: each file has its step.

| Step | File | What you add |
|---|---|---|
| 0 | `AGENTS.md` | Project name, one-sentence description, language of the in-app text |
| 1 | `docs/01-brief.md` | Problem, users, first version, what is out of scope |
| 3 | `docs/02-flows.md` | Up to 3 main flows and their screens |
| 5 | `docs/03-design.md` | Visual direction, references, tone |
| 5 | `design/tokens.css` | Colors, fonts, radii |
| 5 | `design/reference/` | Screenshots you like and the exported final screens |
| 6 | `docs/04-architecture.md` | Stack, data model, constraints |
| 6 | `AGENTS.md` | Commands |
| 6 | `.env.example` | Names of environment variables, never values |
| 7 | `docs/features/` | One file per feature, copied from the template |
| Any | `docs/decisions/` | One short file per important decision |
| Any | `AGENTS.md`, "Project pitfalls" | One line when an agent repeats a mistake |

## What you normally leave alone

| File | Purpose |
|---|---|
| `CLAUDE.md` | Imports `AGENTS.md`, so the rules live in one place |
| `.cursor/rules/ui.mdc`, `.claude/rules/ui.md` | The same pointer to the design rules, one per tool. Change the rules in `docs/03-design.md` |
| `.claude/skills/new-feature/` | Procedure for building one feature. Cursor reads this folder too |
| `.claude/skills/design-review/` | Procedure for reviewing a screen |
| `PROCESS.md` | Steps, prompts and exit criteria |
| `.gitignore`, `.editorconfig` | Extend them if your stack needs it |

## Current library documentation

Agents look up library documentation through Context7.

- **Cursor:** already configured in `.cursor/mcp.json`. Turn the server on in Cursor's MCP settings if asked.
- **Claude Code:** add the `context7` plugin to your Claude account once, and it is available in every project.

An API key is optional and raises the usage limits. Never commit it: add it in your own user settings, not in this repository.

## Getting similar results in both tools

The same instructions don't guarantee identical code, but these settings remove most of the difference:

- **Model:** choose the same Claude model in both. In Cursor, pick it by name instead of using Auto.
- **Cursor settings:** under **Rules, Skills, Subagents**, keep **Include third-party Plugins, Skills, and other configs** on. It lets Cursor load the skills in `.claude/skills/`.
- **Personal rules:** keep your Cursor user rules and `~/.claude/CLAUDE.md` short, and don't put project rules there.
- **Checks:** the linter, type checks and tests from step 6 are what really keeps the code consistent. Set them up before building features.

To check the setup, ask the same question in both tools:

```
Which project instructions and skills do you have here? What must you do before changing the interface, and where do plans go?
```

Both should mention `new-feature`, `design-review`, `docs/03-design.md` and `docs/features/`.

## Keeping the starter useful

After each project, do step 9 in `PROCESS.md`. Bring back only what applies to **every** project. Colors, stack and product rules stay with their product.
