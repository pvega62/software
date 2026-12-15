# Setting up Sweepy

> Set up your search profile using a YAML config file or the interactive setup wizard.

You've installed Sweepy. Now you need a profile. This guide builds that profile and starts your first sweep.

A configuration profile sets your target location, the job titles to search for, and the resume to score those jobs against.

A profile is a small text file in YAML format. YAML, which rhymes with camel, organizes data with indentation, colons, and line breaks. You don't need to write code: if you can read a grocery list, you can read YAML.

## Option A: Run the interactive setup wizard

The setup wizard creates a working profile from plain answers. It opens the search launchpad before the questionnaire and writes the configuration file for you.

Run this command:

```powershell title="Terminal"
sweepy --setup
```

The wizard prints its banner, then the launchpad. The status line under the tiles shows the loaded profile, such as `Current profile: Alex Rivera  /  4 titles  /  Ready`. With nothing loaded yet, it reads `Current profile: none loaded  /  build one to start`.

The launchpad shows six tiles. **Start Sweep** runs the loaded profile. **Load Profile** opens a saved search. **Build Profile** starts a new search and asks plain-English questions. **Sweep Settings** controls ranking, cards, pay currency, and history. **Sweepy's Toolbox** holds profile editing, engine management, aggregator management, the API-search key, the console output detail, the debug toggle, help, recent logs, document conversion, and updates. **Exit Sweepy** saves your changes and closes the wizard.

