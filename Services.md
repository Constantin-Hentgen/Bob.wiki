Services
========

[Since v5.1.0] Bob is moving its nutrition, groceries and routes out to three small services that run **in the same stack**, each with its own repository, releases and database:

| Service | Does | Replaces in Bob | Status |
|---|---|---|---|
| [Remy](https://github.com/Constantin-Hentgen/Remy) | food lookup, meal log, profile, energy needs, daily and weekly balance, anomalies | `nutrition.py`, the meal and profile parts of the state file | running next to Bob, not used yet |
| [Emile](https://github.com/Constantin-Hentgen/Emile) | shopping list, kitchen stock, meal-prep boxes, recipe search, the shopping calendar | the shopping and stock parts of the state file, `recipes.py`, the shopping calendar code | running next to Bob, not used yet |
| [Dora](https://github.com/Constantin-Hentgen/Dora) | loop routes on BRouter and OpenStreetMap, GPX and map images | `routes.py` | planned |

Bob keeps the language model, the conversation, Telegram, the training calendar, Dreeve and the weather. The services hold no language model: they store data and apply rules, and Bob decides what to say.

### How Bob talks to them

```
Telegram ─ bob ──┬── remy   (http://remy:8000,  volume remy-data)
                 ├── emile  (http://emile:8000, volume emile-data)
                 └── dora   (planned)
```

- **Private.** No service publishes a port: only `bob` reaches them, by service name, on the stack's network.
- **Pinned.** Each image is pinned to an exact version in `docker-compose.yml`, and Bob uses the typed Python client of that same release (`pyproject.toml`). A test fails if the two drift apart, and a CI job starts the real images and checks Bob's calls against them.
- **One API key each.** Bob authenticates with `REMY_API_KEY` and `EMILE_API_KEY`. Without a key, Bob does not use that service.
- **Honest failures.** When a service is down, Bob says so and never claims that something was saved.

`/health` lists each configured service with the result of its last call:

```json
"services": {"remy": {"ok": true, "error": null, "at": "2026-11-17T08:00:03+00:00"}}
```

At startup, the logs show one line per service: `[REMY] OK (http://remy:8000) : profil renseigné`, or the error.

### First setup

Do this once, after deploying v5.1.0 or later. Nothing changes for you in Telegram until Bob switches to a service.

1. **Redeploy the stack.** The `remy` and `emile` containers start next to `bob`, with their own volumes.
2. **Create Bob's account at Remy.** In Portainer, open the `remy` container's console (or use `docker exec` on the host):

   ```sh
   remy user create athlete --timezone Europe/Paris --lang fr --label bob
   ```

   It prints `API key (shown once): remy_…`. Copy it into the stack variable `REMY_API_KEY`.
3. **Create Bob's household at Emile.** In the `emile` container's console:

   ```sh
   emile setup bob --household Home --timezone Europe/Paris --language fr --boxes 3
   ```

   Use your `COACH_TZ`, `BOT_LANGUAGE` and `MEAL_BOXES`. The last line printed is the key: copy it into `EMILE_API_KEY`.
4. **Set `EMILE_SECRET_KEY`** (24 characters or more, for example the output of `openssl rand -hex 32`). Emile uses it to encrypt the shopping calendar's password.
5. **Redeploy** and check the startup logs for `[REMY] OK` and `[EMILE] OK`.

Importing the history (meals, profile, shopping list, stock) happens when Bob switches to each service; the steps will be added here with that release.

### Variables

| Variable | Read by | Meaning |
|---|---|---|
| `REMY_API_KEY` | bob | Bob's key at Remy. Empty: Remy is not used. |
| `EMILE_API_KEY` | bob | Bob's key at Emile. Empty: Emile is not used. |
| `REMY_URL`, `EMILE_URL` | bob | Only if a service runs elsewhere. Defaults: `http://remy:8000`, `http://emile:8000`. |
| `REMY_ADMIN_KEY` | remy | Enables Remy's admin API. Empty: disabled (the `remy` command works without it). |
| `EMILE_SECRET_KEY` | emile | Encrypts stored calendar passwords. Empty: no shopping calendar sync. |

The services' other settings are in their own wikis: [Remy](https://github.com/Constantin-Hentgen/Remy/wiki/Configuration), [Emile](https://github.com/Constantin-Hentgen/Emile/wiki/Configuration).

### Backups and upgrades

- Back up `remy-data` and `emile-data` like `coach-data`. In Portainer the volumes are named `<stack name>_remy-data` and so on.
- Bob's releases upgrade the services: a new Bob version moves the image tag and the client together. Do not change the image tags by hand.
