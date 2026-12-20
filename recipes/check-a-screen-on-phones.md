---
type: recipe
description: Prove a screen has no scroll and keeps its structure at the three check heights, in every state.
status: rule
---

# Check a screen fits every phone

One job: say pass or fail for one screen, with numbers.

## Inputs

- Reference (every run): `rules/phone-layout.md`
- Reference (every run): `tokens/tokens.md`

Do NOT load: anything else.

## Process

1. Open the screen in a real browser at each check viewport in `tokens/tokens.md` (384 by 637, 693 and 750).
2. At each one, in every state of the screen (nothing picked, each answer picked, each thing opened), read `document.documentElement.scrollHeight` and `window.innerHeight`. Scroll height greater than inner height is a fail; write down by how many pixels.
3. Read the top edge of the counter, the title and the box. They must match the same three numbers on the neighbouring steps at that viewport.
4. Confirm exactly one element carries the ring, plus the current step circle.
5. Confirm tap heights against `tokens/tokens.md`: main button 44px, outline buttons, rows and quiet links 48px, answers 56px.
6. Turn on reduced motion and confirm nothing moves except the step change itself.
7. Read the browser console. A duplicate `view-transition-name` or an aborted transition is a fail.

## Outputs

- `check.md` beside the work, first line `pass` or `fail: <why>`, then the table of numbers per viewport and state.

## Check

A script or an agent does the measuring. Russell's phone is the final word: what he sees there must match.
