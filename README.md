# OpenCatWatch

**[View the live dashboard](https://smkwray.github.io/catwatch/)**

OpenCatWatch (`catwatch`) is a public registry of catastrophe bonds and other publicly listed insurance-linked securities (ILS), with a rule-based watchlist of natural-hazard events that may overlap a bond's covered peril, region and risk period. Tranche records come from Bermuda Stock Exchange (BSX) listings, with issuers and sponsors matched through the Bermuda Monetary Authority (BMA) register and SEC filings. Each record links to the sources behind it. The dashboard warns when the snapshot is over 14 days old.

The repository holds the code, a committed snapshot of the static dashboard (`apps/site/`, data as of 2026-03-28) and a data-quality audit (`reports/data_audit.md`). It is a work in progress and covers only what public listings show. It is not a pricing tool, a loss-trigger monitor or a complete ILS database, and a watchlist match means a possible overlap, not a triggered bond.

## How the data are built

- Tranche rows carry listing and sponsor source URLs where available.
- Manual sponsor aliases and tranche overrides in `data/manual/` must include a `source_url` and `notes`.
- A tranche enters the public watchlist only when its risk window is active or plausibly active, the event peril matches its peril, the event geography overlaps its coverage region, and its source evidence is strong enough. Matches with broad peril labels or weak region evidence are kept as review candidates and shown separately.
- Families with unresolved sponsor, region or maturity evidence are listed in the audit.

[`docs/METHODS.md`](docs/METHODS.md) describes the matching and linkage rules.

## Data sources

| Source | Used for |
|---|---|
| BSX listing and company pages | Tranche discovery: series, status, listing date, currency, sponsor where shown |
| BMA regulated-entities directory (authorized local HTML) | Issuer and special-purpose insurer names |
| [Artemis Deal Directory](https://www.artemis.bm/deal-directory/) | Manually verified series and class trigger terms |
| SEC EDGAR filings | Sponsor evidence for public sponsors |
| National Weather Service alerts, NOAA Storm Events, IBTrACS tropical cyclone tracks, USGS earthquakes, OpenFEMA disaster declarations | Hazard events for the watchlist |
| `data/manual/` | Sourced aliases and overrides |

NOAA is the National Oceanic and Atmospheric Administration, IBTrACS the International Best Track Archive for Climate Stewardship, USGS the U.S. Geological Survey and FEMA the Federal Emergency Management Agency. Raw downloads (`data/raw/`) and rebuild artifacts (`data/processed/`) are not committed.

## Setup

Requires Python 3.11 or later.

```bash
python3 -m venv .venv
source .venv/bin/activate
make install
cp .env.example .env
```

Before any live fetch, set `OPENCATWATCH_USER_AGENT` in `.env` or your shell to a string with your real contact URL or email. The fetchers reject the default and sample contacts. Follow each provider’s access terms, including the [SEC fair access guidelines](https://www.sec.gov/search-filings/edgar-search-assistance/accessing-edgar-data). Data go to `data/` unless `OPENCATWATCH_DATA_DIR` names another directory. `OPENCATWATCH_AS_OF_DATE=YYYY-MM-DD` pins the registry, dashboard and audit to one date and is required for `make release-check`.

## Usage

Check the committed snapshot without fetching anything:

```bash
make lint
make test
make snapshot-check
```

`make snapshot-check` checks that the committed dashboard and audit agree. `make snapshot-freshness` runs the same checks and also fails when the dashboard is more than 14 days old.

For a registry-only refresh, start with a new data directory so earlier filings and alerts cannot be mixed into the run. With the environment above active, run

```bash
export OPENCATWATCH_AS_OF_DATE=$(date +%F)
export OPENCATWATCH_DATA_DIR=$(mktemp -d "$PWD/data/processed/run-XXXXXXXX")
python -m opencatwatch fetch-bsx
make registry
```

The [BSX directory](https://www.bsx.com/listed-securities?CoListingType=4&CoStatus=1) is filtered to listed ILS. The fetcher checks the unique company count against the directory total and stores normalized facts and source URLs. A failed or page-limited crawl cannot qualify as a complete refresh. Inspect `processed/bsx/manifest.json` and `processed/registry/tranches.jsonl` under the selected directory. Keep these inputs and the code revision to repeat the build offline.

For a full refresh, supply an authorized local copy of the BMA directory at `raw/bma/regulated-entities.html` under the selected directory. BMA [disallows general crawlers](https://www.bma.bm/robots.txt). Run `make refresh` (or `make fetch`) to collect the other sources and build a candidate. Run `make release-check` to rebuild from saved inputs, run lint and tests, and check the candidate against the release thresholds. Both commands write candidate dashboard data, audit reports and a review queue under `processed/snapshot/`, leaving the committed snapshot intact.

Review source dates, unmatched evidence and coverage before replacing a snapshot. File presence alone cannot establish freshness. Direct `make site` and `make audit` commands write to the public paths. The dashboard’s `apps/site/data/audit.json` must match `reports/data_audit.json`.

To preview the dashboard, run `python3 -m http.server -d apps/site 8000` and open `http://localhost:8000`. It is plain HTML, CSS and JavaScript with no build step; charts load Apache ECharts from a CDN.

## Repository map

```
src/opencatwatch/   Fetchers, pipelines and the opencatwatch command
apps/site/          Static dashboard and its committed data
reports/            Committed audit outputs
data/manual/        Manual evidence tables
catalog/sources.yml Source catalog
docs/               Matching and linkage methods
tests/              Parser, pipeline and quality tests
```

## Limitations

- Coverage is limited to tranches visible in public listings; private placements and unlisted deals are missing.
- Sponsor, region, amount, trigger and maturity evidence is incomplete. Totals include only disclosed amounts. The March snapshot has trigger types for 50 of 640 material tranches. Two Radnor Re titles give maturity dates before listing. The chart omits those dates and the table flags them.
- Watchlist matching uses coarse peril, date and geography rules, so it cannot confirm a trigger, a loss or a payout.
- Programme shells without a maturity date are excluded from watchlist matching and maturity counts.
- The sponsor-peril matrix counts only identified sponsors.

## License

MIT. See [`LICENSE`](LICENSE).
