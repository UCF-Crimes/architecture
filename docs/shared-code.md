# Code shared between repositories

A few files are copied between repositories instead of being published as a package. Keep the copies **byte-identical**: change one, then copy it to the others in the same change.

| File | Copies |
|---|---|
| `src/logging_setup.py` (journal-aware logging) and `tests/test_logging_setup.py` | ucfcrimes_db, ucfcrimes_social, ucfcrimes_discord, regional-importer, central-florida-geocoder |

regional-importer and central-florida-geocoder have a slightly older copy, which still names `selenium` among the loggers it quiets. It's harmless, but sync them the next time either changes.

To check a copy:

```sh
diff ucfcrimes_db/src/logging_setup.py ucfcrimes_discord/src/logging_setup.py
```

Other code that once had copies now has a single home:

| Code | Home |
|---|---|
| Crime log parser (`crime_log.py`) | ucfcrimes_db |
| X, Telegram and Meta API clients | ucfcrimes_social |
| Hourly heatmap renderer (`heatmap.py`) | ucfcrimes_discord |
| Place names, emojis, title words | database tables ([database.md](database.md)) |

## Conventions every repository follows

- **Python 3.13**, dependencies declared in `pyproject.toml` and pinned in `uv.lock` ([uv](https://docs.astral.sh/uv/)). Dependabot keeps the lock up to date; secret scanning and CodeQL are on.
- **Logging, not `print`.** Each entry point calls `setup_logging()` once; modules use `logging.getLogger(__name__)`. INFO for progress, WARNING for skipped or retried work, ERROR for failures. Under systemd each line carries its journal priority. Never log tokens or API keys.
- **Store as published.** Importers don't clean, compute or geocode; that happens in the geocoder or the views.
- **Bounded network calls.** Every request has a timeout, retries are capped, and a request that might already have succeeded (like publishing a post) is never retried.
- **Our own API clients** for X, Telegram and Meta instead of SDKs.
- **Least privilege.** Each part has its own database role with only the access it needs ([database.md](database.md#who-writes-and-reads-what)).
- **Tests** with `uv run pytest`.
- **Secrets** live in an untracked `config.ini`. Each repository ships a template with the keys and no values.
