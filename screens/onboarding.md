---
type: screen
description: The onboarding flow after payment as built - every step, its states, where the ring is, its video and its exact words.
tags: [flow, layout, wording]
applies_to: [app]
decided: 2026-12-20
status: rule
---

# Onboarding after payment, as built

Written by the primary Claude account (russelledeming@gmail.com), session 47f46137, Sun Dec 20 2026, 2:10 PM CT. Read from the staged code at commit `22496219` (what runs on the onboarding test site). It is not on the live app: the "New onboarding" switch is off there.

This is the worked example of every rule. When you build a new screen, find the step here that is most like it and copy its structure.

## The order

| # | Step | Page | Counted | Skipped when |
|---|---|---|---|---|
| - | Welcome video | over step 1 | no, it is not a step | no video in the slot |
| 1 | Confirm your phase | `/app/onboarding/start` | yes | never |
| 2 | Choose your protocol | same page | yes | never |
| 3 | Medical disclaimer | same page | yes | never |
| 4 | Do you have a smart scale? | same page | yes | the member answered "Yes, I have one" to the cardiac device question |
| 5 | Profile photo | `/app/onboarding/profile` | yes | never |
| 6 | Verify your phone | `/app/onboarding/verify` | only when not yet verified | phone already verified (most are: the quiz verifies it) |
| 7 | Your nutrition kit | `/app/onboarding/kit` | only with a kit | Self-Directed |
| - | Last video | `/app/onboarding/final-video` | no | never; then the app opens |

A coach goes photo, phone, "Your coach details" (cart link), last video. The counter shows the member's real total, so it is 5, 6 or 7 steps.

## What every step shares

- Top to bottom: step counter, title, one glass panel, then (only where needed) one button, then a quiet "watch again" link.
- Inside the panel: the flat note first (a bold white line, then the reason and "Tap your answer below."), then the answers.
- One ring, on the one next action. See [ring](../rules/ring.md).
- No Back button. The counter and a swipe go back. See [step-counter](../rules/step-counter.md).

## Welcome video

- Plays by itself, full screen, over step 1, the moment the page opens. No Continue button. An X closes it.
- Clears like glass when it ends; then "Watch the welcome video again" sits under step 1 as a quiet link with a play icon.
- Three versions by audience: new member with a red or orange result, new member with a green result, returning member.
- An empty slot shows "Placeholder video. The real welcome is on its way."

## 1. Confirm your phase

| State | Note | Answers | Ring |
|---|---|---|---|
| Red or orange quiz result | "Your quiz result points to Reset." and why | Reset open with a Recommended tag; Refine and Renew folded to their names | on Reset |
| Green quiz result | "Your quiz result points to Refine." (or Renew) and why | Refine and Renew both open, the pointed-to one tagged; Reset folded | on the tagged one |
| Returning member, first view | the note is folded away; a reasons box shows "From your last project's scale entries and habits, we recommend ..." with an "Okay, I understand" button | all three folded to names, the recommended one showing its tick box | on "Okay, I understand" |
| Returning member, after "Okay, I understand" | "Your last project points to ..." | recommended open and tagged, others folded | on the recommended one |
| No recommendation | "Tap your choice below." | all three open | none |

- A folded answer opens on the first tap and is picked on the second. The recommended one is picked in one tap.
- A tap saves and moves on. Nothing starts picked.
- A returning member sees one more sentence on Reset: "Coming back to Reset is how you stay healthy for life."
- A project that does not offer Renew turns a Renew recommendation into Refine.

The reason lines, by result:

- Red: "Your result was Red, Metabolic Resistance. Reset is built to turn that around first."
- Orange: "Your result was Orange, Metabolic Instability. Reset steadies it before anything else."
- Green, Refine: "Your result was Green, Metabolic Stability, with a few signs still to work on. Refine builds on that."
- Green, Renew: "Your result was Green, Metabolic Stability, with almost no warning signs. Renew is for living it."

## 2. Choose your protocol

