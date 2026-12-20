---
type: rule
description: The numbers behind the rules - colours, glass, ring, type, sizes, timings and the viewports a screen is checked at, as built.
tags: [look, motion, layout]
applies_to: [app, web, video]
decided: 2026-12-20
status: rule
---

# Tokens - the numbers

Written by the primary Claude account (russelledeming@gmail.com), session 47f46137. First version Sun Dec 20 2026 2:00 PM CT; rewritten from the code the same day, 2:10 PM CT.

Every value here was read from the staged code at commit `22496219` of the Metabolic-reset repo (branch `claude/new-onboarding-3-screens`), which is what runs on the onboarding test site. When code and this file disagree, the code wins: fix this file the same day with [update-the-framework](../recipes/update-the-framework.md).

Old navy and gold values are not listed here. To turn an old element into an Onward one, use [convert-old-to-new](../rules/convert-old-to-new.md).

## Colour by job

Colours are named by what they mean, never by hue. Source: `onward.css`.

| Variable | Job | Dark | Light |
|---|---|---|---|
| `--ow-tap` | you can tap this | `#8ea2ff` | `#2450e6` |
| `--ow-done` | done or saved | `#6fd487` | `#1a6e30` |
| `--ow-done-wash` | fill behind a saved row | `#153a24` | `#dff6e6` |
| `--ow-earned` | points, ranks, results (text) | `#f0c94f` | `#8a6100` |
| `--ow-earned-arc` | the same, drawn as an arc | `#f0c94f` | `#c48a00` |
| `--ow-urgent` | closing soon or needs you | `#ff8a6e` | `#b83415` |

## Surfaces and ink

| Variable | Job | Dark | Light |
|---|---|---|---|
| `--pilot-bg` | page | `#17181a` | `#ffffff` |
| `--pilot-paper` | card (where not glass) | `#202124` | `#ffffff` |
| `--pilot-line` | line | `#34363b` | `#e6e8ee` |
| `--pilot-selected` | soft fill for "you are here" | `#2a2c30` | `#f0f2f7` |
| `--pilot-ink` | text | `#f4f4f2` | `#15161a` |
| `--pilot-soft` | soft text | `#a9a9b0` | `#5b5d66` |
| `--ow-fill` / `--ow-on-fill` | the solid main button, where it is not glass | ink on page colour | `#15161a` on `#ffffff` |

Other fixed values: near-black cut-in `rgb(8 9 10 / .8)` (finished step, done connector); inset note `rgb(8 9 10 / .45)` with a `rgb(255 255 255 / .08)` line; quiet link `rgb(255 255 255 / .6)`, `#fff` on hover; keyboard focus 2px of `--ow-tap`, 2px off the control.

## The lit page (dark)

| Part | Value |
|---|---|
| Top light | `radial-gradient(130% 75% at 50% -5%, #2c2d33 0%, #17181a 46%, #08090a 100%)`, fixed, swells scale 1 to 1.25 and opacity .85 to 1 over 14 s, ease-in-out, alternate |
| Drifting light | two white patches, `.10` at 28% 34% and `.07` at 74% 70%, blurred 50px, drifting over 26 s, ease-in-out, alternate |
| Reduced motion | both stop |

## Glass

All three share `rgb(24 25 28)` under a 135 degree white sheen and `backdrop-filter: blur(22px) saturate(170%)`.

| Glass | Sheen (white, at 0 / ~40% / 100%) | Base | Brightness | Shadow |
|---|---|---|---|---|
| Card or panel, unpicked answer | `.13 / .03 / .05` | `/ .42` | 1.08 | top edge `inset 0 1px 0 rgb(255 255 255 / .32)`, bottom `.07`, left `.08`, drop `0 12px 30px -14px rgb(0 0 0 / .7)` |
| Button, picked or recommended answer, step reached, tick box | `.26 / .08 / .14` | `/ .35` | 1.1 | top edge `.45`, bottom `.1`, same drop shadow; label `#fff` |
| Step still ahead | `.08 / .02 / .04` | `/ .35` | 1.1 | top edge `.14`; number `rgb(255 255 255 / .4)` |

Dropdown list sheet: `#16181d` at 85% with `backdrop-blur-xl`, top edge `.35`, drop `0 24px 50px -12px rgb(0 0 0 / .85)`.

