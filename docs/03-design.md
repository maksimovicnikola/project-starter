# Design

## Direction

- **Three words for the feeling:** [FILL: specific ones, not "modern" or "clean"]
- **The opposite:** [FILL: what it must never look like]
- **Where it comes from:** [FILL: an object, place or habit from the user's world]
- **One recognizable detail:** [FILL: what identifies the screen without a logo]
- **Density:** [FILL: few items and more space, or a lot of data on one screen, and why]

## References

| Image in `design/reference/` | Exactly what we take | What we don't take |
|---|---|---|
| [FILL] | | |

## Avoid

The most common signs of a generic AI look. An exception needs a reason from "Direction".

- purple and blue-purple gradients, glows and frosted glass
- emoji instead of icons
- everything in identical rounded cards with shadows
- cards with a colored left border
- a row of three equal cards with an icon, a heading and a sentence
- everything centered, everything the same size
- invented numbers, testimonials and data
- phrases such as "Take it to the next level", "effortlessly", "all in one place"
- animation that doesn't explain a change

## States

Every screen with data has an answer for each row.

| State | Question |
|---|---|
| Empty | What can the user do right away? |
| Loading | Does the layout stay in place? |
| Error | What happened, and what now? |
| Slow or lost connection | Is what they entered saved? |
| Lots of data | How do they quickly find what they need? |
| Long text | Where does it wrap? |
| Success | How do they know it's done, and can they undo it? |

## Text

- A button says what it does: "Move booking", not "Confirm".
- An error says what to do, without blame or technical terms.
- Form of address: [FILL: formal or informal]

## Implementation rules

- Colors, fonts, spacing and radii come only from `design/tokens.css`. If a value is missing, ask; don't hard-code it.
- Look for an existing component first. Create a new one only if none fits.
- Build every state from the table above that the screen can have.
- Follow the "Avoid" list and the "Text" section.

## Tokens

Values live only in `design/tokens.css`. Write the reason here, not the number.

- Colors: [FILL: what each color means]
- Typography: [FILL: why this font; check that it covers every character of the app's language]
