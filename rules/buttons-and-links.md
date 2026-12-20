---
type: rule
description: Every button is glass, the next-step button is clear glass inside the ring, quiet links are soft grey with a small icon, and buttons never grow.
tags: [look]
applies_to: [app, web]
decided: 2026-12-19
status: rule
---

# Tappable things are glass

## The rule

- Tappable things are glass. All buttons are glass.
- The next-step button is clear glass inside its turning ring, with a white label.
- Quiet text links are soft grey with a small icon on the left: no underline, no blue.
- Buttons never grow to fill spare height. A button keeps its size on every phone.
- A button inside a panel has breathing room left, right and below (about 25px).
- A link that sits above a button keeps about 22px of space between them.
- A down arrow in glass sits 2px low to look centred, because the glass is lit from above.
- A picked answer shows the small glass tick box. A lone tick box is centred on its row.
- Every tap target is at least 48px tall.

## In Russell's words

- "I kind of like this button" (Sat Dec 19 2026, the clear glass next-step button)
- "That's better." (Sat Dec 19 2026, the smaller Continue)
- "There you go. That's better." (Sat Dec 19 2026, the tick box centred)

## Where it stops

- Dark Onward screens. The classic gold buttons still stand on the marketing pages until the brand UI is redone.

## Code

`onward-onboarding.css` (`[data-ow-next]`, `[data-ow-quiet]`, `[data-ow-tick]`, `[data-ow-inset]`).

## Related

- [ring](ring.md), [depth-glass](depth-glass.md), [forms-and-dropdowns](forms-and-dropdowns.md)
