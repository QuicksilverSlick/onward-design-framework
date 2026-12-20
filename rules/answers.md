---
type: rule
description: Answers are tapped, not confirmed with a button; other answers start folded; a changed answer holds half a second before the step moves.
tags: [flow, motion]
applies_to: [app, web]
decided: 2026-12-19
status: rule
---

# A tap on an answer saves it and moves on

## The rule

- A tap on an answer saves it and moves on. A button stays only where a tap is not the whole answer.
- With a recommendation, the other answers start folded to their names with a soft glass arrow. One tap opens one to read it; a second tap picks it. The recommended answer is picked in one tap.
- On a green quiz result both Refine and Renew start open and only Reset is folded.
- A changed answer holds on screen 500 ms, with its tick, before the step moves on. A first answer moves on at once.
- Exception: the "Already on Trilivy?" follow-up holds 500 ms even on a first pick.
- Reasons come first with one "Okay, I understand" button; then the answers open.
- Answers stay grouped at their normal spacing. Spare height never spreads them apart or makes them bigger.
- A member who has already answered is not asked to confirm again in a later pop-up.
- No "saved" message. The next screen is the proof an answer saved; success toasts are hidden on these screens. Error messages still show.
- Nothing is ever picked for the member. A recommended answer shows the ring and a Recommended tag, not a tick.

## In Russell's words

- "it also can become a rule and a UI rule" (Sat Dec 19 2026, on the 500 ms hold)
- "leave the reset minimized and go ahead and expand renew…" (Sun Dec 20 2026, the green result)
- "it transitions too fast. We need a partial pause like on our other pages where once that's selected, it doesn't just immediately jump to the other one. It needs to match the dynamic of the other ones." (Sun Dec 20 2026, Already on Trilivy)

## Where it stops

- The Trilivy hold is built and live on the test site; Russell has not yet confirmed it on his phone.
- Open: whether opening one folded answer should close the others (see [one-screen-no-scroll](../principles/one-screen-no-scroll.md)).

## Code

`src/pages/app/onboarding/NewOnboardingPage.tsx` (`save(work, then, changed)`, `CHANGED_HOLD_MS`).

## Related

- [ring](ring.md), [step-change](step-change.md), [recommend-never-pick](../principles/recommend-never-pick.md)
