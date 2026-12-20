---
type: recipe
description: Build a step or screen in the Onward look so it matches every rule and fits every phone.
status: rule
---

# Build or change a screen

One job: produce one screen that follows the framework.

## Inputs

- Reference (every run): `principles/next-action-forward.md`
- Reference (every run): `principles/one-screen-no-scroll.md`
- Reference (every run): `principles/same-structure-every-device.md`
- Reference (every run): `principles/recommend-never-pick.md`
- Reference (every run): `rules/ring.md`
- Reference (every run): `rules/phone-layout.md`
- Reference (every run): `rules/buttons-and-links.md`
- Reference (every run): `tokens/tokens.md`

Load as the screen needs them: `screens/onboarding.md` (the worked example: copy the step most like yours), `rules/convert-old-to-new.md` (the screen exists in the old look), `rules/answers.md` (it asks a question), `rules/step-counter.md` and `rules/step-change.md` (it is a step in a flow), `rules/forms-and-dropdowns.md` (it has fields), `rules/notes.md` (it explains something), `rules/photos-and-pictures.md`, `rules/video.md`, `rules/celebration.md`, `rules/wording.md` (any words).

Do NOT load: `sources/`, rules the screen does not use.

## Process

1. If you cannot name the screen's one next action in a sentence, stop and ask.
2. Lay out the skeleton first: counter, title, top of the box, in the fixed places.
3. Reuse the shared pieces named under Code in each rule before writing anything new.
4. Put the ring on the one next action only. Check it against `rules/ring.md`.
5. Decide where the spare height goes, using one of the four ways in `rules/phone-layout.md`.
6. Write the words with `recipes/write-member-copy.md`.
7. If the screen needs something no rule covers, build the smallest thing that fits the principles and list it for Russell. Do not add a rule yourself.

## Outputs

- The screen, in the app's own repo.
- A short list: which rules it uses, and anything no rule covered.
- Once Russell approves the screen, record it with [update-the-framework](update-the-framework.md).

## Check

Run [check-a-screen-on-phones](check-a-screen-on-phones.md). Then Russell looks at it on his phone; a rule is confirmed only by him.
