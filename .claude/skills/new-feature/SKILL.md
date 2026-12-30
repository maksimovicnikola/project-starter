---
name: new-feature
description: Build one feature from spec to verification. Use when the user asks for a new feature or mentions a file in docs/features/.
---

# New feature

1. **Spec.** Read the file in `docs/features/`. If there is none, create it from `docs/features/0000-template.md` and ask the missing questions. If "Progress" shows an approved plan, continue from "Next" instead of planning again. Check that the feature isn't listed under "Out of scope" in `docs/01-brief.md`; if it is, say so and stop.
2. **Plan.** Write which files you will change, in what order, and how you will verify the result. Name the risks. **Wait for approval**, then save the plan under "Progress".
3. **Build.** Work in small steps that each pass the checks on their own. Write tests for the business rules in the spec first, then the code. After each step, update "Progress" and suggest a commit.
4. **Verify.** Run all checks listed in `AGENTS.md`. Run the app and go through every item under "Done when". For interface changes, use the `design-review` skill.
5. **Report.** Keep it short: what works, what was verified and how, what wasn't verified, what you noticed but didn't touch. If an important decision was made, record it in `docs/decisions/`.