- Opens on the protocol explainer video when that slot holds one; then "Watch the video again".
- Note: "You're in the {phase} phase." and "We recommend the {phase} Protocol. It is the nutrition plan built for this phase. Tap below to choose how you want to eat."
- Answers: "{phase} Protocol" (tagged Recommended, ringed) and "Self-Directed" ("You choose what you're eating. No kit needed.").
- Picking the Protocol does not leave the step. In one move the note folds away, the answers slide up and "Already on Trilivy?" opens with "I am already a client" and "No, I started with this project". That answer holds 500 ms, then moves on.
- Picking Self-Directed moves on and the counter loses its kit step in the same move.

## 3. Medical disclaimer

- Opens on the medical disclaimer video; then "Watch the video again".
- Note: "Do you have an implanted cardiac device?" and the reason.
- Answers: "No, I don't have one", "Yes, I have one". Neither is ringed and neither moves on at the tap.
- "Yes" folds the note away and shows what it means: the member will be Untracked.
- Then a consent row: "I have read the medical disclaimer." The ring is on the row once an answer is picked, and moves to the Continue button once it is ticked.
- This step keeps a button because a consent is not a tap-through answer.

## 4. Do you have a smart scale?

- No video.
- Note (stays in every state): "A smart scale is how your results are scored." "It measures body fat as well as weight. Tap your answer below."
- Under the note, a picture of a smart scale takes the spare height.
- Answers: "Yes, I have one" (moves on at the tap), "No, not yet". Neither is ringed.
- "No, not yet": in one move the picture clears, the panel draws up to its answers, the answer says what it means, and a ringed button arrives, balanced in the room under the panel. Before Day 1: "You have until Day 1 to get one. We will ask again on Day 1." with "Continue". From Day 1: the Untracked explanation with "Continue as Untracked".

## 5. Profile photo

- Empty: a dashed circle and a ringed "Upload Photo" button.
- Picking a file opens the centring screen, laid out as a full step (same counter, title and panel) that morphs out of the step in 340 ms. "Set photo" is ringed; a quiet link cancels.
- Set: the photo sits in the glass and grows, the note reads for the new state, and only after the move ends does the ring light on Continue.

## 6. Verify your phone

- Skipped entirely when already verified; the member never sees a blank page on the way past.
- The texted code fills itself in and verifies.
- On success: fine glitter from where the code was typed, the big glass tick, title "Phone verified".
- A finished phone step is never a place to go back to.

## 7. Your nutrition kit

- Title "Your nutrition kit", same panel build. Untracked members who chose a protocol see it too; only Self-Directed skips it.

## Last video

- A page of its own that arrives like the other videos. Chosen by timing: before Day 1, or already running (Days 1-7).
- A late starter sees "Welcome, you're right on time. Today is Day N." and how many lessons are waiting. See [late-starters](../rules/late-starters.md).
- Ends with glitter, then the app.

## The test page

`/app/onboarding/test`: "Test the onboarding". Glass dropdowns choose who the member is, the quiz result, when they join and whether the phone is verified, then a ringed button starts the walk. Made-up data only. It scrolls on a phone, and Russell accepted that for this page.

## Where it stops

- Not yet fitted to the shortest phone (384 by 637): the cart link step, the kit step, the last video, the glitter finish.
- Screens 768px and wider are unchecked.
- Six videos are stand-ins (see [video](../rules/video.md)).
- The reasons shown to a returning member are not final wording.
- Open: on step 1, whether opening one folded answer should close the others.

## Code

`src/pages/app/onboarding/NewOnboardingPage.tsx` (steps 1 to 4), `ProfilePhotoPage.tsx`, `PhoneVerificationPage.tsx`, `KitConfirmationPage.tsx`, `CoachCartLinkPage.tsx`, `AllAudienceVideoPage.tsx`, `OnboardingTestPage.tsx`; the order and its rules in `shared/onboarding-path.ts`.

## Related

- [build-a-screen](../recipes/build-a-screen.md), [answers](../rules/answers.md), [phone-layout](../rules/phone-layout.md), [phases](../rules/phases.md)
