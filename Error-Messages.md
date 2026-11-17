Error Messages
==============

Each log line or bot message you may see, what causes it and how to fix it. Log lines are in French. This command follows the logs:

```bash
docker compose logs -f
```

At startup the bot prints what is enabled (`[CONFIG] …`) and checks each service between `=== TEST DE CONNECTIVITÉ DES SERVICES ===` and `=== FIN DU TEST DE CONNECTIVITÉ ===`.

### Startup

| Symptom | Cause | Fix |
|---|---|---|
| `[CONFIG] <NAME> manquante : le coach ne peut pas fonctionner` | A required variable is empty | Set it in `.env` or the Portainer stack variables |
| The container stops with `… doit être au format HH:MM ou « off »` | A time setting is malformed | Use `08:00` or `off` (see [Configuration](Configuration#training-places) for the formats) |
| `… doit être un entier` / `… doit être un nombre` | A numeric setting contains text | Fix the value |
| `WEATHER_LOCATIONS : « … » doit être au format « Nom: latitude, longitude »` | Malformed places | `Maison: 48.85, 2.35 \| Travail: 48.89, 2.24` |
| `ValueError: LLM_PROVIDER='…' inconnu` | Unknown model provider | Use one of the [listed providers](Configuration#model-provider), or `openai-compatible` with `LLM_BASE_URL` |
| Portainer: `invalid environment variable: =` (Docker message) | A value spread over several lines, or an empty row | Keep every value on one line |
| A new variable from `.env.example` has no effect | It isn't passed by your `docker-compose.yml` | Update the repository (*Pull and redeploy*) |

### Telegram

| Symptom | Cause | Fix |
|---|---|---|
| The bot replies « 👋 Configuration : ajoute TELEGRAM_CHAT_ID=… » | Setup mode: `TELEGRAM_CHAT_ID` is empty | See [Getting Started](Getting-Started#setup-mode) |
| The bot doesn't answer; log `Message ignoré d'un chat non autorisé` | The message comes from another chat | Use the chat whose ID is `TELEGRAM_CHAT_ID` |
| No briefing, debrief or alert at all | `TELEGRAM_CHAT_ID` empty: nothing is scheduled | Set it and restart |
| « Oups, mon message n'est pas parti 🥲 » | Sending a reply to Telegram failed | Try again; check the logs for the network error |
| « ⚠️ J'ai eu un bug en route 🥲 » under a reply | An error or the 240 s limit per message (log `Délai global dépassé`) | Retry; look for the error just before in the logs |

### Language model

| Symptom | Cause | Fix |
|---|---|---|
| « ⚠️ J'ai eu un bug en route 🥲 » and log `API du modèle (…) : HTTP 401` | Wrong `LLM_API_KEY` for this provider | Check the key and [`LLM_PROVIDER`](Configuration#model-provider) |
| Log `API du modèle (…) : HTTP 404` or `400 … model` | `LLM_MODEL` unknown to this provider | Use a model ID from the provider's list |
| Log `HTTP 400 … tools` / `does not support tools` | The model can't call tools | Pick a model with tool (function) calling |
| `Connection refused` with `ollama` | Ollama listens only on 127.0.0.1 | Start Ollama with `OLLAMA_HOST=0.0.0.0`, or set `LLM_BASE_URL` |
| The coach describes actions without doing them | Weak tool calling (common with small local models) | Use a larger model |

### Calendar

| Symptom | Cause | Fix |
|---|---|---|
| `[CALDAV] Échec de connexion à l'agenda` | `CALDAV_URL` points to the server root, or wrong credentials | Use the **calendar** URL (with its ID) |
| « ⚠️ J'ai pas réussi à … dans ton agenda. On réessaie ? » | A write failed or didn't read back correctly | Check the calendar and the logs, then ask again |
| « ⚠️ Attention, en vrai rien n'a changé dans ton agenda. » | The coach claimed a change without making it | Ask again; nothing was modified |
| Sessions are one hour off | Time zone | Check `COACH_TZ` |

### Dreeve and weather

| Symptom | Cause | Fix |
|---|---|---|
| `[DREEVE MCP] Connexion impossible …` | `drvm_…` key missing or wrong, here **or in Dreeve's own configuration** | Set the same MCP key on both sides; don't confuse it with the REST key `drv_…` |
| `[DREEVE] Erreur : … HTTP 401` | `DREEVE_API_KEY` invalid | Create a new REST key in Dreeve |
| `/load` or `/runs` says « Dreeve n'est pas configuré. » | `DREEVE_URL` or `DREEVE_API_KEY` missing | Set both |
| No debrief after a run | Run not in Dreeve yet, `ACTIVITY_POLL_MINUTES=0`, or the very first check (it only records the latest run as a reference) | Check `/health` → `activity`, then the logs |
| `Open-Meteo indisponible` / no weather | `WEATHER_LOCATIONS` empty or Open-Meteo unreachable | Check the variable and network |

### Features

| Symptom | Cause | Fix |
|---|---|---|
| « Il me faut tes lieux (WEATHER_LOCATIONS…) » on `/routes` | No places configured | Set `WEATHER_LOCATIONS` |
| « J'ai pas réussi à tracer de boucle là » | Dora or its BRouter down (first start: tiles still downloading), or no route found | Check `/health` and `docker logs dora`; retry, or try another distance |
| « Le journal des repas ne répond pas, rien n'a été noté » | Remy unreachable | `/health` → `services.remy`; `docker logs remy` |
| « La cuisine ne répond pas, rien n'a changé » / « 🛒 La cuisine (courses et stock) ne répond pas » | Emile unreachable | `/health` → `services.emile`; `docker logs emile` |
| « ⚠️ Repas noté, mais le stock n'a pas pu être mis à jour » | Meal saved in Remy, Emile down | Tell the coach what you used once Emile is back |
| `[REMY] Remy : …` / `[EMILE] …` / `[DORA] …` at startup | Wrong key (`Unauthorized`) or service not started | Check the key; see [Services](Services) |
| « Pour les mèmes, il me faut une clé GIPHY » | `GIPHY_API_KEY` empty | Add a free key |
| « 🎙️ Les messages vocaux sont désactivés » | `WHISPER_MODEL=off` | Set a model, e.g. `small` |
| « 🎙️ Vocal trop long » | Voice note over 5 minutes | Send a shorter one |
| First voice note is slow | The Whisper model is downloaded once (`[VOIX] Chargement du modèle Whisper …`) | Wait; it's kept in memory afterwards |
| Recipes have no 📖 source link | Emile found no close Wikibooks recipe | Nothing to do: the coach writes the recipe itself |

### State file

| Symptom | Cause | Fix |
|---|---|---|
| `Mémoire illisible (…) — repart de zéro (fichier conservé : …corrupt-…)` | The state file was unreadable | The old file is kept next to it; restore it if you can repair it |
| `Impossible d'écrire la mémoire` | The `/data` volume isn't writable or is full | Check the volume and disk space |

Still stuck? [Open an issue](https://github.com/Constantin-Hentgen/Bob/issues) with the relevant log lines (remove any secrets).