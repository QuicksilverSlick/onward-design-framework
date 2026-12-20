---
type: rule
description: Heading, panel and counter travel together between steps, a change inside a step arrives in one move, and the member never passes through an empty page.
tags: [motion]
applies_to: [app, web]
decided: 2026-12-19
status: rule
---

# A step change is one shared move

## The rule

- A step change is one shared move: heading, panel and counter travel together. This shared-element transition is the standard.
- The counter never jumps. "Ultra smooth."
- A dialog that belongs to a step is laid out as a full step page and morphs to and from the step in 340 ms.
- A change inside a step (a picture leaving, a photo being set, a follow-up question appearing) arrives in one move, not in pieces.
- The ring moves to the next button only after the move ends and the work is saved.
- Never route a member through a page that has nothing for them. If a step is already done, go straight to the step after it. A blank page shown for a moment reads as a frosted flash.
- Two things on screen at once must never share one transition name; a covered element gives its name up.
- All of it stops under `prefers-reduced-motion`.

## In Russell's words

- "Yep, that felt smooth. I like that." (Sun Dec 20 2026, the photo transition)
- "Yeah, it's a little jumpy. We need smoother, more elegant. When the photo disappears or reappears, it just needs to be more elegant." (Sun Dec 20 2026)
- "there's that weird like frosted glass plane glitch that we've had before where it temporarily flashes up what appears to be like a frosted screen." (Sun Dec 20 2026, the fault this rule prevents)

## Where it stops

- The smoother picture move on "No, not yet" (smart scale step) is built; Russell has not confirmed it.
- Uses the browser's View Transitions. Where a browser lacks them the step simply changes.

## Code

`smooth(change, 'same'|'open'|'close')` in `NewOnboardingPage.tsx`; `morph()` in `ProfilePhotoPage.tsx`; the `view-transition-name` rules at the end of `onward-onboarding.css`.

## Related

- [answers](answers.md), [video](video.md), [step-counter](step-counter.md), [tokens](../tokens/tokens.md)
