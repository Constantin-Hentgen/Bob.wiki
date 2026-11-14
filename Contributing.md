Contributing
============

### Dev setup

Requirements: Python 3.12+ and [uv](https://docs.astral.sh/uv/).

These commands clone the repository, install the dependencies and run the bot locally:

```bash
git clone https://github.com/Constantin-Hentgen/Running-Coach.git
cd Running-Coach
uv sync                                          # dependencies, pytest included
set -a && . ./.env && set +a                     # load your configuration
uv run uvicorn running_coach.app:app --reload    # run locally (state in ./data)
```

### Tests

This command runs the test suite:

```bash
uv run pytest
```

Tests need no API key and no network: Telegram, the language model, CalDAV, Dreeve and HTTP calls are faked. Guard tests also check that every variable read by the code is passed by `docker-compose.yml` and documented in `.env.example`, and that every command appears in the help text. CI runs the suite on every push and pull request.

### Conventions

- **Language**: code comments and prompts are in French; docs, issues and commit messages are in English. Every message the code sends to the user goes through `_()` (see below).
- **Commits**: [Conventional Commits](https://www.conventionalcommits.org): `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`, `ci:`. They drive the release notes and version bumps.
- **Issues**: each change has a GitHub issue on the project board; reference it in the commit (`Fixes #42`).
- **Keep exact things in code**: anything that must be correct (calendar writes, reports, numbers) is computed by the code, not left to the model.

### Common tasks

**Add an environment variable**: read it in `running_coach/config.py`, add it to `docker-compose.yml` and document it in `.env.example` (the tests fail otherwise), then in [Configuration](Configuration).

**Add a command**: add it to `COMMANDS` and `HELP_TEXT` in `running_coach/commands.py`, write the handler (usually in a `running_coach/handlers/` module) and map it in the handler table of `build_bot()` in `running_coach/bot.py`.

**Write a user-facing message**: wrap the French text in `_()` from `running_coach/i18n.py`, with named fields filled by `.format()` (no f-string inside `_()`), and add its English version to `running_coach/locales/en.py`:

```python
from .i18n import _

await self._push(_("C'était déjà noté à {time} 👌").format(time=meal["time"]))
```

The tests fail if a wrapped text has no translation, if the fields differ, or if `_` is used as a variable (write `for __, x in …`).

**Add a language**: copy `running_coach/locales/en.py` to a new module, translate the values, register it in `CATALOGS` (`i18n.py`) and `LANGUAGES` (`config.py`), and add its day names, Whisper vocabulary and Wikibooks source.

**Rebuild the Ciqual table**: download the official Ciqual XML archive, unzip it, then run the build script on that folder:

```bash
python scripts/build_ciqual.py /path/to/unzipped/ciqual
```

### Pull requests

1. Fork and create a branch.
2. Make the change with tests; `uv run pytest` must pass.
3. Open a pull request describing the change and linking the issue. CI must be green.

### Releases

Versions follow [Semantic Versioning](https://semver.org). Releases are prepared by release-please from the Conventional Commits on `main`: it opens a release pull request that updates `CHANGELOG.md` and the version; merging it tags the release. See [`CHANGELOG.md`](https://github.com/Constantin-Hentgen/Running-Coach/blob/main/CHANGELOG.md).