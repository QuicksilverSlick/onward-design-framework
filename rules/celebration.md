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
- There are two sizes: the glitter burst, and the mega burst, a huge one that fills the screen.
- Someone whose device asks for less motion sees no glitter.

## In Russell's words

The glitter and the tick: approved by seeing them built (Sat Dec 19 2026). No line recorded.

- "It should do that whenever it reveals like the top person in each one of the ones." (Wed Dec 30 2026)
- "Or the team." (Wed Dec 30 2026)
- "And add a mega glitter explosion to it too, so it's like a you know it's like a huge glitter I don't know explosion celebration whatever." (Wed Dec 30 2026)

## Where it stops

- The glitter finish is not yet fitted to the shortest phone height.
- The app's own awards reveal (`src/components/awards/RevealCeremony.tsx`) goes off at first place on each board, but still with the older gold and white confetti. It has not been changed to the glitter.
- He has not said which reveals get the mega burst.
- The mega burst is not in the app.
- PowerPoint, Keynote and Google Slides cannot run either one.

## Code

In the app: `src/components/experience-pilot/onward/confetti.ts` (`glitter`).

In a claude.ai Slides deck: copy the whole block from [glitter-slides.html](../snippets/glitter-slides.html) into the slide where the winner appears. It goes off by itself when that slide is shown. Give each winner a slide of their own: it cannot wait for a click on the same slide. Set `MEGA = true` for the mega burst.

On any other web page: copy the marked script from [glitter.html](../snippets/glitter.html). It is one block of plain JavaScript with no library, so it works offline. Call `glitter(element)` when the winner appears, or `glitter(element, true)` for the mega burst. Open the file in a browser to see it.

## Related

- [depth-glass](depth-glass.md), [ring](ring.md)
