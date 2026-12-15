# Sweepy developer reference

> Map every Sweepy pipeline stage to the module that runs it, then review the module list, dependencies, and supported Python versions.

Sweepy runs as a small Python project with a flat engine. This page maps each pipeline stage to the module that runs it, so you know where to make a change.

## Audience

Read this page if you plan to change Sweepy's code or add a job source. Reviewers can use it to orient a pull request. It covers internals only: modules, dependencies, and Python versions.

:::tip
Skip this page if you want to run sweeps. Start with [Installation](https://pvega62.github.io/software/docs/sweepy/installation.md).
:::

## Pipeline stages and modules

`swee.py` runs five stages in order. The terminal prints each stage as `[1/5]` through `[5/5]`.

| Stage | Module | What it does |
|:------|:-------|:-------------|
| 1. Loading profile | `engine/config.py` | Loads and validates your YAML profile. The wizard in the same module writes one. |
| 1. Resolving the place | `engine/countries.py`, `engine/locations.py` | Reads the country from `search.country` or the place name, then builds the area filter from the places you set, the radius, and the gazetteer. |
| 1. Planning titles | `engine/sectors.py`, `engine/locales.py` | Turns `search.sectors` into queries and recognition titles, then adds the local titles for the profile country. |
| 2. Discovering roles | `engine/discovery.py` | Runs the enabled engines and classifies each platform. |
| 2. Reading employer boards | `engine/sources/` | Fetches named employer boards, or optional seed-list boards when `sources.seed_lists.enabled` is true. |
| 2. Reading national boards | `engine/sources/locale_boards.py` | Reads the national boards that serve the selected country when the profile enables them. |
| 2. Searching board hosts | `engine/site_search.py` | Turns the profile titles into `site:` queries for Brave, Tavily, or your own SearXNG, paced by the cadence you chose and cached for a day. It reads its credential through `engine/secrets.py`. |
| 2. Reading keyed services | `engine/adapters/keyed_api_adapter.py` | Queries Adzuna, Jooble, USAJobs, and Findwork from their environment-variable keys. |
| 2. Deduplicating | `swee.py` | Merges results into one card per job link. |
| 2. Filtering by place | `engine/locations.py` | Applies the country gate and the area filter. `unknown_location` decides the unreadable rows. |
| 2. Fetching missing bodies | `engine/backfill.py` | Reads posting text for the top roles that arrived without one, bounded by `backfill_limit`. It also collects the employer ATS links each page points at, for the tenant harvest. |
| 2. Announcing a dead board | `engine/board_health.py` | Records a board that answered 404 or 410 for seven days, and stores per-board routing yields (`routing_yields.json`). A 403, a 429, or a timeout never retires a board. |
| 2. Routing shared boards | `engine/routing.py` | Assigns each shared board one owner from learned yields and plans bounded top-ups when an owner returns nothing or hits 429. |
| 2. Growing the board lists | `engine/board_discovery.py` | Probes candidate tenants from the Wayback CDX index, urlscan.io, the Ashby customers page, and the employer names on disk. `swee.py --discover-boards` runs it. |
| 2. Filtering by shift and credential | `engine/filters.py` | Drops a posting only when the profile sets the terms, and backs out when the filter would empty the sweep. |
| 3. Validating URLs | `engine/validator.py` | Checks every link with an HTTP `HEAD` request and a `GET` fallback. It prunes dead postings. |
| 4. Scoring against resume | `engine/scorer.py` | Extracts posting and resume terms, then scores `0.6 * job_cover + 0.4 * resume_cover`. It tags postings that demand written answers. |
| 5. Routing resume tracks | `engine/enrich.py` | Picks the track with the highest term overlap and assigns the matching badge color. |
| 5. Enriching cards | `engine/enrich.py` | Builds card summaries, compensation lines, and tailored tip text. It also converts a foreign price into the profile's currency through `engine/currency.py`. |
| 5. Default card PDF | `engine/report.py` | Renders the card layout, six cards per page by default, and returns the page count. |
| 5. Legacy table PDF | `engine/pdf_builder.py` | Renders the table layout when your profile sets `report.style: legacy`. |
| 5. Data exports | `engine/exporter.py` | Writes the 48 CSV columns and the JSON file from the same ranked card list, in the same order. It rasterizes PNG page images on request. |
| 5. Job tracking | `engine/tracking.py` | Adds the eight tracking columns and reads earlier exports so the values you enter come back. |
| 5. Handoff links | `engine/handoff.py` | Builds one pre-filled search link per blocked channel. |
| 5. Report clock | `engine/timefmt.py` | Applies `export.timezone` to the report filename stamp. |

`engine/session.py` holds the card store for the stateful Model Context Protocol (MCP) flow. It keeps cards in a thread-safe map indexed by a stable hash of each job link.

### Where to make a change

| You want to change | Start in |
|:-------------------|:---------|
| A job source or its endpoint | `engine/sources/`; seed lists in `data/sources/` are optional supplements |
| A new national board | `engine/sources/locale_boards.py` and `LOCALE_SITES` |
| Country routing or a place name | `engine/countries.py` and `engine/locations.py` |
| A sector, alias, or exclusion | `data/sectors/` and `engine/sectors.py` |
| Local job titles | `data/sectors/*.yaml`, then `engine/locales.py` |
| A shift or credential term | `engine/filters.py` |
| How matches score | `engine/scorer.py` |
| What a card shows | `engine/enrich.py`, then `engine/report.py` |
| How links get checked | `engine/validator.py` |
| How a search credential is stored | `engine/secrets.py` (the store) and `engine/site_search.py` (the provider call) |
| The `site:` query text or the board hosts | `engine/site_search.py`, then `engine/config.py` for the wizard |
| What a foreign price converts to | `engine/currency.py`; the snapshot is `data/fx/rates.json` |
| Which boards are considered live | `engine/board_health.py`, `data/sources/<platform>_dead.txt`, and `data/sources/routing_yields.json` |
| A command-line flag | `swee.py` |
| An MCP tool | `server.py` |

:::tip
`server.py` imports the same engine modules as the command-line tool. Test the MCP path after any engine change, because one fix affects both entry points.
:::

## Module reference

### Entry points

| Module | Purpose |
|:-------|:--------|
| `swee.py` | Primary orchestrator and `argparse` command-line entry point for the five-stage pipeline. |
| `server.py` | Model Context Protocol (`stdio`) server that exposes engine tools to AI assistants. `get_jobs` returns the parsed resume text so an assistant judges the document, not the profile keyword list. |

### Engine modules

| Module | Purpose |
|:-------|:--------|
| `engine/config.py` | Interactive wizard plus YAML loading and validation. |
| `engine/discovery.py` | Scraper orchestration for every engine, Applicant Tracking System (ATS) detection, and deduplication. |
| `engine/validator.py` | Link uptime checks with soft-404 detection. Unverifiable links stay in the run. |
| `engine/scorer.py` | Resume term extraction, percentage matching (`0.6 * job_cover + 0.4 * resume_cover`), tagging, and per-track scoring. |
| `engine/enrich.py` | Card enrichment for summaries, compensation, track routing, and tailored tips. |
| `engine/session.py` | Thread-safe card store with stable IDs for the stateful MCP flow. |
| `engine/report.py` | Default card-layout PDF, bounded by `report_limit`, the smaller of `max_postings` and `max_cards`. The sweep's log line and the MCP assessment gate both call `report_limit`. |
| `engine/pdf_builder.py` | Legacy table-layout PDF for `report.style: legacy`. |
| `engine/exporter.py` | CSV and JSON exports, plus PNG rasterization of report PDFs. The sweep ranks roles once and passes that list to each exporter, and an empty sweep still writes each requested file. |
| `engine/tracking.py` | Tracking columns and the carry-over read of earlier exports. |
| `engine/docx.py` | DOCX to PDF conversion with `python-docx` and `reportlab`, plus a Microsoft Word fallback. |
| `engine/documents.py` | Document dispatch for `--convert` and the MCP converter, covering DOCX, DOC, text, Markdown, and PDF. |
| `engine/logging.py` | Opt-in debug logs under `logs/`. |
| `engine/cache.py` | SQLite scrape cache keyed by query and engine set, with a one-hour time to live. |
| `engine/circuit_breaker.py` | Counts consecutive source errors and pauses calls during a cooldown. |
| `engine/engine_defaults.py` | Shared default site lists and engine settings, kept import-free to avoid cycles. |
| `engine/engines.py` | Adapter registry and installer for the three optional engines. |
| `engine/history.py` | Persistent record of postings already reported. A daily sweep reports only new roles. |
| `engine/normalize.py` | Normalizes raw engine rows into the shared posting columns. |
| `engine/salary.py` | Pay extraction from posting text when a board omits structured pay. |
| `engine/sweep_config.py` | Applies the shared engine defaults to profile settings. |
| `engine/updater.py` | Git-based update check and dependency reinstall for the checkout. |
| `engine/countries.py` | Country registry and the Indeed, Adzuna, and locale routes keyed by ISO code. |
| `engine/locations.py` | Place parsing, the gazetteer, the radius expansion, and the location filter. |
| `engine/locales.py` | The 42-country locale map and the local title labels. |
| `engine/sectors.py` | Sector catalogue, alias expansion, exclude pruning, and the query planner. |
| `engine/filters.py` | Shift, schedule, and credential filters, with the guard that backs out an empty result. |
| `engine/backfill.py` | Posting-text fetch for the top roles that arrived without a body. |
| `engine/harvest.py` | Harvested board pools and their country tags. |
| `engine/handoff.py` | Pre-filled search links for the channels Sweepy can't read. |
| `engine/fonts.py` | Font resolution for the PDF, including symbols outside Latin-1. |
| `engine/timefmt.py` | Timezone resolution for report filenames. |
| `engine/portfolio.py` | Portfolio sources, piece extraction, and the per-track lookup. |
| `engine/resolve.py` | Title and company matching helpers shared by the reader adapters. |
| `engine/routing.py` | Board ownership, learned yield overrides, and bounded top-up planning across `jobspy` and `jobdrop`. |

### Deterministic sources

| Module | Purpose |
|:-------|:--------|
| `engine/sources/__init__.py` | Fetcher exports and seed-list loading from `data/sources/`. |
| `engine/sources/_common.py` | Shared helpers for HTTP headers, title pre-filtering, and HTML-to-text conversion. |
| `engine/sources/greenhouse.py` | Greenhouse job board fetcher. |
| `engine/sources/ashby.py` | Ashby job board fetcher. |
| `engine/sources/lever.py` | Lever postings fetcher. |
| `engine/sources/workable.py` | Workable widget API fetcher. |
| `engine/sources/smartrecruiters.py` | SmartRecruiters postings fetcher. |
| `engine/sources/workday.py` | Workday CXS fetcher, with paging, title search, and the seed loader. |
| `engine/sources/personio.py` | Personio XML feed fetcher. |
| `engine/sources/recruitee.py` | Recruitee offers API fetcher. |
| `engine/sources/rippling.py` | Rippling board API fetcher. |
| `engine/sources/builtinnyc.py` | Built In NYC category scraper. |
| `engine/sources/computrabajo.py` | Computrabajo fetcher for 18 Latin American sites. |
| `engine/sources/locale_boards.py` | The national board registry: the country rules, the region gate, the per-board parsers, and the one `LOCALE_SITES` table every reader registers in. |
| `engine/sources/world_boards.py` | Extra national and state boards, each with its own page structure. Seventeen in all, including Eluta, Alberta, and Bandana. |
| `engine/sources/africa_boards.py` | MyJobMag on three hosts, CareerJunction, and Tanitjobs. |

### Engine adapters

| Module | Purpose |
|:-------|:--------|
| `engine/adapters/__init__.py` | Registry that maps each engine name to its adapter. |
| `engine/adapters/base.py` | `ScraperAdapter` base class, shared `User-Agent` header, and result-shape helpers. |
| `engine/adapters/jobspy_adapter.py` | `python-jobspy` aggregator adapter for four boards, including LinkedIn, Indeed, Glassdoor, and ZipRecruiter. |
| `engine/adapters/ats_adapter.py` | Adapter over the ten employer readers in `engine/sources/`. |
| `engine/adapters/free_api_adapter.py` | Adapter for the six keyless feeds. |
| `engine/adapters/keyed_api_adapter.py` | Adapter for Adzuna, Jooble, USAJobs, and Findwork, with the environment-variable preflight. |
| `engine/adapters/hirehunt_adapter.py` | Optional hirehunt engine adapter. |
| `engine/adapters/openroles_adapter.py` | Optional openroles engine adapter. |
| `engine/adapters/jobdrop_adapter.py` | Optional jobdrop engine adapter. |

### Data, scripts, and tests

| Path | Purpose |
|:-----|:--------|
| `data/sources/*.txt` | Seed lists for boards, companies, organizations, and categories. Each line may end with a posting count and a country tag. |
| `data/geo/` | `cities.csv` (34,255 cities in 244 countries), `countries.json` (252 countries, 5,429 subdivisions), `us_zips.csv`, and `us_cities.csv`. The checkout includes all four files. `tools/fetch_geo_data.py` refreshes them. `--postal <CC>` writes one country postal table to `data/geo/postal/<CC>.csv`, outside git. |
| `data/sectors/*.yaml` | 23 sector files: titles, aliases, exclusions, local titles, credentials, and shifts. |
| `tools/make_sector_profile.py` | Builds a profile from a sector and verifies the employer boards you name. |
| `tools/probe_workday_seeds.py` | Probes `workday_candidates.txt` and writes the boards that answered. |
| `tools/probe_openroles_seeds.py` | Verifies the OpenRoles company list. |
| `tools/resolve_boards.py` | Resolves a company name to its ATS board. |
| `tools/prune_ats_boards.py` | Drops seed lines that no longer answer. |
| `tools/fetch_geo_data.py` | Downloads and rebuilds the four files in `data/geo/`, and builds one country postal table at a time with `--postal <CC>`. |
| `scripts/make_sample.py` | Builder for the sample report stored in `docs/`. |
| `tests/` | 56 pytest files, one per area. They cover the adapters, config, countries, documents, docx, engines, enrich, filters, history, locales, and locale boards. Further files cover logging, report, salary, scorer, sectors, server, session, sources, swee, tracking, updater, and validator. |

:::note
Add a dedicated test file when you change `discovery.py`, `exporter.py`, or `pdf_builder.py`. Put the file in `tests/`.
:::

## Dependencies

Runtime packages come from `requirements.txt`. Versions below match that file.

| Package | Version | What it does for Sweepy |
|:--------|:--------|:------------------------|
| `reportlab` | 5.0.1 | Builds the styled PDF report with clickable links. |
| `pymupdf` | 1.28.2 | Extracts text from resume PDFs and rasterizes PNG exports. |
| `python-docx` | 1.2.0 | Reads `.docx` resumes and rebuilds DOCX text as a PDF without Word. |
| `requests` | 2.32.5 | Reaches the ATS endpoints and checks each job link for a live response. |
| `beautifulsoup4` | 4.15.0 | Parses HTML from the Greenhouse, Lever, Workable, and Built In NYC sources. |
| `pyyaml` | 6.0.3 | Reads and writes YAML profiles. |
| `questionary` | 2.1.1 | Drives the interactive wizard questions. |
| `prompt-toolkit` | 3.0.53 | Drives the wizard's interactive text input. |
| `python-jobspy` | 1.2.0 | Scrapes LinkedIn, Indeed, Glassdoor, and ZipRecruiter with no API credentials. |
| `pandas` | 2.2.3 | Structures postings and builds the CSV and JSON exports. |
| `mcp` | 1.30.0 | Runs the Model Context Protocol server. |
| `anyio` | 4.12.1 | Runs the asynchronous MCP transport. |
| `tzdata` | 2026.5 | Supplies the IANA zone database on Windows, so `export.timezone` accepts a name such as `America/New_York`. |

`requirements.txt` lists one optional package too. Uncomment `docx2pdf` when Word should build the PDF.

- `docx2pdf` (0.5.2, optional) renders DOCX to PDF through Microsoft Word on Windows. Sweepy calls it whenever Microsoft Word exists on the machine.

:::note
`mcp` stays on 1.x on purpose. The 2.x SDK serves only the 2026-07-28 protocol era. A client that probes `server/discover` and then falls back to the `initialize` handshake gets a `-32022` error. VS Code Copilot follows that fallback.
:::

:::tip
`pandas` stays on 2.x on purpose. Pandas 3.x requires Python 3.11 or newer, and the CI matrix still tests Python 3.10.
:::

### Development packages (`requirements-dev.txt`)

| Package | Version | What it does |
|:--------|:--------|:-------------|
| `pytest` | 9.1.1 | Runs the test suite in `tests/`. |
| `pytest-cov` | 7.1.0 | Reports coverage for `swee.py`, `server.py`, and `engine/scorer.py`. |
| `ruff` | 0.17.0 | Lints the code and sorts imports. |
| `tomli` | 2.2.1 | Supplies `tomllib` for the Python 3.10 test runs. |

```bash title="Terminal"
pip install -r requirements.txt
pip install -r requirements-dev.txt
ruff check .
pytest -q
```

## Requirements and supported Python versions

| Item | Detail |
|:-----|:-------|
| Python floor | Sweepy requires Python 3.10 or newer and targets 3.10 syntax in every module. |
| Tested range | The CI workflow in `.github/workflows/ci.yml` runs Python 3.10, 3.11, and 3.12 on Ubuntu. |
| Lint target | `pyproject.toml` sets ruff `target-version = "py310"`. A newer-only construct fails the lint job. |
| Line length | Ruff enforces a 100-character line limit and ignores `E501`. |
| CI steps | The job installs both requirements files and runs `ruff check .` before `pytest`. |

:::note
`pyproject.toml` declares `requires-python = ">=3.10"`, so pip refuses an older interpreter at install time. The CI matrix and the ruff target define the tested range. Python 3.13 works in practice but stays outside that range.
:::

:::caution[Python 3.13]
The `pymupdf` package may compile from source when no pre-built wheel exists. Install the [Microsoft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) and select the **"Desktop development with C++"** workload before you install dependencies.
:::

## Repository layout

```text title="Repository layout"
swee.py              CLI entry point and sweep orchestrator
server.py            MCP server over stdio
engine/              Pipeline modules
engine/sources/      Employer, Computrabajo, national, and world board readers
engine/adapters/     Engine adapters
data/sources/        Seed lists for each reader
data/geo/            Gazetteer, country registry, and postal tables
data/geo/postal/     Per-country postal tables, built by --postal <CC>
data/sectors/        Sector files: titles, aliases, local titles, filters
tools/               Seed probes, geo refresh, and sector profile builder
profiles/            YAML search profiles
results/             Generated PDF, CSV, JSON, and PNG files
logs/                Opt-in debug logs
styles/              Vale style rules for the docs
tests/               pytest suite
```

When you change a tool signature in `server.py`, update the [MCP tool reference](https://pvega62.github.io/software/docs/sweepy/reference/mcp-tool-reference.md) in the same commit.
