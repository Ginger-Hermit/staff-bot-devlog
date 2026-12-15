# Staff Activity Checker

A Discord bot that checks which staff are active and handles staff applications.

The code is not public. Claude, an AI, wrote it; I gave the ideas and tested it.

## How to use it

1. Add the bot to your server and move its role above your staff role.
2. Type `/setup` and pick what to set up.
3. Activity checks: pick a channel, staff role, day and time, then press **Turn on**.
4. Applications: pick a staff-only channel and a role. Then type `/setup` in a public channel and press **Post Apply button**.

Staff click **I'm active** or **I'm away**. After 48 hours you get a DM listing who answered and who missed it.

Members press **Apply** and answer five questions. A manager presses **Accept** or **Deny**.

## What it saves

Server settings, application answers with the applicant's Discord ID, and who clicked Active or Away.

- Check answers are deleted once results are sent.
- Applications are deleted 30 days after Accept or Deny.
- `/my-data` shows what is stored about you.
- Server managers can delete everything: `/setup`, then **Delete all data**.

## Limits

- Still being tested.
- Check times are on the hour.
- Monthly checks: 1st, 8th, 15th, 22nd or 28th.

## Timeline (15 December 2026)

- **1:02 pm:** project started
- **1:06–1:13:** staff applications and staff role
- **1:20–1:26:** guide, test mode, welcome card
- **1:33–1:34:** activity checks and log channel
- **1:54:** moved to free Cloudflare hosting
- **2:09:** tidier menus, schedule dropdowns, abuse protections
- **After 2:09:** new welcome card, 30-day auto-delete, delete-all button, `/my-data`

**Time so far:** about 1 hour 20 minutes.
