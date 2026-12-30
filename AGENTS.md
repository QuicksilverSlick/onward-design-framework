# Onward brand guide and design framework

The rules for how every 28 Day Reset surface looks, moves and reads, so any agent or person can build a new screen, video or message that matches. The working app code lives in the Metabolic-reset repo; `snippets/` holds the few effects made to be copied elsewhere.

## Where things live

| Folder | What it holds |
|---|---|
| `principles/` | the four ideas everything else follows. Always read these first |
| `rules/` | one rule per file: look, layout, motion, wording. Read only the ones your task names |
| `tokens/` | the numbers: colours, glass, ring, type, sizes, timings, test viewports |
| `screens/` | flows as built, step by step. The worked examples |
| `snippets/` | self-contained code to copy into a page, presentation or site |
| `recipes/` | step-by-step jobs, each with its inputs and its check |
| `sources/` | Russell's decisions in his words, and where the reference code is |
| `stewardship/` | who keeps this current, and how |
| `_meta/` | the note types and how a rule is written |
| `_templates/` | blank starters: a new rule or recipe is a copy |
| `_tools/` | `links.py` checks every link; `index.py` rebuilds each `_index.md` |

## Route by task

| If you are | Go to | Then stop at |
|---|---|---|
| building or changing a screen | [build-a-screen](recipes/build-a-screen.md) | its check |
| converting an old navy or gold screen | [convert-old-to-new](rules/convert-old-to-new.md), then build-a-screen | its check |
| wanting to see a finished flow | [onboarding](screens/onboarding.md) | |
| checking a screen fits every phone | [check-a-screen-on-phones](recipes/check-a-screen-on-phones.md) | its check |
| placing or changing a video in the app | [place-a-video](recipes/place-a-video.md) | its check |
| writing words a member reads | [write-member-copy](recipes/write-member-copy.md) | its check |
| planning or designing a video | [brief-a-video](recipes/brief-a-video.md) | its check |
| revealing a winner, or adding the glitter burst to any page or presentation | [celebration](rules/celebration.md), then copy [glitter-slides.html](snippets/glitter-slides.html) for a claude.ai Slides deck, [glitter.html](snippets/glitter.html) for any other page | |
| looking for one rule | [rules index](rules/_index.md) | the rule |
| recording a new decision | [add-a-rule](recipes/add-a-rule.md) | its check |
| updating this after a screen was added or reworked | [update-the-framework](recipes/update-the-framework.md) | its check |
| asked how this is kept current | [rockets](stewardship/rockets.md) | |

## What is true today

New look only: the old navy and gold guide is not a source. Every rule was checked against the staged app code; [CHANGELOG](CHANGELOG.md) names the version and the commit.

## The one rule

A rule is Russell's decision. If a task needs something no rule covers, build the smallest thing that fits the principles, say so, and ask him. Never invent a rule here.
