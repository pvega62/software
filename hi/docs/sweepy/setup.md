# स्वीपी (Sweepy) को सेटअप करना

> अपना खोज प्रोफ़ाइल YAML कॉन्फ़िगरेशन फ़ाइल का उपयोग करके या इंटरैक्टिव सेटअप विज़ार्ड के माध्यम से सेटअप करें।

आपने स्वीपी को इंस्टॉल कर लिया है! अब आपको एक प्रोफ़ाइल की आवश्यकता है। यह गाइड आपके प्रोफ़ाइल को बनाएगा एवं आपकी पहली खोज प्रक्रिया शुरू कर देगा।

एक कॉन्फ़िगरेशन प्रोफ़ाइल आपका लक्षित स्थान, खोजे जाने वाले नौकरी के शीर्षक, एवं उन नौकरियों के लिए उपयोग में आने वाला रिज़्यूमे निर्धारित करती है।

एक प्रोफ़ाइल YAML प्रारूप में एक छोटी टेक्स्ट फ़ाइल है; यह इंडेंटेशन, कॉलन, एवं लाइन ब्रेक के द्वारा डेटा को संगठित करती है। आपको कोड लिखने की आवश्यकता नहीं है – यदि आप किसी किराने की सूची को पढ़ सकते हैं, तो आप YAML को भी पढ़ सकते हैं।

## विकल्प A: इंटरैक्टिव सेटअप विज़ार्ड चलाएँ।

सेटअप विज़ार्ड सादे उत्तरों के आधार पर एक कार्ययोग्य प्रोफ़ाइल बनाता है; प्रश्नावली से पहले ही यह खोज प्लैटफॉर्म (लॉन्चपैड) खोल देता है एवं कॉन्फ़िगरेशन फ़ाइल भी तैयार कर देता है।

निम्नलिखित कमांड चलाएँ:

```powershell title="टर्मिनल"
sweepy --setup
```

विजार्ड (Wizard) पहले अपना बैनर (banner) प्रिंट करता है, फिर “लॉन्चपैड” (launchpad)। टाइल्स (tiles) के नीचे दिखाई देने वाली स्टेटस लाइन (status line) में लोड किए गए प्रोफाइल (profile) का विवरण होता है; उदाहरण के लिए `Current profile: Alex Rivera  /  4 titles  /  Ready`। यदि कोई प्रोफाइल अभी तक नहीं लोड हुआ है, तो वहाँ `Current profile: none loaded  /  build one to start` दिखाया जाता है।

खोज प्लैटफॉर्म पर छह टाइलें दिखाई देती हैं:

