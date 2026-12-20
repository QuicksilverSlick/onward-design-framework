---
type: rule
description: The turning ring appears only on the one next action and on the current step circle, and comes off an answer once it is picked.
tags: [look, flow]
applies_to: [app, web]
decided: 2026-12-19
status: rule
---

# The ring marks the one next action

## The rule

- The ring marks two things on a screen: the one next action, and the step you are on in the counter (small). Nothing else carries it.
- It fades in. It lights once, and only after the move to the screen has ended and the work behind it is saved.
- A picked answer loses the ring: the decision is made. It shows the small glass tick box instead.
- Once any answer in a group is picked, the recommended ring drops.
- No ring on either answer to a medical fact or a fact about the member.
- The ring never changes while a move is running.
- The ring stops turning under `prefers-reduced-motion`.

## In Russell's words

- "step one in the same glowing ring as the selection button so that they know where they are and what to do on every screen." (Sat Dec 19 2026)
- "we don't want to assume an answer for them… That could get us in trouble." (Sat Dec 19 2026)

## Where it stops

- Dark Onward onboarding screens for now.

## Code

`src/components/experience-pilot/onward/onward-today.css` draws it (`ow-beam`); `onward-onboarding.css` places it (`[data-ow-next]`, `[data-step=now]`, `[data-ow-tick]`). Mark the one next action with the `data-ow-next` attribute. Sizes in [tokens](../tokens/tokens.md).

## Related

- [next-action-forward](../principles/next-action-forward.md), [recommend-never-pick](../principles/recommend-never-pick.md), [answers](answers.md), [step-counter](step-counter.md)
