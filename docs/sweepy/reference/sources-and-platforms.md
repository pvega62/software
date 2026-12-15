# Scraping sources and platform support

> Review Sweepy's search engines, employer-board settings, optional seed lists, and request costs.

Sweepy has four built-in engines, three optional engines, and 79 boards behind the picker. Employer readers open applicant tracking systems (ATS) and Built In NYC, while 21 readers cover national job boards. Keyless feeds publish JSON, and four aggregators take a free key. Sweepy does not need bundled employer lists to run: named board ids work directly, and `sources.seed_lists.enabled` opts into curated lists.

## Built-in engines

| Engine | What it reads | Key needed | Requests per sweep |
|:-------|:--------------|:-----------|:-------------------|
| `jobspy` | LinkedIn, Indeed, Glassdoor, ZipRecruiter, Google Jobs, Bayt, Naukri, BDJobs | None | One per title per board |
| `ats` | Employer boards, Computrabajo, national boards | None | One per board or employer |
| `free_api` | Public feeds that return JSON | None | One per feed |
| `keyed_api` | Adzuna, Jooble, USAJobs, Findwork | A free key per provider | One per title per provider |

`sources.enabled` lists the engines to run. When you omit it, Sweepy enables JobSpy and any national boards that serve the search country. Employer ATS readers run when you name boards or opt into curated lists:

```yaml title="profiles/london.yaml"
sources:
  enabled: [jobspy, ats, keyed_api]
  seed_lists:
    enabled: false
```

## Employer boards

The nine ATS readers open a careers system directly, and each one calls a public endpoint, so no account, browser, or proxy enters the request. Built In NYC reads a public job board instead. Seed lists stay off by default; name employer boards in the profile or set `sources.seed_lists.enabled: true`.

| Reader | Config key | Optional seed list | Endpoint | Country behavior |
|:-------|:-----------|:----------|:---------|:-----------------|
| Greenhouse | `sources.greenhouse` | `data/sources/greenhouse_boards.txt` (30) | `boards-api.greenhouse.io/v1/boards/{board}/jobs` | Reads the listing first and fetches `/jobs/{id}` only for matching titles |
| Ashby | `sources.ashby` | `data/sources/ashby_orgs.txt` (38) | `api.ashbyhq.com/posting-api/job-board/{org}` | Untagged seeds answer every profile |
| Lever | `sources.lever` | `data/sources/lever_companies.txt` (8) | `api.lever.co/v0/postings/{company}?mode=json` | Untagged seeds answer every profile |
| Workable | `sources.workable` | `data/sources/workable_slugs.txt` (9) | `apply.workable.com/api/v1/widget/accounts/{slug}?details=true` | Untagged seeds answer every profile |
| SmartRecruiters | `sources.smartrecruiters` | `data/sources/smartrecruiters_slugs.txt` (11) | `api.smartrecruiters.com/v1/companies/{slug}/postings` | `country` filters before a body fetch, and `sectors` narrows the employers |
| Personio | `sources.personio` | `data/sources/personio_tenants.txt` (6) | `{tenant}.jobs.personio.de/xml?language=en` | Reads only the countries its seeds name |
| Recruitee | `sources.recruitee` | `data/sources/recruitee_tenants.txt` (3) | `{tenant}.recruitee.com/api/offers/` | Reads only the countries its seeds name |
| Rippling | `sources.rippling` | `data/sources/rippling_slugs.txt` (1) | `api.rippling.com/platform/api/ats/v1/board/{slug}/jobs` | Reads only the countries its seeds name |
| Workday | `sources.workday` | `data/sources/workday_boards.txt` (36) | `{tenant}.{host}.myworkdayjobs.com/wday/cxs/{tenant}/{site}/jobs` | A seed ends with `US`, `CA`, or `ALL` |
| Built In NYC | `sources.builtinnyc` | `data/sources/builtin_categories.txt` (5) | `builtinnyc.com/{category}` | New York only |

Each reader takes its own `enabled` flag, optional board ids, and a detail budget:

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  seed_lists:
    enabled: false
  greenhouse:
    enabled: true
    boards: ["databricks", "gitlab", "cloudflare"]
    discovery: standard   # broad adds 619 bundled slugs
    concurrency: 1
  smartrecruiters:
    enabled: true
    slugs: ["SGS", "Aramark"]
    country: us
    sectors: ["53"]       # reads only the employers tagged for sector 53
    max_details: 40
  builtinnyc:
    enabled: true
    categories: ["jobs/legal", "jobs/legal/search/paralegal"]
    detail_pages: false
