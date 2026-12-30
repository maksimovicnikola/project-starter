---
name: design-review
description: Review a screen against the project's design, its states and the signs of a generic AI look. Use after an interface change or when the user asks for a critique of a screen.
---

# Design review

Look at the rendered screen, not only the code. If you can't render it, say so and ask for a screenshot.

1. **Task.** What does the user do here? Is the main action the first thing they see? Compare the number of taps with `docs/02-flows.md`.
2. **Consistency.** Compare it with the screen in `design/reference/screens/`. Look for values that bypass `design/tokens.css`.
3. **Real data.** Try the longest name, zero items, one item and a hundred items, and the special characters of the app's language.
4. **States.** Go through the states table in `docs/03-design.md`.
5. **Accessibility.** Text contrast of at least 4.5:1, touch targets of at least 44 px, keyboard use, visible focus.
6. **Template look.** Go through the "Avoid" list in `docs/03-design.md`. What could be deleted without anyone noticing?

Return at most 7 findings, most important first. For each: where it is, why it hurts the user, and the specific change. Don't change anything until the user picks what to fix.
