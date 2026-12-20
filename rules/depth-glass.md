---
type: rule
description: The page is lit from the top with slow white light behind it, cards are glass, and surfaces carry no colour.
tags: [look]
applies_to: [app, web, video]
decided: 2026-12-19
status: rule
---

# Glass cards over a lit page

## The rule

- Page: lit from the top, a little lighter at the top, falling to near black at the bottom and edges. No colour.
- Light: two soft patches of plain white light drift slowly behind the content and the top light swells gently. No colour, no star points, no texture.
- Cards: glass. They blur and brighten what is behind them, with a bright line along the top edge, a faint sheen from the top-left corner and a soft shadow underneath.
- Surfaces carry no colour. Colour is kept for meaning (see [colour-meanings](colour-meanings.md)).
- Body text never sits straight on a moving light. It sits on a card or on the still page.
- All motion stops under `prefers-reduced-motion`.
- This is part of the brand, not only of onboarding.

## In Russell's words

- "let's go with this. Let's apply it across the onboarding flow and as part of our branding for now" (Sat Dec 19 2026)

## Where it stops

- "For now": built on the onboarding flow, dark theme only. The light theme is a plain white page with ink text and no glass.
- No lens-style bending at the card edges: that needs an SVG filter Safari will not run.

## Code

`src/components/experience-pilot/onward/onward-onboarding.css` ("Depth" comments; exact values in [tokens](../tokens/tokens.md)). To take it to other screens, move those rules to `onward.css` and widen the selector.

## Related

- [buttons-and-links](buttons-and-links.md), [colour-meanings](colour-meanings.md), [tokens](../tokens/tokens.md)
