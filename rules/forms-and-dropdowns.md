---
type: rule
description: Labels line up with the text in their box, a filled box settles into the glass, an empty one stays dashed, and a dropdown is always GlassSelect.
tags: [look]
applies_to: [app, web]
decided: 2026-12-19
status: rule
---

# Forms settle into the glass

## The rule

- A label starts where the text inside its box starts (14px in), white and bold.
- A dashed border means "put something here". An empty box stays dashed.
- A filled box settles into the glass like a set photo: soft edge, a light line along the top, a shadow beneath, over half a second.
- A dropdown is `GlassSelect`, never the browser's own `<select>`: the browser draws that list and it cannot take the look.
- Closed, it is a settled glass box with the soft glass arrow, which flips up while open. Open, the list is a glass sheet as wide as its box, every row a full-size tap target, the chosen row bold with the small glass tick box.
- An optional field is left optional. Do not block the member on it.

## In Russell's words

- "Yeah, that's much better." (Sat Dec 19 2026, the dropdown standard)

## Code

`src/components/experience-pilot/onward/GlassSelect.tsx`.

## Related

- [buttons-and-links](buttons-and-links.md), [photos-and-pictures](photos-and-pictures.md)
