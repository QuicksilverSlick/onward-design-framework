---
type: principle
description: A step fits the screen it is shown on, on every phone, so nothing is hidden below the fold.
tags: [layout]
applies_to: [app, web]
decided: 2026-12-19
status: rule
---

# One screen, no scroll

## The rule

- A step is one screen. Nothing the member needs is below the fold.
- This holds on every phone and viewport, not on one test size. The layout adjusts to the height actually showing.
- When content will not fit, change the content: fold answers, shorten a note, shrink a picture, drop a line. Do not let the page scroll.
- How to make it fit, and how to prove it, is in [phone-layout](../rules/phone-layout.md) and [check-a-screen-on-phones](../recipes/check-a-screen-on-phones.md).

## In Russell's words

- "a clean, single screen, no scroll experience where we can." (Sat Dec 19 2026)
- "…that should be again our formula for all devices. So it always everything is no scrolling in one screen." (Sun Dec 20 2026)

## Where it stops

- "Where we can": a page that is a list by nature may scroll. The onboarding test page with seven boxes scrolls and Russell accepted it ("That's okay. That's fine. I like it like it is.").
- Open: on the phase step, opening a folded answer while others are open makes the panel taller than the screen. Not yet decided whether opening one closes the others.

## Related

- [same-structure-every-device](same-structure-every-device.md), [phone-layout](../rules/phone-layout.md)
