# Working on this repository

For people and coding agents who change this project. To use the planner, read [README.md](README.md).

## Where things are

| Path | What it holds |
| :- | :- |
| `skills/family-planner/SKILL.md` | The rules for every area, and which file to open for each one |
| `skills/family-planner/references/` | One file for each area |
| `skills/family-planner/references/sheet.md` | The only place where tabs, columns and allowed words are defined |
| `chatgpt/family-planner-rules.md` | The same rules in one file for ChatGPT. Generated, so never edit it by hand |
| `scripts/build_chatgpt.py` | Builds the file for ChatGPT |
| `web/` | The code of the web page |
| `.claude-plugin/` | What Claude needs to install the rules as a plugin |

## Rules

- This repository is public. Never add real names, cities, amounts, calories, recipes of a real family, sheet links or screenshots of a real plan. Use made-up examples.
- Personal settings belong in the Settings tab of a family's own sheet. Do not add a settings file here, not even an ignored one.
- Define a tab, a column or an allowed word in `sheet.md` only. The other files use the same words.
- Write rules that any chat assistant can follow. Do not name the tools of one app.
- Keep the rules short. A rule that no mistake would break does not need a line.
- A new area needs a tab in `sheet.md`, its own file in `references/`, a line in `SKILL.md` and its words in the skill's `description`.
- When the layout of the sheet changes, raise the layout version in `sheet.md`, and check that the web page still fits.
- Do not add a top-level `bin/` folder. Claude refuses to install a plugin that has one.

## Before you commit a change to the rules

1. Raise `version` in `.claude-plugin/plugin.json`. Without that, people who installed the plugin may not get the change.
2. Run `python3 scripts/build_chatgpt.py`.
3. Run `python3 scripts/build_chatgpt.py --check` and `claude plugin validate .`
