---
type: recipe
description: Turn something Russell decided into a rule file, with his words and the date.
status: rule
---

# Record a new decision

One job: one new or changed rule, traceable to what he said.

## Inputs

- Reference (every run): `_meta/schema.md`
- Reference (every run): `_templates/rule.md`
- Working (this run): `sources/decisions-2026-12.md`

Do NOT load: the other rules, except the one being changed.

## Process

1. Write his line, word for word, with the date, into the decisions file for that month in `sources/` (start a new file for a new month).
2. If a rule already covers it, change that rule. Otherwise copy `_templates/rule.md` to `rules/<slug>.md`.
3. Fill every section in `_meta/schema.md`. A number goes in `tokens/tokens.md`.
4. A rule he approved by seeing it built says so; do not write a quote he did not say.
5. Run `python -I _tools/index.py principles rules recipes screens` and `python -I _tools/links.py`.

## Outputs

- The rule file, the line in `sources/`, the rebuilt `_index.md` files.
- Then version and save it with [update-the-framework](update-the-framework.md), steps 8 to 11.

## Check

`python -I _tools/links.py` passes, and every quoted line in the rule is found in `sources/`.
