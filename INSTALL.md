# Install

> **Status: design stage.** These are the planned steps. They will work once the first version is published, and they will be tested on phones and computers before this note goes away.

Each person can use Claude or ChatGPT. Both work on the same Google Sheet and the same Google Calendar.

| | Claude | ChatGPT |
| :- | :- | :- |
| Set it up on | A computer, once | A computer, once |
| Use it on | Phone and computer | Phone and computer |
| New rules arrive | By themselves, if you switch that on | You upload the new file by hand |
| Your chats | Only you see them | Everyone in a shared project sees them |

## Before you start

- You need a Google account, and a paid Claude or ChatGPT plan. Free plans are not tested.
- One person does the first setup and then shares the sheet and the calendar with the others.
- Use the same Google account everywhere: in the chat app, in Google Sheets and in Google Calendar.

## Claude

### On a computer

1. Open claude.ai or the Claude desktop app. In **Settings > Capabilities**, switch on **Code execution and file creation**.
2. Open **Plugins**, then **Add > Add marketplace**, and enter `mardaren/simple-family-planner`, which is the repository at https://github.com/mardaren/simple-family-planner.
3. Select the family planner and add it. Switch on **Sync automatically** for the marketplace, so new rules arrive by themselves.
4. Open **Connectors** and connect **Google Drive**, **Google Sheets** and **Google Calendar**.

### On a phone (Android or iPhone)

1. Do the computer steps first.
2. Install the Claude app and sign in with the same Claude account.
3. Start a new chat and write "Show our family plan". The plugin and the connections come with your account.

## ChatGPT

### On a computer

1. Open chatgpt.com. Open **Plugins** and connect **Google Drive** and **Google Calendar**. Google Sheets is part of Google Drive.
2. In the sidebar, point at **Projects**, select **+**, and name the project "Family planner".
3. Download the rules file for ChatGPT from this repository and add it to the project's files.
4. Open the project's menu, then **Project settings**, and write in **Instructions**: "Follow the family planner rules in the project files."
5. To share one setup, select **Share** in the project and invite the others. Everyone in it can read all its chats. Each person still does step 1.

When the rules change, delete the old file in the project and add the new one.

### On a phone (Android or iPhone)

1. Do the computer steps first.
2. Install the ChatGPT app and sign in with the same ChatGPT account.
3. Open **Projects**, then "Family planner", and write there. Chats outside the project do not know the rules.

## First start, once for the whole family

1. In a new chat, write "Set up the family planner". It creates the sheet with all its tabs and asks for your settings.
2. Open the sheet in Google Sheets and share it with the others as editors.
3. In Google Calendar on a computer, create a calendar for the family and share it with the others, with permission to change events.
4. Each person sets their own reminders for that calendar on their phone.

Your settings stay in your sheet. Never add them to a copy of this repository that others can see.

## The web page

The page with the shopping tiles and the dishes belongs to your sheet and opens in any browser, on phones and computers. It does not depend on the chat app. Its setup steps will be added here with the first version.

## If something does not work

- **It does not know the rules.** In Claude, check that the plugin is switched on. In ChatGPT, check that you write inside the project.
- **It cannot find or change the sheet.** Check that the connected Google account can open and edit it.
- **A button has another name.** Both apps change often. These names were checked in January 2027.
