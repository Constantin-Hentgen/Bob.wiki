Deployment
==========

How to run Bob on a server, with plain Docker Compose or as a Portainer stack. First-time setup is in the [README](https://github.com/Constantin-Hentgen/Bob#installation) and [Getting Started](Getting-Started); every variable is in [Configuration](Configuration).

### Docker Compose

The repository's [docker-compose.yml](https://github.com/Constantin-Hentgen/Bob/blob/main/docker-compose.yml) defines the `bob` service below, plus the `remy` and `emile` services Bob relies on (see [Services](Services)):

| Item | Value |
|---|---|
| Build | `build: .` (image built from the [Dockerfile](https://github.com/Constantin-Hentgen/Bob/blob/main/Dockerfile)) |
| Container name | `bob` |
| Restart policy | `restart: unless-stopped` |
| Port | `"${COACH_PORT:-18000}:8000"`: host port `18000` by default, container port `8000` |
| Volume | `coach-data` mounted on `/data` |
| Health check | Defined in the Dockerfile: every 60 s, 5 s timeout, 30 s start period; requests `http://127.0.0.1:8000/health` |

Every variable is passed with `${NAME:-}` interpolation, so it works both with a `.env` file next to `docker-compose.yml` and with Portainer stack variables. A variable that is missing arrives empty and the code falls back to its default. The container runs as the unprivileged `coach` user. `COACH_DATA_DIR` is fixed to `/data` by the compose file, and `TZ` follows `COACH_TZ`.

These commands build, start and inspect the stack:

```bash
docker compose up -d --build   # build and start
docker compose logs -f         # follow the logs
docker compose ps              # status, including the health check
```

### Upgrading to v4.0.0 (renamed to Bob)

[Since v4.0.0] The project and repository are called **Bob**, the Compose service and container are `bob`, and the app module is `bob.app`. The volume (`coach-data`) and the data inside it are unchanged. To upgrade an existing Portainer stack:

1. Open the stack and set **Repository URL** to `https://github.com/Constantin-Hentgen/Bob` (the old URL still redirects, but update it anyway).
2. Keep the **same stack name**, so the existing `<stack name>_coach-data` volume is reused.
3. *Pull and redeploy*, then check *Containers*: if the old `running-coach` container is still there, stop and remove it (the data is in the volume, not the container). Two containers polling the same Telegram bot fail with a `Conflict` error.

With plain Docker Compose: `git remote set-url origin https://github.com/Constantin-Hentgen/Bob.git`, `git pull`, then `docker compose up -d --build --remove-orphans` from the same directory (the directory name is the default project name, so do not rename it, or pass `-p <old name>`).

### Portainer (stack from the Git repository)

1. Go to *Stacks → Add stack → Repository*.
2. Set **Repository URL** to `https://github.com/Constantin-Hentgen/Bob` (or your fork).
3. Set **Repository reference** to `refs/heads/main`.
4. Set **Compose path** to `docker-compose.yml`.
5. Under **Environment variables**, switch to *Advanced mode* and paste the content of your `.env`, one `NAME=value` per line. The repository intentionally contains no `.env`.
6. Click *Deploy the stack*.

**Note:** Values must fit on a single line. The Portainer UI keeps surrounding quotes, which the coach strips, and empty or comment lines are ignored.

**Warning:** Docker names the volume `<stack name>_coach-data`. Never rename the stack: a stack with a new name starts with an empty volume, so the coach forgets everything.

**Note:** The first time, leave `TELEGRAM_CHAT_ID` empty, message the bot to get your ID, then add it to the stack variables and redeploy (see [Getting Started](Getting-Started#setup-mode)).

### Updating

- **Docker Compose:** pull the new code, then rebuild and restart:

  These commands fetch the new version and rebuild:

  ```bash
  git pull
  docker compose up -d --build
  ```

- **Portainer:** open the stack and use *Pull and redeploy*. The image is built from the repository, so there are no images to pull.

The coach's memory lives in the `coach-data` volume and survives redeploys. [Since v6.0.0] The stack also runs Remy, Emile and Dora (with BRouter): first setup and upgrades are on [Services](Services). A new variable added to `.env.example` only takes effect if it is also listed in `docker-compose.yml`; the project's tests check that the two stay in sync.

### Backups

All persistent state is in the `coach-data` volume, mounted on `/data`:

| Path in the container | Content |
|---|---|
| `/data/coach_state.json` | The coach's memory and history (single JSON file). |
| `/data/coach_state.json.corrupt-<timestamp>` | Created only if the state file cannot be read: the coach starts from scratch and keeps the unreadable file under this name. |
| `/data/whisper` | Whisper model for voice notes, downloaded on first use. |
| `/data/huggingface` | Hugging Face cache (`HF_HOME`). |

Back up `coach_state.json`, and the `remy-data` and `emile-data` volumes (meals, profile, shopping list, stock; see [Services](Services#backups-and-upgrades)). `dora-segments` is map data, downloaded again if lost; the Whisper model is re-downloaded if missing. This command copies it out of the running container:

```bash
docker cp bob:/data/coach_state.json ./coach_state.backup.json
```

To restore, copy the file back into the volume (for example with `docker cp` into a running container) and restart the container.

### Resources

- Voice transcription runs locally on the CPU; larger Whisper models need more memory. Set [`WHISPER_MODEL=off`](Configuration#voice-model) to disable voice.
- The Whisper model is only loaded at the first voice note.

### What is exposed on the network

The container listens on port `8000`, published on the host as `COACH_PORT` (default `18000`). The only route the application defines is `GET /health`; the interactive API docs (`/docs`, `/redoc`, `/openapi.json`) are disabled. The Telegram bot works by polling, so no inbound webhook is needed.

**Note:** `/health` returns the status, whether Telegram is running, and the new-run detection state (poll interval, whether Dreeve is enabled, last activity ID). If the server is public, you may still prefer to keep the port off the internet or put it behind a reverse proxy.

For problems after deploying, see [Error Messages](Error-Messages).
