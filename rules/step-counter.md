---
type: rule
description: Every flow with steps shows one counter of numbered circles; on a phone it shows three, the current one centred and ringed, and it replaces Back.
tags: [layout, flow]
applies_to: [app, web]
decided: 2026-12-19
status: rule
---

# One step counter, built one way

## The rule

- Any flow with steps shows ONE counter, built the same way. One per screen and one per flow. A flow that crosses pages keeps counting.
- Shape: a row of numbered circles joined by thin lines. No bar, no percentage.
- Finished step: a near-black circle cut into the page, faint number, no green. Current step: glass, bright white number, the small ring. Step ahead: dim glass, faint number.
- The total is the member's real total. A step they will not see is not counted, and a step they are skipped past (the phone step when already verified) is dropped from the counter.
- The counter never jumps. It travels with the step change.
- The counter replaces the Back button: any step the member has already reached is tappable, back or forward again, never past the furthest step reached. Every step with something to review is a Back destination. The phone step never is.
- On a phone: three steps show, the current one centred and ringed, no "Step N of M" text, a fading line to the left only (no trailing line on the right). The whole page swipes left and right between steps.
- The counter sits centred between the top of the viewport and the title.
- Screen readers: the row is a group labelled "Onboarding steps"; "Step N of M" is spoken (and hidden from sight on a phone). A tappable circle is a button named "Back to step N" or "Forward to step N".
- A circle is 24px with its tap area padded to 48px. A swipe counts from 60px sideways. Swipes are ignored in a text field, on a video and while anything is open over the step.

## In Russell's words

- "So we should only have one step counter." (Sat Dec 19 2026)
- "display the step counter but make it selectable… replace our back button" (Sun Dec 20 2026)
- "Get rid of the step one of six." (Sun Dec 20 2026)
- "Get rid of the trailing indicator to the right." (Sun Dec 20 2026)
- "I would make the whole surface swipeable." and then "Yes, it feels good." (Sun Dec 20 2026)
- "everything I'm talking about should be applied to mobile only, not the rest." (Sun Dec 20 2026)

## Where it stops

- The phone form (three circles, swipe, no label) is phones only. Wider screens keep the full row with its "Step N of M" label.
- Taps and swipe are not yet tested on the photo, kit and cart-link pages.

## Code

`src/components/onboarding/OnboardingProgress.tsx`; colours in `onward-onboarding.css` (`[data-ow-steps]`).

## Related

- [ring](ring.md), [step-change](step-change.md), [phone-layout](phone-layout.md)
