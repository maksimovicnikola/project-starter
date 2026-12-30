# Process: from idea to pilot

One rule covers the whole process: **don't move on until "Done when" is true.** Every step leaves a file in the repository, so the next tool always has the context.

Do steps 1–5 in the Claude app and steps 6–8 in Cursor or Claude Code. You can switch between the two at any point: commit in one, continue in the other. Don't let both edit the same branch at the same time.

---

## 0. Setup

- Create a repository from this starter.
- Create a **new project** in the Claude app. An old project carries old decisions.
- Fill in the name and description at the top of `AGENTS.md`.
- Paste this into the Claude project instructions:

```
This is the [name] project. We follow the steps in PROCESS.md, one at a time.
Challenge my assumptions and say when something doesn't make sense.
Don't suggest new features until the brief is finished.
Write the result of each step in English, as Markdown for the matching file in docs/.
Talk to me in the language I write in.
```

- Add these to the project files: `PROCESS.md`, `AGENTS.md`, the four numbered files in `docs/`, and `.claude/skills/design-review/SKILL.md`. The Claude app doesn't read the repository, so this is how it gets the same templates and rules.
- After each step, save the finished document in the repository and replace the old copy in the project files. **If the two differ, the repository is right.**

**Done when:** the repository and the Claude project exist.

---

## 1. Problem and brief → `docs/01-brief.md`

```
I want to work out [idea]. Take me through questions, one at a time.
Start with the problem and who has it, and only then the solution. Ask for
real examples, not opinions. When you have enough, fill in docs/01-brief.md.
Mark everything I haven't confirmed as an assumption.
```

**Done when:** you can say in one sentence who it is for, what problem it solves and what the first version deliberately leaves out.

---

## 2. Reality check

Test the riskiest assumptions from the brief against real people and the market.

```
Use the brief to write a guide for a 30-minute user interview.
Ask what they do today and when they last had the problem, not whether they
like the idea. Check these assumptions in particular: [list].
```

```
Who already solves this, globally and locally? Include substitutes such as
spreadsheets, chat groups and paper. Cite sources and say what you couldn't verify.
```

**Done when:** you have talked to at least one person who would pay, updated the brief, and know what that person uses today.

---

## 3. Flows → `docs/02-flows.md`

No screens yet. First, what the user does, step by step.

```
From the brief, pick up to 3 flows the first version makes no sense without.
For each, write the trigger, the steps, the end and what can go wrong.
Count the taps and suggest how to reduce them. Fill in docs/02-flows.md.
```

**Done when:** the most frequent flow has the fewest steps, and you know what happens in each flow when something goes wrong.

---

## 4. Wireframes and a test

Gray, with no branding. The goal is layout and order, not beauty.

```
In Claude Design, make gray wireframes for the "[name]" flow in docs/02-flows.md.
No colors, branding or illustrations. Use real names and data: [examples].
Make 3 genuinely different approaches to the layout, not 3 versions of one.
```

Show the chosen wireframe to a user. Give them a task and **stay quiet while they solve it**.

**Done when:** the user completes the main task without your help.

---

## 5. Visual direction → `docs/03-design.md` and `design/tokens.css`

1. Put 3–5 screenshots in `design/reference/`. For each, write down **exactly what** you like.
2. Fill in "Direction" in `docs/03-design.md`.
3. Take **one** key screen all the way, in 3 different directions. Choose one.
4. Derive the tokens from it, and only then the other screens.

```
Read docs/03-design.md and look at the references. Make the "[name]" screen in
3 directions that differ in typography, density and layout, not only in color.
Respect the "Avoid" list. Use real data, including the longest name.
```

```
Critique the chosen screen as a strict designer. What looks like a template?
What would you remove? Give at most 5 points, most important first.
```

**Done when:** the direction is chosen, the tokens are filled in, and the main screens cover every state in `docs/03-design.md`.

Export the screens (PNG and HTML) to `design/reference/screens/`. The HTML shows the intended look. It is not code to copy.

---

## 6. Architecture and skeleton → `docs/04-architecture.md`

From here on, work in Cursor or Claude Code. The prompts are the same in both.

```
Read everything in docs/. Propose the simplest stack that covers the brief, with
one alternative and the reasons. I work alone, [X] hours a week, and I know [technologies] best.
Don't write code yet. Fill in docs/04-architecture.md.
```

Then build the skeleton: one screen that reads one record from the database, with sign-in and a test, **deployed to a real URL**.

- Fill in the commands in `AGENTS.md`.
- Run the linter, type checks and tests in CI. An agent makes fewer mistakes when a tool corrects it right away.

**Done when:** one command runs every check, and a change reaches the real URL without manual work.

---

## 7. Build, feature by feature → `docs/features/`

The same loop for each feature:

1. **Spec:** copy `docs/features/0000-template.md` and fill it in.
2. **Plan:** the agent proposes a plan, and you read it before any code.
3. **Code:** small steps, tests for business logic, one commit per step, and "Progress" kept up to date.
4. **Check:** run the app and go through the flow yourself, on a phone if users will be on one.
5. **Design:** compare it with the exported screen.

```
Use the new-feature skill for docs/features/[file].md. Plan first, then wait for my approval.
```

New feature, new agent conversation. Long conversations make the results worse.

**Done when:** every flow in `docs/02-flows.md` works on the real URL.

---

## 8. Pilot

- One real user, real data. Set everything up for them yourself.
- Track the one number from the brief, not ten.
- Check before the pilot: database backup and a **tested restore**, error tracking, secrets kept out of the repository, who can see whose data, protection of personal data.
- When the agreed period ends, ask for money. "I like it" is not an answer.

**Done when:** the user pays, or you know exactly why they won't.

---

## 9. Bring the lessons back to the starter

```
Review docs/decisions/ and the changes to AGENTS.md in this project. What applies to
every future project, and what only to this one? Suggest at most 5 changes to the
starter, including what should be deleted.
```

**Done when:** the starter is updated and no longer than it needs to be.
