---
type: rule
description: Four colours with four jobs (blue tap, green done, gold earned, orange-red urgent); surfaces have none; the ring is the one next step; quiz colours choose the path.
tags: [look]
applies_to: [app, web, video]
decided: 2026-12-07
status: rule
---

# Colour means something, or it is not there

## The rule

- Surfaces carry no colour: glass over near-black in dark, ink on white in light. The ring and the four colours below are the only colour on a screen.
- Four colours, four jobs, named by job so a hue can change in one place:
  - blue (`--ow-tap`): you can tap this;
  - green (`--ow-done`): done or saved. Never a button;
  - gold (`--ow-earned`): points, ranks and results. Never a button;
  - orange-red (`--ow-urgent`): closing soon or needs you.
- Colour goes on edges, icons and small labels, never on a whole panel, and is never the only signal.
- The turning ring is the one next step (see [ring](ring.md)).
- Red still means an error and is not themed.
- On the dark onboarding screens the buttons, the step counter and picked answers are glass, not blue or green: the ring and the tick box carry "tap this" and "done" there. A finished step is near-black, not green. A quiet link is soft grey, not blue.
- Quiz result colours choose the path: red and orange recommend Reset; green is the other route and points to Refine or Renew.
- The quiz score is never shown to a member, only the colour and its name.
- Values are in [tokens](../tokens/tokens.md).

## In Russell's words

The colour plan was approved Mon Dec 7 2026 and the neutral surfaces Dec 8-10 2026, before the sessions recorded in `sources/`; the code comment at the top of `onward.css` is the record. The glass counter and buttons were decided Sat Dec 19 2026, recorded as rulings in [decisions](../sources/decisions-2026-12.md).

## Where it stops

- Blue, green, gold and orange-red are live on the app's Today screens in both themes. On onboarding only the dark, glass form has been looked at by Russell.
- Gold and orange-red are not used anywhere in onboarding yet.

## Code

`src/components/experience-pilot/onward/onward.css` (the variables, top of file); `onward-onboarding.css` ("What you tap is blue, what is done is green").

## Related

- [depth-glass](depth-glass.md), [phases](phases.md), [convert-old-to-new](convert-old-to-new.md)
