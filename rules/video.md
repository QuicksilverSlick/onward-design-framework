---
type: rule
description: Every video sharpens into view in place and clears in place; a welcome video plays full screen by itself, closes itself and can be reopened.
tags: [motion, video]
applies_to: [app, web]
decided: 2026-12-19
status: rule
---

# A video opens and closes like glass

## The rule

- A closing video clears in place like glass: it eases back to 96%, softens with a blur and fades out over 400 ms. It never shrinks into a link or slides away.
- An opening video does the same backwards: it sharpens into view in place over 400 ms.
- The page under a video is already whole and still, and is never redrawn.
- This is how every video opens and closes, everywhere.
- A welcome video plays by itself, full screen, with no Continue button. It closes itself when it ends and can be reopened from a quiet link.
- A returning member gets a welcome-back video, not the first-time welcome.
- A video belongs to the step it explains. A how-to for another part of the app does not ride along on a step.
- Where a video is not made yet, the slot exists with a placeholder, and an admin can upload into it.

## In Russell's words

- "let's set that as how we do our videos" (Sat Dec 19 2026)
- "the opening should match the closing" (Sat Dec 19 2026)
- "through all of it" (Sat Dec 19 2026, on keeping videos consistent)
- "That's a different video for a different part of the app… Don't get distracted by it." (Sat Dec 19 2026)

## Where it stops

- Six videos are still stand-ins: welcome for a new red or orange result, welcome for a new green result, welcome-back, the last video for a late starter, for Refine and for Untracked.
- The live app plays from Cloudflare Stream, which adapts to the connection. A test site that plays plain files needs light copies (see [tokens](../tokens/tokens.md)).

## Code

`src/components/experience-pilot/onward/LessonFullScreen.tsx`; `goToFinalVideo` in `AllAudienceVideoPage.tsx`; `[data-ow-still=video]` in `onward-onboarding.css`.

## Related

- [step-change](step-change.md), [place-a-video](../recipes/place-a-video.md), [brief-a-video](../recipes/brief-a-video.md)
