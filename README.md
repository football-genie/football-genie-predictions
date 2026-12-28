# Football Genie Daily Top Picks

Every Daily Top Pick that [Football Genie](https://www.football-genie.com) published before kickoff, from 2026-07-08
on, with its result. Release v2026.12.28: 318 picks, kickoffs 2026-08-24 to 2026-12-27.

## What is in it

One row per pick: when it was published, the match, the market and selection, Football Genie's probability, the pick
type and rank, and the result. **No odds, stakes or third-party statistics** are included.

## Method

- Football Genie publishes its Daily Top Picks before kickoff. `published_utc` is the time the pick was first
  written, recorded by the publishing run; rows without a proven publish time before kickoff are left out.
  0 picks without a proven publish time are left out.
- A pick appears once its match has kicked off and it is settled: won, lost or void (stake returned).
- Each release is append-only: a pick, once released, stays in every later release. A result that changes after
  release is a correction and is listed in the changelog below.
- Every release is checked before it is published: unique ids, publish time before kickoff, no future results, no
  odds or stake columns, no fewer rows than the last release, the schema in `datapackage.json`, and the won / lost /
  void counts of the last 90 days (Budapest days, today included) equal those on the public
  accuracy page, once the picks left out above are added back.

## Files

- `data/top_picks.csv`: RFC 4180 CSV, UTF-8.
- `data/top_picks.jsonl`: the same rows as JSON lines.
- `datapackage.json`: Frictionless Data package with the schema and licence.
- `CITATION.cff`: citation metadata.

## Columns

| Column | Type | Description |
|---|---|---|
| `pick_id` | string | Stable id of the pick. |
| `published_utc` | datetime | When the pick was first published (UTC, ISO 8601), always before kickoff. |
| `kickoff_utc` | datetime | Scheduled kickoff (UTC, ISO 8601). |
| `league` | string | Competition name. |
| `home` | string | Home team. |
| `away` | string | Away team. |
| `market_category` | string | Market family, e.g. match result, goals, corners. |
| `pick` | string | The selection as published. |
| `genie_probability` | number | Football Genie's probability for the selection, 0-1. |
| `pick_type` | string | safe or value. |
| `rank` | integer | Rank within the day's picks (1 = top). |
| `result` | string | won, lost or void (stake returned). |

## How to cite

Football Genie (2026). *Football Genie Daily Top Picks* (version v2026.12.28) [Data set]. https://www.football-genie.com/data
DOI: https://doi.org/10.5281/zenodo.24946130

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may share and adapt the data for any purpose if you credit Football Genie and link
to https://www.football-genie.com/data.

## Changelog

- **v2026.12.28** (2026-12-28): 318 rows, 8 added, 0 corrections.
- **v2026.12.21** (2026-12-21): 310 rows, 21 added, 0 corrections.
- **v2026.12.14** (2026-12-14): 289 rows, 24 added, 0 corrections.
- **v2026.12.07** (2026-12-07): 265 rows, 265 added, 0 corrections.
