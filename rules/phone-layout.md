---
type: rule
description: The skeleton is fixed, the box takes the spare height in a bounded way, and short screens tighten instead of scrolling.
tags: [layout]
applies_to: [app, web]
decided: 2026-12-20
status: rule
---

# How a step fits every phone

## The rule

**The skeleton.** Counter, title, top of the box: fixed on every step, every state of a step and every phone. The title is pinned under the counter. The counter is centred between the top of the viewport and the title.

**Height.** Size to the height actually showing (`svh`), not the tallest the browser could be (`vh`, `dvh` with the bar hidden). On a Galaxy S25 Plus in Chrome that difference is 693 against 637.

**Where spare height goes.** One of these, never spread between the answers:

- inside the card or panel, as glass above and below the grouped content, in a bounded share;
- below a snug panel. A snug panel is only as tall as what it holds, and its button sits balanced midway in the room under it;
- a panel with nothing under it runs to the foot of the screen;
- a picture that explains the step takes the spare room, and clears away when the answer needs the room.

**The same in every state.** A step keeps one structure in all its states. A state may add or remove one thing, in one move.

**Short screens.** Below a height of 740px, tighten: smaller gaps, a smaller picture, a shorter note. Nothing is cut and nothing scrolls.

**Breathing room.** The first step is not packed edge to edge; a step keeps room around its content even on the shortest phone.

**Phones only.** These rules apply under 768px wide.

## In Russell's words

- "It needs to be actually the same viewport as a Samsung S25 Galaxy Plus." (Sat Dec 19 2026)
- "It has a little bit of negative space at the bottom, so we want to set the ratio there…" (Sun Dec 20 2026)
- "Yeah, it should balance the spacing for sure, and that should be again our formula for all devices." (Sun Dec 20 2026)
- "we need to bring step counter down a little bit. Because it's not centered between the top of the viewport and confirm your phase." (Sun Dec 20 2026)
- "now that's working perfectly. I like it… As long as it keeps those ratios to fit to viewports and it looks the same across all mobile devices" (Sun Dec 20 2026)

## Where it stops

- Not yet fitted at 384 by 637: the cart link step (135px over), the kit step, the last video, the glitter finish.
- Wider screens are unchecked.

## Code

`onward-onboarding.css`: `.min-h-screen { min-height: 100svh }`, `[data-ow-panel]` with `--ow-air`. Tailwind in the pages: `max-md:` for phones only, `[@media(max-height:740px)]:` for short screens.

## Related

- [one-screen-no-scroll](../principles/one-screen-no-scroll.md), [same-structure-every-device](../principles/same-structure-every-device.md), [check-a-screen-on-phones](../recipes/check-a-screen-on-phones.md), [tokens](../tokens/tokens.md)
