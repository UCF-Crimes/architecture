# Geocoding

[central-florida-geocoder](https://github.com/UCF-Crimes/central-florida-geocoder) turns every location the sources publish into coordinates and a readable description. It's the only part that geocodes. The importers store locations exactly as printed, and readers get coordinates through the views ([database.md](database.md#views-what-readers-use)).

## When it runs

```mermaid
sequenceDiagram
    participant I as Importer
    participant DB as PostgreSQL
    participant G as Geocoder (listening)
    participant R as Reader
    I->>DB: INSERT / UPDATE calls or cases
    DB-->>G: trigger: NOTIFY geocode, 'orlando'
    G->>DB: locations with no row yet (or due for a retry)
    G->>DB: save coordinates, precision, place link
    R->>DB: SELECT … FROM orlando_calls_geo
```

- **On notification:** it's an always-on service listening on the `geocode` channel. A notification names the source, and the geocoder handles that source's new locations within about a second.
- **Every 10 minutes and on startup:** it checks every source anyway, in case a notification was missed while it was down.
- **Retries:** locations that weren't found are retried after 14 days, and again after each refresh of the map data.
- **Map data refresh:** monthly. A failed download keeps the previous data.

Readers never wait for it. At the nightly 00:05 → 00:10 gap, new UCF cases are placed seconds after they're saved. Hourly Orlando PD and OCSO posts read calls placed minutes earlier.

## What the sources publish

| Source | Typical formats |
|---|---|
| UCF crime log | real addresses (`12101 CHALLENGER PKWY`), intersections with `AND` or `/`, campus places (`B8 PARKING LOT`) |
| Orlando PD | blocks (`5500 BLOCK ESTABROOK WOODS DR`, `2500BLK …`), intersections (`E JEFFERSON ST / N MILLS AVE`), withheld (`Restricted Address`) |
| OCSO | number ranges (`[5401 - 5550] PATRICIA DRIVE`), unknown numbers (`[UNK] N ALAFAYA TRL`), intersections |

Each source has its own parser, and all of them produce the same parts: kind, number (or range), street and cross street. Street names are normalized (`DRIVE` → `DR`, directions, extra spaces) before matching.

## How a location is placed

The first method that works wins, and every result must fall inside the source's area (each UCF campus, or Central Florida for calls):

1. **`places`** with coordinates: hand-entered fixes and campus spots.
2. **Address point:** an exact building address from Orange County GIS or OpenStreetMap.
3. **Block:** the middle of the real addresses on that block, else a point interpolated along the street's number range (county or TIGER).
4. **Intersection:** where the two streets' shapes meet.
5. **Street only:** the street's middle. For UCF, only a nearby copy of a street counts, so a common street name can't land across town.

**UCF PD types addresses by hand**, with typos and odd formats (`GEMINI N BLVD`, `ALAFAYA TR`, `PIXYS LN`, `CENTARUS/ ALAFAYA`). For UCF, a location that isn't found, lands far from campus, or is less precise than it should be is tried again with near-miss street names from the map data: one typo or swapped letters, another street type, a missing type, joined words, a misplaced direction. A correction only counts if it lands near an Orlando-area campus, and a corrected intersection must be a real crossing. The `method` says what it was read as, e.g. `county address, read as PYXIS LN`. These rules replaced what Google used to guess.

The result records its `precision` and `method`, so readers can treat a block or street-only point as approximate. A location that can't be mapped at all (`Restricted Address`) is marked `unmappable`, and one that no method placed is `not_found`.

Map data: Orange County GIS address points and street segments (the most precise inside the county), OpenStreetMap addresses and streets, and Census TIGER street ranges (which also cover the neighbouring counties). It's all downloaded, so geocoding needs no online service and has no rate limits.

## Names and corrections: `places`

`places` is the one place to fix or name a location. Each row has a pattern, a match rule (`exact`, `contains`, or `fuzzy`, which allows one typo per word and requires the house number to match), and a name, coordinates or both.

- **Rename:** `UPDATE places SET name = '…'`. It shows at once, because the views look names up when read.
- **Fix one wrong location:** add an `exact` row with its coordinates. The trigger on `places` makes the geocoder redo the affected locations within seconds.
- **Name a campus building:** add a `fuzzy` row with its address and name.
- **A street name no map has** (UCF PD's `RESEARCH PARK` for Research Pkwy): add a row to `street_aliases`. The geocoder redoes the locations that use it.

Every coordinate comes from the geocoder. A UCF case it can't place (about 20 of 2,877: off-campus addresses outside the map data, a few lots OpenStreetMap doesn't have) has no coordinates and shows its address. A `places` row fixes one.