```

### Optional seed lists and country tags

The files under `data/sources/` hold optional employer names and Built In NYC category paths. Empty target lists never load them unless the profile sets `sources.seed_lists.enabled: true`. Explicit board ids and Built In category paths run without that setting. Greenhouse broad discovery remains a separate explicit choice: `discovery: broad` reads its bundled broad list.

Every seed line may end with a `#` note. Sweepy reads the note for the posting count that proved the line and for a trailing two-letter country, and ignores the rest.

```text title="data/sources/workday_boards.txt"
bmo.wd3/External   # 918 postings, finance, BMO, CA
chipotle.wd5/chipotecareers   # 202 postings, food, Chipotle
```

- **The seed-list switch controls fallbacks.** Set `sources.seed_lists.enabled: true` to read bundled and harvested employer lists, plus Built In NYC's bundled categories. Leave it false to use only named board ids and category paths.
- **A named list takes precedence.** When a reader has board ids, it reads those ids instead of its regular curated list.
- **The country gate picks the lines.** A `GB` profile reads the `GB` lines plus the `ALL` lines, so a London sweep never queries a Berlin board.
- **An untagged Workday line reads as `US`.** An untagged line on the other nine readers applies to every profile.
- **Harvested pools extend the curated list only when enabled.** `merge_harvested` adds `{reader}_harvested.txt` entries for the profile country. It drops an untagged pool line when the profile sets a country.
- **Workday needs a candidate list.** Because no public directory exists, `data/sources/workday_candidates.txt` holds 278 employers across 17 sectors. `python tools/probe_workday_seeds.py --merge` verifies each one live and writes the boards that answered.

Workday trades requests for coverage:

| Setting | Default | What it changes |
|:--------|:--------|:----------------|
| `boards` | `[]` | Empty reads no employer boards unless seed lists are enabled; enabled seed mode reads up to 36 verified boards, biggest first |
| `pages` | 3 | 20 postings a page, so 60 rows per board |
| `search` | `true` | Asks the board for a title, which finds postings hundreds of rows down |
| `max_searches` | 6 | Titles asked per board |
| `max_details` | 15 | Posting bodies fetched per sweep |
| `max_boards` | 40 | Boards read in seed mode |
| `states` | `[]` | Empty derives the state from `search.location` |

### Computrabajo

One site per Latin American country, 18 in all. The reader builds the subdomain from the profile country. A London profile skips it. Each card lists the employer, the city, and the pay. Each posting page publishes a `schema.org` JobPosting with the full body.

```yaml title="profiles/madrid.yaml"
sources:
  computrabajo:
    enabled: true
    queries: []        # empty uses the sector's Spanish titles
    max_searches: 6
    max_details: 16
    detail_pages: true
```

## National boards

24 readers cover 16 markets. Each board answers only for its own market. An implicit ATS setup enables the available boards for its search country. If you set `sources.enabled` yourself, include `ats` and set `sources.locale_boards.enabled: true` to read national boards.

| Key | Board | Market | Scope |
|:----|:------|:------|:------|
| `reed` | Reed | Britain | Country |
| `ba` | Arbeitsagentur Jobsuche | Germany | Country |
| `jobtech` | Arbetsformedlingen | Sweden | Country |
| `mcf` | MyCareersFuture | Singapore | Country |
| `bayt` | Bayt | United Arab Emirates | Country |
| `jobbank` | Job Bank Canada | Canada | Country |
| `talentca` | Talent.com Canada | Canada | Country |
| `eluta` | Eluta | Canada | Country |
| `alberta` | Alberta Job Postings | Alberta | Province: `AB` only |
| `bandana` | Bandana | United States | Country, and needs a resolvable city |
| `elempleo` | Elempleo | Colombia | Country |
| `empregos` | Empregos.com.br | Brazil | Country |
| `mjm:ng` | MyJobMag | Nigeria | Country |
| `mjm:ke` | MyJobMag | Kenya | Country |
| `mjm:za` | MyJobMag | South Africa | Country |
| `jbm:ng` | Jobberman | Nigeria | Country |
| `jbm:gh` | Jobberman | Ghana | Country |
| `jwk` | Jobweb Kenya | Kenya | Country |
| `cj` | CareerJunction | South Africa | Country |
| `tnj` | Tanitjobs | Tunisia | Country |
| `jobswa` | Jobs WA | Western Australia | State: `WA` only |
| `qldjob` | SmartJobs Queensland | Queensland | State: `QLD` only |
| `ethical` | Ethical Jobs | Australia | Country |
| `nzgovt` | NZ Government Jobs | New Zealand | Country |

