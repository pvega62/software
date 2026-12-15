# Sweepy की सेटअप प्रक्रिया

> अपना खोज प्रोफ़ाइल YAML कॉन्फ़िगरेशन फ़ाइल या इंटरैक्टिव सेटअप विजार्ड का उपयोग करके सेट करें।

Sweepy इंस्टॉल हो गया है। अब प्रोफ़ाइल बनाएँ और पहली नौकरी-खोज चलाएँ।

प्रोफ़ाइल खोज का स्थान, पदनाम और उपयोग किया जाने वाला रिज़्यूमे तय करती है।

प्रोफ़ाइल, YAML में लिखी एक छोटी टेक्स्ट फ़ाइल है। YAML इंडेंटेशन और कोलन की मदद से डेटा व्यवस्थित करता है। इसमें कोड लिखने की ज़रूरत नहीं होती; किराने की सूची पढ़ सकते हैं, तो YAML भी पढ़ सकते हैं।

## विकल्प A: इंटरैक्टिव सेटअप विजार्ड को चलाएँ

सेटअप विज़ार्ड आम जवाबों से काम करने योग्य प्रोफ़ाइल बनाता है। सवालों के जवाब देने से पहले, यह खोज लॉन्चपैड खोलता है और कॉन्फ़िगरेशन फ़ाइल तैयार करता है।

इस कमांड को चलाएँ:

```powershell title="Terminal"
sweepy --setup
```

विजार्ड अपना बैनर प्रिंट करता है, फिर लॉन्चपैड (launchpad) प्रदर्शित किया जाता है। टाइल्स (tiles) के नीचे दिखाई देने वाली स्थिति-लाइन (status line) में लोड किए गए प्रोफाइल का विवरण दिया जाता है; उदाहरण के लिए `Current profile: Alex Rivera  /  4 titles  /  Ready`। जब कुछ भी नहीं लोड हुआ होता, तो वहाँ `Current profile: none loaded  /  build one to start` प्रदर्शित होता है।

लॉन्चपैड पर छह टाइलें दिखाई देती हैं।

