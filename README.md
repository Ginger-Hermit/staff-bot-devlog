<div align="center">

# Staff Activity Checker

**A Discord bot that asks your staff "are you there?" and shows you who answered.**

**[Add to Discord](https://discord.com/oauth2/authorize?client_id=1582176905531101276)**

![Discord](https://img.shields.io/badge/Discord-bot-5865F2?style=for-the-badge&logo=discord&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-free-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-reports-217346?style=for-the-badge)

</div>

---

The code is not public. Claude, an AI, wrote it; I gave the ideas and tested it.

> [!IMPORTANT]
> Coming soon, not live yet: the time zone setting and the monthly Excel report.

## Features

- Pings roles or individual people, and can leave people out
- Your own message on the check
- Repeats weekly or monthly, in your time zone
- Results sent to you by DM (off until you turn it on)
- Monthly Excel report in a log channel
- You choose who can see who's active
- Free to run on Cloudflare

---

## How it works

```mermaid
flowchart LR
    A["Bot pings staff"] --> B["They press I'm active"]
    B --> C["Check closes"]
    C --> D["You see the results"]
    style A fill:#5865F2,color:#fff,stroke:none
    style B fill:#57F287,color:#000,stroke:none
    style C fill:#FEE75C,color:#000,stroke:none
    style D fill:#EB459E,color:#fff,stroke:none
```

## Add the bot

1. **[Add to Discord](https://discord.com/oauth2/authorize?client_id=1582176905531101276)** and pick your server. It comes with its own role and the permissions it needs.
2. In the Discord developer page, turn on **Server Members Intent** (needed to show who missed).
3. To ping a role, turn on "Allow anyone to @mention this role", or give the bot **Mention everyone**.

## Set up in your server

1. Type `/setup` and choose **Activity checks**.
2. Pick a **channel** and your **staff** (roles or people).
3. Set the date, repeat (weekly or monthly) and how long staff have to answer.
4. Pick your **time zone**.
5. Optional: pick a **log channel** to get the Excel report.
6. Press **Turn on**.

> [!TIP]
> Use `/check-now` to try it straight away.

## Settings

| Setting | Choices |
|---|---|
| **Channel** | Where the check is posted |
| **Staff** | Roles or people who get pinged |
| **Leave out people** | Not pinged or counted as missed |
| **Your message** | Words shown on the check |
| **Set date** | First check, like `18/12 6:00 pm` (day first) |
| **Repeat** | Weekly or monthly |
| **Time zone** | One for the whole server |
| **Send results after** | 1 to 144 hours (48 unless you change it) |
| **Who can see the list** | Everyone, managers only, or people you choose |
| **Results DM** | Off by default. Press the button to turn it on |
| **Log channel** | Where records and the Excel report go |

Use **Preview** to see what staff will get, without pinging anyone.

## Commands

| Command | What it does |
|---|---|
| `/setup` | Set up the bot |
| `/check-now` | Send a check right now |
| `/check-end` | Close the open check now |
| `/access` | Choose who can see the active list |
| `/my-data` | See what the bot has stored about you |
| `/test` | Developer only: try it without saving anything |

## Excel report

One file per month, posted in the log channel.

| Tab | What's in it |
|---|---|
| **Guide** | What everything means |
| **Summary** | Totals, ratings and reply times for each person |
| **Check-ins** | Every check, one block each |

**Ratings:** Great (80%+) · OK (50–79%) · Needs a look (under 50%)

### How often the report is posted

Set it on the **Log channel** screen: after each check (the usual), weekly, monthly, every 1 to 30 days, or off.
Anyone who can see the log channel can open the file.

## Your data

- **Saved:** your server's setup, and who pressed **I'm active**.
- **How long:** with the Excel report on, check-ins and their times are kept for up to 2 months (less on very large servers, oldest go first).
- **See yours:** type `/my-data`.
- **Delete everything:** `/setup`, then **Settings**, then **Delete all data** (managers only).

## Problems?

| Problem | Fix |
|---|---|
| Bot can't post | Let it view the channel, send messages and embed links |
| Role isn't pinged | Make the role mentionable, or give the bot **Mention everyone** |
| Missed shows "Unknown" | Turn on **Server Members Intent** |
| No results DM | Open your DMs, and check **Results DM** is on |

## Timeline

<details open>
<summary><b>Week 1 · 14–20 December 2026</b> · about 1 hour 20 minutes so far</summary>

### Tuesday, 15 December

| Time | What happened |
| --- | --- |
| 1:02 pm | Project started |
| 1:06 pm | Staff application form and review buttons |
| 1:13 pm | Accepted applicants get a staff role |
| 1:20 pm | Start up guide |
| 1:21 pm | Test mode |
| 1:25 pm | Welcome card and setup panel |
| 1:33 pm | Activity checks |
| 1:34 pm | Log channel |
| 1:54 pm | Moved to free Cloudflare hosting |
| 2:09 pm | Tidier menus, schedule dropdowns, abuse protections |
| Later | New welcome card, 30-day auto-delete, delete-all button, `/my-data` |
| Later | Break testing in batches (schedule input, Excel report, Discord buttons, check flow, data deletion): fixed corrupt save files, odd characters in names breaking the Excel file, and lost results when Discord hiccups |

</details>
