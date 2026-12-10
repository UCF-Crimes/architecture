# UCF Crimes architecture

How the UCF Crimes projects fit together, and where they're heading.

UCF Crimes republishes the [UCF Police Department Daily Crime Log](https://police.ucf.edu/clery-act/daily-crime-log/) to Discord, Instagram, Facebook, Telegram and X, and adds Orlando PD and Orange County Sheriff's Office (OCSO) active calls to the Discord server.

**Today everything runs from one repository, [UCF-Crimes](https://github.com/UCF-Crimes/UCF-Crimes) (the monolith).** Its parts are being split into separate repositories that each do one job and share a single PostgreSQL database. A website is coming next and will read from the same database.

## Target architecture

```mermaid
flowchart LR
    subgraph sources[Public sources]
        pdf[UCF PD<br>Daily Crime Log PDF]
        opd[Orlando PD<br>active calls XML]
        ocso[OCSO<br>active calls]
    end

    subgraph jobs[Import jobs]
        db[ucfcrimes_db<br>download + parse + geocode]
        regional[regional-importer<br>fetch + parse]
    end

    pg[(PostgreSQL)]

    subgraph out[Readers]
        social[ucfcrimes_social<br>daily posts]
        discord[Discord bot<br>commands, daily post,<br>hourly heatmaps]
        web[Website<br>coming soon]
    end

    pdf --> db --> pg
    opd --> regional
    ocso --> regional
    regional --> pg
    pg --> social
    pg --> discord
    pg --> web
    social --> platforms[Instagram · Facebook<br>Telegram · X]
    discord --> server[Discord server]
```

The database is the only thing the parts share. Importers write to it; everything else reads from it. A reader never talks to an importer directly, so each one can be deployed, restarted or replaced on its own.

## Repositories

| Repository | Job | Status |
|---|---|---|
| [UCF-Crimes](https://github.com/UCF-Crimes/UCF-Crimes) | The monolith: crime log loader, social posting, Orlando/OCSO importer and the Discord bot, all in one. | **In production.** Being split up. |
| [ucfcrimes_db](https://github.com/UCF-Crimes/ucfcrimes_db) | Downloads the daily crime log PDF, parses it, geocodes new cases and upserts them into `crimes`. | Split out; not in production yet. |
| [ucfcrimes_social](https://github.com/UCF-Crimes/ucfcrimes_social) | Reads the previous day's cases from `crimes`, renders a map image and posts to Instagram, Facebook, Telegram and X. | Split out; not in production yet. |
| [regional-importer](https://github.com/UCF-Crimes/regional-importer) | Fetches Orlando PD and OCSO active calls and upserts them into `orlando_crimes` and `orange_crimes`. | Split out; not in production yet. |
| Discord bot | Slash commands, the daily UCF post and the hourly Orlando/OCSO heatmaps. | Still inside the monolith. The hardest part to split; see [docs/migration.md](docs/migration.md). |
| Website | Public site over the same data. | Coming soon. |
| [UCF-Crimes-Discord](https://github.com/UCF-Crimes/UCF-Crimes-Discord) | The original 2023 Discord bot. | Superseded by the monolith. |

## How a crime report flows

1. **Overnight**, the loader downloads the daily crime log PDF. UCF PD publishes a rolling window of roughly the last 60 days, so every case is re-read on each run until it ages out.
2. It parses the PDF table by column position ([docs/parser.md](docs/parser.md)) into one row per case: case number, incident type, campus, disposition, reported time, occurred-between times, and location.
3. New cases are geocoded and given a readable place name (`near …`, or a known campus location). Existing cases have their fields refreshed, since the disposition changes as a case progresses.
4. Shortly after, the publisher reads the cases **reported the previous day**, draws a map image for each, and posts it with a caption to every enabled platform.
5. The Discord bot posts the same day's cases to its channel and answers lookups (`/crimes`, `/locations`, `/heatmap`) from the database at any time.

Orlando PD and OCSO calls follow a separate, faster path: the importer refreshes them every few minutes, and the Discord bot posts an hourly heatmap and list of the previous hour's calls.

## More

- [docs/database.md](docs/database.md): the shared tables and who reads and writes each one
- [docs/parser.md](docs/parser.md): how the crime log PDF is parsed, and why it's done by column position
- [docs/migration.md](docs/migration.md): moving from the monolith to separate services, and why Discord is the hard part
- [docs/shared-code.md](docs/shared-code.md): files copied between repositories that must be kept identical
