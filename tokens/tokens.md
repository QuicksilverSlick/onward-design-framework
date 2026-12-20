---
type: rule
description: The numbers behind the rules - colours, timings, sizes and the viewports a screen is checked at.
tags: [look, motion, layout]
applies_to: [app, web, video]
decided: 2026-12-20
status: rule
---

# Tokens - the numbers

Written by the primary Claude account (russelledeming@gmail.com), session 47f46137, Sun Dec 20 2026 2:00 PM CT. Values are read from the working code; when code and this file disagree, check the code and fix this file the same day.

## Colour

| Name | Value | Use |
|---|---|---|
| Navy 900 | `#0F172A` | main background (classic look) |
| Navy 950 | `#020617` | darkest sections |
| Navy 800 | `#1E293B` | cards (classic look) |
| Gold 500 | `#F59E0B` | points, results, classic primary button |
| Gold 400 | `#FBBF24` | lighter gold |
| Slate 400 | `#94A3B8` | secondary text |
| Slate 300 | `#CBD5E1` | light text on dark |
| Green 500 | `#22C55E` | done elsewhere |
| Red 500 | `#EF4444` | error |
| Onward near-black | `rgb(8 9 10)` | finished step, inset note |
| Onward quiet link | `rgb(255 255 255 / .6)`, white on hover | quiet text links |

The Onward look puts glass over a lit near-black page; the navy and gold values are the classic look still used on marketing pages.

## Time

| What | Value |
|---|---|
| Changed answer holds | 500 ms |
| Step dialog morph | 340 ms, `cubic-bezier(.2, .7, .2, 1)` |
| Video opens and closes | 400 ms, to and from 96% scale with a 14px blur |
| Filled box settles | about 500 ms |
| Ring turn | 5 s, linear; fades in over 0.5 s |
| Background light drift | 26 s; top light swell 14 s |

## Size

| What | Value |
|---|---|
| Step circle | 24px, joined by 2px lines |
| Ring on a button | 3px ring, 4px gap, 16px corner radius |
| Ring on the current step | 2px ring, 2px gap |
| Tap target | at least 48px tall |
| Label inset | 14px |
| Button breathing room in a panel | about 25px left, right and below |
| Link above a button | about 22px apart |
| Glass down arrow | 2px low |

## Viewports

| What | Value |
|---|---|
| Phone rules apply under | 768px wide |
| Short screen | under 740px tall |
| Check every screen at | 384 by 637, 384 by 693, 384 by 750 (Galaxy S25 Plus in Chrome) |
| Height unit | `svh` (the height actually showing) |
| Spare height | `max(0px, 100dvh - 812px)`, shared in a bounded way |

## Test-site video copies

720px wide, H.264 at about 0.6 Mbps, with fast start. The live app streams and needs none of this.
