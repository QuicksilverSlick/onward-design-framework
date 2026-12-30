---
type: source
description: Where the working code that shows these rules lives, and where to see it running.
status: rule
---

# Reference code

Written by the primary Claude account (russelledeming@gmail.com), session 47f46137, Sun Dec 20 2026 2:00 PM CT.

The rules were worked out on the onboarding flow of the 28 Day Reset app. That code is the reference; this framework holds no app code, only the copyable effects in `snippets/`.

| What | Where |
|---|---|
| Repo | QuicksilverSlick/Metabolic-reset on GitHub |
| Branch | `claude/new-onboarding-3-screens` (PR 1042, held, not merged). Local commits beyond the pushed head exist on Russell's desktop only |
| Onward CSS | `src/components/experience-pilot/onward/`: `onward.css` (colours by job, font), `onward-palette.css` (grey ramps), `onward-today.css` (the ring), `onward-onboarding.css` (glass, lit page, counter, step changes) |
| Switching the look on | `OnboardingLook.tsx` in the same folder sets `data-onward` and `data-onward-onboarding` on `<html>`; every rule hangs off those |
| Step pages | `src/pages/app/onboarding/` (`NewOnboardingPage.tsx`, `ProfilePhotoPage.tsx`, `PhoneVerificationPage.tsx`, `KitConfirmationPage.tsx`, `CoachCartLinkPage.tsx`, `AllAudienceVideoPage.tsx`, `OnboardingTestPage.tsx`); the order in `shared/onboarding-path.ts` |
| Shared pieces | `src/components/onboarding/OnboardingProgress.tsx`, `PhotoCenter.tsx`; `src/components/experience-pilot/onward/GlassSelect.tsx`, `LessonFullScreen.tsx`, `confetti.ts` |
| Checked against | commit `22496219` (Sun Dec 20 2026). `CHANGELOG.md` names the commit each version matches |
| Not a source | `STYLE_GUIDE.md` in that repo describes the old navy and gold look. Do not build from it; to convert an old element use `rules/convert-old-to-new.md` |
| Running copy | the onboarding test site, a separate Cloudflare test project with made-up data. Ask Russell for the link; it is not for sharing yet |

## The markers a screen uses

A screen opts into the look with attributes, not class names:

| Attribute | Marks |
|---|---|
| `data-ow-next` | the one next action: gets the ring |
| `data-ow-inset` | a next button that sits under a panel: narrower, centred |
| `data-ow-panel`, `data-ow-card` | the step's one glass panel; it travels in a step change |
| `data-ow-steps`, `data-step="done"` or `"now"`, `data-sep="done"` | the step counter and its parts |
| `aria-pressed` on a button | an answer; `true` once picked |
| `data-ow-tick`, `data-ow-tick="big"` | the glass tick box, small or finish size |
| `data-ow-check` | a consent row |
| `data-ow-quiet` | a quiet link |
| `data-button="outline"` | a secondary button |
| `data-ow-video` | a video page |
| `data-ow-under` | a step covered by its own full-step dialog |
| `data-no-swipe` | an area where a swipe must not change step |
| on `<html>`, set by code during a move: `data-ow-still="same"`, `"open"`, `"close"`, `"video"`; `data-ow-quick` | which kind of move is running |

When the code moves (a merge, a rename, the main app rebuild), update this file and the Code line of each rule that names a moved file.
