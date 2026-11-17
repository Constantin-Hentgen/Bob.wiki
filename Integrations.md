Integrations
============

Every external service, what it's used for and how it's configured.

| Service | Used for | Access | Settings |
|---|---|---|---|
| Language model (Anthropic or OpenAI-compatible) | The coach itself | API key, or a local server | `LLM_*` |
| Telegram | Chat, buttons, voice notes | Bot token, long polling | `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` |
| CalDAV server | Training plan | Read and write | `CALDAV_*` |
| Dreeve REST | Load, run history, new runs | Read-only | `DREEVE_URL`, `DREEVE_API_KEY` |
| Dreeve MCP | Laps, splits, zones, records… on demand | Read-only | `DREEVE_MCP_KEY`, `DREEVE_MCP_URL` |
| Open-Meteo | Forecasts per training place | No key | `WEATHER_LOCATIONS`, `WEATHER_API_URL` |
| Remy | Meal log, foods and nutrients (Ciqual), profile, needs, recaps | Same stack, API key | `REMY_API_KEY` |
| Emile | Shopping list, stock, boxes, recipes (Wikibooks), shopping calendar | Same stack, API key | `EMILE_API_KEY` |
| Dora | Running loops, maps and GPX (BRouter, OpenStreetMap) | Same stack, no key | `DORA_URL` |
| GIPHY | Occasional GIFs, `/meme` | API key | `GIPHY_API_KEY` |
| faster-whisper | Voice transcription | Local | `WHISPER_MODEL` |

### Language model

[`LLM_PROVIDER`](Configuration#model-provider) picks the API: Anthropic's Messages API (with prompt caching), or the OpenAI-compatible Chat Completions API with tool calling for every other provider. `LLM_MODEL` handles conversation, debriefs, the briefing, shopping and meals; `LLM_PLANNING_MODEL` handles only the weekly review. Each call has a 90 s timeout, each message 240 s overall. Token usage is logged after every reply.

### CalDAV

Give the coach a calendar **dedicated to running** on any CalDAV server (`CALDAV_URL`, the full calendar URL). It identifies events by UID, never by title, reads every write back, and refuses to touch past events. [Changed in v6.0.0] The shopping calendar is no longer written by Bob: [Emile](Services#emile) writes it.

### Dreeve

Two read-only channels:

- **REST** (`drv_…` key): with every message, the training load and your whole running history (totals, records, volume per month and per week, one line per run). It also detects new runs for debriefs.
- **MCP** (`drvm_…` key): tools the model calls when it needs detail. The same key must be configured on the Dreeve side. If MCP is unavailable, the coach carries on with REST data.

### Open-Meteo

One request covers all places in `WEATHER_LOCATIONS`: daily forecasts for the coach, hourly ones for weather alerts.

### Remy, Emile and Dora

[Since v6.0.0] Nutrition, groceries and routes are three services in the same stack. Each has its own repository, wiki and releases; Bob talks to them with their typed clients. See [Services](Services).

- **Remy** looks foods up in the ANSES Ciqual 2020 table and computes nutrients, needs and recaps. Attribution: Anses. 2020. Table de composition nutritionnelle des aliments Ciqual. [ciqual.anses.fr](https://ciqual.anses.fr), Licence Ouverte / Open Licence.
- **Emile** searches base recipes in the Wikibooks cookbook (CC BY-SA), sending only the dish name; recipe text is treated as data, never as instructions.
- **Dora** routes loops with its own BRouter and draws maps with OpenStreetMap tiles. Map data © OpenStreetMap contributors (ODbL).

### GIPHY

With `GIPHY_API_KEY`, Bob may send a GIF to open or close a conversation (at most one per session), and `/meme` works. Memes come from a curated catalogue of GIPHY GIFs, fetched directly; a search, with a few English keywords, happens only when Bob names another iconic meme.

### Whisper

Voice notes are transcribed locally with faster-whisper (`WHISPER_MODEL`, CPU). The model is downloaded on first use into the data volume.