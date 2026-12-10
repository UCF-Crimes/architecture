# Code shared between repositories

Some files are copied between repositories instead of being published as a package. Keep each copy **byte-identical**: change it in the monolith first, then copy it across in the same change.

| File | Monolith | Copies |
|---|---|---|
| `crime_log.py` (crime log PDF parser) and `tests/test_crime_log.py` | `src/` | `ucfcrimes_db/src/` |
| `clients/x.py`, `clients/telegram.py`, `clients/meta.py` (API clients) and their tests | `src/clients/` | `ucfcrimes_social/src/clients/` |
| `logging_setup.py` (journal-aware logging) and `tests/test_logging_setup.py` | `src/` | `ucfcrimes_social`, `ucfcrimes_db`, `regional-importer` |

To check a copy:

```sh
diff UCF-Crimes/src/crime_log.py ucfcrimes_db/src/crime_log.py
```

If the list grows, publish these as one small internal package instead.

## Conventions every repository follows

- **Python 3.13**, dependencies declared in `pyproject.toml` and pinned in `uv.lock` ([uv](https://docs.astral.sh/uv/)). Dependabot keeps the lock up to date.
- **Logging, not `print`.** Each entry point calls `setup_logging()` once; modules use `logging.getLogger(__name__)`. INFO for progress, WARNING for skipped or retried work, ERROR for failures. Never log tokens or API keys.
- **Bounded network calls.** Every request has a timeout, retries are capped, and a request that might already have succeeded (like publishing a post) is never retried.
- **Our own API clients** for X, Telegram and Meta instead of SDKs: a few hundred lines with `requests`, no OAuth or SDK dependencies.
- **Tests** with `uv run pytest`.
- **Secrets** live in an untracked `config.ini`. Each repository ships a template with the keys and no values.
