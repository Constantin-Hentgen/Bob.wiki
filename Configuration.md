Configuration
=============

Running Coach is configured only through environment variables: a `.env` file next to [`docker-compose.yml`](https://github.com/Constantin-Hentgen/Running-Coach/blob/main/docker-compose.yml) for Docker Compose, or the stack variables in Portainer (see [Deployment](Deployment)). [`.env.example`](https://github.com/Constantin-Hentgen/Running-Coach/blob/main/.env.example) lists every variable with comments, and [`config.py`](https://github.com/Constantin-Hentgen/Running-Coach/blob/main/running_coach/config.py) is where they are read and validated.

Every value must fit on one line. Surrounding quotes are stripped and an empty value means "use the default". Options that take a time accept `off` (also `non`, `no`, `none`, `0`) to disable the feature. A malformed value stops the bot at startup with a message naming the variable (see [Error Messages](Error-Messages#startup)).

Environment Variables
---------------------

| Option | Documented under |
|---|---|
| `ANTHROPIC_API_KEY` | [Anthropic API Key](#anthropic-api-key) |
| `TELEGRAM_BOT_TOKEN` | [Telegram Bot Token](#telegram-bot-token) |
| `TELEGRAM_CHAT_ID` | [Telegram Chat ID](#telegram-chat-id) |
| `RADICALE_URL` | [Training Calendar URL](#training-calendar-url) |
| `RADICALE_USER` | [CalDAV User](#caldav-user) |
| `RADICALE_PASS` | [CalDAV Password](#caldav-password) |
| `BOT_NAME` | [Coach Name](#coach-name) |
| `BOT_LANGUAGE` | [Bot Language](#bot-language) |
| `CLAUDE_MODEL` | [Conversation Model](#conversation-model) |
| `CLAUDE_PLANNING_MODEL` | [Planning Model](#planning-model) |
| `CLAUDE_MAX_TOKENS` | [Max Output Tokens](#max-output-tokens) |
| `CLAUDE_MAX_TOOL_ROUNDS` | [Max Tool Rounds](#max-tool-rounds) |
| `HISTORY_MESSAGES` | [Conversation History](#conversation-history) |
| `COACH_SEED_MEMORY` | [Seed Memory](#seed-memory) |
| `COACH_TZ` | [Time Zone](#time-zone) |
| `RADICALE_SHOPPING_URL` | [Shopping Calendar URL](#shopping-calendar-url) |
| `RADICALE_TASKS_URL` | [Shopping Calendar URL (old name) (deprecated)](#shopping-calendar-url-old-name) |
| `PLANNING_HORIZON_DAYS` | [Planning Horizon](#planning-horizon) |
| `CALENDAR_CONTEXT_DAYS` | [Calendar Context](#calendar-context) |
| `DREEVE_URL` | [Dreeve URL](#dreeve-url) |
| `DREEVE_API_URL` | [Dreeve URL (old name) (deprecated)](#dreeve-url-old-name) |
| `DREEVE_API_KEY` | [Dreeve REST Key](#dreeve-rest-key) |
| `DREEVE_MCP_KEY` | [Dreeve MCP Key](#dreeve-mcp-key) |
| `DREEVE_MCP_URL` | [Dreeve MCP URL](#dreeve-mcp-url) |
| `DREEVE_RUN_TYPES` | [Running Activity Types](#running-activity-types) |
| `ACTIVITY_POLL_MINUTES` | [New-Run Check Interval](#new-run-check-interval) |
| `WEATHER_LOCATIONS` | [Training Places](#training-places) |
| `WEATHER_LAT` | [Single Place Latitude (old) (deprecated)](#single-place-latitude-old) |
| `WEATHER_LON` | [Single Place Longitude (old) (deprecated)](#single-place-longitude-old) |
| `WEATHER_API_URL` | [Forecast API URL](#forecast-api-url) |
| `RAIN_ALERT_CHECK_MINUTES` | [Alert Check Interval](#alert-check-interval) |
| `RAIN_ALERT_HOURS_AHEAD` | [Alert Window](#alert-window) |
| `RAIN_ALERT_PROBABILITY` | [Rain Probability Threshold](#rain-probability-threshold) |
| `RAIN_ALERT_MIN_MM` | [Rain Amount Threshold](#rain-amount-threshold) |
| `RAIN_ALERT_SKIP_KEYWORDS` | [Skipped Keywords](#skipped-keywords) |
| `WEATHER_ALERT_HEAT_C` | [Heat Threshold](#heat-threshold) |
| `WEATHER_ALERT_GUST_KMH` | [Wind Threshold](#wind-threshold) |
| `WEATHER_ALERT_FREEZE_C` | [Ice Threshold](#ice-threshold) |
| `BRIEFING_TIME` | [Morning Briefing Time](#morning-briefing-time) |
| `WEEKLY_REVIEW_TIME` | [Weekly Review Time](#weekly-review-time) |
| `EAT_SUGGEST_TIMES` | [Meal Suggestion Times](#meal-suggestion-times) |
| `MEAL_CHECK_TIMES` | [Meal Question Times](#meal-question-times) |
| `NUTRITION_CHECK_TIME` | [Nutrition Check Time](#nutrition-check-time) |
| `PANTRY_CHECK_TIME` | [Keep-By Check Time](#keep-by-check-time) |
| `NEW_DISH_TIME` | [Dish of the Week Time](#dish-of-the-week-time) |
| `MEAL_BOXES` | [Meal-Prep Boxes](#meal-prep-boxes) |
| `SHOP_LAST_CALL` | [Shop Last Call](#shop-last-call) |
| `WHISPER_MODEL` | [Voice Model](#voice-model) |
| `GIPHY_API_KEY` | [GIPHY API Key](#giphy-api-key) |
| `COACH_PORT` | [Host Port](#host-port) |
| `COACH_DATA_DIR` | [Data Directory](#data-directory) |
| `HTTP_TIMEOUT` | [HTTP Timeout](#http-timeout) |
| `LOG_LEVEL` | [Log Level](#log-level) |
| `TZ` | [System Time Zone](#system-time-zone) |

Required
--------

### Anthropic API Key

* `ANTHROPIC_API_KEY=...`

**Type:** string. **Default:** none (required).

API key used for every call to Claude. Without it the coach can't answer; startup logs `[CONFIG] ANTHROPIC_API_KEY manquante`. E.g., `ANTHROPIC_API_KEY=sk-ant-...`.

### Telegram Bot Token

* `TELEGRAM_BOT_TOKEN=...`

**Type:** string. **Default:** none (required).

Token of the bot created with @BotFather. Without it the bot is disabled and only `/health` runs. E.g., `TELEGRAM_BOT_TOKEN=123456:ABC...`.

### Telegram Chat ID

* `TELEGRAM_CHAT_ID=...`

**Type:** string. **Default:** none.

The only chat the bot obeys. While empty, the bot runs in setup mode: it replies to any message with the chat ID to set, and schedules nothing. See [Getting Started](Getting-Started#setup-mode). E.g., `TELEGRAM_CHAT_ID=123456789`.

### Training Calendar URL

* `RADICALE_URL=...`

**Type:** URL. **Default:** none (required).

Full CalDAV URL of the calendar dedicated to running, including the calendar ID. The coach creates, moves and deletes events in it. E.g., `RADICALE_URL=https://radicale.example.com/me/1a2b3c/`.

### CalDAV User

* `RADICALE_USER=...`

**Type:** string. **Default:** none.

CalDAV username, also used for the shopping calendar. E.g., `RADICALE_USER=me`.

### CalDAV Password

* `RADICALE_PASS=...`

**Type:** string. **Default:** none.

CalDAV password, also used for the shopping calendar. E.g., `RADICALE_PASS=secret`.

Coach
-----

### Coach Name

[Since v3.0.0]

* `BOT_NAME=...`

**Type:** string, max 32 characters. **Default:** `Bob`.

Name of the coach: his persona in the system prompt, the bot's Telegram display name (set at startup if it differs) and the help text. E.g., `BOT_NAME=Ginette`.

### Bot Language

[Since v3.2.0]

* `BOT_LANGUAGE=...`

**Type:** `fr` or `en` (`en-GB`, `English`… are read as `en`). **Default:** `fr`.

Language the coach speaks: his replies, the help and the `/` command menu, buttons, weather forecast and alerts, recaps, route captions, day names and number formats. Voice messages are transcribed in this language, and recipes come from the matching Wikibooks cookbook. An unsupported value falls back to French with an error in the logs. E.g., `BOT_LANGUAGE=en`.

**Note:** The coach's internal instructions stay in French in both languages, and the [Ciqual](Integrations#ciqual) food table only has French names: the coach searches it in French and answers in your language. See [Known Limitations](Known-Limitations#languages).

### Conversation Model

* `CLAUDE_MODEL=...`

**Type:** Anthropic model ID. **Default:** `claude-haiku-5-5`.

Model used for everything except the weekly review: conversation, voice notes, debriefs, briefing, meals, shopping. E.g., `CLAUDE_MODEL=claude-haiku-5-5`.

### Planning Model

[Since v3.0.0]

* `CLAUDE_PLANNING_MODEL=...`

**Type:** Anthropic model ID. **Default:** `claude-sonnet-5-5`.

Model used only for the [weekly review](Coaching#weekly-review), automatic or `/review`. Set it to the conversation model to use one model everywhere. E.g., `CLAUDE_PLANNING_MODEL=claude-haiku-5-5`.

### Max Output Tokens

* `CLAUDE_MAX_TOKENS=...`

**Type:** integer. **Default:** `16000`.

Maximum output tokens per model call. E.g., `CLAUDE_MAX_TOKENS=8000`.

### Max Tool Rounds

* `CLAUDE_MAX_TOOL_ROUNDS=...`

**Type:** integer. **Default:** `25`.

Safeguard: maximum tool round-trips per message before the run stops and reports it. E.g., `CLAUDE_MAX_TOOL_ROUNDS=15`.

### Conversation History

**Note:** [Changed in v3.0.0] Default was `6`.

* `HISTORY_MESSAGES=...`

**Type:** integer. **Default:** `20`.

Number of chat messages kept as conversation history and sent back to the model. The kept history always starts with one of your messages. E.g., `HISTORY_MESSAGES=30`.

### Seed Memory

* `COACH_SEED_MEMORY=...`

**Type:** list of `category: text`, separated by `|`. **Default:** empty.

Starting knowledge, read **once** when the state file is first created; afterwards memory is managed in conversation. Categories: `preference`, `habitude`, `contrainte`, `objectif`, `santé`, `nutrition`, `équipement`, `autre` (unknown category → `autre`). E.g., `COACH_SEED_MEMORY=contrainte: Bureau lundi et jeudi | preference: Courir avant 8h`.

### Time Zone

* `COACH_TZ=...`

**Type:** IANA time zone. **Default:** `Europe/Paris`.

Time zone for schedules, calendar times without an offset and every displayed time. Falls back to `TZ`. E.g., `COACH_TZ=Europe/Brussels`.

Calendar and Shopping
---------------------

### Shopping Calendar URL

[Since v3.0.0]

* `RADICALE_SHOPPING_URL=...`

**Type:** URL, or `off`. **Default:** empty (disabled).

Full URL of a separate shopping calendar. `/shopping` then also saves the list as one event at your shopping time, with the checklist in its description, kept in sync with the Telegram checklist. Ignored (with an error log) if it equals `RADICALE_URL`. See [Meals and Nutrition](Meals-and-Nutrition#shopping-list). E.g., `RADICALE_SHOPPING_URL=https://radicale.example.com/me/shopping-id/`.

### Shopping Calendar URL (old name)

[Since v3.0.0]

**Note:** Deprecated: use `RADICALE_SHOPPING_URL`.

* `RADICALE_TASKS_URL=...`

**Type:** URL. **Default:** empty.

Old name of `RADICALE_SHOPPING_URL`, still read when the new name is empty.

### Planning Horizon

* `PLANNING_HORIZON_DAYS=...`

**Type:** integer (days). **Default:** `30`.

Days ahead (re)planned by the [morning briefing](Coaching#morning-briefing). E.g., `PLANNING_HORIZON_DAYS=21`.

### Calendar Context

* `CALENDAR_CONTEXT_DAYS=...`

**Type:** integer (days). **Default:** `45`.

Days of calendar events sent to the coach with every message. E.g., `CALENDAR_CONTEXT_DAYS=30`.

Dreeve
------

### Dreeve URL

* `DREEVE_URL=...`

**Type:** URL. **Default:** empty.

Root of your Dreeve instance. An API or `/mcp` URL is also accepted: only the root is kept. Dreeve REST is enabled when this and `DREEVE_API_KEY` are set. E.g., `DREEVE_URL=https://dreeve.example.com`.

### Dreeve URL (old name)

**Note:** Deprecated: use `DREEVE_URL`.

* `DREEVE_API_URL=...`

**Type:** URL. **Default:** empty.

Old name of `DREEVE_URL`, still read when the new name is empty.

### Dreeve REST Key

* `DREEVE_API_KEY=...`

**Type:** string (`drv_…`). **Default:** empty.

REST API key: training load, run history, new-run detection. E.g., `DREEVE_API_KEY=drv_...`.

### Dreeve MCP Key

* `DREEVE_MCP_KEY=...`

**Type:** string (`drvm_…`). **Default:** empty.

MCP key for on-demand detail tools (laps, zones, records…). The same key must also be set in Dreeve's own configuration. See [Integrations](Integrations#dreeve). E.g., `DREEVE_MCP_KEY=drvm_...`.

### Dreeve MCP URL

* `DREEVE_MCP_URL=...`

**Type:** URL. **Default:** `<DREEVE_URL>/mcp`.

MCP endpoint. Only change it to reach Dreeve through an internal URL. E.g., `DREEVE_MCP_URL=http://dreeve:8080/mcp`.

### Running Activity Types

* `DREEVE_RUN_TYPES=...`

**Type:** comma-separated list. **Default:** `Run,TrailRun,VirtualRun`.

Dreeve activity types counted as runs. E.g., `DREEVE_RUN_TYPES=Run,TrailRun`.

### New-Run Check Interval

**Note:** [Changed in v3.0.0] Default was `15`.

* `ACTIVITY_POLL_MINUTES=...`

**Type:** integer (minutes). **Default:** `1`.

How often Dreeve is checked for new runs to debrief. `0` disables detection. Each check is one REST call; the model only runs when there is a new run. E.g., `ACTIVITY_POLL_MINUTES=5`.

Weather and Alerts
------------------

### Training Places

* `WEATHER_LOCATIONS=...`

**Type:** `Name: lat, lon | Name: lat, lon`. **Default:** empty (weather disabled).

Your training places. They drive forecasts in replies, [weather alerts](Weather-Alerts) and [running routes](Running-Routes). Names are matched against an event's location. Startup fails with an explicit message if the format or coordinates are invalid. E.g., `WEATHER_LOCATIONS=Maison: 48.85, 2.35 | Travail: 48.89, 2.24`.

### Single Place Latitude (old)

**Note:** Deprecated: use `WEATHER_LOCATIONS`.

* `WEATHER_LAT=...`

**Type:** number. **Default:** empty.

Old single-place format, used with `WEATHER_LON` only when `WEATHER_LOCATIONS` is empty. The place is named « Domicile ».

### Single Place Longitude (old)

**Note:** Deprecated: use `WEATHER_LOCATIONS`.

* `WEATHER_LON=...`

**Type:** number. **Default:** empty.

See `WEATHER_LAT`.

### Forecast API URL

* `WEATHER_API_URL=...`

**Type:** URL. **Default:** `https://api.open-meteo.com/v1/forecast`.

Open-Meteo-compatible forecast endpoint (no key needed). E.g., `WEATHER_API_URL=https://api.open-meteo.com/v1/forecast`.

### Alert Check Interval

* `RAIN_ALERT_CHECK_MINUTES=...`

**Type:** integer (minutes). **Default:** `60`.

How often upcoming sessions are checked against the hourly forecast. `0` disables all weather alerts. Despite the name, it drives every hazard. E.g., `RAIN_ALERT_CHECK_MINUTES=30`.

### Alert Window

**Note:** [Changed in v3.0.0] Default was `24`.

* `RAIN_ALERT_HOURS_AHEAD=...`

**Type:** integer (hours). **Default:** `48`.

Sessions starting within this many hours are watched. E.g., `RAIN_ALERT_HOURS_AHEAD=24`.

### Rain Probability Threshold

* `RAIN_ALERT_PROBABILITY=...`

**Type:** integer (%). **Default:** `60`.

Rain alert when the peak precipitation probability over the session slot reaches this value… E.g., `RAIN_ALERT_PROBABILITY=70`.

### Rain Amount Threshold

* `RAIN_ALERT_MIN_MM=...`

**Type:** number (mm). **Default:** `0.3`.

…and the total rain over the slot reaches this amount. E.g., `RAIN_ALERT_MIN_MM=1`.

### Skipped Keywords

* `RAIN_ALERT_SKIP_KEYWORDS=...`

**Type:** comma-separated list. **Default:** `repos,rest,off`.

Events whose title contains one of these whole words are not watched. E.g., `RAIN_ALERT_SKIP_KEYWORDS=repos,rest,off,vélo`.

### Heat Threshold

[Since v3.0.0]

* `WEATHER_ALERT_HEAT_C=...`

**Type:** number (°C). **Default:** `28`.

Heat alert when the peak "feels like" temperature over the slot reaches this value. E.g., `WEATHER_ALERT_HEAT_C=30`.

### Wind Threshold

[Since v3.0.0]

* `WEATHER_ALERT_GUST_KMH=...`

**Type:** number (km/h). **Default:** `50`.

Wind alert when peak gusts over the slot reach this value. E.g., `WEATHER_ALERT_GUST_KMH=60`.

### Ice Threshold

[Since v3.0.0]

* `WEATHER_ALERT_FREEZE_C=...`

**Type:** number (°C). **Default:** `1`.

Ice alert when the minimum temperature is at or below this value with snow, freezing rain, or wet ground (precipitation in the 12 h before). E.g., `WEATHER_ALERT_FREEZE_C=0`.

Schedules
---------

### Morning Briefing Time

* `BRIEFING_TIME=...`

**Type:** `HH:MM` or `off`. **Default:** `08:00`.

Daily [morning briefing](Coaching#morning-briefing). E.g., `BRIEFING_TIME=07:15`.

### Weekly Review Time

[Since v3.0.0]

* `WEEKLY_REVIEW_TIME=...`

**Type:** `day HH:MM` or `off`. **Default:** `sun 19:00`.

Weekly [review](Coaching#weekly-review). Days `mon`…`sun` (or `lun`…`dim`). `/review` works even when `off`. E.g., `WEEKLY_REVIEW_TIME=mon 07:30`.

### Meal Suggestion Times

[Since v3.0.0]

* `EAT_SUGGEST_TIMES=...`

**Type:** list of `HH:MM`, or `off`. **Default:** `07:00,11:30,18:30`.

When dish ideas are sent on their own, for the meal coming next. See [Meals and Nutrition](Meals-and-Nutrition#eat). E.g., `EAT_SUGGEST_TIMES=07:00,19:00`.

### Meal Question Times

[Since v3.0.0]

* `MEAL_CHECK_TIMES=...`

**Type:** list of `HH:MM`, or `off`. **Default:** `10:30,14:30,21:30`.

When « tu as mangé quoi ? » is asked, only if no meal was logged since the previous question (5 h at most). See [Meals and Nutrition](Meals-and-Nutrition#food-log). E.g., `MEAL_CHECK_TIMES=14:30,21:30`.

### Nutrition Check Time

[Since v3.0.0]

* `NUTRITION_CHECK_TIME=...`

**Type:** `HH:MM` or `off`. **Default:** `22:00` [Changed in v3.2.0: was `22:30`].

Time of the daily nutrition recap (dishes, calories vs needs, macros), followed by a coach note when the day was off. See [Meals and Nutrition](Meals-and-Nutrition#evening-recap). E.g., `NUTRITION_CHECK_TIME=23:00`.

### Keep-By Check Time

[Since v3.0.0]

* `PANTRY_CHECK_TIME=...`

**Type:** `HH:MM` or `off`. **Default:** `18:00`.

Daily « Encore là ? » for fresh stock items that reached their keep-by date. E.g., `PANTRY_CHECK_TIME=19:00`.

### Dish of the Week Time

[Since v3.0.0]

* `NEW_DISH_TIME=...`

**Type:** `day HH:MM` or `off`. **Default:** `sat 10:00`.

Weekly new dish to discover. See [Meals and Nutrition](Meals-and-Nutrition#dish-of-the-week). E.g., `NEW_DISH_TIME=sun 11:00`.

Meals
-----

### Meal-Prep Boxes

[Since v3.0.0]

* `MEAL_BOXES=...`

**Type:** integer, minimum 1. **Default:** `3`.

Number of meal-prep boxes you own: batch cooking never plans more than the free ones. E.g., `MEAL_BOXES=5`.

### Shop Last Call

[Since v3.0.0]

* `SHOP_LAST_CALL=...`

**Type:** `HH:MM` or `off`. **Default:** `19:30`.

After this time and before 07:00, meal ideas only use what's in stock. `off` = shopping always possible. E.g., `SHOP_LAST_CALL=20:00`.

Extras
------

### Voice Model

[Since v3.0.0]

* `WHISPER_MODEL=...`

**Type:** faster-whisper model name, or `off`. **Default:** `small`.

Model for local voice transcription (`tiny`, `base`, `small`, `medium`…), downloaded on the first voice note into `COACH_DATA_DIR/whisper`. `off` disables voice notes. E.g., `WHISPER_MODEL=medium`.

### GIPHY API Key

[Since v3.0.0]

* `GIPHY_API_KEY=...`

**Type:** string. **Default:** empty (disabled).

Enables Bob's occasional GIFs and `/meme`. Only a few English keywords are sent to GIPHY. E.g., `GIPHY_API_KEY=...`.

Technical
---------

### Host Port

* `COACH_PORT=...`

**Type:** integer. **Default:** `18000`.

Host port published by `docker-compose.yml` for `/health` (container port 8000). Read by Docker Compose only. E.g., `COACH_PORT=18080`.

### Data Directory

* `COACH_DATA_DIR=...`

**Type:** path. **Default:** `data` (`/data` in Docker).

Directory of the state file and the Whisper model. Fixed to `/data` by `docker-compose.yml`. E.g., `COACH_DATA_DIR=/srv/coach`.

### HTTP Timeout

* `HTTP_TIMEOUT=...`

**Type:** integer (seconds). **Default:** `8`.

Timeout of outgoing HTTP calls (Dreeve, weather, GIPHY, Wikibooks). E.g., `HTTP_TIMEOUT=15`.

### Log Level

* `LOG_LEVEL=...`

**Type:** Python log level. **Default:** `INFO`.

Logging verbosity. E.g., `LOG_LEVEL=DEBUG`.

### System Time Zone

* `TZ=...`

**Type:** IANA time zone. **Default:** follows `COACH_TZ` in Docker.

Fallback for `COACH_TZ`; `docker-compose.yml` sets it from `COACH_TZ`.
