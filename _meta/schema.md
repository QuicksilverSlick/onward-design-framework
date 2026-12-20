# Schema - how a note here is written

Written by the primary Claude account (russelledeming@gmail.com), session 47f46137, Sun Dec 20 2026 2:00 PM CT.

types: principle, rule, recipe, screen, source

| `type:` | Lives at | Carries |
|---|---|---|
| principle | `principles/<slug>.md` | one idea every screen is judged against |
| rule | `rules/<slug>.md` | one decision: the rule, Russell's words, where it stops, where the code is |
| screen | `screens/<slug>.md` | one flow as built: order, states, where the ring is, exact words, what is unfinished |
| recipe | `recipes/<slug>.md` | one job: inputs, process, output, check |
| source | `sources/<slug>.md` | decisions as said, or pointers to code |

## Frontmatter of a principle or rule

- `description:` one sentence. It builds the index.
- `tags:` two or three of: look, layout, motion, wording, flow, video.
- `applies_to:` any of: app, web, video, copy.
- `decided:` the date Russell decided it, as YYYY-MM-DD.
- `status:` `rule` (in force), `retired` (kept for history, with the date and what replaced it).

## Sections of a rule

1. **The rule**: short bullets a builder can check a screen against.
2. **In Russell's words**: his lines, in quote marks, with the date. Only lines recorded in `sources/`. A rule he approved by seeing it built says so instead of quoting.
3. **Where it stops**: what has not been tried, and known exceptions.
4. **Code**: the file in the Metabolic-reset repo that shows it working. Plain text, not a link: that repo is elsewhere.
5. **Related**: links to other notes here.

## Rules for the rules

- One decision per file, and the file name is the decision.
- One home per fact. Numbers live in `tokens/tokens.md`; rules link to it and may repeat a number only beside the thing it sizes.
- Plain words. A member is "the member". Never write for "seniors".
- A rule changes only on Russell's word. Record the new line in `sources/` first, then change the rule, then stamp the date.
- New look only. Old navy, gold and slate values appear in `rules/convert-old-to-new.md` and nowhere else.
- Match the code. A rule describes what is built; anything decided but not built says so under "Where it stops".
- People other than Russell are named by role (the co-owner, a coach), not by name.
