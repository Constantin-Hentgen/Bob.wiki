Compatibility
=============

What each Bob release needs to run. The Docker image provides Python and every Python dependency; the external services below are yours to provide.

### Python

| Bob | Python |
|---|---|
| v3.0.0 | 3.12 or newer (the Docker image uses 3.13) |
| v2.0.0 | 3.11 or newer |

Dependencies are pinned in [`uv.lock`](https://github.com/Constantin-Hentgen/Bob/blob/main/uv.lock) and installed with `uv sync --frozen` in the [Dockerfile](https://github.com/Constantin-Hentgen/Bob/blob/main/Dockerfile).

**Note:** Running outside Docker needs [uv](https://docs.astral.sh/uv/) and a supported Python; see [Contributing](Contributing#dev-setup).

### Required services

* **Telegram**: a bot token from @BotFather. The bot uses long polling, so no public URL or webhook is needed.
* **A language model with tool calling**: Anthropic, or any OpenAI-compatible API: OpenAI, DeepSeek, Mistral, OpenRouter, Groq, Gemini, or a local Ollama / LM Studio / vLLM server (see [Model Provider](Configuration#model-provider)). Small local models often call tools poorly; a 14B+ model with good tool support is a sensible minimum.
* **CalDAV server**: one calendar dedicated to running, on any CalDAV server (Radicale, Nextcloud, Baïkal, SOGo, Fastmail, iCloud…). The project is developed against [Radicale](https://radicale.org).

### Optional services

* **Dreeve**: REST API (`/api/v1`, key `drv_…`) and MCP over streamable HTTP (key `drvm_…`). Without it, there is no training load, run history or debrief.
* **Open-Meteo**: no key needed, enabled by [`WEATHER_LOCATIONS`](Configuration#training-places).
* **GIPHY**: an API key for GIFs and `/meme`.
* **Sibling services in the same stack** [Since v6.0.0]: Emile and Dora [Changed in v7.0.0: no more Remy], at the versions pinned in `docker-compose.yml` (see [Services](Services)).
* **Public services used without configuration** (through the services): nominatim.openstreetmap.org and tile.openstreetmap.org by Dora, fr.wikibooks.org or en.wikibooks.org by Emile.

### Language

French (default) or English, set with [`BOT_LANGUAGE`](Configuration#bot-language). See [Known Limitations](Known-Limitations#languages).

### Hardware

Voice notes are transcribed on the CPU with faster-whisper. Larger models (`tiny` < `base` < `small` < `medium`) are more accurate but slower and use more memory; set [`WHISPER_MODEL=off`](Configuration#voice-model) to skip them entirely.
