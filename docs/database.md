# Database

One PostgreSQL database is the contract between every part of UCF Crimes. Importers write the raw tables; the geocoder writes the location tables; readers (social posting, the Discord bot and the website) use the views and lookup tables.

## Raw tables: as each source publishes

Importers store values as printed, including the sources' occasional typos, and never compute anything into them. They upsert by the natural key and never delete, so a record that ages out of its source stays in the database.

### `crimes`: UCF PD daily crime log

Written by ucfcrimes_db.

| Column | Type | Notes |
|---|---|---|
| `case_id` | varchar | Case number, e.g. `2026-3157`, or a Campus Security Authority report, e.g. `2026-CSA220`. Unique. |
| `title` | varchar | Incident type as printed, e.g. `MV THEFT (ELECTRIC SCOOTER)`. |
| `campus` | varchar | `MAIN CAMPUS`, `UCF DOWNTOWN`, `ROSEN COLLEGE OF HOSPITALITY MANAGEMENT`, `HEALTH SCIENCES`, `COLLEGE OF MEDICINE`, …, or `UNSPECIFIED CAMPUS` when the log leaves it blank. |
| `disposition` | varchar | `OPEN`, `CLOSED`, `INACTIVE`, `ARREST - ADULT`, `EXC CLR - ADULT`, `REPORT`, `UNFOUNDED`, … Updated on every run while the case is still in the log. |
| `address` | varchar | Location as printed. The key into `ucf_locations`. |
| `report_dt`, `start_dt`, `end_dt` | varchar | ISO 8601 text (`2026-12-09T14:04:00Z`): when it was reported, and the "occurred between" range. |

### `orlando_crimes`: Orlando PD active calls

Written by regional-importer.

| Column | Type | Notes |
|---|---|---|
| `incident` | varchar | Orlando PD incident number. Unique. |
| `date` | varchar | `M/DD/YYYY HH:MM` |
| `description`, `location`, `district` | varchar | As published. `location` is the key into `orlando_locations`. |

### `orange_crimes`: OCSO active calls

Written by regional-importer.

| Column | Type | Notes |
|---|---|---|
| `incident` | varchar | OCSO's incident number resets daily, so it's stored with a year and day-of-year prefix, e.g. `2026-344-0515`. |
| `entrytime` | varchar | `M/DD/YYYY HH:MM:SS` |
| `description`, `location`, `sector`, `zone`, `rd` | varchar | As published. `location` is the key into `orange_locations`. |

## Location tables: written by the geocoder

See [geocoding.md](geocoding.md) for how they're filled.

| Table | Contents |
|---|---|
| `ucf_locations`, `orlando_locations`, `orange_locations` | One row per distinct location text as published. Each row holds the parsed parts (`kind`, `number`, `street`, `cross_street`), a readable `display` (e.g. `5500 block of Estabrook Woods Dr`), `lat`/`lng`, `precision` (`exact`, `block`, `intersection`, `street`, `place`), `method`, `status` (`located`, `not_found`, `unmappable`), and `place_id`. |
| `places` | Hand-maintained names and corrections: campus buildings and lots, landmarks, one-off fixes. Edited with SQL; changes take effect by themselves. |
| `street_aliases` | Street names a source uses that no map has, and the street they mean (UCF PD's `RESEARCH PARK` is Research Pkwy). Edited with SQL like `places`. |
| `ref_address_points`, `ref_street_segments`, `ref_street_nodes`, `ref_loads` | Downloaded map data (county GIS, OpenStreetMap, Census TIGER) and when each source was last loaded. |

## Views: what readers use

Owned by the geocoder. Each joins the raw table to its location row and place, so readers never join or decide which name to show themselves.

| View | Columns readers use |
|---|---|
| `ucf_crimes_geo` | every `crimes` column, plus `lat`, `lng` and `place`: the place name, else the cleaned address. No coordinates when the geocoder couldn't place it |
| `orlando_calls_geo` | `incident`, `time`, `description`, `location`, `district`, `lat`, `lng`, `place` |
| `orange_calls_geo` | `incident`, `time`, `description`, `location`, `sector`, `zone`, `rd`, `lat`, `lng`, `place` |

## Lookup tables: written by hand, owned by ucfcrimes_db

| Object | Use |
|---|---|
| `crime_emojis` + `emojis_for(title)` | Emojis after a crime title. Each row is a case-insensitive regular expression and the emojis it adds. Readers call `emojis_for(title)` in their queries. |
| `title_words` | Words title casing must keep as written (`UCF`, `UCFPD`, `McCulloch`). |

All of these are edited with SQL; no code change or redeploy is needed. ucfcrimes_db's `--setup` and the geocoder's `setup` create them with starting rows, and only fill empty tables.

## Triggers

`crimes`, `orlando_crimes` and `orange_crimes` each have statement-level triggers that run `NOTIFY geocode, '<source>'` after an insert, or after an update of the location column. `places` has one that notifies `places` when a pattern, match rule or coordinates change. The triggers do no work themselves, so an import can't be slowed or broken by geocoding.

## Who writes and reads what

| Object | Written by | Read by |
|---|---|---|
| `crimes` | ucfcrimes_db | geocoder; Discord bot (`/crimes all` counts) |
| `orlando_crimes`, `orange_crimes` | regional-importer | geocoder |
| location tables, `places`, `street_aliases`, `ref_*` | geocoder (`places` and `street_aliases` also by hand) | views; Discord bot reads `places` for `/locations` |
| views | (defined by the geocoder) | ucfcrimes_social, Discord bot, website |
| `crime_emojis`, `title_words` | ucfcrimes_db `--setup`, then by hand | ucfcrimes_social, Discord bot |
| `archive.*` | moved there once, when the monolith was retired | nothing |

Each part connects with its own database role that can do only what this table says. Importers can't touch location tables; readers can only `SELECT`.

## Conventions and planned changes

- Each importer backs up its tables to CSV once a day.
- **Dates are text** in a fixed format per source, exactly as published, and each reader parses them. Parsed timestamps belong in the views, not new columns in the raw tables, so the raw tables keep only what was published.
- **The `archive` schema** holds what was moved out when the monolith was retired, readable only by the database admin:
  - `archive.crimes_legacy_geo`: the coordinates and place names the monolith got from Google for each UCF case (`case_id`, `address`, `place`, `lat`, `lng`). `crimes` no longer has those columns, and nothing reads them.
  - `archive.geocode_cache`: the monolith's Nominatim cache for Orlando PD / OCSO calls.
  - `archive.crimes_copy`: a one-off backup from before the parser repair.
