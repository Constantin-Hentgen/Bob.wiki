Getting Started
===============

What to do after the [installation in the README](https://github.com/Constantin-Hentgen/Running-Coach#installation): get the bot out of setup mode, check that it can reach your services, and introduce yourself to the coach.

### Setup mode

While [`TELEGRAM_CHAT_ID`](Configuration#telegram-chat-id) is empty, the bot only tells you your chat ID and does nothing else. This prevents anyone from controlling the calendar of a freshly installed bot.

Send any message to your bot; it answers:

```text
👋 Configuration : ajoute TELEGRAM_CHAT_ID=123456789 dans ton .env puis redémarre le conteneur.
```

Then set the ID and restart. With Docker Compose:

```bash
docker compose up -d
```

**Note:** No scheduled message (briefing, debriefs, alerts, meal questions) is sent until `TELEGRAM_CHAT_ID` is set.

### Checking the services

At startup the logs show what is enabled and test each service. This command follows them:

```bash
docker compose logs -f
```

| Log line | Meaning |
|---|---|
| `[CONFIG] … : activé` / `désactivé` | Which optional features are on |
| `[CONFIG] <NAME> manquante` | A required variable is empty |
| `[RADICALE] CalDAV OK : N événement(s) sur 7 jours` | The training calendar is reachable |
| `[DREEVE] API REST OK` | Dreeve REST works |
| `[DREEVE MCP] N outil(s) : …` | Dreeve MCP works |
| `[METEO] Open-Meteo OK.` | Forecasts work |

The health endpoint gives the same picture without the logs (default port `18000`):

```bash
curl http://localhost:18000/health
```

If a check fails, see [Error Messages](Error-Messages).

### First conversation

Tell the coach about yourself (in French, or in English with [`BOT_LANGUAGE=en`](Configuration#bot-language)): your goal race, your constraints, your preferences. He stores lasting facts in his memory and goals as structured goals; check them with `/memory` and `/goals`.

```text
Semi de Paris le 7 mars, je vise 1h45. Je suis au bureau le lundi et le jeudi, je cours avant 8h.
```

To get your energy balance, also tell him your weight, height, birth year and sex once (see [Meals and Nutrition](Meals-and-Nutrition#energy-balance)). Then list the commands with `/help` or read [Commands](Commands).
