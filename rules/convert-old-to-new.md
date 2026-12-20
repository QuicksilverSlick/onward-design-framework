---
type: rule
description: How to turn an element from the old navy and gold look into its Onward equivalent - a lookup table, element by element.
tags: [look, layout]
applies_to: [app, web]
decided: 2026-12-19
status: rule
---

# Converting an old element to Onward

The only place the old look is mentioned. Use it when a screen you are reworking still has navy, gold or slate pieces. Do not copy old values anywhere else.

## The rule

Find the old thing on the left; build the thing on the right.

| Old element | Onward equivalent | Rule |
|---|---|---|
| Navy page (`bg-[#0a1628]`, `bg-navy-900`) | the lit near-black page, `--pilot-bg` | [depth-glass](depth-glass.md) |
| Navy or slate card (`bg-navy-800`, `bg-slate-800`) | a glass card or panel | [depth-glass](depth-glass.md) |
| Dark box inside a card (`bg-slate-900`) holding information | the flat inset note at the top of the panel | [notes](notes.md) |
| Gold primary button (`bg-gold-500`) | the screen's one main button: glass, white label, 44px, 16px corners, inside the ring when it is the next action | [buttons-and-links](buttons-and-links.md), [ring](ring.md) |
| Green or emerald button | the same main button. Green is never a button | [colour-meanings](colour-meanings.md) |
| Gold outline button (`border-gold-500/50`) | a glass button, 48px, 16px corners | [buttons-and-links](buttons-and-links.md) |
| Gold, amber or slate text link | a quiet link: soft grey, small icon on its left, no underline. A link that must stand out is `--ow-tap` blue | [buttons-and-links](buttons-and-links.md) |
| Gold text that meant "brand" | plain ink. Gold now means only points, ranks and results | [colour-meanings](colour-meanings.md) |
| Green tick or green "done" text | the small glass tick box on dark onboarding screens; `--ow-done` green elsewhere | [colour-meanings](colour-meanings.md) |
| Radio list or option cards with a Continue button | tappable answers that save and move on at the tap | [answers](answers.md) |
| Gold border on the chosen option | the picked answer's brighter glass and tick box, no coloured line | [answers](answers.md) |
| Progress bar, percentage, or four header circles | the one numbered step counter | [step-counter](step-counter.md) |
| Back button or Back link | the step counter: a step already reached is tappable, and on a phone the page swipes | [step-counter](step-counter.md) |
| Browser `<select>` | `GlassSelect` | [forms-and-dropdowns](forms-and-dropdowns.md) |
| "Saved" success toast | nothing: the next screen is the proof. Error toasts stay | [answers](answers.md) |
| Cartoon confetti | fine glitter and the large glass tick | [celebration](celebration.md) |
| Video in a card with a Continue button under it | a full-screen video that plays by itself, clears like glass when it ends, and reopens from a quiet link | [video](video.md) |
| Pop-up box (modal) that belongs to a step | a full step page that morphs out of, and back into, its step | [step-change](step-change.md) |
| Screen that scrolls on a phone | one screen, fitted with the phone layout formula | [phone-layout](phone-layout.md) |
| `min-h-screen` sized in `vh` | `100svh` | [phone-layout](phone-layout.md) |
| Open Sans or mixed fonts | Onward Sans throughout | [tokens](../tokens/tokens.md) |
| "cohort", "track", "weigh-in" in copy | "project", "phase" or "protocol", "scale entry" | [wording](wording.md) |

How the working code does it without rewriting each screen: the Onward stylesheet re-reads the old class names (`bg-gold-500`, `bg-slate-800`, `button[aria-pressed]` and so on) under `html[data-onward-onboarding]` and restyles them. That is a bridge for screens not yet rebuilt. A new screen is written in the Onward form directly and marks its parts with the `data-ow-*` attributes listed in [reference-code](../sources/reference-code.md).

## In Russell's words

- "the buttons do not follow our branding guide" (Sat Dec 19 2026, as recorded in the code comment beside the button rule)

## Where it stops

- The table covers what the onboarding rework met. An old element not listed has no ruling yet: build the smallest thing that fits the principles and list it for Russell.
- The app still has many hand-written gold buttons and gold texts outside onboarding; they are converted one screen at a time.

## Code

`src/components/experience-pilot/onward/onward-onboarding.css` (the first 50 lines are the bridge), `onward-palette.css`.

## Related

- [build-a-screen](../recipes/build-a-screen.md), [tokens](../tokens/tokens.md)