## The ring

| Part | Value |
|---|---|
| Colours | `conic-gradient(#ff5733, #33ff57, #3357ff, #f1c40f, #ff5733)`, with a soft glow of the same four |
| Turn | 5 s, linear, forever; one shared angle (`--ow-turn`) for everything on the page |
| Arrives | fades in over 0.5 s, ease-out |
| On a button | 3px ring, 4px gap, 1px edge, 16px corner radius |
| On the current step | 2px ring, 2px gap, glow reach 3px, blur 9px |
| On a tick box | 2px ring, 5px out, 10px radius, glow reach 3px, blur 9px |
| On the big finish tick | 3px ring, 12px out, 32px radius, glow reach 8px, blur 26px |
| Default elsewhere in the app | 2.5px ring, glow reach 7px, blur 16px |

## Type

One typeface: "Onward Sans" (Instrument Sans, weights 400 to 700), falling back to Open Sans, then the system font.

| Text | Size and weight |
|---|---|
| Step title (`h1`) | 24px, 700, centred |
| Answer title, follow-up question | 18px, 700 |
| Answer body, button label, quiet link, dropdown | 16px (button label 700) |
| Note | 14px; its first line 600 in white |
| Recommended tag | 12px, 600 |
| Step number | 12px, 700 |

## Size

| What | Value |
|---|---|
| Column | 448px wide at most (512px from 768px wide), 16px side padding |
| Column height | fills the screen up to 50rem, then sits in the middle |
| Panel | 16px radius; padding `min(1.5rem, .75rem + air * .06)`; gap `min(1.5rem, .625rem + air * .08)`, where air is `max(0px, 100dvh - 812px)` |
| Note | 12px radius, 16px by 12px padding |
| Answer | at least 56px tall (46px when folded on a short screen), 16px radius, 16px by 12px padding |
| Space between two answers | 10px more than the panel gap; with three, 6px more |
| Main button | 44px tall, 16px radius, full width; under a panel it is 28px narrower than the screen column and centred |
| Outline button | 48px tall, 16px radius |
| Quiet link | 48px tall tap area (44px on the phone and cart link steps) |
| Step circle | 24px, 2px connectors 64px long, tap area padded to 48px |
| Tick box | 24px, 6px radius, 14px tick with a 3px stroke; 16px from the top and right of its answer |
| Big finish tick | 80px, 20px radius, 44px tick |
| Dropdown | box and every row 48px tall, 12px radius; label inset 14px; arrow in a 28px glass dot, 1px low |
| Consent row | 48px tall, 24px box |
| Scale picture | 112px tall on wide screens (96px under 700px tall); on a phone it takes the spare height |
| Profile photo circle | on a phone `min(20svh, 10rem)` empty, `min(27svh, 14rem)` once set |

## Time

| What | Value |
|---|---|
| Step change: counter, title and panel travel | 450 ms, `cubic-bezier(.2, .7, .2, 1)` |
| Old title and panel fade out | 180 ms |
| New title and panel lift in | 450 ms after an 80 ms wait, from 10px lower |
| Rest of the page cross-fades | 350 ms |
| Quick move on the same step (photo centring) | 340 ms travel, 120 ms out, 180 ms page fade |
| Video opens and closes | 400 ms, `cubic-bezier(.4, 0, .2, 1)`, to and from 96% scale, 14px blur, transparent |
| Fold open or shut (note, follow-up, picture) | 300 ms, ease-out |
| Photo sets into its card | 500 ms, ease-out |
| Changed answer holds | 500 ms |
| Swipe between steps | at least 60px sideways and 1.5 times more sideways than up or down |

## Viewports

| What | Value |
|---|---|
| Phone rules apply under | 768px wide (`max-md:`) |
| Short screen | under 740px tall (`[@media(max-height:740px)]:`) |
| Check every screen at | 384 by 637, 384 by 693, 384 by 750 (Galaxy S25 Plus in Chrome) |
| Height unit | `svh`: `.min-h-screen` is `100svh` on these screens |

## Test-site video copies

720px wide, H.264 at about 0.6 Mbps, with fast start. The live app streams and needs none of this.
