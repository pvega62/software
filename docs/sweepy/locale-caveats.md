# Can you trust a Sweepy result outside the US?

> Point a sweep at London, Lagos, or San Francisco de Macoris, then read what the engine skips, misreads, or never receives before you trust one result.

Sweepy reads a place anywhere in the world. This page covers the settings that point a sweep at a local market, and the limits that bound what you can trust.

Alex's guide stays in New York. Read this page when your search sits in London, Berlin, Lagos, São Paulo, or anywhere else outside the United States.

## Checklist before your first sweep abroad

Look up each default and each type in the [configuration reference](https://pvega62.github.io/software/docs/sweepy/reference/configuration-reference.md).

| Setting | Example | What it changes |
|:--------|:--------|:----------------|
| `search.country` | `"GB"` | The Indeed site, the seed lines, the country gate, and the title language |
| `search.location` | `"London, UK"` | Resolves the city and the country when `country` stays out |
| `search.radius_km` | `40` | Distance. The checkout includes a postal table for the United States alone |
| `search.min_salary` | `45000` | The floor, read in the currency of the profile country |
| `search.locale` | `"en-GB"` | Local job titles, or the English canonicals |
| `sources.locale_boards.enabled` | `true` | The national board for that country, off by default |
| `export.timezone` | `"Europe/London"` | The clock on report filenames |

A short profile that sets all seven:

```yaml title="profiles/london.yaml"
name: "Martha Jones"
search:
  titles: ["Account Executive", "Sales Manager"]
  country: GB
  location: "London, UK"
  radius_km: 40
  min_salary: 45000
  locale: "en-GB"
  sectors: ["41"]
sources:
  locale_boards:
    enabled: true
export:
  timezone: "Europe/London"
```

## Country routing

A posting that lists a country other than yours never matches, whatever its workplace. A New York profile stops receiving `Toronto, Canada (Remote)` and `Remote - EMEA`.

- **Evidence decides an ambiguous name.** `Berlin, CT`, `Hamburg, PA`, and `Toronto, OH` stay American. `Berlin, Germany` and `Toronto, Canada` resolve abroad.
- **A blank country leaves the gate off.** `location: London` matches London, Ontario as often as London, England, so Sweepy keeps every posting and queries the American Indeed site. Write `London, UK` or set `country: GB`, and the log prints that fix.
- **`unknown_location` decides the unreadable.** `keep`, the default, retains a posting whose place Sweepy can't parse. `drop` discards it.
- **A country name works in place of a code.** `country: "United Kingdom"` reaches `GB`.

## Board coverage by country

| Source | Reach outside the United States |
|:-------|:-------------------------------|
| Indeed, through JobSpy | A country site for 71 of 252 countries |
| Glassdoor, ZipRecruiter | United States alone. A sweep abroad skips both |
| Adzuna | 19 countries under one free credential |
| USAJobs | United States alone |
| Jooble, Findwork | Any country |
| Native ATS readers | Named employer boards, or optional country-tagged seeds when `sources.seed_lists.enabled` is true |
| Computrabajo | 18 Latin American countries |
| National boards | 24 boards across 16 markets, including two Australian state boards and one Canadian provincial board |

A country with no Indeed route loses Indeed, Glassdoor, and ZipRecruiter. The sweep records the gap in `skipped_sources` instead of reporting an empty market. The Dominican Republic, Laos, Mali, and Russia have no Indeed site, along with 177 others.

Outside its 19 countries, Sweepy skips Adzuna and records `no site for NG`. It doesn't fall back to the American index.

## Currency

Sweepy reads `search.min_salary` in your country's currency. The floor never converts, because a bundled rate goes stale and then hides real jobs. A posting priced in another currency passes the floor untouched.

A card still shows what the pay means in your own money. `report.currency_conversion` prints the converted figure beside the posting's own, with the date of the exchange rate, and writes it to the CSV and JSON as `converted_min_amount`, `fx_rate`, and `fx_as_of`. Conversion is a display layer: it never changes `min_amount`, `max_amount`, or `currency`, and it never drops a posting. Rates come from the European Central Bank reference feed through `api.frankfurter.app`, which needs no key, and `data/fx/rates.json` is a committed snapshot for an offline run. Set `enabled: false` to turn it off.

The pay parser accepts fewer formats than the boards:

| Posting text | What Sweepy stores |
|---|---|
| `$85,000 - $110,000 a year` | `85000 USD` / `110000 USD` |
| `€45,000 - €55,000 a year` | `45000 EUR` / `55000 EUR` |
| `£45,000 - £55,000 a year` | `45000 GBP` / `55000 GBP` |
| `AED 18,000 - 25,000 per month` | `18000 USD` / `25000 USD` |
| `KES 560,000 - 720,000 per year` | `560000 USD` / `720000 USD` |
| `S$ 5,000 - 7,000 per month` | `5000 USD` / `7000 USD` |
| `R 45 000 - R 60 000 per month` | no pay at all |
| `R$ 8.000 - R$ 12.000 por mes` | no pay at all |
| `45.000 € - 55.000 €` | no pay at all |

The parser reads three symbols and five codes: `$`, `€`, `£`, USD, EUR, GBP, CAD, and AUD. Anything else falls back to `USD`, and unreadable text leaves a blank.

A period as the thousands separator defeats it. `45.000 €` reads as the float `45.0`, so the range collapses and Sweepy stores a blank. German, Dutch, Italian, and Portuguese postings write pay that way. Those four markets show a blank column most often. A euro amount with commas works.

What to do until the parser widens:

- Read the `currency` column before you trust a floor. A Dubai or Lagos card may say `USD` when the board printed dirhams or naira.
- Treat a blank `min_amount` on a national board as a parse failure, not as a missing salary.
- Drop `min_salary` outside the dollar, euro, and pound markets, and rank by score instead.

## Language

A country's job titles arrive in its own words. Sweepy maps 42 countries to nine locales:

| Locale | Countries | Example title |
|---|---|---|
| `en-GB` | 4 | `staff nurse`, `warehouse operative` |
| `en-CA` | 1 | `registered practical nurse` |
| `es` | 19 | `ejecutivo de ventas`, `enfermero` |
| `fr` | 6 | `chargé de clientèle` |
| `pt` | 5 | `assistente administrativo` |
| `de` | 3 | `Sachbearbeiter` |
| `it` | 2 | No local block yet |
| `sv` | 1 | `lagermedarbetare` |
| `nl` | 1 | `magazijnmedewerker` |

Local blocks cover 17 sectors in `en-GB` and three in `en-CA`, at 25, 31, and 53. Spanish carries five, at 15, 29, 41, 43, and 53. French, German, Portuguese, Swedish, and Dutch carry four each, at 15, 41, 43, and 53. Italian has none.

- **A local title costs a request.** Each block separates `search` titles, which become requests, from `match` titles, which widen recognition without spending a request. `search.max_locale_queries` caps the requests at four by default, and `0` sends every local title. A Madrid sales profile then asks for four Spanish titles and recognizes the rest.
- **`search.locale` overrides the country.** A Madrid profile that sets `en-GB` keeps the English canonicals.
- **Italian maps but has no blocks.** Set `locale: "it"` once the sector files list Italian titles. Until then the English list runs.

The filters stay in English. `shifts`, `schedules`, `credentials_required`, and `credentials_excluded` match English words, so `jornada completa` never matches `full-time` and `turno de noche` never matches `night`. Leave all four empty outside an English-language market, or write the terms the local postings actually use.

A resume written in English scores low on a local-language posting. Keyword overlap compares words, and a Spanish posting shares few with an English resume. Read the score as a ranking signal in that case.

## Distance and place names

- **`radius_km` expands through the gazetteer.** `data/geo/cities.csv` lists 34,255 cities of 15,000 people and up across 244 countries, and the checkout includes it.
- **A small town may not resolve.** GeoNames stops at 15,000 people, so name the nearest city and widen the radius.
- **The unit follows the country.** A United States profile defaults to miles, and every other country defaults to kilometres. `search.radius_unit` overrides either default.
- **A postal code needs its country table, built once.** The checkout includes the United States table. Run `python tools/fetch_geo_data.py --postal GB` for Britain or `--postal DE` for Germany. The sweep then reads `data/geo/postal/GB.csv` with no profile change. A code that table misses, or a country with no table, falls back to a radius around the city instead of dropping the area.
- **A named city limits the country.** `locations: ["Hong Kong"]` keeps Hong Kong and Kowloon, and drops London and New York.
- **Accents fold.** `São Paulo` matches `Sao Paulo`, and `Köln` matches `Koln`. A translated name needs the form the gazetteer files: `Munich` resolves, `München` doesn't.

## Time

`export.timezone` sets the clock on report filenames. It accepts `local` by default, `UTC`, an IANA zone such as `Europe/Berlin`, or an offset such as `+01:00`. A bad value fails before the scrape starts.

Sweepy doesn't model public holidays, local weekends, or business hours. A sweep at 03:00 local time queries the same boards.

## National board quirks

| Board | Market | Quirk |
|---|---|---|
| `reed` | Britain | 27 cards a page with the pay range and the town |
| `ba` | Germany | Lists the vacancies employers report to the agency. The body comes from a second request |
| `jobtech` | Sweden | The public search API with pay type and town as structured fields |
| `mcf` | Singapore | Singapore law requires structured pay. Each answer runs to 253 KB and can take 13 seconds |
| `bayt` | United Arab Emirates | 30 cards a page, 22 seconds an answer. The board declares a 45-second timeout |
| `jobbank`, `talentca` | Canada | Federal and commercial boards with 25 and 20 cards a page |
| `eluta`, `alberta` | Canada, Alberta | Eluta prints an hourly rate as `/hr` and an annual figure with no suffix, so the magnitude is the unit. Alberta is the provincial board: it answers only for `AB`, and it prints no employer because the province is the employer |
| `bandana` | United States | A local-first index that answers a bounding box, not a place name. Its rows carry no title, so each query reads up to twelve posting pages. A city it cannot place returns nothing rather than US results from anywhere |
| `elempleo`, `empregos` | Colombia, Brazil | 20 cards a page, each naming the employer |
| `mjm:ng`, `mjm:ke`, `mjm:za` | Nigeria, Kenya, South Africa | One reader on three hosts, priced in naira, shillings, and rand |
| `cj`, `tnj` | South Africa, Tunisia | Rand ranges and French-language cards |
| `jbm:gh`, `jbm:ng`, `jwk` | Ghana, Nigeria, Kenya | The badge row lists the town, the employment type, and the pay |
| `jobswa`, `qldjob` | Western Australia, Queensland | State boards. A search outside that state skips them |
| `ethical`, `nzgovt` | Australia, New Zealand | National boards for the nonprofit and public sectors |

`jobswa` and `ethical` match one word at a time. Both declare `head_word: true`, so a `Shop Assistant` search asks for `shop` and keeps the result. A profile that sets `sources.locale_boards.queries` overrides that and sends exactly what it wrote.

`jobswa`, `mcf`, and `bayt` refuse a plain request. `jobswa` sends five hidden fields and returns a Turbo Stream. `mcf` needs a long timeout, and `bayt` needs 45 seconds. Each reader handles its own case, and a board that returns a bot check raises a named error instead of reporting an empty market.

## What Sweepy can't do abroad

- **No visa or work-authorization filter.** Sweepy reads what the posting says and doesn't know your right to work.
- **No currency conversion for the floor.** A card shows your money beside the posting's, but `min_salary` still compares figures in one currency, and a range in another stays out of the comparison.
- **No local-language scoring.** An English resume scores low on a posting in another language.
- **No credential equivalence.** `credentials_required` matches words, not licences. `C+E` doesn't match `CDL-A`.
- **No board behind a bot wall.** SEEK, CareerOne, I Work for New South Wales, NEOGOV, hh.ru, Wuzzuf, and the rest stay out by design.

## Read the log after the first run

The log prints one of these lines when the routing changes:

```text title="Log lines that name a locale decision"
Locale board MyCareersFuture serves SG; set sources.locale_boards.enabled: true to read it.
Country: undetermined, so Indeed is asked for the United States.
Locale board Jobs WA covers Western Australia only; this search is in Sydney, Australia, so the board is skipped.
Titles go to the boards in English: no local titles for Japan (JP) yet. Write the words you want with search.title_aliases.
```

- The first line reports a board your market has. An implicit ATS setup enables supported national boards for its search country. A profile with an explicit `sources.enabled` list can enable `sources.locale_boards` and name `sites` to narrow the selection.
- The second means the log never found a country. Write the country with the place.
- The third means a state board covers a different state. Sweepy skips that board.
- The fourth means the title language has no words yet. The sweep sends English titles.

Next, read [Sweepy's sources and platforms](https://pvega62.github.io/software/docs/sweepy/reference/sources-and-platforms.md) for the full board list, or [Scoring and limits](https://pvega62.github.io/software/docs/sweepy/guides/scoring-and-limits.md) for what a percentage measures.