[कमांड संदर्भ](https://pvega62.github.io/software/hi/docs/sweepy/reference/cli-reference.md) में हर प्रविष्टि के उपलब्ध विकल्प देखें।

नीचे एलेक्स के पहले विज़ार्ड सत्र का टर्मिनल आउटपुट है। इसमें **“Build Profile”** विकल्प चुना गया है:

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
```powershell title="प्रोफ़ाइल प्रश्न"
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

बोर्ड सूची में वे प्लेटफ़ॉर्म शामिल हैं जिन्हें Sweepy खोज सकता है। सूची इन्हें पढ़ने वाले इंजन के अनुसार समूहित करती है और वैकल्पिक इंजन भी दिखाती है।

![“विजार्ड बोर्ड पिकर” (Wizard Board Picker), “जॉबस्पाई” (JobSpy), “एटीएस” (ATS), “फ्री_एपीआई” (Free_API) एवं “कीड_एपीआई” (Keyed_API) समूहों की सूची प्रदर्शित कर रहा है; “जॉबस्पाई फीड्स” (JobSpy Feeds) एवं “एटीएस रीडर्स” (ATS Readers) डिफ़ॉल्ट रूप से चेक किए गए हैं।](./screenshots/sweepy-12-board-picker.png)

:::tip
नया प्रोफ़ाइल बनाने या मौजूदा प्रोफ़ाइल संपादित करने के लिए `sweepy --setup` फिर चलाएँ। विज़ार्ड केवल चुनी गई फ़ाइल में बदलाव करता है; दूसरे प्रोफ़ाइलों पर इसका असर नहीं पड़ता।

लॉन्चपैड छोड़े बिना किसी सहेजे गए प्रोफ़ाइल को सीधे संपादित करने के लिए `--profile` विकल्प दें:

```powershell title="Terminal"
sweepy --setup --profile profiles/paralegal_nyc.yaml
```

:::

## विकल्प बी: कॉन्फ़िगरेशन फ़ाइल को मैन्युअल रूप से संपादित करें

अपनी सेटिंग्स को सीधे टाइप करने के लिए, नमूना टेम्पलेट की कॉपी करें और इसे नोटपैड या VS Code जैसे सादे-पाठ संपादक (plain-text editor) में खोलें। वर्ड प्रोसेसर (word processor) का उपयोग न करें, क्योंकि वे सीधे उद्धरण चिह्न (“”) को घुमावदार उद्धरण चिह्न (“”) से बदल देते हैं एवं YAML को भी खराब कर देते हैं।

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

### एलेक्स का प्रोफाइल

विजार्ड इस फ़ाइल को `profiles/alex_rivera_paralegal.yaml` पर लिखता है। वे पंक्तियाँ जो `#` से शुरू होती हैं, कमेंट हैं; वे प्रत्येक सेटिंग की व्याख्या करती हैं, और स्वीपी (Sweepy) उन्हें नज़रअंदाज़ कर देता है। यदि आप किसी भी खंड या सेटिंग को छोड़ देते हैं, तो स्वीपी उसके लिए डिफ़ॉल्ट मान भर देता है।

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
**विंडोज पर:** YAML में पथों (paths) में डबल बैकस्लैश (`\\`) या फॉरवर्ड स्लैश (`/`) का उपयोग करें। एक बैकस्लैश (`\`) YAML के फॉर्मेटिंग को बिगाड़ देता है।

✅ सही: `"C:\\Users\\Alex\\Documents\\resume.pdf"` या `"C:/Users/Alex/Documents/resume.pdf"`

❌ गलत: `"C:\Users\Alex\Documents\resume.pdf"`
:::

## प्रीसेट प्रोफाइलों का उपयोग करना

`profiles/` फ़ोल्डर में प्रोफ़ाइल सेटअप्स (profile presets) उपलब्ध हैं, जिनका तुरंत उपयोग किया जा सकता है। ये आठ प्रोफ़ाइल सामान्य खोजों को कवर करते हैं, और एक टेम्पलेट किसी भी प्रकार के करियर के लिए उपयोग में आ सकता है।

| फ़ाइल | करियर पथ | यह क्या खोजता है? |
|:-----|:------------|:-----------------|
| `paralegal_nyc.yaml` | कानूनी | पैरालीगल (Paralegal), कानूनी सहायक (Legal Assistant), मुकदमा सहायता विशेषज्ञ (Litigation Support Specialist), कानूनी सचिव (Legal Secretary) |
| `frontend_developer.yaml` | सॉफ्टवेयर इंजीनियरिंग | फ्रंट एंड डेवलपर (Front End Developer), रिएक्ट डेवलपर (React Developer), यूआई इंजीनियर (UI Engineer) |
| `tech_writer.yaml` | तकनीकी लेखन | 23 शीर्षक, जैसे तकनीकी लेखक (Technical Writer) से लेकर स्थानीयकरण प्रबंधक (Localization Manager) तक |
| `healthcare.yaml` | स्वास्थ्य सेवा (Healthcare) | “सेक्टर 29” में 9 शीर्षक एवं 52 मान्यता प्राप्त पदनाम |
| `retail.yaml` | खुदरा व्यापार (Retail) | “सेक्टर 41” में 8 शीर्षक एवं 45 मान्यता प्राप्त पदनाम |
| `warehouse_ops.yaml` | लॉजिस्टिक्स (Logistics) | “सेक्टर 53” में 7 शीर्षक एवं 37 मान्यता प्राप्त पदनाम |
| `london.yaml` | ब्रिटेन में बिक्री | क्षेत्र 41, `London, UK`, ब्रिटिश स्थानीय शीर्षकों के साथ |
| `k_jenkins_teacher.yaml` | शिक्षा (Education) | शिक्षक (Teacher) |
| `template_custom.yaml` | कोई भी करियर | नमूना शीर्षक; प्रत्येक सेटिंग के साथ टिप्पणी भी दी गई है। |

किसी प्रोफ़ाइल सेटअप का उपयोग करने हेतु, स्विच चलाते समय उसका नाम पास करें।

```powershell title="Terminal"
sweepy --profile profiles/frontend_developer.yaml
```

:::tip
आप जितने चाहें प्रोफ़ाइल बना सकते हैं; प्रत्येक नौकरी के शीर्षक या लक्षित शहर के लिए अलग-अलग प्रोफ़ाइल संग्रहीत करें। `--profile` फ़्लैग का उपयोग करके तुरंत बीच में स्विच कर सकते हैं।
:::

## स्वीपी का टूलबॉक्स

टूलबॉक्स में दो प्रविष्टियाँ यह बदलती हैं कि स्वीपी कितना खर्च करता है और यह कितना प्रिंट करता है।

**API खोज सेट अप करें** एक सर्च-प्रोवाइडर कुंजी संग्रहीत करता है ताकि Sweepy उन जॉब-बोर्ड डोमेन पर पोस्टिंग ढूंढ सके जिन्हें कोई डायरेक्टरी सूचीबद्ध नहीं करती। विज़ार्ड प्रदाता के लिए पूछता है, एक छिपे हुए प्रॉम्प्ट में कुंजी लेता है, इसे मान्य करने के लिए एक लाइव क्वेरी चलाता है, और तभी इसे आपके ऑपरेटिंग सिस्टम के गुप्त स्टोर में संग्रहीत करता है। यह कभी भी कुंजी को प्रोफ़ाइल में नहीं लिखता। अंतिम प्रश्न कैडेंस है, जिसे इसकी लागत के साथ दिखाया गया है:

```text
How often should each job board be checked?
  > Every sweep      all 7 boards each run   ~84 queries/sweep, ~2,520/month
    Weekly rotation  ~1 board each run       ~12 queries/sweep,   ~360/month
    Custom interval  every N days            shown once N is entered
```

उस लय को चुनें जिसे आप वहन कर सकते हैं।  दैनिक प्रोफ़ाइल पर साप्ताहिक रोटेशन एक सप्ताह के भीतर लगभग 1/7 क्वेरीज़ के लिए प्रत्येक बोर्ड की जाँच करता है। `sweepy --forget-search-key` संग्रहीत कुंजी को हटाता है।

**स्वीप आउटपुट विवरण** यह निर्धारित करता है कि स्वीप कितना प्रिंट करे। `Grouped` स्टेज हेडर और उन स्रोतों के लिए एक लाइन लिखता है जिन्होंने कुछ भी नहीं लौटाया, `Verbose` प्रत्येक स्रोत, बोर्ड और लिंक के लिए एक पंक्ति लिखता है, और `Quiet` केवल स्टेज हेडर और समापन ब्लॉक लिखता है। प्रत्येक रन के लिए वही विकल्प उपलब्ध है जैसे `--verbose-sources` या `-q`.

## विकल्प सी: Antigravity डेस्कटॉप ऐप के साथ स्वचालित करें

Google Antigravity AI एजेंटों के लिए मुफ़्त डेस्कटॉप ऐप है। यह MCP से Sweepy को जोड़ता है, ताकि आप टर्मिनल खोले बिना चैट में नौकरी खोज सकें।

### Sweepy को MCP के माध्यम से क्यों चलाएँ?

* **योग्यताओं का विश्लेषण करें।** Gemini पूरा नौकरी विवरण पढ़ता है एवं अनुपस्थित कौशलों की जानकारी देता है; जबकि टर्मिनल उपयोग से केवल सटीक शब्दों की मेल खोज होती है।
* **अपनी आवंटित सीमा का उपयोग करें।** इस ऐप में अपने Google खाते की सीमा का उपयोग करें, ताकि तृतीय-पक्ष API की सदस्यता न लेनी पड़े।
* **चैट से खोज करें।** चैट में लक्षित पद बताएँ; यह ऐप प्रोफ़ाइल और PDF रिपोर्ट तैयार करेगा।

### विधियों की तुलना

| विशेषता | विकल्प ए (विजार्ड) | विकल्प बी (मैन्युअल) | विकल्प सी (Antigravity MCP) |
| :--- | :--- | :--- | :--- |
| **इंटरफ़ेस** | टर्मिनल CLI | टेक्स्ट एडिटर | डेस्कटॉप GUI चैट कैनवास |
| **प्रोफ़ाइल सेटअप** | मार्गदर्शित प्रश्नावली | मैन्युअल फ़ाइल संपादन | प्रॉम्प्ट या `/sweepy` कमांड |
| **स्कोरिंग विधि** | शब्दों का ओवरलैप | शब्दों का ओवरलैप | अर्थात्मक योग्यता मिलान |
| **बाहरी LLM की लागत** | कोई नहीं | कोई नहीं | कोई नहीं (गूगल अकाउंट क्वोटा का उपयोग) |
| **ज़रूरी चीज़ें** | Python रनटाइम | Python रनटाइम | Python रनटाइम और डेस्कटॉप ऐप |

### त्वरित सेटअप

इस ऐप में Sweepy सेटअप करने के लिए दो चीज़ें चाहिए: खोज टूल के लिए MCP सर्वर और `/sweepy` शॉर्टकट के लिए संबंधित कौशल।

:::note[Antigravity डाउनलोड करें]
आधिकारिक [Antigravity वेबसाइट](https://antigravity.google) से ऐप का नवीनतम संस्करण डाउनलोड करें।
:::

#### विधि 1: एजेंट से पूछें

Antigravity डेस्कटॉप ऐप खोलें, चैट शुरू करें और यह प्रॉम्प्ट भेजें:

> > “मेरे लिए Sweepy सेटअप करें: `python <PATH_TO_SWEEPY>/server.py` पर चल रहे स्थानीय MCP सर्वर को पंजीकृत करें और `<PATH_TO_SWEEPY>/skills/sweepy` से स्किल इंस्टॉल करें.”

यह ऐप कॉन्फ़िगरेशन फ़ाइलें बनाकर उन्हें आपके सिस्टम में जोड़ता है।

#### विधि 2: मैन्युअल सेटअप

ऐप को स्वयं कॉन्फ़िगर करने के लिए निम्नलिखित चरणों का पालन करें:

1. **MCP सर्वर जोड़ें**:
   - एंटीग्रैविटी डेस्कटॉप में, **सेटिंग्स** (गियर आइकन) पर क्लिक करें > **MCP सर्वर्स**.
   - Sweepy सर्वर को जोड़ें:
     - **नाम**: `sweepy`
     - **कमांड**: `python`
     - **तर्क**: `["<PATH_TO_SWEEPY>/server.py"]`

2. **कौशल को इंस्टॉल करें।** कौशल फ़ाइल `/sweepy` मेनू शॉर्टकट को सक्षम बनाती है।
   - अपने कंप्यूटर की “skills” फ़ोल्डर खोलें:
     - **विंडोज**: <kbd>Win</kbd>+<kbd>R</kbd> दबाएँ, फिर `%USERPROFILE%\.gemini\config\skills` दर्ज करें।
     - **macOS**. फाइंडर (Finder) में, <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>G</kbd> दबाएँ, फिर `~/.gemini/config/skills` दर्ज करें.
   - `sweepy` फ़ोल्डर को `sweepy/skills/sweepy` से सीधे `skills` डायरेक्टरी में कॉपी करें।
   - एंटीग्रेविटी डेस्कटॉप ऐप को पुनः शुरू करें।

3. **अपनी खोज चलाएँ।** चैट में `/sweepy` टाइप करें, या सीधे पूछें:
   > `C:/path/to/resume.pdf` पर मेरे रिज्यूमे से एक प्रोफाइल बनाएँ, एवं “रिमोट पैरेलीगल” (Remote Paralegal) नौकरियों की तलाश करें, फिर मेरा पहला स्कैन (sweep) चलाएँ।

VS Code जैसे अन्य क्लाइंट्स को कॉन्फ़िगर करने के लिए, [MCP इंटीग्रेशन रेफ़रेंस](https://pvega62.github.io/software/hi/docs/sweepy/reference/mcp-integration.md) पढ़ें।

## स्वीपी (Sweepy) कहाँ नौकरियों की तलाश करता है?

स्वीपी को नियोक्ता-संबंधी “सीड फाइलें” (employer seed files) की आवश्यकता नहीं होती है। किसी प्रोफाइल में सीधे “ग्रीनहाउस” (Greenhouse), “एशबी” (Ashby), “लेवर” (Lever), “वर्केबल” (Workable), “स्मार्टरिक्रूटर्स” (SmartRecruiters), “वर्कडे” (Workday), “पर्सनियो” (Personio), “रिपलिंग” (Rippling) जैसे बोर्डों के आईडी दिए जा सकते हैं। वैकल्पिक, परिष्कृत सूचियाँ जोड़ने हेतु `sources.seed_lists.enabled: true` का उपयोग करें। नए प्रोफाइलों के लिए “जॉबस्पाई” (JobSpy) एवं खोज के देश के अनुसार उपलब्ध अन्य राष्ट्रीय बोर्ड उपयोग में आते हैं।

वैकल्पिक इंजनों को डाउनलोड करना आवश्यक है; “ओपनरोल्स” (OpenRoles) को चलाने से पहले कंपनियों की सूची आवश्यक है, एवं “जॉबड्रॉप” (JobDrop) “जॉबस्पाई” (JobSpy) की निर्भरताओं से टकराव पैदा करता है। सेटअप विजार्ड (setup wizard) का “जॉब इंजन डाउनलोड करें” (Download job engines) विकल्प इन्हें इंस्टॉल करता है।

संयुक्त राज्य अमेरिका के बाहर एक प्रोफ़ाइल 24 राष्ट्रीय बोर्ड, 18 Computrabajo साइटें और 19 देशों के लिए Adzuna इंडेक्स का उपयोग कर सकती है। Sweepy प्रत्येक स्रोत को केवल उन बाजारों तक सीमित करता है जिनकी यह सेवा करता है। आप अपनी खोज के अनुरूप होने पर Computrabajo या कीड फीड्स को सक्षम कर सकते हैं।

[स्रोत और प्लेटफॉर्म](https://pvega62.github.io/software/hi/docs/sweepy/reference/sources-and-platforms.md) पृष्ठ वैकल्पिक इंजनों, सीड फाइलों, कस्टम प्लेटफॉर्म प्रविष्टियों, एवं संगतता संबंधी जानकारियों को कवर करता है।

आपकी प्रोफ़ाइल तैयार है। अब [पहली नौकरी खोज चलाएँ](https://pvega62.github.io/software/hi/docs/sweepy/first-sweep.md)।
