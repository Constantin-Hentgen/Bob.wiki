Services
========

[Since v5.1.0] [Changed in v7.0.0: Bob uses two] Bob's groceries and routes run as small services **in the same stack**, each with its own repository, releases and storage. [Removed in v7.0.0] Bob no longer uses Remy (nutrition): see [Leaving Remy](#leaving-remy).

| Service | Does | In Bob since |
|---|---|---|
| [Emile](https://github.com/Constantin-Hentgen/Emile) | shopping list, meal-prep box count, recipe search, the shopping calendar | v6.0.0 (replaces `recipes.py`, the shopping and stock parts of the state file, the shopping calendar code) |
| [Dora](https://github.com/Constantin-Hentgen/Dora) | running loops on its own BRouter and OpenStreetMap, captions, GPX and map images | v6.0.0 (replaces `routes.py`) |

Bob keeps the language model, the conversation, Telegram and its buttons, the training calendar, Dreeve and the weather. The services hold no language model: they store data and apply rules, and Bob decides what to say.

### How Bob talks to them

```
Telegram ─ bob ──┬── emile  (http://emile:8000, volume emile-data) ── your shopping calendar (CalDAV)
                 └── dora   (http://dora:8000) ── brouter (volume dora-segments)
```

- **Private.** No service publishes a port: only `bob` reaches them, by service name, on the stack's network.
- **Pinned.** Each service is pinned to an exact version in `docker-compose.yml` (an image for Emile; a Git tag that the stack builds for Dora and BRouter), and Bob uses the typed Python client of that same release (`pyproject.toml`). A test fails if the two drift apart, and a CI job starts the real services and checks Bob's calls against them.
- **Keys.** Bob authenticates with `EMILE_API_KEY`. Without it, Bob does not use Emile. Dora needs no key.
- **Honest failures.** When a service is down, Bob says so and never claims that something was saved: a button answers « … ne répond pas, rien n'a changé », and the coach sees « INDISPONIBLE » instead of stale data.

`/health` lists each configured service with the result of its last call:

```json
"services": {"emile": {"ok": true, "error": null, "at": "2026-11-17T08:00:03+00:00"}, "dora": {…}}
```

At startup, the logs show one line per service: `[EMILE] OK (http://emile:8000) : foyer « Home »`, `[DORA] OK … : v0.6.0, BRouter joignable`, or the error.

### Leaving Remy

[Since v7.0.0] Bob keeps only the shopping list: no meal log, `/eat`, `/nutrition`, meal questions or stock. Pulling and redeploying the stack (with *Prune services* on) removes the `remy` container; its volume `<stack name>_remy-data` stays, untouched, with the meal history. You can delete `REMY_API_KEY`, `REMY_URL`, `REMY_ADMIN_KEY` and the [removed food settings](Configuration#removed-food-settings) from the stack variables. To delete the history too, remove the volume in Portainer (*Volumes*).

### Moving to v6.0.0

[Only for v6.x; from v7.0.0 skip the Remy steps.] Do this once, in this order. Your old data stays in `coach_state.json`, untouched: it is the backup.

1. **Accounts and keys** (if not done with v5.1.0). In Portainer, open each container's console (or use `docker exec` on the host):

   ```sh
   # remy container
   remy user create athlete --timezone Europe/Paris --lang fr --label bob
   # emile container
   emile setup bob --household Home --timezone Europe/Paris --language fr --boxes 3
   ```

   Use your `COACH_TZ` and `BOT_LANGUAGE`, and the number of meal-prep boxes you own (it replaces `MEAL_BOXES`). Copy the printed keys into `REMY_API_KEY` and `EMILE_API_KEY`, and set `EMILE_SECRET_KEY` (24 characters or more, e.g. `openssl rand -hex 32`).

2. **Import the history.** From the host, while the old Bob still runs (both imports only read Bob's file and can be repeated safely):

   ```sh
   # meals, profile and meal questions → Remy (try with --dry-run first)
   docker exec bob cat /data/coach_state.json | docker exec -i remy remy import bob /dev/stdin --user athlete --dry-run
   docker exec bob cat /data/coach_state.json | docker exec -i remy remy import bob /dev/stdin --user athlete
   # shopping list and stock → Emile (household id: `docker exec emile emile households list`)
   docker exec bob cat /data/coach_state.json | docker exec -i emile emile import bob - --household 1
   ```

   Emile keeps the list and stock ids, so shopping buttons sent earlier still work.

3. **Shopping calendar** (only if you used `CALDAV_SHOPPING_URL`). Register it once in Emile, with the URL, user and password Bob had:

   ```sh
   docker exec emile python -c "from emile.client import Emile; print(Emile('http://localhost:8000', 'EMILE_API_KEY_HERE').set_calendar('https://dav.example.org/me/shopping/', 'me', 'password'))"
   ```

   Emile takes over Bob's existing shopping event instead of duplicating it, and updates it when you tick an item. `CALDAV_SHOPPING_URL` and `MEAL_BOXES` can then be deleted from the stack variables.

4. **Pull and redeploy** the stack. The first start builds Dora and BRouter and downloads the BRouter map tiles (about 1.5 GB for France): `/routes` answers « J'ai pas réussi à tracer de boucle là » until `brouter` is up, a few minutes. Check the startup logs for `[REMY] OK`, `[EMILE] OK` and `[DORA] OK`.

5. **Run the Remy import again** right after the deploy: it adds only the meals logged in between (nothing if there were none). If you ticked or changed the shopping list in between, run the Emile import again with `--replace`.

**Roll back:** redeploy the previous Bob version. Its data is still in `coach_state.json`; what was logged in the services in between stays there.

### Variables

| Variable | Read by | Meaning |
|---|---|---|
| `EMILE_API_KEY` | bob | Bob's key at Emile. Empty: Emile is not used. |
| `EMILE_URL`, `DORA_URL` | bob | Only if a service runs elsewhere. Defaults: `http://emile:8000`, `http://dora:8000`. |
| `EMILE_SECRET_KEY` | emile | Encrypts the stored calendar password. Empty: no shopping calendar sync. |
| `SEGMENTS_BBOX` | segments | Area of the BRouter tiles, `lon_min,lat_min,lon_max,lat_max`. Default: mainland France. |
| `DORA_LOG_LEVEL` | dora | Dora's log level (`INFO`). |

The services' other settings are in their own wikis: [Emile](https://github.com/Constantin-Hentgen/Emile/wiki/Configuration), [Dora](https://github.com/Constantin-Hentgen/Dora/wiki/Configuration).

### Emile

Shopping list, meal-prep box count and recipe search. A list replaced by a new one makes its old buttons answer « Cette liste a été remplacée ». [Changed in v7.0.0] Emile still keeps a stock of ticked items, but Bob no longer reads or shows it. To change the number of boxes later: `PATCH /v1/household` with `{"meal_boxes": 4}`.

#### Shopping calendar

Emile writes one event per list in the calendar registered in step 3 and keeps it up to date. Bob's training calendar (`CALDAV_URL`) is never touched by Emile. Sync problems never block the list: they show in `last_error` of `GET /v1/calendar`.

### Dora

Running loops. Bob sends the place (or coordinates), distance, surface, the language and, for « never run » loops, your Dreeve tracks (not stored); Dora answers with the loops, captions, maps and GPX files. See [Running Routes](Running-Routes).

- Needs about 2 GB of disk and 1.5 GB of RAM more than Bob alone.
- **Refresh the map data monthly**: in Portainer, *Recreate* the `dora-segments` container, then restart `brouter`.

### Backups and upgrades

- Back up `emile-data` like `coach-data`. In Portainer the volumes are named `<stack name>_emile-data` and so on. `dora-segments` is map data, downloaded again if lost.
- Bob's releases upgrade the services: a new Bob version moves the version and the client together. Do not change the image tags or Git tags by hand.
- A service bug or a missing feature is fixed in that service's repository, then picked up by a Bob release.
