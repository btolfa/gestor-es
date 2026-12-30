# Changing gestor's code

These rules are for changes to this repository, not for using gestor.

- `mise run check` runs every check, the same set as CI. It must pass before a change is done. `mise run fix` applies the safe fixes.
- Do not disable a lint rule to get a change through. An exception covers one line or one file and one rule, gives the reason, and needs a human decision.
- `gestor/dr/*.json` comes from `scripts/dr_extract.py`. Do not edit it by hand.
- The ground rules, languages and database rules are in [CONTRIBUTING.md](CONTRIBUTING.md).
