# Web page

> Not built yet.

This folder will hold the Google Apps Script code of the page that shows the plan on phones and computers.

- It reads and changes the same tabs as the chat. They are defined in [sheet.md](../skills/family-planner/references/sheet.md).
- It runs as the person who opens it, so only people who can open the sheet see the plan.
- It checks the sheet again every few seconds while it is open, because Google does not tell a page about changes made by a chat app.
- Before it changes a row, it checks that the row still holds the same item.
- It holds no family data and no sheet link.

Planned files: `appsscript.json`, `Code.gs` and `index.html`.
