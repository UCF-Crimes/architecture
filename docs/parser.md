# Parsing the daily crime log

UCF PD publishes the daily crime log as a PDF table:

| Case # | Incident Type | Campus | Disposition | Reported Date & Time | Occurred Between Dates & Times | Location |
|---|---|---|---|---|---|---|

Long values wrap onto extra lines inside their own column, and a row can continue onto the next page.

## How it's parsed now

`crime_log.py` (in `ucfcrimes_db`) uses pypdf's layout mode, which keeps every value at its column's horizontal position:

1. On each page, find the header line and record where each column starts. Positions shift by a character or two between pages, so they're read per page.
2. A line whose first value sits in the Case # column and looks like a case number starts a new row.
3. Every other line continues the row above it, including the last row of the previous page. Each value is added to the column it sits under.
4. Dates are read with strict patterns. A row with unreadable dates or no location is logged and skipped; the rest of the page still loads.
5. A page without the column header is an error, so a format change fails loudly instead of loading garbage.

It has no keyword lists. Any campus, disposition or incident text is taken exactly as printed.

## Why not the old way

From 2023 until December 2026, the parser flattened each page into one stream of words, then guessed where the title, campus and disposition ended using short keyword lists (campuses starting `MAIN`, `UCF` or `ROSEN`; disposition words; a list of words that could appear in a title). Every new campus, disposition or unusual title broke it, silently:

| What went wrong | Example |
|---|---|
| A regex that inserts spaces before keywords turned `INACTIVE` into `IN ACTIVE` (from August 2024). | campus `MAIN CAMPUS IN`, disposition `ACTIVE` |
| Campuses not on the list were merged into the title. | `CRIMINAL MISCHIEFCOLLEGE OF MEDICINE`, campus `UNSPECIFIED CAMPUS` |
| `(NOT UCF …)` in a title was taken for the campus. | title `SEXUAL BATTERY (NOT AT`, campus `UCF REFERRED TO …) MAIN CAMPUS` |
| `ARREST` or `REPORT` in a title was taken for the disposition. | disposition `ARREST MAIN CAMPUS ARREST - ADULT` |
| CSA numbers past two digits weren't recognized as case numbers. | `2026-CSA220` glued onto the previous case's address |
| Rows that didn't fit were dropped without a trace. | later status changes never stored |

About 300 stored rows were affected; they were repaired in December 2026.

**Lesson:** the log's layout and vocabulary change without notice. Parse by structure, take values as printed, and log every row that can't be read.

The parser lives in [ucfcrimes_db](https://github.com/UCF-Crimes/ucfcrimes_db) (`src/crime_log.py`). The old keyword parser survives only in the archived monolith, as `loadcrimes_legacy.py`.
