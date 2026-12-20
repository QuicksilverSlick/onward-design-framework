---
type: principle
description: The counter, the title and the top of the box sit in the same place on every step and every phone; only the spare room changes.
tags: [layout]
applies_to: [app, web]
decided: 2026-12-20
status: rule
---

# Same structure on every device

## The rule

- Fully responsive: every surface works on every device and viewport. Phones come first.
- On a phone the skeleton is fixed: step counter, then title, then the top of the box. They do not move between steps, between states of a step, or between phones.
- What changes with the device is the spare room, and only the spare room. Where it goes is in [phone-layout](../rules/phone-layout.md).
- What you see on the dev server and what the member sees on their phone must be the same thing.

## In Russell's words

- "we need to make sure that we're keeping the same structure regardless of the type of phone and their viewport" (Sun Dec 20 2026)
- "What I see on your screen and server and on my remote mobile server, it should look exactly the same." (Sun Dec 20 2026)
- "As long as it keeps those ratios to fit to viewports and it looks the same across all mobile devices" (Sun Dec 20 2026)

## Where it stops

- Proven on one phone, a Samsung Galaxy S25 Plus in Chrome, at three heights (see [tokens](../tokens/tokens.md)). Other phones are covered by the method, not by a test on the device.
- Screens 768px and wider have not been checked against these rules. Several rules were made for phones only: "everything I'm talking about should be applied to mobile only, not the rest." (Sun Dec 20 2026)

## Related

- [one-screen-no-scroll](one-screen-no-scroll.md), [phone-layout](../rules/phone-layout.md), [step-counter](../rules/step-counter.md)
