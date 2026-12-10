# Universal Telegram Bot

Cloudflare Worker Telegram bot: single-channel parser + reminders.

## Commands
- `/start` — claim the bot as owner (first user only; keep bot private until claimed).
- `/channel @username` — select one public channel; `/channel off` disables parsing.
- `/remind YYYY-MM-DD HH:mm text` — schedule a reminder in Europe/Kyiv time.
- `/reminders` — list pending reminders; `/delete ID` — delete one.

## Deploy
1. Install Wrangler and authenticate: `npx wrangler login`.
2. Confirm D1 database ID in `wrangler.toml`.
3. Set Worker secrets `TELEGRAM_BOT_TOKEN` and a newly generated `WEBHOOK_SECRET`.
4. Deploy: `npx wrangler deploy`.
5. Open `https://<worker-host>/setup/<WEBHOOK_SECRET>` once to register Telegram webhook.
6. Send `/start` to the bot. Add it as an administrator to the channel, then configure `/channel @username`.

## Notes
- Telegram only sends channel posts to bots that are channel administrators.
- Parser forwards text/captions and public message links; it does not mirror media files.
- Never commit tokens or webhook secrets.
