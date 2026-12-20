---
type: recipe
description: Put a video into a step so it opens, closes and can be replayed the standard way.
status: rule
---

# Place or change a video

One job: one video in one slot, behaving like every other video.

## Inputs

- Reference (every run): `rules/video.md`
- Reference (every run): `rules/step-change.md`
- Reference (every run): `tokens/tokens.md`

Do NOT load: the look and wording rules.

## Process

1. Name the step the video explains. If it explains a different part of the app, it does not go here.
2. Use the existing slot and player. If the video is not made yet, leave the slot with its placeholder.
3. Opening and closing use the standard 400 ms glass move. The page under it stays whole.
4. A welcome video plays by itself, full screen, with no Continue, closes itself and leaves a quiet link to reopen it.
5. Pick the version by who the member is: new or returning, quiz colour, late starter, phase.

## Outputs

- The video playing in its slot, and a line saying which versions are real and which are stand-ins.

## Check

Watch it open, play to the end and close on a phone-sized screen, then reopen it. No shrink, no slide, no redraw of the page under it.