```yaml title="profiles/london.yaml"
sources:
  locale_boards:
    enabled: true
    sites: []          # empty uses every board for the profile country
    queries: []        # empty uses the sector's local titles
    max_searches: 6
    max_details: 8
    detail_pages: true
```

While the block stays off, the log reports the board that serves your market:

```text
Locale board MyCareersFuture serves SG; set sources.locale_boards.enabled: true to read it.
```

The wizard lists every national board for the profile's country, each tagged with its region. A Sydney profile sees Jobs WA (WA), Ethical Jobs (AU), and SmartJobs Queensland (QLD). At search time the region gate reads only the board that covers the city, so Ethical Jobs runs and the two state boards log a skip.

![The wizard's national-board group for Australia, listing Jobs WA with the WA tag, Ethical Jobs with the AU tag, and SmartJobs Queensland with the QLD tag](../screenshots/sweepy-13-national-boards.png)

`mcf`, `bayt`, `nzgovt`, and `jobswa` need special handling, and each reader handles its own case. `mcf`, `bayt`, and `nzgovt` extend the timeout, and `jobswa` posts five hidden fields and answers with a Turbo Stream. A board that returns a bot check raises a named error rather than reporting an empty market. [Locale caveats](https://pvega62.github.io/software/docs/sweepy/locale-caveats.md) lists the per-board quirks.

Board-specific parser and transport quirks:

- **`eluta`** prints `/hr` on hourly rates and omits units on annual salaries. The reader infers the unit from magnitude. The server also refuses Python's default DHE cipher suite. Sweepy mounts a TLS context without DHE instead of lowering the security level.
- **`alberta`** omits the employer field because the province is the employer. It declares `regions: ("AB",)`. A Toronto profile skips it just like Jobs WA for Sydney.
- **`bandana`** queries by geographic bounding box and omits titles from search rows. The reader geocodes a US city center and reads up to twelve posting pages to extract titles. Unplaced or non-US cities return zero rows.

## Free feeds

These endpoints publish JSON with no key:

| Provider | Board |
|:---------|:------|
| `remotive` | Remotive |
| `remoteok` | RemoteOK |
| `arbeitnow` | Arbeitnow |
| `jobicy` | Jobicy |
| `himalayas` | Himalayas |
| `working_nomads` | Working Nomads |

```yaml title="profiles/remote.yaml"
sources:
  free_api:
    enabled: true
    providers: [jobicy, remoteok, working_nomads]
    max_age_days: 0    # 0 keeps every posting
```

The block is off by default because each feed publishes a short date window. One request per feed per sweep, and a feed that stops answering logs a skip.

## Keyed aggregators

Adzuna, Jooble, USAJobs, and Findwork each issue a free key. Each key comes from an environment variable rather than the profile, which keeps credentials out of a shared file.

| Provider | Variables | Applies to |
|:---------|:----------|:-----------|
| `adzuna` | `ADZUNA_APP_ID`, `ADZUNA_APP_KEY` | 19 countries, each with its own index |
| `jooble` | `JOOBLE_API_KEY` | Any country |
| `usajobs` | `USAJOBS_API_KEY`, `USAJOBS_EMAIL` | United States federal hiring |
| `findwork` | `FINDWORK_API_TOKEN` | Any country |

```yaml title="profiles/london.yaml"
sources:
  keyed_api:
    enabled: true
    providers: [adzuna, jooble]
    results_per_title: 25
```

A provider you enable without its key stops the sweep before the first request and names the variable. `sweepy --check-keys` prints the keys present in your environment, and `sweepy --check-keys --live` asks each service for three real rows.

Adzuna queries the index for the profile country. Outside its 19 countries, the reader skips Adzuna and records `no site for NG`. It doesn't fall back to the American index.

## Aggregator engines

`jobspy` reads eight boards through `python-jobspy`:

| Board | Reach |
|:------|:------|
| LinkedIn | Worldwide |
| Indeed | A country site for 71 of 252 countries |
| Glassdoor | United States only |
| ZipRecruiter | United States only |
| Google Jobs | Where the profile country has a site |
| Bayt | Middle East |
| Naukri | India |
| BDJobs | Bangladesh |

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  routing:
    enabled: true
  jobspy:
    sites: [linkedin, indeed, glassdoor, zip_recruiter]
    proxies: []          # opt-in, read from this file only
    fetch_descriptions: false
```

Setting `sources.routing.enabled: true` gives each shared board one owner between `jobspy` and `jobdrop`, using learned yields in `data/sources/routing_yields.json`. When an owner returns nothing or hits HTTP `429`, Sweepy tops up that board on the sibling. Each top-up caps at 3 titles and 30 seconds per title, and skips siblings that already hit `429` in the same sweep.

### Optional engines

The optional engines install on their own. Each adds boards rather than replacing a built-in:

| Engine | Boards | Before you install |
|:-------|:-------|:-------------------|
| `hirehunt` | LinkedIn, Indeed, Naukri, Shine, Internshala, Unstop, Google Careers, Amazon, Meta, Apple, Netflix, Microsoft | None |
| `openroles` | Greenhouse, Lever, Ashby, and Workday boards you name | A `companies` list |
| `jobdrop` | 33 boards, including Google, Wellfound, iCIMS, Dice, and USAJobs | `--allow-engine-conflicts` alongside JobSpy |

```powershell title="Terminal"
sweepy --install-engines all
```

The `all` set skips JobDrop, which pins `curl-cffi<0.8` while JobSpy needs `curl_cffi>=0.16.2`. Install it alone:

```powershell title="Terminal"
sweepy --install-engines jobdrop --allow-engine-conflicts
```

The setup wizard's **Download job engines** option runs the same installs. Then list the engine under `sources.enabled` and set its options:

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  enabled: [jobspy, ats, openroles]
  openroles:
    ats: [greenhouse, lever, ashby, workday]
    companies: ["figma", "stripe", "notion"]
```

## Gating rules

A reader runs when both switches hold:

1. `sources.enabled` names its engine, or the profile omits the key and Sweepy runs `jobspy` plus `ats`.
2. `sources.<reader>.enabled` is true and `platforms.<reader>` is true, where both exist.

Both reader gates default to true, but they do not choose employers. `sources.seed_lists.enabled` controls curated employer lists. The `platforms` block survives for profiles written before `sources` grew its seed lists, and new profiles should write `sources`.

Built In NYC and Glassdoor break this pattern:

- **Built In NYC** has no `platforms.builtinnyc` key, so `sources.builtinnyc.enabled` decides alone.
- **Glassdoor** runs through `python-jobspy` and honors `sources.jobspy.glassdoor`. No `platforms.glassdoor` key exists.

## Custom platforms

Register a board Sweepy has no reader for under `platforms.custom`. The engine compares every job link it discovers against your domains and sends a match to its own report directory.

```yaml title="profiles/paralegal_nyc.yaml"
platforms:
  custom:
    - name: "LawCrossing"
      domain: "lawcrossing.com"
      enabled: true
    - name: "Breezy HR"
      domain: "breezy.hr"
      enabled: true
```

| Field | Required | What it does |
|:------|:--------:|:-------------|
| `name` | **Yes** | The label Sweepy shows in reports |
| `domain` | **Yes** | The domain or path compared with each job link |
| `enabled` | No | `false` keeps the entry and skips the match |

## Request cost

A sweep costs one request per board or employer, plus one per title on a query engine. Every budget follows from that split:

- `max_queries` (12) caps titles per location.
- `max_query_pairs` (12) caps the product of titles and locations.
- `max_searches` (6) caps titles per national board and per Workday board.
- `max_details` caps body fetches per reader.

A 23-sector selection sends about 190 titles. The query budget sends 12 and the other 178 still recognize postings from the board readers, which cost one request per employer regardless of title. The log says so:

```text
  * Query budget: 12 of 190 titles go to the search engines; the other 178 still recognize board postings.
```

`SWEEPY_SOURCE_DELAY` sets the pause between requests and defaults to 0.2 seconds. If you opt into seed lists, smaller lists finish faster.

## Platform compatibility

Sweepy reads HTML and JSON without a headless browser.

| Platform type | Examples | Compatibility | Caveats |
|:--------------|:---------|:--------------|:--------|
| **Public ATS JSON** | Greenhouse, Ashby, Lever, Workable, SmartRecruiters, Personio, Recruitee, Rippling, Workday | **Fully supported** | One payload supplies the title and place. Ashby, Lever, Workable, Personio, and Recruitee also return the body. Greenhouse fetches `/jobs/{id}` for matching titles. SmartRecruiters and Workday fetch bodies separately, bounded by `max_details`. Rippling scores on the title until backfill reads the page |
| **Server-rendered HTML** | Built In NYC, Reed, Bayt, CareerJunction | **Supported** | A posting body may need a second request, bounded by `max_details` |
| **Auth-walled portals** | Handshake, corporate intranets | **Unsupported** | These need session cookies or SSO credentials |
| **Bot-walled boards** | SEEK, CareerOne, I Work for NSW, NEOGOV, hh.ru, Wuzzuf | **Refused** | A named error replaces an empty result, and the board stays out by design |

A board with no reader still appears in a report when an aggregator includes it. Register its domain under `platforms.custom` to route those postings into their own directory.
