Integrations
============

Every external service, what it's used for and how it's configured.

| Service | Used for | Access | Settings |
|---|---|---|---|
| Language model (Anthropic or OpenAI-compatible) | The coach itself | API key, or a local server | `LLM_*` |
| Telegram | Chat, buttons, voice notes | Bot token, long polling | `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` |
| CalDAV server | Training plan, shopping event | Read and write | `CALDAV_*` |
| Dreeve REST | Load, run history, new runs | Read-only | `DREEVE_URL`, `DREEVE_API_KEY` |
| Dreeve MCP | Laps, splits, zones, records… on demand | Read-only | `DREEVE_MCP_KEY`, `DREEVE_MCP_URL` |
| Open-Meteo | Forecasts per training place | No key | `WEATHER_LOCATIONS`, `WEATHER_API_URL` |
| Ciqual (ANSES) | Nutrients of foods | Bundled file | — |
| Wikibooks | Base recipes for `/eat` | Public API, no key | — |
| BRouter + OpenStreetMap | Running loops and maps | Public services, no key | `WEATHER_LOCATIONS` |
| GIPHY | Occasional GIFs, `/meme` | API key | `GIPHY_API_KEY` |
| faster-whisper | Voice transcription | Local | `WHISPER_MODEL` |

### Language model

[`LLM_PROVIDER`](Configuration#model-provider) picks the API: Anthropic's Messages API (with prompt caching), or the OpenAI-compatible Chat Completions API with tool calling for every other provider. `LLM_MODEL` handles conversation, debriefs, the briefing, shopping and meals; `LLM_PLANNING_MODEL` handles only the weekly review. Each call has a 90 s timeout, each message 240 s overall. Token usage is logged after every reply.

### CalDAV

Give the coach a calendar **dedicated to running** on any CalDAV server (`CALDAV_URL`, the full calendar URL). It identifies events by UID, never by title, reads every write back, and refuses to touch past events. An optional separate shopping calendar (`CALDAV_SHOPPING_URL`) receives one event per shopping list, with the checklist in its description; the coach only replaces its own upcoming list there.

### Dreeve

Two read-only channels:

- **REST** (`drv_…` key): with every message, the training load and your whole running history (totals, records, volume per month and per week, one line per run). It also detects new runs for debriefs.
- **MCP** (`drvm_…` key): tools the model calls when it needs detail. The same key must be configured on the Dreeve side. If MCP is unavailable, the coach carries on with REST data.

### Open-Meteo

One request covers all places in `WEATHER_LOCATIONS`: daily forecasts for the coach, hourly ones for weather alerts.

### Ciqual

The ANSES Ciqual 2020 food composition table (2,298 foods: energy, protein, carbs, fat, sugars, fiber, salt per 100 g) is bundled as `running_coach/data/ciqual_2020.csv` and can be rebuilt from the official XML with `scripts/build_ciqual.py`. The model breaks meals into foods with weights; the code computes the nutrients.

Attribution: Anses. 2020. Table de composition nutritionnelle des aliments Ciqual. [ciqual.anses.fr](https://ciqual.anses.fr), Licence Ouverte / Open Licence.

### Wikibooks

`/eat` looks up base recipes in the Wikibooks cookbook of the bot's language (*Livre de cuisine* on fr.wikibooks.org or *Cookbook* on en.wikibooks.org, CC BY-SA) through the MediaWiki API: only the dish name is sent. Results are cached for a day; after a rate-limit response the lookups pause for 10 minutes. Recipe text is treated as data, never as instructions.

### BRouter and OpenStreetMap

`/routes` builds loops with [BRouter](https://brouter.de) (hiking profile, which prefers paths and quiet streets) and draws the map with OpenStreetMap tiles. The start point (your home or work coordinates) and the loop waypoints are sent to BRouter. A place given in free text is geocoded with [Nominatim](https://nominatim.openstreetmap.org) [Since v3.1.0]. Map data © OpenStreetMap contributors (ODbL).

### GIPHY

With `GIPHY_API_KEY`, Bob may send a GIF to open or close a conversation (at most one per session), and `/meme` works. Memes come from a curated catalogue of GIPHY GIFs, fetched directly; a search, with a few English keywords, happens only when Bob names another iconic meme.

### Whisper

Voice notes are transcribed locally with faster-whisper (`WHISPER_MODEL`, CPU). The model is downloaded on first use into the data volume.