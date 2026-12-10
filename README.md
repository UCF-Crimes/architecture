# UCF Crimes architecture

How the UCF Crimes projects fit together.

UCF Crimes republishes the [UCF Police Department Daily Crime Log](https://police.ucf.edu/clery-act/daily-crime-log/) to Discord, Instagram, Facebook, Telegram and X, and adds Orlando PD and Orange County Sheriff's Office (OCSO) active calls to the Discord server.

Each part is its own repository doing one job, and they share a single PostgreSQL database. The original all-in-one repository, [UCF-Crimes](https://github.com/UCF-Crimes/UCF-Crimes) (the monolith), was retired in December 2026 and is kept for its history ([docs/migration.md](docs/migration.md)). A website is coming next and will read from the same database.

## Architecture

```mermaid
flowchart LR
    subgraph sources[Public sources]
        pdf[UCF PD<br>Daily Crime Log PDF]
        opd[Orlando PD<br>active calls]
        ocso[OCSO<br>active calls]
    end

    subgraph refdata[Map data, refreshed monthly]
        county[Orange County GIS<br>addresses + streets]
        osm[OpenStreetMap]
        tiger[US Census TIGER]
    end

    subgraph importers[Importers: store data as published]
        db[ucfcrimes_db<br>nightly]
        regional[regional-importer<br>every 10 min]
    end

    subgraph pg["One PostgreSQL database"]
        raw["Raw tables<br>crimes · orlando_crimes · orange_crimes"]
        loc["Location tables<br>*_locations · places · street_aliases"]
        lookups["Lookup tables, edited by hand<br>crime_emojis · title_words"]
        views[["Views<br>ucf_crimes_geo · orlando_calls_geo · orange_calls_geo"]]
    end

    geocoder[central-florida-geocoder<br>always on]

    subgraph readers[Readers]
        social[ucfcrimes_social<br>nightly posts]
        discord[ucfcrimes_discord<br>commands, daily post,<br>hourly heatmaps]
        web[Website<br>coming soon]
    end

    pdf --> db --> raw
    opd --> regional
    ocso --> regional
    regional --> raw
    raw -- "trigger: NOTIFY geocode" --> geocoder
    county --> geocoder
    osm --> geocoder
    tiger --> geocoder
    geocoder --> loc
    raw --> views
    loc --> views
    views --> social
    views --> discord
    views --> web
    lookups --> social
    lookups --> discord
    social --> platforms[Instagram · Facebook<br>Telegram · X]
    discord --> server[Discord server]
```

**One database is the only thing the parts share.** The boxes inside it are groups of tables in the same PostgreSQL database, not separate databases. No part calls another directly, so each can be deployed, restarted or replaced on its own:
- **Importers** write the raw tables, exactly as each source publishes. They do no geocoding.
- **Triggers** on the raw tables notify the geocoder whenever rows arrive or a location changes. It places new locations within seconds.
- **Readers** use the views. The views join each record to its coordinates and the text to show for its location, so readers never decide which name to show.
- **Readers also use two lookup tables** for emojis and title casing.

## Repositories

| Repository | Job | Runs |
|---|---|---|
| [ucfcrimes_db](https://github.com/UCF-Crimes/ucfcrimes_db) | Downloads the daily crime log PDF, parses it by column position and upserts `crimes`. Owns the `crime_emojis` and `title_words` lookup tables. | Nightly, 00:05 |
| [regional-importer](https://github.com/UCF-Crimes/regional-importer) | Fetches Orlando PD and OCSO active calls and upserts `orlando_crimes` and `orange_crimes`. Daily CSV backup. | Every 10 minutes |
| [central-florida-geocoder](https://github.com/UCF-Crimes/central-florida-geocoder) | Turns every published location into coordinates from downloaded map data (no online geocoding service). Owns the location tables, `places`, `street_aliases` and the views. | Always on, woken by triggers; map data refreshed monthly |
| [ucfcrimes_social](https://github.com/UCF-Crimes/ucfcrimes_social) | Posts the previous day's UCF cases, with a map image, to Instagram, Facebook, Telegram and X. | Nightly, 00:10 |
| [ucfcrimes_discord](https://github.com/UCF-Crimes/ucfcrimes_discord) | The Discord bot: slash commands, the daily UCF post and hourly Orlando PD / OCSO lists with heatmaps. | Always on |
| Website | Public site over the same data. | Coming soon |
| [UCF-Crimes](https://github.com/UCF-Crimes/UCF-Crimes) | The monolith, which did all of the above until December 2026. | Archived |
| [UCF-Crimes-Discord](https://github.com/UCF-Crimes/UCF-Crimes-Discord) | The original 2023 Discord bot. | Archived |

## How a UCF report flows

1. **00:05:** ucfcrimes_db downloads the crime log PDF. UCF PD publishes a rolling window of roughly the last 60 days, so every case is re-read on each run until it ages out.
2. **Parsing:** it reads the PDF table by column position ([docs/parser.md](docs/parser.md)) into one row per case. New cases are inserted and existing ones refreshed, since the disposition changes as a case progresses.
3. **Geocoding:** the insert or update fires a trigger. Within seconds the geocoder places any new address and links it to a campus place name if one matches ([docs/geocoding.md](docs/geocoding.md)).
4. **00:10:** ucfcrimes_social reads the cases **reported the previous day** from `ucf_crimes_geo`, draws a map image for each, and posts it with a caption. The caption's title gets its emojis from `emojis_for(title)`.
5. **00:15:** the Discord bot posts the same day's cases. It also answers `/crimes`, `/locations` and `/heatmap` from the database at any time.

## How Orlando PD and OCSO calls flow

1. **Every 10 minutes**, regional-importer saves each agency's active calls as published.
2. **The trigger** wakes the geocoder, which places any location it hasn't seen before. Most calls repeat known locations, so this is usually a handful.
3. **At :15 past each hour**, the Discord bot reads the previous hour's calls from `orlando_calls_geo` and `orange_calls_geo` and posts a list and a heatmap for each agency.

## More

- [docs/database.md](docs/database.md): every table and view, who writes and reads each one, and the access each part needs
- [docs/geocoding.md](docs/geocoding.md): how locations are placed and named, and how to correct them
- [docs/parser.md](docs/parser.md): how the crime log PDF is parsed, and why it's done by column position
- [docs/migration.md](docs/migration.md): how the monolith was split, and what's left to clean up
- [docs/shared-code.md](docs/shared-code.md): files copied between repositories, and conventions every repository follows
