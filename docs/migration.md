# From the monolith to separate services

## What the monolith does today

| Monolith file | Job | Split-out replacement |
|---|---|---|
| `src/loadcrimes.py` + `src/crime_log.py` | Nightly: download and parse the crime log PDF, geocode new cases, upsert `crimes`, CSV backup. | [ucfcrimes_db](https://github.com/UCF-Crimes/ucfcrimes_db) |
| `src/notify_case.py` + `src/clients/` | Nightly, after the loader: post the previous day's cases to Instagram, Facebook, Telegram and X. | [ucfcrimes_social](https://github.com/UCF-Crimes/ucfcrimes_social) |
| `src/orlando_orange.py` | Every 10 minutes: refresh Orlando PD and OCSO calls, prewarm `geocode_cache`. Daily CSV backup. | [regional-importer](https://github.com/UCF-Crimes/regional-importer) (no geocode prewarm yet) |
| `src/main.py`, `src/sendcrimes.py`, `src/image.py`, `src/heatmap.py`, `src/utils.py` | Discord bot: slash commands, the daily UCF post and the hourly Orlando/OCSO heatmaps. | Not split yet |

## Order of the switch-over

The importers and the publisher are independent jobs that only touch the database, so each can replace its monolith counterpart on its own:

1. **Loader**: run `ucfcrimes_db` in place of the monolith's nightly load. Both use the same `crime_log.py` parser and write the same `crimes` rows, so this is a drop-in swap.
2. **Social posting**: run `ucfcrimes_social` in place of `notify_case.py`, after the loader. Its API clients are the same files as the monolith's.
3. **Orlando/OCSO**: run `regional-importer` in place of `orlando_orange.py`. It first needs the geocode prewarm, or the hourly heatmap has to geocode every location itself and runs into the geocoder's rate limit.
4. **Discord bot**: last, once the monolith is only the bot (below).
5. **Website**: reads the database; it doesn't depend on any of the above being split.

Never run a split-out job and its monolith counterpart at the same time. They write the same rows, and the publisher would post every case twice.

## Why Discord is the hard part

The other parts each do one thing to one table. The Discord bot touches nearly everything:

- **It reads every table.** `/crimes`, `/locations` and `/heatmap` query `crimes`; the hourly report reads `orlando_crimes` and `orange_crimes`; the hourly heatmap reads and writes `geocode_cache`.
- **It owns two schedules.** A loop inside the bot posts the daily UCF summary and, every hour, the Orlando and OCSO call lists with heatmaps. Splitting the bot means either keeping that schedule in the bot or moving the posts into jobs that post through a Discord webhook.
- **It depends on the Orlando/OCSO pipeline being on time.** The hourly heatmap is only good if the calls were imported and their locations geocoded in the last hour; today that works because the same codebase does both.
- **It renders images.** Case images, campus heatmaps and the hourly heatmap use the map renderer (`image.py`, `heatmap.py`) and the CARTO tile key, which the social publisher also has its own copy of.
- **It shares helpers** (`utils.py`: titles, emojis, place names, geocoding) with the loader, so a split bot needs its own copy or a shared package.

A reasonable path is to make the monolith *become* the Discord bot: once the loader, publisher and regional importer run from their own repositories, delete `loadcrimes.py`, `notify_case.py` and `orlando_orange.py` from it, and what remains is the bot.

## Before the monolith can lose a job

- The replacement has been run alongside in a dry-run or read-only mode and its output compared (the parser port was checked this way: same 107 cases from the live PDF).
- It logs to the journal with levels (all repositories use the same `logging_setup.py`).
- It's monitored: the run finishing, its result, and errors logged.
