# Understanding your results

> Learn to read the PDF report cards, match percentages, posting badges, and CSV export data.

You've run your first sweep and generated your daily report files. This page walks through the data Sweepy found for you.

[Open the sample report](https://github.com/pvega62/sweepy/blob/main/docs/sample_report.pdf) from Alex's paralegal sweep. It shows six matches for one resume track. Use it as a reference to follow along with.

## Reading the PDF reports

Open the PDF file in your `results` folder. Sweepy generates a high-density, 6-card-per-page directory. The engine sorts postings from highest match percentage to lowest.

Each card represents one active job opening. This example shows a card from Alex's paralegal sweep:

```powershell title="Sample job card"
┌────────────────────────────────────────────────────────────────────────┐
│  Rank: #1                                                              │
│  Match: 92% MATCH                                                      │
│  [SUBMIT: Alex_Rivera_Resume]                                          │
│  [STANDARD / QUICK APPLY]                                              │
│                                                                        │
│  Role: Entry-Level Legal Assistant - NY 2027                           │
│  Company: Milbank LLP                                                  │
│  Location: New York City Metropolitan Area                             │
│                                                                        │
│  Overview: Milbank hires entry-level legal assistants into a           │
│  single practice area, handling case files, document                   │
│  productions, docket monitoring, filings, and cite-checking.           │
│  Key Requirements: A four-year college degree required by the          │
│  time employment commences, plus Microsoft Office and Adobe            │
│  Acrobat proficiency.                                                  │
│  Application Tip: The only stated bar is a four-year degree by         │
│  the start date, and Alex earns one in May 2026.                       │
│                                                                        │
│  Comp & Benefits: $63K - $65K  |  Not disclosed                        │
│  Application Format: Standard Application                              │
│  Apply: [Apply on Linkedin Job Board]                                  │
└────────────────────────────────────────────────────────────────────────┘
```

[![Report masthead for Alex's paralegal sweep, followed by the first legal assistant card at 92% match](./sample_report_header.png)](./sample_report_header.png "Open the full-resolution image")

### Match percentage score
The engine parses the job description and compares it with the text extracted from your resume PDF or Word file. Requirement overlap supplies 60% of the score, and keyword overlap supplies the remaining 40%:

- **Requirement overlap** measures the posting's own wording that your resume already shows.
- **Keyword overlap** measures your resume's vocabulary that the posting repeats.

A score of **75%** means the posting and your resume cover most of the same weighted terms for both metrics. A posting term listed as required weighs twice as much as an unlabeled one, and a preferred term weighs half as much.

The card prints `75% KEYWORD OVERLAP` beside the score when a sweep writes it. The label reports the blended score, not the 40% share. A model connected through the Model Context Protocol (MCP) can set its own percentage, and those cards read `75% MATCH` instead. The sample card above shows an agent's label. The [scoring guide](https://pvega62.github.io/software/docs/sweepy/guides/scoring-and-limits.md) covers the full formula.

`get_jobs` returns the parsed text of each resume track in `resume_documents`. The model reads that file instead of your keyword list, then scores it the way an applicant tracking system parses it. A term inside a table, header, image, or sidebar weighs less than the same term in a standard section.

:::tip
Read the score as a ranking signal. A high number reports shared vocabulary. Check the Application Tip line on the card, then judge seniority, scope, and career direction yourself. Compare scores within one report, because `keywords_weight` shifts the scale across profiles.
:::

### The submit badge
The `[SUBMIT: <resume track>]` badge names the resume track Sweepy routed the job to. When your profile defines `resume.tracks`, the engine sends each posting to the track that shares the most terms with it. The badge prints in that track's color. A single-resume profile uses the resume filename as the track name.

### Compensation and benefits
Compensation prints a formatted range when Sweepy finds pay data. Greenhouse metadata, Lever salary ranges, and Ashby compensation tiers supply structured fields. The New York City board, Built In NYC, lists pay on each posting, and Sweepy reads it. Workable doesn't send pay data, so Sweepy pulls the first credible figure from the posting text.

Cards keep the unit the posting used. Hourly roles read `$45 - $55 / hour`, monthly roles read `$8K - $10K / month`, and annual roles read `$85K - $110K`. Sweepy skips numbers tied to bonuses, equity, funding rounds, and stipends. Set `search.salary_from_description: false` in your profile to read structured fields only.

A card priced in another currency also prints the figure in yours, with the date of the exchange rate:

```text title="Converted pay on a card"
Comp & Benefits: CA$95,000 - CA$110,000 / year  ≈ 70K - 81K USD / year @ 2026-12-08  |  Not disclosed
```

`report.currency_conversion` controls it. The target defaults to your profile country's currency, and a profile that writes `target: "USD"` pins it. The converted figure arrives in the CSV and JSON as `converted_currency`, `converted_min_amount`, `converted_max_amount`, `fx_rate`, `fx_as_of`, and `converted_comp`. Rates come from the European Central Bank reference feed through `api.frankfurter.app`, which needs no key, and `data/fx/rates.json` is a committed snapshot so an offline sweep still renders. A pair with no rate keeps its original figure rather than showing an invented one.

[![Cards two through four with match scores, an hourly rate, a salary range, and a card where Sweepy didn't find pay data](./sample_report_cards.png)](./sample_report_cards.png "Open the full-resolution image")

The `search.min_salary` filter compares annual pay. Sweepy converts an hourly rate at 2,080 hours and a monthly rate at 12 months. It then drops any role whose top annual figure stays below `search.min_salary`.

Benefits always read `Not disclosed` without a model. A model connected through MCP writes both lines through `submit_judgments`, and it can supply pay data that the board never published.

### Application tips and the playbook
A card tip and the closing strategy table serve different purposes. Each card prints its own tip, and the report closes with one strategy table.

**Application Tip** prints on every card. The scorer picks the top three terms that the posting and your resume share, then names them in one sentence. When no terms overlap, the tip falls back to a generic instruction.

```text title="Application Tip lines"
Highlight your Litigation Support, document management, court filings experience in your application.
Tailor your cover letter to the core responsibilities listed in the role.
```

A model can replace the line through `submit_judgments` with the `alignment` field.

**Playbook** appears once per report, after the last card on the final page. The heading reads `APPLICATION STRATEGY // DUAL RESUME ROUTING & WORKFLOW PLAYBOOK`. The table groups the amber roles and the slate roles, then states how many roles each resume track covers.

[![The final card and the application strategy playbook, listing six roles by resume track](./sample_report_playbook.png)](./sample_report_playbook.png "Open the full-resolution image")

Through MCP, an assistant can replace that table with its own strategy note. Pass the text to `render_report` as plain prose, and it prints close to what you typed. Ampersands and angle brackets stay the same, while newlines become line breaks and `**bold**` adds emphasis. Sweepy saves the note with the session. A later render keeps it.

### Clickable links
Each card links to the posting itself. A native reader supplies the employer's careers page, while an aggregator supplies the source board. Selecting `[Apply on <platform> Job Board]` opens that page in your browser. Sweepy reads roles natively from ten employer readers, including Greenhouse, Lever, Ashby, Workable, SmartRecruiters, and Workday. The 24 national boards and 18 Computrabajo sites supply their own links. A posting the sweep couldn't read appears in the handoff block as a pre-filled search link for that channel.

## Posting badges and resume tracks

Sweepy scans each posting for extended-response signals and adds a badge to every card. The badge shows how much effort the application requires *before* you open the link.

- **Slate cards** mark standard or quick apply. The application asks for a resume upload and basic contact details. Most take a few minutes.
- **Amber cards** mark extended written responses. The application demands real writing. Expect portfolio samples, a cover letter, or custom essay prompts about the company.

:::tip[Time management strategy]
Use the badges to pace yourself. Submit five to ten Slate applications during a quick 15-minute break. Save the Amber applications for when you have an hour of focused time to write custom responses.
:::

## Using the CSV export

Alongside the PDF, the engine writes a companion CSV file. CSV stands for Comma Separated Values, and the file holds raw tabular data.

The PDF suits reading and opening links. The CSV supports pipeline tracking. Each row contains 48 columns. The card fields, a posting excerpt, and the eight tracking columns make up the set. `export.description_chars` sets the excerpt length at 1,000 characters by default and cuts on a sentence boundary. Set it to `0` for the whole body. The excerpt fits the 2,000-character limit of a Notion cell and reads cleanly in Excel. The `badge`, `match_score`, `min_amount`, `max_amount`, `currency`, `key_matches`, `missing_skills`, and `playbook` columns repeat the values the PDF shows as badges, percentages, pay ranges, and application tips.

### Coverage by format

The sweep ranks roles once and writes that list to every file. A role keeps the same rank, score, title, employer, and link in the PDF, the PNG, the CSV, and the JSON. The count differs, because a PDF with 400 cards is unreadable.

The wizard, the command line, and the MCP `run_sweep` tool all call the same pipeline, so all three write the same files.

- **CSV and JSON list every role.** The rows stay in rank order, 1 to N.
- **The PDF and PNG print the top 24.** `report.max_cards` (24) and `report.max_postings` (300) both bound the page count, and the smaller positive value applies. Set either to `0` to drop that bound.
- **A capped PDF says so on page one.** It reads "This PDF prints the top 24 of 300 roles. The CSV and JSON files list all 300." The coverage line states `24 of 300 Live Links` in the same sentence.
- **An empty sweep still writes every requested file.** The PDF states that no role matched, the CSV keeps its header row, and the JSON keeps `[]`. A sweep that finds nothing new because you saw the roles already behaves the same way.

### Tracking in Microsoft Excel or Google Sheets
The CSV ends with eight tracking columns: `date_applied`, `status`, `interview_stage`, `offer_amount`, `offer_date`, `follow_up_date`, `contact`, and `notes`. Fill them in as your pipeline moves. Double-click the `.csv` file to open it in Excel, or upload it to Google Sheets.

Sweepy reads the previous exports for the same profile and copies your entries into the newest file. A role you marked **Applied** on Monday still reads **Applied** on Friday. Matching runs on the posting link, so a replaced link still matches through the role title, company, and location. Turn the columns off with `export.tracking: false` in the profile, or from **Sweep Settings**.

### Reading pay and dates

- **`currency` names the label Sweepy stored, not the currency the board printed.** The parser reads `$`, `€`, and `£`, plus USD, EUR, GBP, CAD, and AUD. Any other currency falls back to `USD`, so a dirham or naira card may read `USD`.
- **A period used as a thousands separator leaves a blank.** `45.000 €` reads as `45.0`, so the range collapses and `min_amount` stays blank. German, Dutch, Italian, and Portuguese postings write pay that way.
- **The filename clock follows `export.timezone`.** `local` uses the machine, `UTC` pins Coordinated Universal Time, and an IANA name such as `Europe/London` or an offset such as `+01:00` stamps the files with another zone.

[Locale caveats](https://pvega62.github.io/software/docs/sweepy/locale-caveats.md) covers the full routing outside the United States.

### Importing to Notion
Notion appends CSV rows to a full-page database. It never updates existing rows, so import one file and track later changes inside Notion.

To import the CSV into a Notion database:
1. Open your Notion workspace.
2. Create a page and select **Table** or **Board** under **Get started with**.
3. Open the `...` menu on the full-page database, select **Merge with CSV**, then choose your generated file.
4. Map each CSV column to a Notion property. Notion creates a property for every header, and headers that match existing properties fill those instead.

Notion can't build relations, rollups, or formulas from a CSV.

## Your daily sweep

You installed Sweepy and configured your search profile. You also read your first match reports.

You now have everything you need to automate your job search. Run the sweep every morning, then apply to your top matches.

_Good luck._
