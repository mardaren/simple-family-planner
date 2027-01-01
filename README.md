# Simple Family Planner

Plan chores, dinners, shopping, bills and dates with your family by chatting with Claude or ChatGPT. Your plan lives in a Google Sheet and a Google Calendar that only the people you share them with can open.

> **Status: design stage.** This page describes the first version. It is not built yet, so there is nothing to install.

## What it does

| Area | What you get |
| :- | :- |
| Chores | One fixed weekly list: what has to be done, on which day, and by whom if you want |
| Dinners | You say what you feel like this week, and it suggests dishes you can take, change or replace |
| Dishes | A page for each dish, including your own recipes: steps, time, estimated cost, calories and macros |
| Shopping | A shared page with a tile for each category, filled from your dinners, plus anything you add |
| Money | Your bills and subscriptions, and a monthly maximum for things like groceries or going out |
| Dates | Birthdays, appointments and waste collection in a shared calendar, so your phones can remind you |

## What you can say

- "This week something light, one soup, and pasta on Tuesday."
- "Save my grandmother's goulash recipe."
- "We have onions. Add bananas and dishwasher tablets."
- "Who cleans the bathroom this week?"
- "The internet bill is 35 euros now."
- "Paper waste is every second Thursday."

## How it works

You talk to Claude or ChatGPT, on the phone or the computer. It follows the rules in this repository and changes your sheet or your calendar.

| Part | What it is for |
| :- | :- |
| Claude or ChatGPT | The chat. Each person uses their own account, and you can mix both apps |
| Google Sheet | The plan: chores, dishes, dinners, shopping and money |
| Small web page | Shows the plan from the sheet on phones and computers. You can add items and tick off shopping there |
| Google Calendar | Shared dates, with reminders on your phones |
| This repository | The rules the chat follows and the code of the web page |

There is no server to run. The web page is hosted by Google as part of your sheet.

### How dinners become a shopping list

1. You say what you want, and the chat suggests dishes with time, cost, calories, protein, carbs and fat.
2. You agree on the dishes.
3. Portions follow the daily calories each of you has set. You can change them or add extra portions.
4. Only then are the quantities calculated. What you already have stays off the list.

The planner also shows how many calories that leaves for everything outside dinner. It does not track what you eat.

## Your data stays yours

This repository is public, so it holds only rules, code and empty examples. Names, your city, calories, amounts, dates and the links to your sheet and calendar belong in your own Google account.

Personal settings go in a **Settings** tab in your sheet, never in a file here. No passwords or keys are needed: each person signs in to Google themselves.

Google stores your sheet and calendar. The maker of your chat app, Anthropic or OpenAI, processes your chats and the parts of your plan that the app reads.

## Install it

[INSTALL.md](INSTALL.md) has the steps for Claude and for ChatGPT, on a computer and on a phone. You will need:

- A paid Claude or ChatGPT plan for each person. Free plans are not tested.
- A Google account for each person.
- A computer once, for the setup. After that, a phone is enough.

## Good to know

- Costs are estimates from public shop prices and the prices you report. They are not a record of what you spent.
- Calories and macros are estimates, not medical advice.
- The chat can make mistakes. The version history of Google Sheets can bring back an earlier state.
- The web page needs an internet connection.

## Ideas for later

- Warranties and maintenance
- Recording what you spend, splitting costs, savings goals and a bank connection
- Chores that take turns

## License

Not decided yet.