[कमांड संदर्भ](https://pvega62.github.io/software/hi/docs/sweepy/reference/cli-reference.md) में प्रत्येक विकल्प संबंधी विवरण दिए गए हैं।

यहाँ एलेक्स के पहले “विजार्ड सत्र” (wizard session) से टर्मिनल आउटपुट है; इसमें **“Build Profile”** पथ का उपयोग किया गया है।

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

पिकर Sweepy द्वारा खोजे जा सकने वाले बोर्डों की सूची देता है, जो प्रत्येक को पढ़ने वाले इंजन के अंतर्गत समूहित हैं; प्रत्येक वैकल्पिक इंजन के लिए एक समूह अंतर्निहित चार के बाद आता है।

![विज़ार्ड बोर्ड पिकर जो jobspy, ats, free_api, और keyed_api समूहों की सूची देता है, जिसमें jobspy फीड्स और ats रीडर्स डिफ़ॉल्ट रूप से चेक किए गए हैं](./screenshots/sweepy-12-board-picker.png)

:::tip
किसी भी समय `sweepy --setup` को दोबारा चलाकर नया प्रोफाइल बनाया जा सकता है या मौजूदा प्रोफाइल संपादित किया जा सकता है। विजार्ड उस फ़ाइल में डेटा लिखता है जिसका नाम दिया जाता है, एवं अन्य प्रोफाइलों पर कोई प्रभाव नहीं पड़ता।

लॉन्चपैड (launchpad) को छोड़कर सीधे किसी सहेजे गए प्रोफाइल को संपादित करने के लिए, `--profile` फ्लैग का उपयोग करें।

```powershell title="टर्मिनल"
sweepy --setup --profile profiles/paralegal_nyc.yaml
```

:::

## विकल्प बी: कॉन्फ़िगरेशन फ़ाइल को मैन्युअल रूप से संपादित करें।

अपनी सेटिंग्स सीधे टाइप करने के लिए, नमूना टेम्पलेट की कॉपी करें एवं उसे नोटपैड या VS Code जैसे सादे-टेक्स्ट एडिटर में खोलें; वर्ड प्रोसेसरों से बचें, क्योंकि वे सीधे उद्धरण चिह्नों (”) को घुमावदार उद्धरण चिह्नों (“”) में बदल देते हैं।

**Windows**

```powershell title="टर्मिनल"
copy config.sample.yaml profiles\alex_rivera_paralegal.yaml
notepad profiles\alex_rivera_paralegal.yaml
```

**macOS / Linux**

```bash title="टर्मिनल"
cp config.sample.yaml profiles/alex_rivera_paralegal.yaml
open profiles/alex_rivera_paralegal.yaml    # macOS
# or: nano profiles/alex_rivera_paralegal.yaml   # Linux
```

### एलेक्स का प्रोफाइल

विजार्ड इस फ़ाइल को `profiles/alex_rivera_paralegal.yaml` में लिखता है। `#` से शुरू होने वाली पंक्तियाँ कमेंट हैं; स्वीपी (Sweepy) इन्हें नज़रअंदाज़ कर देता है। यदि कोई विभाग/सेटिंग छोड़ दी जाए, तो स्वीपी उसके लिए डिफ़ॉल्ट मान भर देता है।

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

  jobspy:
    linkedin: true
    indeed: true
    glassdoor: true
    zip_recruiter: true

  greenhouse:
    enabled: true
    boards: []           # empty reads data/sources/greenhouse_boards.txt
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
**विंडोज (Windows) पर:** YAML में पथ (path) लिखते समय डबल बैकस्लैश (double backslashes) (`\\`) या फॉरवर्ड स्लैश (forward slashes) (`/`) का उपयोग करें। एक बैकस्लैश (`\`) का उपयोग YAML के फॉर्मेटिंग में बाधा पहुँचा सकता है।

✅ सही: `"C:\\Users\\Alex\\Documents\\resume.pdf"` या `"C:/Users/Alex/Documents/resume.pdf"`

❌ गलत: `"C:\Users\Alex\Documents\resume.pdf"`
:::

## पहले से तैयार प्रोफाइलों का उपयोग

स्वीपी, `profiles/` फ़ोल्डर में पहले से तैयार प्रोफाइल प्रदान करता है; ये चार प्रोफाइल सामान्य उपयोगों के लिए हैं।

| फ़ाइल | करियर पथ | यह क्या खोजता है |
|:-----|:------------|:-----------------|
| `paralegal_nyc.yaml` | कानूनी | पैरालीगल, कानूनी सहायक, मुकदमा सहायता विशेषज्ञ, कानूनी सचिव |
| `frontend_developer.yaml` | सॉफ्टवेयर इंजीनियरिंग | फ्रंट एंड डेवलपर, रिएक्ट डेवलपर, यूआई इंजीनियर |
| `tech_writer.yaml` | तकनीकी लेखन | 23 पदनाम, Technical Writer से Localization Manager तक |
| `healthcare.yaml` | स्वास्थ्य सेवा | क्षेत्र 29: नौ पदनाम और 52 मान्यता प्राप्त भूमिका नाम |
| `retail.yaml` | खुदरा | क्षेत्र 41: आठ पदनाम और 45 मान्यता प्राप्त भूमिका नाम |
| `warehouse_ops.yaml` | लॉजिस्टिक्स | क्षेत्र 53: सात पदनाम और 37 मान्यता प्राप्त भूमिका नाम |
| `london.yaml` | ब्रिटेन में बिक्री | क्षेत्र 41, `London, UK`, ब्रिटिश स्थानीय पदनामों के साथ |
| `k_jenkins_teacher.yaml` | शिक्षा | शिक्षक |
| `template_custom.yaml` | कोई भी करियर | नमूना शीर्षक (प्रत्येक विकल्प के साथ टिप्पणी है) |

पूर्वनिर्धारित विकल्प का उपयोग करने हेतु, स्कीप (Sweep) चलाते समय उसका नाम पास करें।

```powershell title="टर्मिनल"
sweepy --profile profiles/frontend_developer.yaml
```

:::tip
आप जितने भी प्रोफ़ाइल चाहें बना सकते हैं; प्रत्येक नौकरी के शीर्षक या लक्षित शहर के लिए अलग-अलग प्रोफ़ाइल संग्रहीत करें। `--profile` फ़्लैग का उपयोग करके तुरंत बीच बदलाव करें।
:::

## विकल्प सी: Antigravity डेस्कटॉप ऐप के साथ स्वचालित करें।

Google Antigravity एक मुफ़्त डेस्कटॉप ऐप है; यह Model Context Protocol (MCP) का उपयोग करके Sweepy से जुड़ता है। इससे आप चैट के माध्यम से नौकरियों की खोज कर सकते हैं, बिना टर्मिनल खोले।

### Sweepy को MCP के माध्यम से क्यों चलाएँ?

* **योग्यताओं का विश्लेषण करें.** जेमिनी (Gemini) पूरा नौकरी का विवरण पढ़ता है एवं उन कौशलों का पता लगाता है जो नहीं मौजूद हैं; यह तब होता है जब टर्मिनल (terminal) में चलाए गए कमांड से मिलने वाले शब्द (keywords) नौकरी के विवरण में मौजूद शब्दों से बिल्कुल मेल खाते हैं.
* **अपनी दी गई क्वोटा का उपयोग करें.** Antigravity में आपके स्टैंडर्ड गूगल अकाउंट की राशि ही खर्च होती है; इसलिए आपको किसी तृतीय-पक्ष के API सब्सक्रिप्शन की ज़रूरत नहीं पड़ेगी.
* **चैट से ही खोजें।** एक बातचीत-आधारित प्रॉम्प्ट में लक्षित भूमिकाओं का वर्णन करें, और Antigravity प्रोफ़ाइल एवं अंतिम PDF रिपोर्ट तैयार कर देगा।

### विधियों की तुलना

| विशेषता | विकल्प A (विजार्ड) | विकल्प B (मैन्युअल YAML) | विकल्प C (Antigravity MCP) |
| :--- | :--- | :--- | :--- |
| **इंटरफ़ेस** | टर्मिनल CLI | टेक्स्ट एडिटर | डेस्कटॉप GUI चैट कैनवास |
| **प्रोफ़ाइल सेटअप** | मार्गदर्शित प्रश्नावली | मैन्युअल फ़ाइल संपादन | प्रॉम्प्ट या `/sweepy` कमांड |
| **स्कोरिंग विधि** | कीवर्ड ओवरलैप | कीवर्ड ओवरलैप | सेमैंटिक योग्यता मिलान |
| **बाहरी LLM की लागत** | कोई नहीं | कोई नहीं | कोई नहीं (गूगल अकाउंट क्वोटा का उपयोग करता है) |
| **पूर्वापेक्षाएँ** | पायथन रनटाइम | पायथन रनटाइम | पायथन रनटाइम + Antigravity डेस्कटॉप |

### त्वरित सेटअप

Antigravity में Sweepy को सेटअप करने के लिए दो चीज़ों की आवश्यकता है: खोज उपकरणों के लिए MCP सर्वर एवं `/sweepy` शॉर्टकट के लिए आवश्यक कौशल।

:::note[Antigravity डाउनलोड]
आधिकारिक [Antigravity पेज](https://antigravity.google) से नवीनतम संस्करण डाउनलोड करें।
:::

#### विधि 1: एजेंट से पूछें

Antigravity डेस्कटॉप ऐप खोलें, चैट शुरू करें, एवं निम्नलिखित प्रॉम्प्ट भेजें:

> “मुझे Sweepy सेटअप करने में मदद करें: `python <PATH_TO_SWEEPY>/server.py` पर चल रहे स्थानीय MCP सर्वर को पंजीकृत करें एवं `<PATH_TO_SWEEPY>/skills/sweepy` से स्किल इंस्टॉल करें।”

Antigravity कॉन्फ़िगरेशन तैयार करता है एवं स्किल फ़ाइलों को आपके सिस्टम में जोड़ देता है।

#### विधि 2: मैन्युअल सेटअप

ऐप को स्वयं कॉन्फ़िगर करने हेतु निम्न चरणों का पालन करें:

1. **MCP सर्वर जोड़ें:**
   - एंटीग्रेविटी डेस्कटॉप में, **Settings** (गियर आइकन) > **MCP Servers** खोलें।
   - अपने कंप्यूटर की “Skills” फ़ोल्डर खोलें…
     - **नाम**: `sweepy`
     - **कमांड**: `python`
     - **तर्क**: `["<PATH_TO_SWEEPY>/server.py"]`

2. **कौशल को इंस्टॉल करें।** कौशल फ़ाइल `/sweepy` मेनू शॉर्टकट को सक्षम बनाती है।
   - अपने कंप्यूटर की “skills” फोल्डर खोलें:
     - **विंडोज**: <kbd>Win</kbd>+<kbd>R</kbd> दबाएं, फिर `%USERPROFILE%\.gemini\config\skills` दर्ज करें।
     - **मैकओएस**: फाइंडर में, <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>G</kbd> दबाएं, फिर `~/.gemini/config/skills` दर्ज करें।
   - `sweepy` फोल्डर को `sweepy/skills/sweepy` से सीधे `skills` डायरेक्टरी में कॉपी करें।
   - एंटीग्रेविटी डेस्कटॉप ऐप को पुनः शुरू करें।

3. अपनी खोज चलाएं: चैट में `/sweepy` टाइप करें, या सीधे पूछें:
   > “`C:/path/to/resume.pdf` पर मेरे रिज्यूमे (resume) से एक प्रोफाइल बनाएँ, एवं ‘रिमोट टेक्निकल राइटर’ (Remote Technical Writer) के पदों की खोज करें, फिर मेरा पहला स्कैन चलाएँ।”

अन्य क्लाइंट्स (clients) जैसे VS Code को कॉन्फ़िगर करने हेतु, [MCP इंटीग्रेशन रेफरेंस](https://pvega62.github.io/software/hi/docs/sweepy/reference/mcp-integration.md) पढ़ें।

## जाँचें कि Sweepy कहाँ नौकरियाँ खोजता है

Sweepy डिफ़ॉल्ट रूप से दस नियोक्ता बोर्ड पढ़ता है; रीडर्स Greenhouse, Ashby, Lever, Workable, SmartRecruiters, Workday, Personio, Recruitee, Rippling, और Built In NYC को कवर करते हैं। प्रत्येक रीडर एक क्यूरेटेड सीड सूची पर फ़ॉलबैक करता है। एक नया प्रोफ़ाइल अपने पहले चलाव पर अनुरोध करता है। LinkedIn, Indeed, Glassdoor, और ZipRecruiter से एग्रीगेटर फीड्स, जब आपका प्रोफ़ाइल उन्हें सक्षम करता है, तो `python-jobspy` से गुज़रते हैं।

वैकल्पिक इंजन बोर्ड जोड़ते हैं; HireHunt, OpenRoles, और JobDrop में से प्रत्येक के लिए एक डाउनलोड आवश्यक है। OpenRoles को चलने से पहले कंपनी सूची चाहिए, और JobDrop JobSpy के डिपेंडेंसी पिन से टकराव करता है। सेटअप विज़ार्ड का **Download job engines** विकल्प इन्हें इंस्टॉल करता है।

संयुक्त राज्य अमेरिका के बाहर का प्रोफ़ाइल 21 राष्ट्रीय बोर्ड, 18 Computrabajo साइटें, और 19 देशों के लिए Adzuna इंडेक्स प्राप्त करता है। राष्ट्रीय बोर्ड डिफ़ॉल्ट रूप से बंद होते हैं, और कंट्री गेट वह बोर्ड चुनता है जो आपकी खोज को सेवा देता है।

[स्रोत एवं प्लेटफॉर्म](https://pvega62.github.io/software/hi/docs/sweepy/reference/sources-and-platforms.md) पृष्ठ वैकल्पिक इंजनों, सीड फाइलों, कस्टम प्लेटफॉर्म प्रविष्टियों, एवं संगतता संबंधी जानकारियों को कवर करता है।

आपका प्रोफाइल तैयार है। अब [अपनी पहली स्कीम चलाने](https://pvega62.github.io/software/hi/docs/sweepy/first-sweep.md) का समय है।