The [command reference](https://pvega62.github.io/software/docs/sweepy/reference/cli-reference.md) lists the flags behind each entry.

Here's the terminal output from Alex's first wizard session, which takes the **Build Profile** path:

```powershell title="Launchpad"
╭────────────────────────────────────────────────────────────────────────────╮
│  SWEEPY  /  SEARCH LAUNCHPAD                                               │
├────────────────────────────────────────────────────────────────────────────┤
│  ╭────────────────────────────────╮   ╭────────────────────────────────╮   │
│  │ 01  START SWEEP                │   │ 04  BUILD PROFILE              │   │
│  │ Run your job search now        │   │ Set up your job search         │   │
│  ╰────────────────────────────────╯   ╰────────────────────────────────╯   │
│  ╭────────────────────────────────╮   ╭────────────────────────────────╮   │
│  │ 02  LOAD PROFILE               │   │ 05  SWEEP SETTINGS             │   │
│  │ Open a search you saved        │   │ Ranking, cards, tracking       │   │
│  ╰────────────────────────────────╯   ╰────────────────────────────────╯   │
│  ╭────────────────────────────────╮   ╭────────────────────────────────╮   │
│  │ 03  SWEEPY'S TOOLBOX           │   │ 06  EXIT SWEEPY                │   │
│  │ Edit profile, logs, help       │   │ Save changes and close         │   │
│  ╰────────────────────────────────╯   ╰────────────────────────────────╯   │
├────────────────────────────────────────────────────────────────────────────┤
│  Current profile: none loaded  /  build one to start                       │
│  ↑ ↓ ← → navigate   Enter select   Esc exit                                │
╰────────────────────────────────────────────────────────────────────────────╯
```
```powershell title="Profile questions"
Selected: 04  BUILD PROFILE

What is your name? Alex Rivera
What job titles are you looking for?
  (Separate multiple titles with a comma)
  > Paralegal, Legal Assistant, Litigation Support Specialist, Legal Secretary

Where do you want to work? (City, Country, or City, State): New York, NY

ZIP or postal code for your search area? (Leave blank to skip): 10032

How far from 10032 should the search reach, in miles? (Leave blank to search the city alone): 25

Do you want to see remote-only roles? (yes/no): no

Do you want to include hybrid roles? (yes/no): yes

What is the path to your resume PDF?
  Hint: In File Explorer, select the file and press Ctrl+Shift+C (Windows 11); on older Windows, Shift+right-click and pick Copy as path.
  > Alex_Rivera_Resume.pdf

What is your minimum target salary? (Leave blank to skip): 65000

Which boards do you want to search? Employer boards, national boards, and downloaded engines are grouped.
  ── jobspy · built in ──
  ● LinkedIn  [jobspy · built in]
  ● Indeed  [jobspy · built in]
  ● Glassdoor  [jobspy · built in]
  ● ZipRecruiter  [jobspy · built in]
  ○ Google Jobs  [jobspy · built in]
  ○ Bayt  [jobspy · built in]
  ○ Naukri  [jobspy · built in]
  ○ BDJobs  [jobspy · built in]
  ── ats · built in ──
  ● Greenhouse  [ats · built in]
  ● Ashby  [ats · built in]
  ● Lever  [ats · built in]
  ● Workable  [ats · built in]
  ● Workday  [ats · built in]
  ● SmartRecruiters  [ats · built in]
  ● Personio  [ats · built in]
  ● Recruitee  [ats · built in]
  ● Rippling  [ats · built in]
  ● Built In NYC  [ats · built in]
  ● Computrabajo  [ats · built in]
  ○ Locale boards  [ats · built in]
  ── free_api · built in ──
  ○ Remotive  [free_api · built in]
  ○ RemoteOK  [free_api · built in]
  ○ Arbeitnow  [free_api · built in]
  ○ Jobicy  [free_api · built in]
  ○ Himalayas  [free_api · built in]
  ○ Working Nomads  [free_api · built in]
  ── keyed_api · built in ──
  ○ Adzuna  [keyed_api · built in]
  ○ Jooble  [keyed_api · built in]
  ○ USAJobs  [keyed_api · built in]
  ○ Findwork  [keyed_api · built in]

Do you want to add custom platforms or ATS domains? (yes/no): yes

Enter custom platform names and domains (format: Name:domain.com, comma-separated):
  e.g. SmartRecruiters:smartrecruiters.com, Breezy HR:breezy.hr
  > SmartRecruiters:smartrecruiters.com, Breezy HR:breezy.hr

Enter must-have skills or keywords to prioritize (comma-separated, leave blank to extract from resume): Westlaw, LexisNexis, e-discovery, Contract Review, Legal Research

What export formats do you want?
  [x] PDF Report
  [x] CSV Spreadsheet
  [ ] JSON Data

Add job-tracking columns to the CSV? (date applied, status, interview stage, offer, follow-up date, contact, notes): (yes/no): yes

Do you want to configure multiple resume tracks (e.g. Tech Writer vs UX Writer)? (yes/no): no

Do you have a portfolio, writing samples, or case studies to submit with applications? (yes/no): no

Enable debug logging? (Logs are saved under logs/ in the application directory): (yes/no): no

What would you like to do?
  1. Submit profile
  2. Edit an answer
  3. Toggle job tracking columns
  4. Manage job engines
  5. Adjust engine performance
  6. Download job engines
  7. Convert a document to PDF (bonus)
  8. Show help
  9. Show recent logs
  10. Start over
```

The picker lists the boards Sweepy can search, grouped under the engine that reads each one. A group per optional engine follows the built-in four.

![Wizard board picker listing the jobspy, ats, free_api, and keyed_api groups, with the jobspy feeds and the ats readers checked by default](./screenshots/sweepy-12-board-picker.png)

:::tip
Re-run `sweepy --setup` at any time to create a new profile or edit an existing one. The wizard writes to the file it names and leaves your other profiles alone.

To skip the launchpad and edit a saved profile straight away, pass the `--profile` flag:

```powershell title="Terminal"
sweepy --setup --profile profiles/paralegal_nyc.yaml
```

:::

## Option B: Edit the config file manually

To type your settings directly, copy the sample template and open it in a plain-text editor such as Notepad or VS Code. Avoid word processors, which replace straight quotes with curly quotes and break YAML.

**Windows**

```powershell title="Terminal"
copy config.sample.yaml profiles\alex_rivera_paralegal.yaml
notepad profiles\alex_rivera_paralegal.yaml
```

**macOS / Linux**

```bash title="Terminal"
cp config.sample.yaml profiles/alex_rivera_paralegal.yaml
open profiles/alex_rivera_paralegal.yaml    # macOS
# or: nano profiles/alex_rivera_paralegal.yaml   # Linux
```

### Alex's profile

The wizard writes this file to `profiles/alex_rivera_paralegal.yaml`. Lines that start with `#` are comments: they explain each setting, and Sweepy ignores them. Sweepy fills in a default for any section or setting you leave out.

```yaml title="profiles/alex_rivera_paralegal.yaml"
# ─────────────────────────────────────────────────
# Sweepy — Alex's Paralegal Profile
# ─────────────────────────────────────────────────

# Your name (appears in the PDF report header)
name: "Alex Rivera"

# ─── Job Search Settings ──────────────────────────
search:
  # List every job title you want to find.
  # The engine searches for ALL of these titles simultaneously.
  titles:
    - "Paralegal"
    - "Legal Assistant"
    - "Litigation Support Specialist"
    - "Legal Secretary"

  # Your target city and state.
  location: "New York, NY"

  # Set to true to ONLY see remote roles.
  # Set to false to see remote, hybrid, and on-site roles.
  remote_only: false

  # Set to false to exclude hybrid positions.
  include_hybrid: true

  # Minimum annual salary filter (optional).
  # Leave as 0 or remove this line to skip salary filtering.
  min_salary: 65000

# ─── Resume Settings ─────────────────────────────
resume:
  # The full path to your resume PDF on your computer.
  # On Windows, use double backslashes (\\) or forward slashes (/).
  path: "Alex_Rivera_Resume.pdf"

  # Must-have skills to prioritize for the match percentage.
  must_have_skills:
    - "Westlaw"
    - "LexisNexis"
    - "e-discovery"
    - "Contract Review"
    - "Legal Research"

  # How heavily to weigh keyword matches when scoring roles.
  # 1.0 = standard weight. Increase to 2.0 if you want
  # exact skill matches to dominate the score.
  keywords_weight: 1.5

# ─── Source Settings ──────────────────────────────
# The wizard writes `sources`, which names the engines and the boards.
sources:
  enabled: [jobspy, ats]
  seed_lists:
    enabled: false
  routing:
    enabled: true

  jobspy:
    sites: [linkedin, indeed, glassdoor, zip_recruiter]
    request_delay_seconds: 1
    fetch_descriptions: false

  greenhouse:
    enabled: true
    boards: []           # e.g. ["relativity", "rocketlawyer"]; empty requires seed_lists.enabled: true
  ashby:
    enabled: true
    orgs: []
  lever:
    enabled: true
    companies: []
  workable:
    enabled: true
    slugs: []
  smartrecruiters:
    enabled: true
    slugs: []
  workday:
    enabled: true
    boards: []           # empty reads the 36 verified seeds

# Optional: extra domains Sweepy has no reader for.
platforms:
  custom:
    - name: "Dice"
      domain: "dice.com"
      enabled: true
    - name: "Breezy HR"
      domain: "breezy.hr"
      enabled: true

# ─── Export Settings ──────────────────────────────
export:
  # Comma-separated list of output formats.
  # Options: pdf, csv, json
  format: "pdf,csv"

  # Where to save the output files.
  # The engine creates this folder if it does not exist.
  output_dir: "results"
```

:::caution
**On Windows:** use double backslashes (`\\`) or forward slashes (`/`) in YAML paths. One backslash (`\`) breaks YAML formatting.

✅ Correct: `"C:\\Users\\Alex\\Documents\\resume.pdf"` or `"C:/Users/Alex/Documents/resume.pdf"`

❌ Incorrect: `"C:\Users\Alex\Documents\resume.pdf"`
:::

## Using preset profiles

Sweepy includes ready-to-use profile presets in the `profiles/` folder. These eight cover common searches, and one template covers any career:

| File | Career path | What it searches |
|:-----|:------------|:-----------------|
| `paralegal_nyc.yaml` | Legal | Paralegal, Legal Assistant, Litigation Support Specialist, Legal Secretary |
| `frontend_developer.yaml` | Software engineering | Front End Developer, React Developer, UI Engineer |
| `tech_writer.yaml` | Technical writing | 23 titles, from Technical Writer to Localization Manager |
| `healthcare.yaml` | Healthcare | Sector 29 with nine titles and 52 recognized role names |
| `retail.yaml` | Retail | Sector 41 with eight titles and 45 recognized role names |
| `warehouse_ops.yaml` | Logistics | Sector 53 with seven titles and 37 recognized role names |
| `london.yaml` | Sales in Britain | Sector 41, `London, UK`, with the British local titles |
| `k_jenkins_teacher.yaml` | Education | Teacher |
| `template_custom.yaml` | Any career | Sample titles you swap out. Each setting has a comment. |

To use a preset, pass its filename when you run a sweep:

```powershell title="Terminal"
sweepy --profile profiles/frontend_developer.yaml
```

:::tip
You can create as many profiles as you want. Store a different one for each job title variation or city you target. Switch between them instantly using the `--profile` flag.
:::

## Sweepy's Toolbox

Two entries in the toolbox change how much Sweepy spends and how much it prints.

**Set up API search** stores a search-provider key so Sweepy can look for postings on job-board domains that no directory lists. The wizard asks for the provider, takes the key in a hidden prompt, spends one live query validating it, and only then stores it in your operating system's secret store. It never writes the key into the profile. The last question is the cadence, shown with its cost:

```text
How often should each job board be checked?
  > Every sweep      all 7 boards each run   ~84 queries/sweep, ~2,520/month
    Weekly rotation  ~1 board each run       ~12 queries/sweep,   ~360/month
    Custom interval  every N days            shown once N is entered
```

Pick the cadence you can pay for. A weekly rotation on a daily profile checks every board inside a week for about a seventh of the queries. `sweepy --forget-search-key` deletes the stored key.

**Sweep output detail** sets how much a sweep prints. `Grouped` writes the stage headers and one line for the sources that returned nothing, `Verbose` writes one line per source, board, and link, and `Quiet` writes the stage headers and the closing block only. The same choice is available per run as `--verbose-sources` or `-q`.

## Option C: Automate with the Antigravity desktop app

Google Antigravity is a free desktop app for AI agents. It connects to Sweepy using the Model Context Protocol (MCP). This setup lets you search for jobs in chat without opening a terminal.

### Why run Sweepy through MCP?

* **Analyze qualifications.** Gemini reads entire job descriptions and names missing skills, where a terminal run matches exact keywords.
* **Use your included quota.** Runs spend your standard Google Account allowance in Antigravity, so you skip third-party API subscriptions.
* **Drive searches from chat.** Describe target roles in a conversational prompt, and Antigravity builds the profile and the final PDF report.

### Method comparison

| Feature | Option A (wizard) | Option B (manual YAML) | Option C (Antigravity MCP) |
| :--- | :--- | :--- | :--- |
| **Interface** | Terminal CLI | Text editor | Desktop GUI chat canvas |
| **Profile setup** | Guided questionnaire | Manual file editing | Prompt or `/sweepy` slash command |
| **Scoring method** | Keyword overlap | Keyword overlap | Semantic qualification matching |
| **External LLM cost** | None | None | None (uses Google Account quota) |
| **Prerequisites** | Python runtime | Python runtime | Python runtime + Antigravity desktop |

### Quick setup

Setting up Sweepy in Antigravity requires two pieces: the MCP server for search tools and the skill for the `/sweepy` shortcut.

:::note[Downloading Antigravity]
Download the latest version of Antigravity from the official [Antigravity page](https://antigravity.google).
:::

#### Method 1: Ask the agent

Open the Antigravity desktop app, start a chat, and send this prompt:

> *"Set up Sweepy for me: register its local MCP server running `python <PATH_TO_SWEEPY>/server.py` and install the skill from `<PATH_TO_SWEEPY>/skills/sweepy`."*

Antigravity writes the config and adds the skill files to your system.

#### Method 2: Manual setup

Follow these steps to configure the app yourself:

1. **Add the MCP server**:
   - In Antigravity desktop, open **Settings** (gear icon) > **MCP Servers**.
   - Add the Sweepy server:
     - **Name**: `sweepy`
     - **Command**: `python`
     - **Arguments**: `["<PATH_TO_SWEEPY>/server.py"]`

2. **Install the skill.** The skill file enables the `/sweepy` menu shortcut.
   - Open your computer's skills folder:
     - **Windows**. Press <kbd>Win</kbd>+<kbd>R</kbd>, then enter `%USERPROFILE%\.gemini\config\skills`.
     - **macOS**. In Finder, press <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>G</kbd>, then enter `~/.gemini/config/skills`.
   - Copy the `sweepy` folder from `sweepy/skills/sweepy` directly into that `skills` directory.
   - Restart the Antigravity desktop app.

3. **Run your search.** Type `/sweepy` in the chat, or ask directly:
   > *"Create a profile from my resume at `C:/path/to/resume.pdf` searching for Remote Paralegal roles, and run my first sweep."*

To configure other clients such as VS Code, read the [MCP integration reference](https://pvega62.github.io/software/docs/sweepy/reference/mcp-integration.md).

## Check where Sweepy looks for jobs

Sweepy does not require employer seed files. A profile can name Greenhouse, Ashby, Lever, Workable, SmartRecruiters, Workday, Personio, Recruitee, or Rippling board ids directly. Set `sources.seed_lists.enabled: true` to add the optional curated lists. New profiles use JobSpy and national boards available for the search country.

Optional engines add boards. HireHunt, OpenRoles, and JobDrop each need a download. OpenRoles requires a company list before it runs, and JobDrop conflicts with JobSpy's dependency pin. The setup wizard's **Download job engines** option installs them.

A profile outside the United States can use 24 national boards, 18 Computrabajo sites, and the Adzuna index for 19 countries. Sweepy routes each source only to markets it serves. You can enable Computrabajo or keyed feeds when they fit your search.

The [sources and platforms](https://pvega62.github.io/software/docs/sweepy/reference/sources-and-platforms.md) page covers optional engines, seed files, custom platform entries, and compatibility caveats.

Your profile is ready. It's time to [run your first sweep](https://pvega62.github.io/software/docs/sweepy/first-sweep.md).
