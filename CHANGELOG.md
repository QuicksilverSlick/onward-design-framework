# Changelog

Newest first. Each entry names the app commit the framework was checked against. How to add one: [update-the-framework](recipes/update-the-framework.md).

## 0.3 - Wed Dec 30 2026, 5:03 PM CT

Claude account: primary (c3a9b36c), session f811360d.
Only the celebration rule was checked, against Metabolic-reset commit `d610654b` on `main`. Everything else still matches the commit named under 0.2.

- New: `snippets/glitter.html`, the glitter burst as one block of plain JavaScript, for web pages outside the app. Two sizes: the burst, and a new mega burst that fills the screen.
- New: `snippets/glitter-slides.html`, the same two for a claude.ai Slides deck.
- `rules/celebration.md`: the glitter goes off when the top person on each board and the top team are revealed.

## 0.2 - Sun Dec 20 2026, 2:10 PM CT

Claude account: russelledeming@gmail.com, session 47f46137.
Matches Metabolic-reset commit `22496219` on branch `claude/new-onboarding-3-screens` (staged, not merged; it is what runs on the onboarding test site).

- Every rule and number re-read from the code instead of from notes.
- Old navy and gold values removed. They now appear only in `rules/convert-old-to-new.md`, as a lookup for converting an old element.
- `tokens/tokens.md` rewritten: colours by job in both themes, the three kinds of glass, the lit page, the ring, type, sizes, timings.
- New: `screens/onboarding.md`, the flow as built, step by step and state by state.
- New: `recipes/update-the-framework.md` and this file.
- Corrected: the main button is 44px tall (outline buttons and rows 48px, answers 56px); the step counter is a labelled group with a spoken "Step N of M", not a progress bar; steps already reached are tappable forward as well as back; success toasts are hidden on these screens.

## 0.1 - Sun Dec 20 2026, 2:00 PM CT

Claude account: russelledeming@gmail.com, session 47f46137.

- First version: four principles, sixteen rules, tokens, six recipes, sources.
