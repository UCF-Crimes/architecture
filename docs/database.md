# Database

One PostgreSQL database is the contract between every part of UCF Crimes. Importers write to it; publishers, the Discord bot and the website read from it.

## Tables

### `crimes`: UCF PD daily crime log

One row per case. Written by the crime log loader; read by social posting, the Discord bot and (soon) the website.

| Column | Type | Notes |
|---|---|---|
| `case_id` | varchar | Case number, e.g. `2026-3157`, or a Campus Security Authority report, e.g. `2026-CSA220`. Unique. |
| `title` | varchar | Incident type as printed, e.g. `MV THEFT (ELECTRIC SCOOTER)`. |
| `campus` | varchar | `MAIN CAMPUS`, `UCF DOWNTOWN`, `ROSEN COLLEGE OF HOSPITALITY MANAGEMENT`, `HEALTH SCIENCES`, `COLLEGE OF MEDICINE`, …, or `UNSPECIFIED CAMPUS` when the log leaves it blank. |
| `disposition` | varchar | `OPEN`, `CLOSED`, `INACTIVE`, `ARREST - ADULT`, `EXC CLR - ADULT`, `REPORT`, `UNFOUNDED`, … Updated on every run while the case is still in the log. |
| `address` | varchar | Location as printed. |
| `place` | varchar | Readable place name, set once when the case is first seen. |
| `lat`, `lng` | double | Set once when first seen; retried later if geocoding failed. |
| `report_dt`, `start_dt`, `end_dt` | varchar | ISO 8601 text (`2026-12-09T14:04:00Z`): when it was reported, and the "occurred between" range. Stored as printed, including the log's occasional typos. |

### `orlando_crimes`: Orlando PD active calls

| Column | Type | Notes |
|---|---|---|
| `incident` | varchar | Orlando PD incident number. Unique. |
| `date` | varchar | `M/DD/YYYY HH:MM` |
| `description`, `location`, `district` | varchar | As published. |

### `orange_crimes`: OCSO active calls

| Column | Type | Notes |
|---|---|---|
| `incident` | varchar | OCSO's incident number resets daily, so it's stored with a year and day-of-year prefix, e.g. `2026-344-0515`. |
| `entrytime` | varchar | `M/DD/YYYY HH:MM:SS` |
| `description`, `location`, `sector`, `zone`, `rd` | varchar | As published. |

### `geocode_cache`

Coordinates for call locations, keyed by the exact query string sent to the geocoder. Misses are cached too and retried after 14 days. The Orlando/OCSO importer fills it ahead of time so the hourly heatmap rarely has to geocode anything itself.

| Column | Type |
|---|---|
| `query` | varchar, unique |
| `lat`, `lng` | double, null for a miss |
| `updated_at` | timestamptz |

## Who reads and writes what

| Table | Written by | Read by |
|---|---|---|
| `crimes` | crime log loader (`ucfcrimes_db`, monolith `loadcrimes.py`) | social posting, Discord bot, website |
| `orlando_crimes`, `orange_crimes` | `regional-importer` (monolith `orlando_orange.py`) | Discord bot (hourly heatmap and list) |
| `geocode_cache` | monolith `orlando_orange.py` (prewarm) and Discord bot | Discord bot |

## Conventions

- Writers upsert by the natural key (`case_id`, `incident`) and never delete rows, so a record that ages out of its source stays in the database.
- Each writer backs up its tables to CSV once a day.
- Dates are stored as text in a fixed format. Moving them to `timestamptz` columns would be a worthwhile schema change once every reader has been split out, because each reader currently parses them itself.
