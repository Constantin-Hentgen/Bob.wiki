Compatibility
=============

What each Running Coach release needs to run. The Docker image provides Python and every Python dependency; the external services below are yours to provide.

### Python

| Running Coach | Python |
|---|---|
| v3.0.0 | 3.12 or newer (the Docker image uses 3.13) |
| v2.0.0 | 3.11 or newer |

Dependencies are pinned in [`uv.lock`](https://github.com/Constantin-Hentgen/Running-Coach/blob/main/uv.lock) and installed with `uv sync --frozen` in the [Dockerfile](https://github.com/Constantin-Hentgen/Running-Coach/blob/main/Dockerfile).

**Note:** Running outside Docker needs [uv](https://docs.astral.sh/uv/) and a supported Python; see [Contributing](Contributing#dev-setup).

### Required services

* **Telegram**: a bot token from @BotFather. The bot uses long polling, so no public URL or webhook is needed.
* **Anthropic API**: an API key. Default models are `claude-haiku-5-5` and `claude-sonnet-5-5` (see [Configuration](Configuration#conversation-model)).
* **CalDAV server**: one calendar dedicated to running. The project is built and documented against [Radicale](https://radicale.org); other CalDAV servers are not tested.

### Optional services

* **Dreeve**: REST API (`/api/v1`, key `drv_…`) and MCP over streamable HTTP (key `drvm_…`). Without it, there is no training load, run history or debrief.
* **Open-Meteo**: no key needed, enabled by [`WEATHER_LOCATIONS`](Configuration#training-places).
* **GIPHY**: an API key for GIFs and `/meme`.
* **Public services used without configuration**: brouter.de, nominatim.openstreetmap.org and tile.openstreetmap.org for [Running Routes](Running-Routes), fr.wikibooks.org or en.wikibooks.org for recipes.

### Language

French (default) or English, set with [`BOT_LANGUAGE`](Configuration#bot-language). See [Known Limitations](Known-Limitations#languages).

### Hardware

Voice notes are transcribed on the CPU with faster-whisper. Larger models (`tiny` < `base` < `small` < `medium`) are more accurate but slower and use more memory; set [`WHISPER_MODEL=off`](Configuration#voice-model) to skip them entirely.
