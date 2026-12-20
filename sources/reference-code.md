---
type: source
description: Where the working code that shows these rules lives, and where to see it running.
status: rule
---

# Reference code

Written by the primary Claude account (russelledeming@gmail.com), session 47f46137, Sun Dec 20 2026 2:00 PM CT.

The rules were worked out on the onboarding flow of the 28 Day Reset app. That code is the reference; this framework holds no code.

| What | Where |
|---|---|
| Repo | QuicksilverSlick/Metabolic-reset on GitHub |
| Branch | `claude/new-onboarding-3-screens` (PR 1042, held, not merged). Local commits beyond the pushed head exist on Russell's desktop only |
| Onward CSS | `src/components/experience-pilot/onward/onward-onboarding.css`, `onward.css` |
| Step pages | `src/pages/app/onboarding/` (`NewOnboardingPage.tsx`, `ProfilePhotoPage.tsx`, `PhoneVerificationPage.tsx`, `KitConfirmationPage.tsx`, `AllAudienceVideoPage.tsx`) |
| Shared pieces | `src/components/onboarding/OnboardingProgress.tsx`, `PhotoCenter.tsx`; `src/components/experience-pilot/onward/GlassSelect.tsx`, `LessonFullScreen.tsx`, `confetti.ts` |
| Older written guide | `STYLE_GUIDE.md` sections 15a, 15b and 16 in that repo. This framework replaces them as the place to read the rules |
| Running copy | the onboarding test site, a separate Cloudflare test project with made-up data. Ask Russell for the link; it is not for sharing yet |

When the code moves (a merge, a rename, the main app rebuild), update this file and the Code line of each rule that names a moved file.
