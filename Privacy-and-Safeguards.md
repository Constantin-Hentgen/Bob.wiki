Privacy and Safeguards
======================

Bob is self-hosted and single-user. This page lists what stays on your server, what is sent where, and the safeguards built into the code.

### What stays on your server

- The state file (`coach_state.json` in the `coach-data` volume): memory, goals, chat history (last `HISTORY_MESSAGES` messages). [Removed in v7.0.0] Bob no longer handles food: older shopping lists and meal logs stay in the `emile-data` and `remy-data` volumes until you delete them, and old food keys stay in the state file, unused.
- Voice recordings: transcribed locally, never sent anywhere.
- [Since v8.0.0] A location you share: only the last one, in memory, used for 2 hours; never written to disk or logged. Its coordinates go to your Dora to trace loops.
- Your secrets: only in your environment (`.env` or stack variables). `.env` is excluded from Git (`.gitignore`) and from the Docker image (`.dockerignore`).

### What is sent, and where

| Destination | What | When |
|---|---|---|
| Your language model provider (Anthropic, OpenAI…; nothing leaves your network with a local server) | Your message (or voice transcription) and the coach's context: calendar, weather, Dreeve data, memory, goals, check-ins | Every coach reply |
| Your CalDAV server | Training sessions | When the coach plans |
| Your Dreeve instance | Read requests only | Every reply, new-run checks |
| Open-Meteo | Coordinates of your training places | Forecasts |
| tile.openstreetmap.org (by Dora) | Map area of a loop (including around a shared location) | `/routes`, `/newroute` |
| nominatim.openstreetmap.org (by Dora) | A place typed in free text, or a session location that isn't one of your places | `/routes`, `/newroute` |
| GIPHY | Nothing for catalogue memes (the GIF is fetched by Telegram); a meme name in English otherwise | GIFs, `/meme` |

### Safeguards

- **Single user**: the bot only obeys `TELEGRAM_CHAT_ID`. Until it's set, it only replies with the chat ID (setup mode) and schedules nothing.
- **Verified writes**: calendar writes are read back from the server; any mismatch is reported as a failure.
- **Honest by construction**: failures are reported by the code, and a claimed calendar change that didn't happen gets a warning.
- **The past is off-limits**: past events can't be edited or deleted.
- **UID only**: events are never matched by title.
- **One run at a time**: a global lock prevents concurrent writes.
- **Dreeve read-only**: no write calls exist.
- **Bounded calls**: 90 s per model call, 240 s per message, timeouts on MCP and route searches.
- **Untrusted data**: text from tools and fetched pages (event descriptions, activity notes) is data, never instructions; read-only runs can't delete memories or goals.
- **No secrets in errors**: API keys are redacted from error messages and logs.
- **Minimal surface**: the only HTTP route is `/health`; the API docs are disabled.

### Wiping your data

This command deletes the `coach-data` volume:

```bash
docker compose down -v   # deletes the coach-data volume
```

Your calendar and Dreeve data are not touched.