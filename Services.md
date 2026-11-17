Services
========

[Since v5.1.0] [Changed in v6.0.0: Bob uses all three] Bob's nutrition, groceries and routes run as three small services **in the same stack**, each with its own repository, releases and storage:

| Service | Does | In Bob since |
|---|---|---|
| [Remy](https://github.com/Constantin-Hentgen/Remy) | food lookup (Ciqual), meal log, profile, energy needs, daily and weekly balance, meal checks | v6.0.0 (replaces `nutrition.py`'s tables and the meal parts of the state file) |
| [Emile](https://github.com/Constantin-Hentgen/Emile) | shopping list, kitchen stock, meal-prep boxes, recipe search, the shopping calendar | v6.0.0 (replaces `recipes.py`, the shopping and stock parts of the state file, the shopping calendar code) |
| [Dora](https://github.com/Constantin-Hentgen/Dora) | running loops on its own BRouter and OpenStreetMap, captions, GPX and map images | v6.0.0 (replaces `routes.py`) |

Bob keeps the language model, the conversation, Telegram and its buttons, the training calendar, Dreeve and the weather. The services hold no language model: they store data and apply rules, and Bob decides what to say.

### How Bob talks to them

```
Telegram ─ bob ──┬── remy   (http://remy:8000,  volume remy-data)
                 ├── emile  (http://emile:8000, volume emile-data) ── your shopping calendar (CalDAV)
                 └── dora   (http://dora:8000) ── brouter (volume dora-segments)
```

- **Private.** No service publishes a port: only `bob` reaches them, by service name, on the stack's network.
- **Pinned.** Each service is pinned to an exact version in `docker-compose.yml` (an image for Remy and Emile; a Git tag that the stack builds for Dora and BRouter), and Bob uses the typed Python client of that same release (`pyproject.toml`). A test fails if the two drift apart, and a CI job starts the real services and checks Bob's calls against them.
- **Keys.** Bob authenticates with `REMY_API_KEY` and `EMILE_API_KEY`. Without a key, Bob does not use that service. Dora needs no key.
- **Honest failures.** When a service is down, Bob says so and never claims that something was saved: a button answers « … ne répond pas, rien n'a changé », a meal button keeps working for a retry, and the coach sees « INDISPONIBLE » instead of stale data. A meal already saved in Remy is never lost when Emile is down: the coach says the stock wasn't updated.

`/health` lists each configured service with the result of its last call:

```json
"services": {"remy": {"ok": true, "error": null, "at": "2026-11-17T08:00:03+00:00"}, "emile": {…}, "dora": {…}}
```

At startup, the logs show one line per service: `[REMY] OK (http://remy:8000) : profil renseigné`, `[EMILE] OK … : foyer « Home »`, `[DORA] OK … : v0.6.0, BRouter joignable`, or the error.

### Moving to v6.0.0

Do this once, in this order. Your old data stays in `coach_state.json`, untouched: it is the backup.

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
| `REMY_API_KEY` | bob | Bob's key at Remy. Empty: Remy is not used. |
| `EMILE_API_KEY` | bob | Bob's key at Emile. Empty: Emile is not used. |
| `REMY_URL`, `EMILE_URL`, `DORA_URL` | bob | Only if a service runs elsewhere. Defaults: `http://remy:8000`, `http://emile:8000`, `http://dora:8000`. |
| `REMY_ADMIN_KEY` | remy | Enables Remy's admin API. Empty: disabled (the `remy` command works without it). |
| `EMILE_SECRET_KEY` | emile | Encrypts the stored calendar password. Empty: no shopping calendar sync. |
| `SEGMENTS_BBOX` | segments | Area of the BRouter tiles, `lon_min,lat_min,lon_max,lat_max`. Default: mainland France. |
| `DORA_LOG_LEVEL` | dora | Dora's log level (`INFO`). |

The services' other settings are in their own wikis: [Remy](https://github.com/Constantin-Hentgen/Remy/wiki/Configuration), [Emile](https://github.com/Constantin-Hentgen/Emile/wiki/Configuration), [Dora](https://github.com/Constantin-Hentgen/Dora/wiki/Configuration).

### Remy

Meals, profile and meal questions. The coach still breaks a meal into foods and weights; Remy matches them to Ciqual and computes the nutrients, the day's needs and the recaps. A dish logged twice within three hours is not counted twice. See [Meals and Nutrition](Meals-and-Nutrition).

### Emile

Shopping list, stock, meal-prep boxes and recipes. Ticking an item puts it in the stock in the same call; a list replaced by a new one makes its old buttons answer « Cette liste a été remplacée ». The « still there? » check, the boxes count and the recipe search are Emile's rules. To change the number of boxes later: `PATCH /v1/household` with `{"meal_boxes": 4}`.

#### Shopping calendar

Emile writes one event per list in the calendar registered in step 3 and keeps it up to date. Bob's training calendar (`CALDAV_URL`) is never touched by Emile. Sync problems never block the list: they show in `last_error` of `GET /v1/calendar`.

### Dora

Running loops. Bob sends the place (or coordinates), distance, surface, the language and, for « never run » loops, your Dreeve tracks (not stored); Dora answers with the loops, captions, maps and GPX files. See [Running Routes](Running-Routes).

- Needs about 2 GB of disk and 1.5 GB of RAM more than Bob alone.
- **Refresh the map data monthly**: in Portainer, *Recreate* the `dora-segments` container, then restart `brouter`.

### Backups and upgrades

- Back up `remy-data` and `emile-data` like `coach-data`. In Portainer the volumes are named `<stack name>_remy-data` and so on. `dora-segments` is map data, downloaded again if lost.
- Bob's releases upgrade the services: a new Bob version moves the version and the client together. Do not change the image tags or Git tags by hand.
- A service bug or a missing feature is fixed in that service's repository, then picked up by a Bob release.
