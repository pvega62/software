# Profile configuration reference

> Look up every setting a Sweepy profile accepts, including search filters, resume tracks, job sources, report layout, and export formats.

This page lists every setting a Sweepy profile accepts. Keep it open while you edit your profile. For a guided walkthrough, see [Setting up Sweepy](https://pvega62.github.io/software/docs/sweepy/setup.md) instead.

## Where profiles live

Sweepy reads profiles from the `profiles/` folder inside your Sweepy directory. Each profile uses YAML, a plain-text format organized by indentation and colons. Open one in Notepad, VS Code, or any text editor you already have.

Start from `config.sample.yaml` or a preset such as `profiles/paralegal_nyc.yaml`. Copy a template, rename it, and edit the values:

```powershell title="Terminal"
copy config.sample.yaml profiles\my_search.yaml
notepad profiles\my_search.yaml
```

Then point a sweep at that file:

```powershell title="Terminal"
sweepy --profile profiles/my_search.yaml
```

:::note
A profile holds your entire configuration. Create one profile per city or role family. Sweepy keeps sweep state outside the profile, in the discovery cache, the history database, and the `logs/` and `results/` folders.
:::

:::caution
Indent with spaces, never with tabs. YAML rejects tabs, and one stray tab makes the whole profile unreadable.
:::

## Complete profile example

The example below shows Alex's complete profile. Lines that start with `#` act as comments, and Sweepy ignores them:

```yaml title="profiles/paralegal_nyc.yaml"
# ─────────────────────────────────────────────────
# Sweepy — Alex's Paralegal Profile (New York City)
# ─────────────────────────────────────────────────

# Your name. It appears in the PDF report header.
name: "Alex Rivera"

# Set true to write rotating debug logs under logs/.
debug: false

# ─── Job search ───────────────────────────────────
search:
  # Every title Sweepy searches at the same time.
  titles:
    - "Paralegal"
    - "Legal Assistant"
    - "Litigation Support Specialist"
    - "Legal Secretary"

  # Optional. A SOC sector adds its own titles and recognition list.
  # sectors: ["23"]

  # Your target market.
  location: "New York, NY"
  country: "US"             # optional, resolved from the place when omitted
  zip: "10029"              # postal code for the radius filter
  radius_miles: 20          # radius_km outside the United States
  # nationwide: false       # true ignores the location filter

  # true keeps remote roles only. false keeps remote, hybrid, and on-site roles.
  remote_only: false
  include_remote: true

  # false removes hybrid roles from every report.
  include_hybrid: true

  # Annual salary floor. Use 0 to skip salary filtering.
  min_salary: 65000

  # true reads pay from the posting text when a board omits structured pay.
  salary_from_description: true

  # Request budgets. Titles beyond the cap still recognize board postings.
  max_queries: 12
  max_query_pairs: 12

  # Optional filters. English terms only, and a filter that would empty the
  # sweep backs out and says so.
  # shifts: [first, second]
  # schedules: [full-time]
  # credentials_required: [paralegal certificate]
  # credentials_excluded: [JD]

  # Titles that look close and are a different job.
  # exclude_titles: ["attorney", "counsel"]

  # Unreadable locations: keep drops nothing, drop removes the posting.
  unknown_location: keep

  # Text backfill for the top roles that arrive without a body.
  backfill: true
  backfill_limit: 40

# ─── Resume ───────────────────────────────────────
resume:
  # Path to a PDF or DOCX resume. Forward slashes work on Windows.
  path: "Alex_Rivera_Resume.pdf"

  # Terms that carry the most weight when Sweepy scores a posting.
  must_have_skills:
    - "Westlaw"
    - "LexisNexis"
    - "e-discovery"
    - "Contract Review"
    - "Legal Research"

  # 1.0 is standard. Raise it to reward exact skill matches.
  keywords_weight: 1.5

  # Interchangeable terms. Sweepy matches every member of a group either way.
  synonyms:
    - ["e-discovery", "ediscovery", "electronic discovery"]
    - ["legal research", "case law research"]
    - ["docketing", "case calendaring"]
    - ["legal assistant", "legal secretary"]
    - ["contract review", "contract analysis", "agreement review"]

  # Optional: one resume per role family. Sweepy picks the best fit for each posting.
  tracks:
    - name: "Paralegal Resume"
      path: "C:/Users/Alex/Documents/Alex_Rivera_Paralegal.pdf"
      color: "#1D4ED8"
      route_keywords: ["paralegal", "litigation", "e-discovery"]
    - name: "Legal Assistant Resume"
      path: "C:/Users/Alex/Documents/Alex_Rivera_Legal_Assistant.pdf"
      color: "#7E22CE"
      route_keywords: ["legal assistant", "legal secretary", "scheduling"]

# ─── Platforms ────────────────────────────────────
# Legacy switches. Both `platforms.<reader>` and `sources.<reader>.enabled`
# must be true, so either one turns the reader off.
platforms:
  greenhouse: true
  ashby: true
  lever: true
  workable: true
  smartrecruiters: true
  workday: true
  personio: true
  recruitee: true
  rippling: true
  aggregators: false

  # Extra ATS domains. Sweepy labels matching postings with this name.
  custom:
    - name: "Dice"
      domain: "dice.com"
      enabled: true
    - name: "Breezy HR"
      domain: "breezy.hr"
      enabled: true

# ─── Sources ──────────────────────────────────────
sources:
  # Optional. Without this list, Sweepy enables JobSpy and supported national
  # boards for the profile country. Employer ATS readers need named boards or
  # the optional seed lists below.
  enabled: [jobspy, ats, keyed_api]
  seed_lists:
    enabled: false

  jobspy:
    linkedin: true
    indeed: true
    glassdoor: true
    zip_recruiter: true

  # Name employer boards directly. Empty lists stay empty unless seed_lists.enabled is true.
  ashby:
    orgs:
      - "crosby"
      - "normlaw"
      - "hargrove-firm"
      - "lawhive"
  workable:
    slugs:
      - "shegerianand-associates-1"
      - "harper-james"
      - "legalvision"
  builtinnyc:
    enabled: true
    categories:
      - "jobs/legal"
      - "jobs/legal/search/paralegal"

  # Keyed aggregators read their keys from the environment, never this file.
  keyed_api:
    enabled: true
    providers: [adzuna, usajobs]
    results_per_title: 25

# ─── Cache and history ────────────────────────────
cache:
  enabled: true
  ttl_seconds: 3600       # reuse discovery results for an hour

history:
  enabled: true
  retention_days: 4       # hide a reported posting for four days
  match: "url+role"       # "url" matches only an identical posting address
  path: null              # null uses ~/.sweepy/history.db

orchestrator:
  timeout_per_source_seconds: 180
  circuit_breaker:
    failure_threshold: 5
    cooldown_seconds: 30

# ─── Report layout ────────────────────────────────
report:
  style: "cards"          # "cards" (default) or "legacy"
  cards_per_page: 6       # cards on each PDF page
  max_cards: 24           # 0 or less shows every match; the smaller cap wins
  max_postings: 300       # ceiling on the scored list before the PDF cap
  destinations: []        # extra folders for a copy of the PDF
  assessment: "agent"     # "keyword" accepts reports without agent judgments
  handoff: true           # one search link per blocked channel
  currency_conversion:
    enabled: true         # show the pay in your currency beside the posting's
    target: ""            # blank follows the profile country; or "USD", "CAD"

# ─── Optional search API ──────────────────────────
site_search:
  enabled: true           # with no stored key the layer does nothing
  provider: "brave"       # "brave", "tavily", or "searxng"
  base_url: ""            # required only for searxng
  cadence: "weekly"       # "every_sweep", "weekly", or "custom"
  rotate_days: 7          # used only when cadence is "custom"
  queries_per_sweep: 0    # 0 means one full pass for the chosen cadence
  cache_hours: 24

# ─── Console output ───────────────────────────────
log:
  console: "grouped"      # "grouped", "verbose", or "quiet"

# ─── Exports ──────────────────────────────────────
export:
  format: "pdf,csv,json"  # add "png" for page images
  output_dir: "results"
  tracking: true          # job-tracking columns in the CSV
  description_chars: 1000 # posting excerpt length in the CSV and JSON
  timezone: "local"       # clock behind the report filename stamp
```

## Every setting

Sweepy falls back to the defaults below for any setting you leave out. A useful sweep needs a title source and a place: `search.titles` or `search.sectors`, plus `search.location`, `search.locations`, or `search.nationwide`. `resume.path` is optional when `must_have_skills` supplies the scoring terms.

| Section | Key | Required | Default | Description |
|:--------|:----|:--------:|:-------:|:------------|
| Top level | `name` | No | `"Job Seeker"` | Your name. Appears in the PDF report header. |
| Top level | `debug` | No | `false` | Set `true` to write rotating debug logs in `logs/`. |
| `search` | `titles` | Yes* | `[]` | Job titles you target. Sweepy searches every title at once. Needed unless `sectors` fills the list. |
| `search` | `sectors` | No | `[]` | Standard Occupational Classification (SOC) sector codes. See [Job sectors](https://pvega62.github.io/software/docs/sweepy/reference/sectors.md). |
| `search` | `sector` | No | `""` | Single-sector shorthand for `sectors`. |
| `search` | `title_aliases` | No | `{}` | A map from one title to the words that also match it. Aliases become queries too. |
| `search` | `exclude_titles` | No | `[]` | Titles that look close and are a different job. An exclusion applies only when no selected sector wants that title. |
| `search` | `location` | Yes* | `""` | Your market, written as `"City, State"` or `"City, Country"`. Needed unless `locations` or `nationwide` covers the search. |
| `search` | `locations` | No | `[]` | More than one place to keep. Overrides `location` for filtering. |
| `search` | `primary_location` | No | `""` | The one place the query engines search. Falls back to `location`, then the first entry in `locations`, then `zip`. |
| `search` | `country` | No | `""` | Two-letter code or country name. Sets the Indeed and Adzuna index, optional seed lines, the title language, and the country gate. |
| `search` | `zip` | No | `""` | Postal code for the radius filter. The checkout includes the United States table. Build another country with `python tools/fetch_geo_data.py --postal <CC>`. A code the table misses falls back to the city. |
| `search` | `radius_miles` | No | `0` | Radius in miles. `0` skips the expansion. |
| `search` | `radius_km` | No | `0` | Radius in kilometres. |
| `search` | `radius_unit` | No | country | `mi` or `km`. Overrides the unit implied by the key. |
| `search` | `nationwide` | No | no place | `true` ignores the location filter. Defaults to `true` only when the profile leaves the place empty. |
| `search` | `remote_only` | No | `false` | Set `true` to keep remote roles only. |
| `search` | `include_remote` | No | `true` | Set `false` to drop remote roles. |
| `search` | `include_hybrid` | No | `true` | Set `false` to drop hybrid roles. |
| `search` | `min_salary` | No | `0` | Annual salary floor, read in the currency of the profile country. `0` disables the filter. |
| `search` | `salary_from_description` | No | `true` | Read pay ranges from the posting text when a board doesn't publish structured pay. |
| `search` | `shifts` | No | `[]` | Keep these shifts. English terms such as `first`, `second`, `third`, `night`, `rotating`. |
| `search` | `schedules` | No | `[]` | Keep these schedules. `full-time`, `part-time`, `weekend`, `seasonal`. |
| `search` | `credentials_required` | No | `[]` | Keep postings that name one of these terms. |
| `search` | `credentials_excluded` | No | `[]` | Drop postings that name one of these terms. |
| `search` | `max_queries` | No | `12` | Titles sent per location. Titles beyond the cap still recognize board postings. |
| `search` | `max_query_pairs` | No | `12` | Ceiling on titles times locations. |
| `search` | `max_locale_queries` | No | `4` | Local-language titles sent per sweep. `0` sends every one. |
| `search` | `unknown_location` | No | `"keep"` | `keep` retains a posting with an unreadable place. `drop` removes it. |
| `search` | `locale` | No | country | Title language. Overrides the country mapping. |
| `search` | `backfill` | No | `true` | Fetch posting text for top roles that arrived without a body. |
| `search` | `backfill_limit` | No | `40` | Roles fetched per sweep during backfill. |
| `resume` | `path` | No | `""` | Path to your resume PDF or Word (DOCX) file. Leave it empty to score on `must_have_skills`. |
| `resume` | `must_have_skills` | No | `[]` | Terms that receive the highest scoring weight. |
| `resume` | `keywords_weight` | No | `1.0` | Multiplier for skill matches. Higher values reward overlap. |
| `resume` | `synonyms` | No | `[]` | Groups of interchangeable terms. See [Resume synonyms](#resume-synonyms). |
| `resume` | `tracks` | No | `[]` | One resume per role family. See [Resume tracks](#resume-tracks). |
| `resume.tracks[]` | `name` | Yes | n/a | Label shown on the report card and in the track badge. |
| `resume.tracks[]` | `path` | Yes | n/a | Path to that track's resume PDF or DOCX file. |
| `resume.tracks[]` | `color` | No | `#1D4ED8` | Badge color as a hex code or a color name such as `navy`. |
| `resume.tracks[]` | `route_keywords` | No | `[]` | Keywords that assign a posting to this track. |
| `platforms` | `greenhouse` | No | `true` | Run Greenhouse searches. |
| `platforms` | `ashby` | No | `true` | Run Ashby searches. |
| `platforms` | `lever` | No | `true` | Run Lever searches. |
| `platforms` | `workable` | No | `true` | Run Workable searches. |
| `platforms` | `smartrecruiters` | No | `true` | Run SmartRecruiters searches. |
| `platforms` | `workday` | No | `true` | Run Workday searches. |
| `platforms` | `personio` | No | `true` | Run Personio searches. |
| `platforms` | `recruitee` | No | `true` | Run Recruitee searches. |
| `platforms` | `rippling` | No | `true` | Run Rippling searches. |
| `platforms` | `aggregators` | No | `false` | Run free aggregator feeds such as Remotive and Adzuna. |
| `platforms` | `custom` | No | `[]` | Extra applicant tracking system (ATS) domains. Each entry takes `name`, `domain`, and `enabled`. |
| `sources` | `enabled` | No | `["jobspy", "ats"]` | Engines to run. Add `hirehunt`, `openroles`, `jobdrop`, `free_api`, or `keyed_api` after you install or configure each one. See [Sources and platforms](https://pvega62.github.io/software/docs/sweepy/reference/sources-and-platforms.md). |
| `sources` | `jobspy.linkedin` | No | `true` | Query LinkedIn through `python-jobspy`. |
| `sources` | `jobspy.indeed` | No | `true` | Query Indeed through `python-jobspy`. |
| `sources` | `jobspy.glassdoor` | No | `true` | Query Glassdoor through `python-jobspy`. |
| `sources` | `jobspy.zip_recruiter` | No | `true` | Query ZipRecruiter through `python-jobspy`. |
| `sources` | `jobspy.sites` | No | `["linkedin", "indeed", "glassdoor", "zip_recruiter"]` | JobSpy boards as a list. Takes precedence over the `jobspy.linkedin` style booleans. |
| `sources` | `jobspy.fetch_descriptions` | No | `true` | Fetch full posting text inside JobSpy. Sweepy disables this at runtime when `search.backfill` runs. |
| `sources` | `routing.enabled` | No | `false` | Route each shared board to one engine (`jobspy` or `jobdrop`) using learned yields and top up empty or `429`-throttled boards. |
| `sources` | `jobspy.proxies` | No | `[]` | Proxy targets written as `user:pass@host:port`. Proxy credentials stay on your machine. |
| `sources` | `jobspy.user_agent` | No | `null` | User agent for JobSpy requests. Leave it out to use the built-in Chrome value. |
| `sources` | `greenhouse.enabled` | No | `true` | Gate the Greenhouse source on or off. |
| `sources` | `seed_lists.enabled` | No | `false` | Read curated employer lists and Built In NYC categories when a reader has no explicit targets. |
| `sources` | `greenhouse.boards` | No | `[]` | Greenhouse board tokens. Empty reads no boards unless seed lists are enabled. |
| `sources` | `greenhouse.discovery` | No | `"standard"` | `broad` adds the 619 bundled slugs to whatever `boards` names. |
| `sources` | `greenhouse.concurrency` | No | `1` | Boards read at once. Broad mode defaults to `20`. |
| `sources` | `ashby.enabled` | No | `true` | Gate the Ashby source on or off. |
| `sources` | `ashby.orgs` | No | `[]` | Ashby organization slugs. Empty reads no boards unless seed lists are enabled. |
| `sources` | `lever.enabled` | No | `true` | Gate the Lever source on or off. |
| `sources` | `lever.companies` | No | `[]` | Lever company tokens. Empty reads no boards unless seed lists are enabled. |
| `sources` | `workable.enabled` | No | `true` | Gate the Workable source on or off. |
| `sources` | `workable.slugs` | No | `[]` | Workable account slugs. Empty reads no boards unless seed lists are enabled. |
| `sources` | `smartrecruiters.enabled` | No | `true` | Gate the SmartRecruiters source on or off. |
| `sources` | `smartrecruiters.slugs` | No | `[]` | Company identifiers. Empty reads no boards unless seed lists are enabled. |
| `sources` | `smartrecruiters.country` | No | `""` | Two-letter ISO country code filter applied before the reader fetches a posting body. |
| `sources` | `smartrecruiters.max_details` | No | `40` | Body fetches per employer after title matching. |
| `sources` | `workday.enabled` | No | `true` | Gate the Workday source on or off. |
| `sources` | `workday.boards` | No | `[]` | `{tenant}.{host}/{site}` entries. Empty reads no boards unless seed lists are enabled. |
| `sources` | `workday.pages` | No | `3` | Pages of 20 postings read per board. |
| `sources` | `workday.search` | No | `true` | Ask each board for a title, which reaches a posting far down the list. |
| `sources` | `workday.max_searches` | No | `6` | Titles asked per board. |
| `sources` | `workday.max_details` | No | `15` | Posting bodies fetched per sweep. |
| `sources` | `workday.max_boards` | No | `40` | Boards read in seed mode, biggest first. |
| `sources` | `workday.states` | No | `[]` | State filter. Empty derives it from `search.location`. |
| `sources` | `personio.enabled` | No | `true` | Gate the Personio source on or off. Reads only the countries its seeds name. |
| `sources` | `personio.tenants` | No | `[]` | Subdomains of `{tenant}.jobs.personio.de`. Empty reads no boards unless seed lists are enabled. |
| `sources` | `recruitee.enabled` | No | `true` | Gate the Recruitee source on or off. |
| `sources` | `recruitee.tenants` | No | `[]` | Subdomains of `{tenant}.recruitee.com`. Empty reads no boards unless seed lists are enabled. |
| `sources` | `rippling.enabled` | No | `true` | Gate the Rippling source on or off. |
| `sources` | `rippling.boards` | No | `[]` | Board slugs at `api.rippling.com/platform/api/ats/v1/board/{board}/jobs`. Empty reads no boards unless seed lists are enabled. |
| `sources` | `builtinnyc.enabled` | No | `false` | Enable the New York-only Built In source. |
| `sources` | `builtinnyc.categories` | No | `[]` | Built In NYC category paths such as `jobs/legal`. Empty uses curated categories only when seed lists are enabled. |
| `sources` | `builtinnyc.detail_pages` | No | `false` | Read each posting's full text from its detail page. Built In challenges those pages after a few requests. |
| `sources` | `computrabajo.enabled` | No | `false` | Enable Computrabajo for the 18 Latin American countries it serves. |
| `sources` | `computrabajo.queries` | No | `[]` | Titles asked of the board. Empty uses the sector's Spanish titles. |
| `sources` | `computrabajo.max_searches` | No | `6` | Titles asked per sweep. |
| `sources` | `computrabajo.max_details` | No | `16` | Posting pages read per sweep. |
| `sources` | `locale_boards.enabled` | No | `false` | Enable the national board that serves your country. New implicit ATS profiles select an available board automatically. |
| `sources` | `locale_boards.sites` | No | `[]` | Narrow to the boards you name. Empty uses every board for the profile country. |
| `sources` | `locale_boards.queries` | No | `[]` | Titles asked of each board. Empty uses the sector's local titles. |
| `sources` | `locale_boards.max_searches` | No | `6` | Titles asked of each board per sweep. |
| `sources` | `locale_boards.max_details` | No | `8` | Posting pages read per sweep. |
| `sources` | `free_api.enabled` | No | `false` | Turn on the six keyless feeds. |
| `sources` | `free_api.providers` | No | `[]` | Feeds to read: `remotive`, `remoteok`, `arbeitnow`, `jobicy`, `himalayas`, `working_nomads`. Sweepy reads none of them until you name one. |
| `sources` | `free_api.max_age_days` | No | `0` | Drop postings older than this. `0` keeps every posting. |
| `sources` | `keyed_api.enabled` | No | `false` | Turn on the four keyed aggregators. |
| `sources` | `keyed_api.providers` | No | `[]` | Aggregators to read: `adzuna`, `jooble`, `usajobs`, `findwork`. None runs until you name it. |
| `sources` | `keyed_api.results_per_title` | No | `25` | Rows requested per title. |
| `cache` | `enabled` | No | `true` | Reuse discovery results between sweeps. |
| `cache` | `ttl_seconds` | No | `3600` | Seconds Sweepy reuses a cached result. |
| `cache` | `path` | No | `null` | Cache database location. `null` uses `~/.sweepy/cache.db`, and `SWEEPY_CACHE_PATH` overrides both. |
| `history` | `enabled` | No | `true` | Hide postings that earlier sweeps already reported. |
| `history` | `retention_days` | No | `4` | Days Sweepy hides a reported posting before it can reappear. |
| `history` | `match` | No | `"url+role"` | `url` matches only an identical posting address. `url+role` also matches the same title, company, and location on another board. |
| `history` | `path` | No | `null` | History database location. `null` uses `~/.sweepy/history.db`, and `SWEEPY_HISTORY_PATH` overrides both. |
| `orchestrator` | `timeout_per_source_seconds` | No | `180` | Seconds one source may run before Sweepy stops it. |
| `orchestrator` | `parallel_engines` | No | `true` | Run native ATS discovery and optional engines concurrently. |
| `orchestrator` | `engine_stagger_seconds` | No | `3` | Delay before starting optional engines alongside native discovery. |
| `orchestrator` | `circuit_breaker.failure_threshold` | No | `5` | Failures in a row before Sweepy skips that source. |
| `orchestrator` | `circuit_breaker.cooldown_seconds` | No | `30` | Seconds Sweepy waits before it retries a skipped source. |
| `report` | `style` | No | `"cards"` | Report layout: `cards` or `legacy`. |
| `report` | `cards_per_page` | No | `6` | Cards placed on each PDF page. |
| `report` | `max_cards` | No | `24` | Highest number of cards. `0` or less shows every match. The smaller of `max_cards` and `max_postings` decides the page count. |
| `report` | `max_postings` | No | `300` | Ceiling on the scored list that reaches the PDF. The CSV and JSON carry every row. |
| `report` | `destinations` | No | `[]` | Extra folders that receive a copy of the PDF and PNG files. |
| `report` | `assessment` | No | `"agent"` | `agent` blocks a report while any card has keyword overlap alone. `keyword` permits reports without agent judgments. |
| `report` | `handoff` | No | `true` | Add one pre-filled search link per blocked channel to the PDF. |
| `report` | `handoff_titles` | No | `2` | Titles written into each handoff link. |
| `report` | `currency_conversion.enabled` | No | `true` | Show the posting's pay in your own currency beside the figure the posting printed. |
| `report` | `currency_conversion.target` | No | `""` | Currency code for the converted figure. Blank uses the profile country's currency, and a country with no currency in the table turns the layer off. |
| `site_search` | `enabled` | No | `true` | Turn the board-scoped `site:` search on. With no stored key the layer does nothing. |
| `site_search` | `provider` | No | `"brave"` | `brave`, `tavily`, or `searxng`. |
| `site_search` | `base_url` | No | `""` | Your SearXNG address. Required only for `searxng`, which needs no key: the URL is the credential, so it stays in the profile while a Brave or Tavily key goes to the secret store. |
| `site_search` | `cadence` | No | `"weekly"` | How often the rotation advances: `every_sweep`, `weekly`, or `custom`. |
| `site_search` | `rotate_days` | No | `7` | Days between rotation steps. Used only when `cadence` is `custom`. |
| `site_search` | `queries_per_sweep` | No | `0` | Cap on queries per sweep, `0` to `200`. `0` means one full pass for the chosen cadence, and a cap reports the pairs it skipped. |
| `site_search` | `cache_hours` | No | `24` | Hours a search answer is reused, `0` to `168`. |
| `log` | `console` | No | `"grouped"` | `grouped` prints stage headers and one line per group of empty sources, `verbose` prints one line per source, board, and URL, and `quiet` prints the stage headers and the closing block only. |
| `export` | `format` | No | `"pdf,csv"` | Any mix of `pdf`, `csv`, `json`, and `png`, separated by commas. |
| `export` | `output_dir` | No | `"results"` | Folder for your report files. Sweepy creates it when missing. |
| `export` | `tracking` | No | `true` | Add the job-tracking columns to the CSV: `date_applied`, `status`, `interview_stage`, `offer_amount`, `offer_date`, `follow_up_date`, `contact`, and `notes`. Sweepy keeps the values you enter for later sweeps of the same profile. Set `false` for raw data only. |
| `export` | `description_chars` | No | `0` | Characters of posting text saved in the CSV and JSON. `0` saves the whole posting. A positive number cuts on a sentence boundary. |
| `export` | `timezone` | No | `"local"` | Clock behind the date and time in each report filename. `local` follows the machine, `UTC` pins Coordinated Universal Time, an IANA name such as `America/New_York` follows that zone, and an offset such as `-05:00` works without a timezone database. On Windows, IANA names need the `tzdata` package, which Sweepy installs with its requirements. |

:::tip
Detail on sources and platform support appears in [Sources and platforms](https://pvega62.github.io/software/docs/sweepy/reference/sources-and-platforms.md). The gating rules there explain how `platforms.*` and `sources.*` work together. The optional `hirehunt`, `openroles`, and `jobdrop` blocks live under `sources` as well, and the [command reference](https://pvega62.github.io/software/docs/sweepy/reference/cli-reference.md) lists the flags that set their keys.
:::

## International settings

These settings set whether a sweep reads a local market or the United States one. [Locale caveats](https://pvega62.github.io/software/docs/sweepy/locale-caveats.md) covers what changes outside the United States, and this table covers the mechanics.

| Setting | What it decides | Notes |
|:--------|:----------------|:------|
| `country` | Route, gate, seeds, and title language | Accepts `GB` or `United Kingdom`. Resolved from `location` when omitted. |
| `locations` | Every place the area filter keeps | Overrides `location` for filtering. The query engines still need one answer, which `primary_location` supplies. |
| `radius_km` / `radius_miles` | Distance around a city or postal code | A postal code needs its country table. A city with `radius_km` uses the bundled city list. |
| `radius_unit` | `mi` or `km` | Overrides the unit implied by the key name. |
| `nationwide` | Whether the area filter runs at all | `true` ignores it. Defaults to `true` only when the profile leaves the place empty. |
| `sectors` | Title list and recognition list | [Job sectors](https://pvega62.github.io/software/docs/sweepy/reference/sectors.md) lists all 23. |
| `locale` | Title language | A code with no sector block, such as `it`, keeps the English canonicals. |

The same limits apply in every market. The pay parser recognizes three symbols and five codes, and anything else falls back to `USD`. The shift, schedule, and credential filters match English terms only. Both limits appear in [Locale caveats](https://pvega62.github.io/software/docs/sweepy/locale-caveats.md).

## Resume tracks

A track is a named resume. Use tracks when you target two different roles/titles and want each posting scored against the right document.

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  tracks:
    - name: "Paralegal Resume"
      path: "C:/Users/Alex/Documents/Alex_Rivera_Paralegal.pdf"
      color: "#1D4ED8"
      route_keywords: ["paralegal", "litigation", "e-discovery"]
    - name: "Legal Assistant Resume"
      path: "C:/Users/Alex/Documents/Alex_Rivera_Legal_Assistant.pdf"
      color: "#7E22CE"
      route_keywords: ["legal assistant", "legal secretary", "scheduling"]
```

Each entry takes four fields:

- **`name`** labels the track. The report card shows this label, so write one or two words.
- **`path`** points at that track's resume PDF or DOCX file.
- **`color`** sets the badge color. Use a hex code such as `#1D4ED8`, or a color name such as `navy`.
- **`route_keywords`** decide which postings Sweepy assigns to this track.

Sweepy routes each posting by keyword overlap. It counts whole-word matches between the posting's title and description and each track's `route_keywords`. Sweepy assigns the posting to the track with the highest count. When two tracks tie, Sweepy uses the first one in your list.

:::tip
`route_keywords` send a posting to a resume, and they never change the match percentage. Add the phrases each role family actually uses in its postings.
:::

Leave `tracks` out and Sweepy uses `resume.path` as one implicit track.

## Resume synonyms

`resume.synonyms` holds groups of words that mean the same thing. Sweepy treats every word in a group as equal to the others. Matching then works either way. See [Adding industry-specific terms](https://pvega62.github.io/software/docs/sweepy/guides/resume-tips.md#adding-industry-specific-terms) for the wider formatting checklist.

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  synonyms:
    - ["e-discovery", "ediscovery", "electronic discovery"]
    - ["legal research", "case law research"]
    - ["docketing", "case calendaring"]
    - ["legal assistant", "legal secretary"]
    - ["contract review", "contract analysis", "agreement review"]
```

A group needs at least two terms, or Sweepy ignores it. Matching ignores case and handles regular singular and plural forms. The engine still matches whole phrases, so list `legal research` and `legal researcher` as separate terms when you want both to count.

Alex writes `e-discovery` on a resume. A posting that says `electronic discovery` now matches it, because both terms belong to the same group.

:::tip
Add a group whenever you notice the same miss twice. Copy the posting's exact wording into the group beside your own term.
:::

## Common formatting mistakes

Most broken profiles trace back to a couple of common errors.

**Windows paths need forward slashes or doubled backslashes.** YAML reads one backslash as an escape character. A path such as `C:\Users\Alex` breaks the file.

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  path: "C:/Users/Alex/Documents/Alex_Rivera_Resume.pdf"     # ✅ works
  # path: "C:\\Users\\Alex\\Documents\\Alex_Rivera_Resume.pdf"  # ✅ also works
  # path: "C:\Users\Alex\Documents\Alex_Rivera_Resume.pdf"      # ❌ breaks YAML
```

:::caution
One stray backslash in a path stops Sweepy from reading your profile. The setup wizard writes forward slashes for you, so copy that style when you edit by hand.
:::

**Comments start with `#`.** Sweepy ignores everything after a `#` on that line. Use comments to note why a value matters, as the example profile does.

**Indentation sets the structure.** Indent each level by two spaces. One tab anywhere in the file breaks YAML.
