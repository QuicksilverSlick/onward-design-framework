---
type: rule
description: A finish is marked with fine shimmering glitter and the large glass tick box, and a winner reveal with the same glitter, not cartoon confetti.
tags: [look, motion]
applies_to: [app, web, video]
decided: 2026-12-30
status: rule
---

# Celebrate with glitter and the glass tick

## The rule

- Fine glitter with shimmer, not cartoon confetti.
- The completed mark is the glass tick box, large and centred, with its ring and glow.
- When winners are revealed, the glitter goes off as the top person on each board appears, and as the top team appears. Once per reveal, from the winner's name or card. Not for the other places.
- Someone whose device asks for less motion sees no glitter.

## In Russell's words

The glitter and the tick: approved by seeing them built (Sat Dec 19 2026). No line recorded.

- "It should do that whenever it reveals like the top person in each one of the ones." (Wed Dec 30 2026)
- "Or the team." (Wed Dec 30 2026)

## Where it stops

- The glitter finish is not yet fitted to the shortest phone height.
- The app's own awards reveal (`src/components/awards/RevealCeremony.tsx`) goes off at first place on each board, but still with the older gold and white confetti. It has not been changed to the glitter.
- It needs a web page. PowerPoint, Keynote and Google Slides cannot run it.

## Code

In the app: `src/components/experience-pilot/onward/confetti.ts` (`glitter`).

Anywhere else (a presentation, a website): copy the marked script from [glitter.html](../snippets/glitter.html). It is one block of plain JavaScript with no library, so it works offline. Call `glitter(element)` when the winner appears. Open the file in a browser to see it.

## Related

- [depth-glass](depth-glass.md), [ring](ring.md)
