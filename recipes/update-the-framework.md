---
type: recipe
description: Bring the framework up to date after a screen is added or reworked, check it, version it and save it to git.
status: rule
---

# Update the framework

One job: after the app changes, make this folder match it again and save a new version.

Run it when: a new screen is built in the Onward look; an existing screen is reworked to follow these rules; Russell changes a decision; a file named under "Code" moves.

## Inputs

- Reference (every run): `_meta/schema.md`
- Reference (every run): `CHANGELOG.md`
- Reference (every run): `sources/reference-code.md`
- Working (this run): `tokens/tokens.md`

Load the rule and screen files that the change touches. Do NOT load the rest.

## Process

1. **Find what changed.** In the Metabolic-reset repo, read the diff since the commit named at the top of `CHANGELOG.md`. Read the code, not a summary of it.
2. **A new decision by Russell:** run [add-a-rule](add-a-rule.md) for each one. His line goes into `sources/` first.
3. **A number changed:** fix it in `tokens/tokens.md`. Numbers live only there.
4. **A screen was added or reworked:** add or update its file in `screens/` (copy the shape of `screens/onboarding.md`): the order, each state, where the ring is, the exact words, what is not finished. If the screen replaced old navy or gold pieces that are not yet in [convert-old-to-new](../rules/convert-old-to-new.md), add a row there.
5. **A rule no longer matches the code:** if Russell decided the change, update the rule and its "In Russell's words". If nobody decided it, do not change the rule: tell Russell the code and the rule disagree.
6. **Something was confirmed or finished:** remove it from that rule's "Where it stops".
7. **A file moved:** fix the Code line of each rule that names it, and `sources/reference-code.md`.
8. **Stamp it.** Add an entry at the top of `CHANGELOG.md`: the version, the date and time in Central Time, the Claude account, the app commit it now matches, and what changed in a few lines. Version: `0.x` while the app rebuild is under way; add one to x for each update. Russell decides when it becomes `1.0`.
9. **Check.** From this folder:
   - `python -I _tools/index.py principles rules recipes screens`
   - `python -I _tools/links.py`
10. **Save.** `git add -A`, then commit with a one-line summary and a `Claude-Account: <login>` trailer above `Co-Authored-By`. Tag it `v0.x`.
11. **Share.** If this folder has a GitHub remote (`git remote -v` shows one), work on a branch, push it and open a pull request for Russell; never push straight to `main`. If there is no remote, stop after the commit and tell Russell the new version is local only.

## Outputs

- The changed files, a new `CHANGELOG.md` entry, one commit and one tag.
- A short note to Russell: what changed, and anything where the code and a rule disagree.

## Check

Both commands in step 9 pass with 0 broken links; every quoted line in a changed rule is found in `sources/`; the commit named in the new `CHANGELOG.md` entry exists in the app repo; no old navy or gold value appears outside `rules/convert-old-to-new.md`.
