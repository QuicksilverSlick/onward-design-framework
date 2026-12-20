---
type: rule
description: Information sits in a flat dark inset note at the top of its panel, and what it says follows the state of the step.
tags: [look, wording]
applies_to: [app, web]
decided: 2026-12-19
status: rule
---

# Information is a flat note at the top of the panel

## The rule

- Information is a flat dark inset note. It is not glass and not tappable.
- It sits at the top of the panel, as the panel's own headline, with the answers straight under it.
- A note is state-based: it says what is true now. On the photo step, an empty photo and a set photo read differently ("Confirm your profile photo" once one is set).
- A note that explains why comes before the answers it explains.

## In Russell's words

- "you can also take the text box and put it back up towards the top instead of towards the bottom. Like by the protocol button." (Sun Dec 20 2026)
- The state-based note was asked for and approved on screen (Sun Dec 20 2026); no exact line recorded.

## Where it stops

- Seen once after a photo was set: the note still read "Next: Secure Your Account". Not yet confirmed whether that was mid-upload.

## Code

`NewOnboardingPage.tsx`, `ProfilePhotoPage.tsx`; the inset style in `onward-onboarding.css` (`[data-ow-panel] div[class*="bg-slate-900"]`).

## Related

- [phone-layout](phone-layout.md), [write-member-copy](../recipes/write-member-copy.md)
