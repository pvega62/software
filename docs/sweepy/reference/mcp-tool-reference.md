# Sweepy MCP tool reference

> Look up all eighteen Sweepy MCP tools, including every parameter, default, return payload, and MCP behavior hint.

The MCP server in `server.py` exposes eighteen tools. The [MCP integration](https://pvega62.github.io/software/docs/sweepy/reference/mcp-integration.md) page covers registration and common workflows. This page lists every signature, so you can predict what a call does before an assistant runs it.

## Response payload

Each tool returns a JSON string inside a text content block. Success payloads start with `"status": "ok"`. Failure payloads start with `"status": "error"` and include a `message` that explains the cause. A failed sweep also reports `job_id` and `sweep_status: "failed"`.

An assistant invokes a tool with a `tools/call` request. This one runs a sweep with a long blocking wait:

```json title="Request"
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "run_sweep",
    "arguments": {
      "profile_path": "profiles/alex_rivera_paralegal.yaml",
      "wait_seconds": 300
    }
  }
}
```

```json title="Response, truncated"
{
  "status": "ok",
  "sweep_status": "completed",
  "job_id": "b41e9c0d7a12",
  "discovered_count": 137,
  "new_count": 41,
  "previously_seen_count": 96,
  "active_count": 137,
  "top_match": {
    "title": "Senior Paralegal",
    "company": "Acme",
    "match_score": 92,
    "url": "https://example.com/jobs/4412"
  },
  "reports": {
    "pdf": "C:\\Users\\Alex\\sweepy\\results\\alex_rivera_paralegal_mcp_2026-10-27-223115.pdf",
    "csv": "C:\\Users\\Alex\\sweepy\\results\\alex_rivera_paralegal_mcp_2026-10-27-223115.csv"
  },
  "card_count": 24,
  "assessment_mode": "agent",
  "assessment_required": true,
  "elapsed_seconds": 214.6,
  "message": null
}
```

The full payload also reports `top_roles`, `job_ids`, `skipped_sources`, and `debug_log`.

## Behavior hints

Sweepy declares four MCP annotations on every tool. A compatible host reads these hints before it invokes the tool.

| Hint | Meaning |
|:-----|:--------|
| `readOnlyHint` | The call doesn't persist changes. |
| `destructiveHint` | The call can overwrite or delete files, profiles, or history. |
| `idempotentHint` | Repeating the same call reaches the same end state. |
| `openWorldHint` | The call reaches beyond the local machine. |

| Tool | Read-only | Destructive | Idempotent | Open world |
|:-----|:----------|:------------|:-----------|:-----------|
| `engine_catalog` | Yes | No | Yes | No |
| `configure_engines` | No | Yes | Yes | No |
| `create_profile` | No | Yes | Yes | No |
| `profile_interview_questions` | Yes | No | Yes | No |
| `create_profile_from_interview` | No | Yes | Yes | No |
| `set_portfolio` | No | Yes | Yes | No |
| `run_sweep` | No | Yes | No | Yes |
| `get_sweep_status` | No | No | Yes | No |
| `get_jobs` | No | No | Yes | No |
| `submit_judgments` | No | Yes | Yes | No |
| `import_jobs` | No | Yes | Yes | Yes |
| `render_report` | No | Yes | Yes | No |
| `get_results` | Yes | No | Yes | No |
| `export_report` | No | Yes | Yes | No |
| `clear_history` | No | Yes | Yes | No |
| `convert_document` | No | Yes | Yes | No |
| `convert_docx` | No | Yes | Yes | No |

## Engine and interview tools

### `engine_catalog`

Reports the evidence for choosing an engine and a board. It doesn't choose.

| Parameter | Type | Default | Description |
|:----------|:-----|:--------|:------------|
| `profile_path` | string | `null` | Saved profile. Its place resolves the country and state that decide which national boards can serve it. |
| `location` | string | `null` | Place to judge before a profile exists, such as `"Sydney, Australia"`. Wins over a saved profile's location. |
| `country` | string | `null` | ISO code or country name, such as `"GB"`. Wins over `search.country`. |

Returns `engines` (boards, capabilities, install state, preflight errors), `locale_boards` (one row per national board with `serves_country` and `serves_place`), `native_readers` (available seed counts for the country), `profile` when you pass a path, and `guidance`.

Every `locale_boards` row also carries `currency`, `market`, `search`, and `regions`, so you can see what a board covers before choosing it. `regions` is how a provincial board declares its own scope: `alberta` answers only for `AB`, and `jobswa` only for `WA`. The `site_search` block reports whether a search credential is configured for the profile's provider, which provider that is, and the cadence the profile uses.

Call it before `configure_engines` or `create_profile`. OpenRoles reports optional `seeded_boards`; the profile reads them only when `sources.seed_lists.enabled` is true. Otherwise, ask the user for company slugs.

### `configure_engines`

Applies an engine and board choice to a saved profile. The adapters' preflight checks run before Sweepy writes the file.

| Parameter | Type | Default | Description |
|:----------|:-----|:--------|:------------|
| `profile_path` | string | Required | Saved profile to change. |
| `engines` | string array | `null` | Engine ids to enable. Replaces `sources.enabled`, and any engine you omit is off. Leave it unset to reuse the current list. |
| `boards` | object | `null` | Per-engine board picks, such as `{"ats": ["greenhouse", "locale_boards"], "jobspy": ["indeed"]}`. A list of `"engine:board"` strings works too. |
| `locale_sites` | string array | `null` | National board ids to turn on, such as `["reed"]` or `["ethical"]`. Every id must serve the profile's country. |
| `sources_config` | object | `null` | Extra `sources` settings merged first, such as `{"keyed_api": {"providers": ["adzuna"]}}`. |
| `dry_run` | boolean | `false` | Validates the plan and reports it without writing the file. |

Returns `profile_path`, `enabled_engines`, `boards_in_use`, `locale_boards`, `engines_not_enabled`, `routing`, the written `sources` block, and `dry_run`.

### `profile_interview_questions`

Returns the wizard's questions, in order, so an assistant can run the same interview in chat.

| Parameter | Type | Default | Description |
|:----------|:-----|:--------|:------------|
| `profile_path` | string | `null` | Saved profile whose answers seed every default. |

Returns `questions`, each with `id`, `label`, `writes_to`, `answer_type`, `hint`, `required`, `default`, and `choices`. Sweepy requires only `name`, `titles`, `location`, and `resume_path`. The optional `zip` question refines the area with a postal code. The `radius` question that follows measures from that code or from the city in `location`. A metro sweep works with the city alone. A postal code outside the United States needs its country table, built once with `python tools/fetch_geo_data.py --postal <CC>`. When that table is missing, the radius falls back to the city.

### `create_profile_from_interview`

Builds a profile from interview answers keyed by question id. The file uses the same structure the wizard saves.

| Parameter | Type | Default | Description |
|:----------|:-----|:--------|:------------|
| `answers` | object | Required | Question id to answer, such as `{"name": "Alice", "titles": ["UX Writer"], "location": "New York, NY", "zip": "10032", "radius": "25 mi", "resume_path": "C:/cv/alice.pdf"}`. |
| `profile_path` | string | `null` | Saved profile to update. Its answers fill every question the caller leaves out. |
| `output_filename` | string | `null` | Custom YAML path. Defaults to the saved profile, or `profiles/{name}_{title}.yaml` for a new one. |

Returns `profile_path`, `enabled_engines`, `engines_not_enabled`, `resume_tracks`, the resume documents, and the portfolio state.

## Profile and sweep tools

### `create_profile`

Validates each enabled engine, then writes the profile YAML file.

| Parameter | Type | Default | Description |
|:----------|:-----|:--------|:------------|
| `name` | string | Required | Full name written to the profile. |
| `titles` | string array | Required | Target job titles, such as `["Paralegal", "Legal Assistant"]`. |
| `location` | string | Required | Target location, such as `"New York, NY"`. |
| `resume_path` | string | Required | Path to a PDF or DOCX resume. |
| `resume_tracks` | array of objects | `null` | One entry per resume track, each with `name` and an optional resume `path`. Sweepy scores each posting against the track it routes to. |
| `portfolios` | array of objects | `null` | Portfolio entries, each with an optional `track`, an optional `url` or `path`, and an optional `pieces` list. |
| `pieces_per_card` | integer | `3` | Portfolio pieces listed on each card, 1 to 10. |
| `remote_only` | boolean | `false` | Restricts results to 100% remote roles. |
| `include_hybrid` | boolean | `true` | Keeps hybrid roles in the results. |
| `min_salary` | integer | `0` | Minimum annual base salary. Zero means no minimum. |
| `must_have_skills` | string array | `null` | Skill terms that boost matching. |
| `synonyms` | array of arrays | `null` | Interchangeable term groups, such as `[["docs-as-code", "documentation as code"]]`. |
| `boards` | object | `null` | Per-engine board picks, in the format the wizard's picker returns, such as `{"ats": ["greenhouse", "locale_boards"], "jobspy": ["indeed"]}`. A list of `"engine:board"` strings works too. |
| `engines` | string array | `null` | Engine ids to enable, such as `["jobspy", "ats", "keyed_api"]`. Replaces `sources.enabled`. |
| `locale_sites` | string array | `null` | National board ids to turn on, such as `["reed"]`. Every id must serve the profile's country. |
| `custom_platforms` | array of objects | `null` | Extra domains, each with `name` and `domain`, such as `[{"name": "Dice", "domain": "dice.com"}]`. |
| `platforms` | object | `null` | Platform switches merged into the profile's `platforms` block. |
| `sources_config` | object | `null` | Engine selection merged into the `sources` block. Every engine validates before the write. |
| `cache_config` | object | `null` | Cache settings: `enabled` and `ttl_seconds`. |
| `orchestrator_config` | object | `null` | Timeout and circuit-breaker settings. |
| `history_config` | object | `null` | Cross-run settings that control which postings the sweep skips. |
| `job_tracking` | boolean | `true` | Add the job-tracking columns to the CSV and carry earlier values forward. |
| `export_formats` | string array | `["pdf", "csv", "json"]` | Any mix of `pdf`, `csv`, and `json`. |
| `output_dir` | string | `null` | Folder for the sweep's files. Defaults to `results`. |
| `timezone` | string | `null` | Clock behind report filenames, as an IANA name or a `±HH:MM` offset. Defaults to the machine's zone. |
| `report_config` | object | `null` | `style`, `cards_per_page`, `max_cards`, and `max_postings`. `0` for `max_cards` means unlimited. |
| `assessment` | string | `"agent"` | Report gate. `agent` blocks a report while any card has keyword overlap alone. `keyword` permits keyword-only reports. |
| `output_filename` | string | `null` | Custom YAML path. Defaults to `profiles/{name}_{title}.yaml`. Sweepy lowercases both parts and replaces every non-alphanumeric character with `_`. |

`orchestrator_config` takes `timeout_per_source_seconds`, `parallel_engines`, `engine_stagger_seconds`, and a `circuit_breaker` object with `failure_threshold` and `cooldown_seconds`. New MCP profiles enable `sources.routing.enabled: true` by default.

`history_config` takes `enabled`, `retention_days`, `match`, and `path`. `retention_days` defaults to `4`, `match` accepts `url` or `url+role`, and `path` defaults to `~/.sweepy/history.db`.

`portfolios` accepts an online URL, a local PDF, DOCX, Markdown, text, or HTML file, or a list of pieces. Name a `track` on an entry to keep a separate portfolio per track, then pass the chosen pieces to `submit_judgments` as `portfolio_highlight`. Use [`set_portfolio`](#set_portfolio) to change the portfolio on a profile that already exists.

Returns `profile_path`, `enabled_engines`, `engines_not_enabled`, and the new profile's `resume_documents`. Each resume entry reports its `path` and the tracks that use it, without the parsed text.

### `set_portfolio`

Adds or replaces the portfolios a saved profile submits. Call it after the user names a portfolio.

| Parameter | Type | Default | Description |
|:----------|:-----|:--------|:------------|
| `profile_path` | string | Required | Path to an existing profile YAML file. |
| `portfolios` | array of objects | `null` | Entries to add. An entry without `track` serves every track. Pass an empty list with `replace` to remove every portfolio. |
| `replace` | boolean | `false` | Drops the saved portfolios before adding these. `false` keeps saved entries for every track the new entries don't name. |
| `pieces_per_card` | integer | `3` | Portfolio pieces listed per card, 1 to 10. Leave unset to keep the saved value. |

Pass `portfolios`, `pieces_per_card`, or both. An entry takes an optional `track`, an optional `url` or `path`, and an optional `pieces` list of `{title, url, tags}`.

Returns `profile_path`, `resume_tracks`, `portfolio_configured`, `portfolio_sources`, `portfolio_pieces_per_card`, and `portfolio_guidance`. When the profile has no portfolio, `portfolio_guidance` states what to ask the user for.

### `run_sweep`

Starts the five-stage pipeline and returns deterministic keyword-overlap scores. It doesn't invoke LLM judgment.

| Parameter | Type | Default | Description |
|:----------|:-----|:--------|:------------|
| `profile_path` | string | `null` | Path to the profile YAML. When omitted, Sweepy uses the last saved profile, then the newest profile in `profiles/`, then the first conventional profile on disk: `profiles/custom_profile.yaml`, `profiles/paralegal_nyc.yaml`, or `config.sample.yaml`. |
| `deduplicate` | boolean | `true` | Merges repeated URLs and matching postings from different boards for this run. |
| `include_seen` | boolean | `false` | Reports postings from earlier sweeps and refreshes their history. |
| `include_dead` | boolean | `false` | Re-checks postings confirmed dead in the last day. |
| `wait_seconds` | integer | `45` | Longest blocking wait before the call returns progress. Clamped to the range 0 to 600. |
| `timestamp` | string | `null` | The user's local time for the report filenames, as `YYYY-MM-DD-HHMMSS` or ISO 8601. An assistant passes the time it already knows from the conversation, which stamps each report with the user's clock instead of the server's. |

A live sweep often runs longer than a client timeout. The pipeline handles that gap by running on a background thread. A call that returns `sweep_status: "running"` includes a `job_id`. Pass that id to `get_sweep_status` until the status reads `completed`.

A second call with the same profile and flags attaches to the running job instead of starting another. The server process must stay running. Sweep job ids live in memory. A restart clears them.

Returns one of three payloads:

- Running: `sweep_status`, `job_id`, `progress` with `step`, `total`, and `label`, plus `elapsed_seconds`, `debug_log`, and `message`.
- Completed: `sweep_status`, `job_id`, `discovered_count`, `new_count`, `previously_seen_count`, `active_count`, `top_match`, `top_roles`, `reports`, `job_ids`, `card_count`, `assessed_count`, `assessment_mode`, `assessment_required`, `skipped_sources`, `refusals`, `routing`, `elapsed_seconds`, `debug_log`, and `message`. `top_roles` holds the first five roles.
- Failed: `status: "error"`, `message`, `job_id`, and `sweep_status: "failed"`.

A missing or unreadable profile path fails before a job starts. That error has no `job_id`.

When every discovered posting is a repeat, `previously_seen_count` reports the total and `active_count` reports zero. Call `run_sweep` with `include_seen` set to `true` to review them.

An MCP sweep writes the same artifact names as the command line and adds an `mcp` marker, as in `results/alex_rivera_paralegal_mcp_2026-10-27-223115.pdf` and its matching `.csv` and `.json` files. A CLI or wizard run writes the name without the marker, so the folder shows which path produced each report. Pass `timestamp` to stamp the files with the user's own date and time. Without it, Sweepy reads the clock from the profile's `export.timezone`.

The wizard, the CLI, and `run_sweep` all call `run_sweep_pipeline`, so they write the same files from one ranked list. The PDF caps at `report_limit` and states the full count on page one. The CSV and JSON keep every role in the same order. A sweep with no matches still writes each requested format.

### `get_sweep_status`

Waits on a sweep that `run_sweep` started and reports its progress.

| Parameter | Type | Default | Description |
|:----------|:-----|:--------|:------------|
| `job_id` | string | `null` | Sweep id from `run_sweep`. Defaults to the most recent job. |
| `wait_seconds` | integer | `45` | Longest blocking wait before the call returns progress. Clamped to the range 0 to 600. |

Each response returns the same fields as the matching `run_sweep` result. A missing or unknown `job_id` returns an error that points back to `run_sweep`.

A finished sweep also loads its cards into the live session, so `get_jobs`, `submit_judgments`, and `render_report` work once the status reads `completed`.

### `get_jobs`

Returns the card records held in the current session, ranked by keyword overlap or submitted match score.

| Parameter | Type | Default | Description |
|:----------|:-----|:--------|:------------|
| `profile_stem` | string | `null` | Profile identifier used to load a saved session, such as `alex_rivera_paralegal`. |
| `results_dir` | string | `"results"` | Folder that holds `report_session.json`. |
| `limit` | integer | `null` | Number of cards to return. Omit it to return every card. Sweepy enforces a minimum of one. |
| `needs_description` | boolean | `null` | `true` returns only cards with no posting body. `false` returns only cards with a posting body. |

Returns `count`, `session_count`, `needs_description_count`, `jobs`, and the resume documents for the active profile. While a sweep runs, the payload adds `sweep_status`, `running_job_id`, `progress`, and a `message` that warns the cards predate that sweep.

A card priced in a currency other than the profile's own also carries `converted_currency`, `converted_min_amount`, `converted_max_amount`, `converted_period`, `fx_rate`, `fx_as_of`, and `converted_comp`. `min_amount`, `max_amount`, and `currency` stay exactly as the posting printed them, so the converted figure is a display layer and never a filter.

#### Resume documents

`resume_documents` lists one entry per resume file. Each entry reports `path`, the `tracks` that use that file, and `text`, the parsed document. Tracks that share a file share one entry, so Sweepy never repeats the text. The payload also reports `resume_default_path`, `resume_configured`, and `resume_guidance`.

Your assistant judges that text. The profile's `must_have_skills` and `synonyms` only drive the deterministic keyword pass. Scoring from them measures the YAML instead of the candidate.

The assistant reads the file the way a recruiter reads it. It weighs transferable skills, scope, seniority, domain, tools, and the outcome behind each bullet. Then it scores the file the way the posting's applicant tracking system (ATS) parses it:

- A term in a standard `Experience` or `Skills` section counts as evidence.
- The same term inside a table, header, footer, image, or two-column sidebar may never reach a person, so it weighs less.
- The assistant states the ATS family when the apply link reveals it, such as Workday, Greenhouse, Lever, Ashby, iCIMS, Taleo, Workable, or SmartRecruiters.
- Whatever a parser would lose goes in `concerns` on that card.

A missing or unreadable file returns empty `text` and no error. The path still appears, so the assistant can report the problem.

### `submit_judgments`

Merges an assistant's assessment into one card or a whole batch. Only non-null fields change.

| Parameter | Type | Default | Description |
|:----------|:-----|:--------|:------------|
| `job_id` | string | `null` | Stable card id from `run_sweep` or `get_jobs`. Required unless you pass `judgments`. |
| `match_pct` | integer | `null` | Match percentage from 0 to 100. Read `resume_documents` first, then score the parsed file the way the posting's ATS parses it. Supplying it changes the card label to `MATCH`. |
| `resume_track` | string | `null` | Resume track to display on the card. |
| `resume_color` | string | `null` | Badge color for that track. |
| `domain` | string | `null` | Role domain shown on the card. |
| `summary` | string | `null` | Card summary text. |
| `requirements` | string | `null` | Requirements text. |
| `alignment` | string | `null` | Note that connects the resume evidence to the role. |
| `concerns` | string | `null` | What works against the candidate. Name unmet requirements, tenure gaps, domain mismatches, on-site expectations, pay below the floor, or content that a parser would lose. |
| `has_extended_response` | boolean | `null` | Flags a posting that requires written answers. |
| `app_format` | string | `null` | App format, such as a portal or an email. |
| `comp` | string | `null` | Compensation line. |
| `benefits` | string | `null` | Benefits line. |
| `page_theme` | string | `null` | Card theme override. |
| `portfolio_fit` | integer | `null` | Portfolio score from 0 to 100. The card prints it as `PORTFOLIO FIT`. |
| `portfolio_highlight` | string | `null` | Names the pieces to send with this application. A card without one lists the pieces saved on the profile. |
| `description` | string | `null` | Posting body read from the card's URL, for a card the sweep couldn't parse. |
| `judgments` | array | `null` | List of judgment objects, each with a `job_id` plus any field preceding. Don't combine it with `job_id`. |

Score the document, not the profile. `get_jobs` returns the parsed resume text in `resume_documents`, while `must_have_skills` and `synonyms` only feed the deterministic pass. Record whatever a parser would lose in `concerns`, such as skills set inside a sidebar graphic.

Returns the merged card as `job`. A batch returns `applied`, `jobs`, and `rejected`, where `rejected` names any entry whose id is missing from the session.

### `import_jobs`

Adds roles that independent research found and verified. Sweepy doesn't confirm them by default.

| Parameter | Type | Default | Description |
|:----------|:-----|:--------|:------------|
| `jobs_json` | string | Required | JSON array of card records. |
| `validate` | boolean | `false` | Runs each URL through the link checker before import. |

Returns `imported` and `skipped`. A rate limit or bot-protection response counts as unverified, so it doesn't prove a posting is dead.

### `render_report`

Renders the cards PDF from the current session.

| Parameter | Type | Default | Description |
|:----------|:-----|:--------|:------------|
| `profile_stem` | string | `null` | Profile identifier used to load a saved session. |
| `results_dir` | string | `"results"` | Folder for the default output and the saved session. |
| `output_filename` | string | `null` | Explicit PDF path. It must stay inside the workspace. An empty value writes `{profile_stem}_mcp_{YYYY-MM-DD-HHMMSS}.pdf` into `results_dir`. That name matches the command line's dated names and adds an `mcp` marker. |
| `playbook` | string | `""` | Plain-text strategy note. Sweepy escapes `&` and angle brackets, and it renders `**bold**` as bold. Newlines become line breaks. Sweepy saves the text with the session, so a later call without it reuses the saved text. An empty value with no saved text generates a deterministic playbook. |
| `timestamp` | string | `null` | The user's local time for the default filename, as `YYYY-MM-DD-HHMMSS` or ISO 8601. It applies only when `output_filename` is empty. |

Returns `pdf_report`, `pages`, `card_count`, `pdf_cards`, `pdf_limit`, and `playbook_saved`. `card_count` counts every card in the session. `pdf_cards` counts the cards the PDF printed, and `pdf_limit` reports the bound from `report_limit`.

Profiles default to `report.assessment: "agent"`, which blocks the render while any card has only keyword overlap. The error lists `unassessed_job_ids` and `unassessed_titles` so the assistant knows what to judge. Set `report.assessment: "keyword"` to allow mixed reports, or `SWEEPY_REQUIRE_JUDGMENTS=1` to apply the gate to every profile and to `export_report`.

## Results and history tools

### `get_results`

Reads the latest sweep JSON from disk. It never re-runs discovery or scoring.

| Parameter | Type | Default | Description |
|:----------|:-----|:--------|:------------|
| `profile_stem` | string | `null` | Profile identifier that filters the result files. Omit it to read the newest result file. |
| `results_dir` | string | `"results"` | Folder that holds the result files. |
| `limit` | integer | `10` | Number of top roles to return. Clamped to the range 1 to 100. |

Returns `result_file`, `pdf_report`, `csv_report`, `total_roles`, and `top_roles`. Each role contains `title`, `company`, `location`, `match_score`, `match_kind`, `resume_track`, `domain`, `url`, and `playbook`.

Scores labeled `KEYWORD OVERLAP` are deterministic first-pass values. Use `get_jobs` and `submit_judgments` before you present them as matches.

### `export_report`

Rebuilds report files from an existing sweep JSON.

| Parameter | Type | Default | Description |
|:----------|:-----|:--------|:------------|
| `json_source` | string | `null` | Path to the sweep JSON. It takes priority over `profile_stem`. |
| `profile_stem` | string | `null` | Profile identifier used to find the latest matching JSON. |
| `results_dir` | string | `"results"` | Folder that holds the result files. |
| `formats` | string array | `["pdf"]` | Output formats: `pdf`, `png`, `csv`, or `json`. |
| `candidate_name` | string | `"Job Seeker"` | Name in the PDF header. |
| `output_dir` | string | `null` | Output folder. Defaults to the folder that contains the source JSON. |
| `job_tracking` | boolean | `null` | Add the job-tracking columns to a CSV export. Leave unset to follow the profile's `export.tracking` setting. |

Returns `source_file`, `roles_exported`, `pdf_cards`, `pdf_limit`, `generated`, and `errors`. The `generated` object holds `pdf`, `pdf_pages`, `png`, `csv`, `csv_rows`, and `json` when the request includes those formats. `pdf_cards` counts the cards the PDF printed and `pdf_limit` names the bound from `report_limit`. A PNG request renders the PDF first. JSON output writes `{stem}_export.json`, so it never overwrites the sweep file that feeds it. The tool reads `profiles/<stem>.yaml`. The PDF repeats the sweep's masthead, portfolio routing, and cap. A capped PDF states its own limit on page one, and the CSV keeps every row.

### `clear_history`

Forgets reported postings so the next sweep can report them again.

| Parameter | Type | Default | Description |
|:----------|:-----|:--------|:------------|
| `profile_path` | string | `null` | Path to the profile YAML. |
| `profile_stem` | string | `null` | Profile identifier, such as `alex_rivera_paralegal`. |

Returns `scope`, `cleared`, and `remaining`. Histories are per profile. Call the tool with neither parameter after a sweep to clear the profile that sweep used. That fallback reads state from the running server, so pass `profile_path` or `profile_stem` after a restart.

## Search API tool

### `site_search`

Runs the profile's board-scoped `site:` search across ATS hosts. One query against an ATS domain finds postings from employers omitted by directories.

| Parameter | Type | Default | Description |
|:----------|:-----|:--------|:------------|
| `titles` | string | `""` | Comma-separated titles. Empty uses the profile's own titles. |
| `location` | string | `""` | Place to include in the query. |
| `hosts` | string | `""` | Comma-separated hosts: `greenhouse`, `lever`, `ashby`, `recruitee`, `personio`, `workday`, `rippling`. Empty queries all of them. |
| `limit` | integer | `50` | Maximum postings to return. |

Returns `postings`, `queries_spent`, `cache_hits`, `providers`, and `notes`. The tool is read-only: nothing enters the session until you pass what you verified to `import_jobs`.

It needs a search key in the operating system's secret store, configured through `Sweepy's Toolbox → Set up API search`. Without one the tool returns `configured: false` and names the fallback rather than failing, so report that instead of treating it as an error. Sweepy stores the key with DPAPI on Windows, Keychain on macOS, and Secret Service on Linux, and never writes it to a profile. `SWEEPY_BRAVE_KEY`, `SWEEPY_TAVILY_KEY`, or `SWEEPY_SEARXNG_URL` in the environment take precedence over the store.

The tool calls the provider the profile names, and `providers` in the answer says which one answered. A self-hosted SearXNG needs no key: the profile keeps its base URL, so `configured` is true for that provider without anything in the secret store.

Report `queries_spent` when you relay the result: a Brave key carries $20 of monthly credit, a Tavily key 1,000 credits without a card, and a self-hosted SearXNG answers for free.

## Document conversion tools

### `convert_document`

Converts `.docx`, `.doc`, `.txt`, `.md`, or `.pdf` to PDF. A PDF source passes through unchanged. Legacy `.doc` files need Microsoft Word.

| Parameter | Type | Default | Description |
|:----------|:-----|:--------|:------------|
| `document_path` | string | Required | Path to the file to convert. |
| `pdf_path` | string | `null` | Output path. Defaults to the source folder. |

Returns `pdf_path` and `source_path`.

### `convert_docx`

Converts a DOCX resume to PDF with `python-docx` and `reportlab`. When Microsoft Word is available, it falls back to `docx2pdf`.

| Parameter | Type | Default | Description |
|:----------|:-----|:--------|:------------|
| `docx_path` | string | Required | Path to the `.docx` file. |
| `pdf_path` | string | `null` | Output path. Defaults to the DOCX folder. |

Returns `pdf_path`.

## Write paths

Tools that write keep their output inside the Sweepy folder. A target outside that folder fails until you set `SWEEPY_ALLOW_EXTERNAL_WRITES` to `1`. Reads accept any path the process can open.
