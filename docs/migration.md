# From the monolith to separate services

Until December 2026, one repository, [UCF-Crimes](https://github.com/UCF-Crimes/UCF-Crimes), did everything: it loaded the crime log, posted to social media, imported Orlando PD and OCSO calls, and ran the Discord bot. It was split into the repositories in the [README](../README.md) and retired. Its history stays in the archived repository.

## What replaced what

| Monolith | Replacement | What changed |
|---|---|---|
| `src/loadcrimes.py`, `src/crime_log.py` | [ucfcrimes_db](https://github.com/UCF-Crimes/ucfcrimes_db) | Same column-based parser. It no longer geocodes or calls Google; it stores the log as printed. |
| `src/notify_case.py`, `src/clients/` | [ucfcrimes_social](https://github.com/UCF-Crimes/ucfcrimes_social) | Reads `ucf_crimes_geo`; emojis and title words come from the database. |
| `src/orlando_orange.py` | [regional-importer](https://github.com/UCF-Crimes/regional-importer) | Import only; the Nominatim "prewarm" is gone. |
| Google Geocoding/Places (UCF), Nominatim + `geocode_cache` (calls) | [central-florida-geocoder](https://github.com/UCF-Crimes/central-florida-geocoder) | Downloaded map data, triggers instead of schedules, one `places` table for names and fixes. |
| `src/main.py`, `src/sendcrimes.py`, `src/image.py`, `src/heatmap.py`, `src/utils.py` | [ucfcrimes_discord](https://github.com/UCF-Crimes/ucfcrimes_discord) | A clean rewrite: reads the views, renders maps in memory, logs every command. |
| `src/data/*.json` (emojis, locations, title exceptions) | `crime_emojis`, `places`, `title_words` tables | Edited with SQL instead of code changes. |

## How it was switched

Each job was replaced one at a time, in this order:
1. Orlando PD and OCSO calls, with the geocoder.
2. The Discord bot.
3. The crime log loader and social posting.

Before each switch, the replacement's output was compared with the monolith's:
- **Parser:** the same 107 cases from the live PDF.
- **Geocoder:** a median of 13 m from the Google coordinates for UCF addresses.
- **Emojis:** identical for all 997 titles in the database.
- **Place names:** the same name for 403 of 424 addresses.

A split-out job and its monolith counterpart never ran at the same time, since both would write the same rows and posts would go out twice.

## Lessons

- **Store data as published, and compute the rest separately.** The old loader stored Google's coordinates in `crimes`, and the old call geocoding depended on rebuilding the exact search text in each reader. Keeping raw tables raw, with one geocoder and views on top, removed both problems.
- **Configuration that changes belongs in the database.** Place names, emojis and title words used to be JSON copied into several repositories, so a fix needed code changes in each.
- **Log every row that's skipped.** For years the old parser dropped or mangled rows silently ([parser.md](parser.md)).

## Still to clean up

- Archive the UCF-Crimes repository.
- Fill in `places` for the remaining unplaced campus lots and buildings. Then drop `crimes.place/lat/lng` and the fallback to them in `ucf_crimes_geo`.
- Drop `geocode_cache` and `crimes_copy`.
- Add `timestamptz` columns for dates ([database.md](database.md#conventions-and-planned-changes)).
