How It Works
============

One Python process (FastAPI + uvicorn) runs the Telegram bot by long polling and an APScheduler for timed jobs. The AI part is a tool loop on the configured language model; everything that must be exact (calendar writes, failure reports, weather hazards, routes) is computed by the code.

The runtime components and the services they talk to:

```mermaid
flowchart LR
    TG[Telegram] <--> CORE[bot.py<br/>queue · auth · dispatch]
    CORE --- H[handlers/<br/>ui · kitchen · runs · jobs · info]
    SCHED[APScheduler<br/>briefing · review · weather · new runs] --> H
    H --> AGENT[agent.py<br/>tool loop]
    AGENT <--> LLM[llm.py] <--> CLAUDE[(Anthropic or OpenAI-compatible API)]
    AGENT -- context --> CTX[calendar · weather · Dreeve history · shopping list]
    AGENT -- tools --> TOOLS[tools.py]
    TOOLS --> CAL[(CalDAV server)]
    TOOLS --> STATE[(coach_state.json)]
    TOOLS --> EXT[(GIPHY)]
    AGENT -- MCP tools --> DRV[(Dreeve, read-only)]
    TOOLS & H --> SVC[services/]
    SVC --> EMILE[(Emile<br/>groceries)]
    SVC --> DORA[(Dora<br/>loops)] --> BR[(BRouter)]
```

### Modules

| Module | Role |
|---|---|
| `app.py` | FastAPI app (`/health` only), startup connectivity checks, starts the bot and schedules the jobs |
| `bot.py` | Bot core: message queue (messages in a row answered together), voice, ask and deliver, authorization, error handler, button dispatch, proposals, `build_bot` |
| `handlers/ui.py` | Sending (one message per paragraph, typing pauses, max 4 in a row), keyboards, shopping checklist |
| `handlers/kitchen.py` | Shopping checklist, `/shopping`, `/list`, `/recipes` |
| `handlers/runs.py` | New-run detection, debriefs, check-ins |
| `handlers/jobs.py` | Morning briefing, weekly review, weather alerts |
| `handlers/info.py` | Instant commands, `/routes`, `/newroute`, `/meme` |
| `agent.py` | System prompt, context gathering, tool loop, timeouts, corrective retries |
| `tools.py` | Tools exposed to the model, action ledger, failure report |
| `memory.py` | Persistent state (memory, goals, proposals, history, check-ins…) |
| `services/` | One module per sibling service (`emile`, `dora`): typed client, one error model, status for `/health`. See [Services](Services) |
| `calendar_store.py` | CalDAV access; every write read back by UID |
| `dreeve.py` / `dreeve_mcp.py` | Dreeve REST context and run detection / on-demand MCP tools |
| `weather.py` / `weather_alerts.py` | Open-Meteo forecasts per place / hazard detection on session slots |
| `coaching.py` | Code-computed coaching data: goal countdowns, check-ins, planned vs done |
| `commands.py` | Command list, help text, instant replies, prompts |
| `config.py` | Reads and validates every environment variable |
| `voice.py` | Local transcription with faster-whisper |

### How a message is handled

1. **Queue**: messages sent within 4 s of each other are merged into one request.
2. **Ask**: `agent.ask` takes a global lock (one run at a time, so no concurrent calendar writes) and a 240 s overall limit.
3. **Context**: calendar (`CALENDAR_CONTEXT_DAYS`), weather, Dreeve load and run history, goals, check-ins and the current shopping list are gathered and added to the message. Memory and goals sit in the system prompt, a stable prefix that is cached.
4. **Tool loop**: the model calls tools (up to `LLM_MAX_TOOL_ROUNDS`); each call is recorded in a ledger.
5. **Corrections**: at most 2 extra rounds if the reply is empty, dodges the question, announces a proposal it didn't record, writes tool calls as text, or is too long.
6. **Report**: the code adds one plain sentence per failed action, and a warning if the reply claims a calendar change that didn't happen.
7. **Delivery**: one Telegram message per paragraph, proposals each in their own message with buttons.

### Scheduled jobs

Only scheduled when `TELEGRAM_CHAT_ID` is set. Times are in `COACH_TZ`.

| Job | Trigger | Setting |
|---|---|---|
| Morning briefing | daily | `BRIEFING_TIME` |
| Weekly review | weekly | `WEEKLY_REVIEW_TIME` |
| Weather alerts | every N minutes | `RAIN_ALERT_CHECK_MINUTES` (needs places and a calendar) |
| New-run detection | every N minutes | `ACTIVITY_POLL_MINUTES` (needs Dreeve) |

### State

Everything persistent is one JSON file, `coach_state.json` in `COACH_DATA_DIR` (`/data` in Docker), written atomically (temporary file, fsync, rename). It holds the memory, goals, chat history, open proposals, check-ins, weather alert state and the last run seen. [Changed in v6.0.0] The shopping list is in Emile. [Removed in v7.0.0] Older food log, profile and stock keys stay in the file, unused. If it can't be read, it is kept as `coach_state.json.corrupt-<timestamp>` and the coach starts fresh.

### Design principles

- **Verified writes**: every calendar create, update and delete is read back from the server by UID; a mismatch is a failure.
- **Honest reports**: failures shown to you are built by the code from the ledger, never written by the model.
- **Read-only runs**: debriefs, recipes and reviews can't write to the calendar or delete memories [Since v3.0.0].
- **Numbers from code**: weather hazards from hourly forecasts, planned vs done from the calendar and Dreeve.

See also [Integrations](Integrations) and [Privacy and Safeguards](Privacy-and-Safeguards).