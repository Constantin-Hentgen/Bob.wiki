Services
========

[Since v5.1.0] [Changed in v7.0.0: Bob uses one] Bob's routes run as a small service **in the same stack**, with its own repository, releases and storage. [Removed in v7.0.0] Bob no longer uses Emile (groceries) nor Remy (nutrition): see [Leaving Emile](#leaving-emile) and [Leaving Remy](#leaving-remy). The stack is now Bob, Dora, BRouter and `dora-segments`.

| Service | Does | In Bob since |
|---|---|---|
| [Dora](https://github.com/Constantin-Hentgen/Dora) | running loops on its own BRouter and OpenStreetMap, captions, GPX and map images | v6.0.0 (replaces `routes.py`) |

Bob keeps the language model, the conversation, Telegram and its buttons, the training calendar, Dreeve and the weather. The services hold no language model: they store data and apply rules, and Bob decides what to say.

### How Bob talks to them

```
Telegram ─ bob ──── dora   (http://dora:8000) ── brouter (volume dora-segments)
```

- **Private.** No service publishes a port: only `bob` reaches them, by service name, on the stack's network.
- **Pinned.** Each service is pinned to an exact version in `docker-compose.yml` (a Git tag that the stack builds for Dora and BRouter), and Bob uses the typed Python client of that same release (`pyproject.toml`). A test fails if the two drift apart, and a CI job starts the real services and checks Bob's calls against them.
- **Keys.** Dora needs no key.
- **Honest failures.** When a service is down, Bob says so and never claims that something was saved: a button answers « … ne répond pas, rien n'a changé », and the coach sees « INDISPONIBLE » instead of stale data.

`/health` lists each configured service with the result of its last call:

```json
"services": {"dora": {"ok": true, "error": null, "at": "2026-11-17T08:00:03+00:00"}}
```

At startup, the logs show one line per service: `[DORA] OK … : v0.6.0, BRouter joignable`, or the error.

### Leaving Remy

[Since v7.0.0] Bob no longer logs meals: no meal log, `/eat`, `/nutrition`, meal questions or stock. Pulling and redeploying the stack (with *Prune services* on) removes the `remy` container; its volume `<stack name>_remy-data` stays, untouched, with the meal history. You can delete `REMY_API_KEY`, `REMY_URL`, `REMY_ADMIN_KEY` and the [removed food settings](Configuration#removed-food-settings) from the stack variables. To delete the history too, remove the volume in Portainer (*Volumes*).

### Leaving Emile

[Removed in v7.0.0] Bob no longer handles food: no shopping list, `/shopping`, `/list`, `/recipes`, recipe search or meal-box count, and no Emile client, no `EMILE_URL` or `EMILE_API_KEY` setting, no `emile` service nor `emile-data` volume in `docker-compose.yml`, no `EMILE_SECRET_KEY`, no Emile step in CI. Pulling and redeploying the stack (with *Prune services* on) removes the `emile` container. What you may delete afterwards:

- the volumes `<stack name>_emile-data` (shopping lists and stock; in Portainer, *Volumes*) and `<stack name>_remy-data` (meal history), once you no longer want that data. Both stay untouched until you remove them;
- the stack variables `EMILE_API_KEY`, `EMILE_SECRET_KEY`, `MEAL_CHECK_TIMES` and `REMY_API_KEY` (see [Removed food settings](Configuration#removed-food-settings));
- the shopping event Emile wrote in your shopping calendar, if you had one: Bob does not touch it anymore.

Old state keys (`shopping`, `pantry`, `meals`, `profile`…) stay in `coach_state.json`, untouched and ignored, so an existing data volume starts without errors. See [Meals and Nutrition](Meals-and-Nutrition).

### Setting up Dora

[Since v6.0.0] [Removed in v7.0.0: the Remy and Emile accounts, imports and shopping calendar steps] Dora needs no account or key. Pull and redeploy the stack: the first start builds Dora and BRouter and downloads the BRouter map tiles (about 1.5 GB for France), so `/routes` answers « J'ai pas réussi à tracer de boucle là » until `brouter` is up, a few minutes. Check the startup logs for `[DORA] OK`.

**Roll back:** redeploy the previous Bob version. Its data is still in `coach_state.json`.

### Variables

| Variable | Read by | Meaning |
|---|---|---|
| `DORA_URL` | bob | Only if Dora runs elsewhere. Default: `http://dora:8000`. |
| `SEGMENTS_BBOX` | segments | Area of the BRouter tiles, `lon_min,lat_min,lon_max,lat_max`. Default: mainland France. |
| `DORA_LOG_LEVEL` | dora | Dora's log level (`INFO`). |

Dora's other settings are in its own wiki: [Dora](https://github.com/Constantin-Hentgen/Dora/wiki/Configuration).

### Dora

Running loops. Bob sends the place (or coordinates), distance, surface, the language and, for « never run » loops, your Dreeve tracks (not stored); Dora answers with the loops, captions, maps and GPX files. See [Running Routes](Running-Routes).

- Needs about 2 GB of disk and 1.5 GB of RAM more than Bob alone.
- **Refresh the map data monthly**: in Portainer, *Recreate* the `dora-segments` container, then restart `brouter`.

### Backups and upgrades

- Back up `coach-data`. In Portainer the volumes are named `<stack name>_coach-data` and so on. `dora-segments` is map data, downloaded again if lost.
- Bob's releases upgrade the services: a new Bob version moves the version and the client together. Do not change the image tags or Git tags by hand.
- A Dora bug or a missing feature is fixed in Dora's repository, then picked up by a Bob release.
