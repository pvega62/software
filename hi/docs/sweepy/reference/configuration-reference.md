# प्रोफ़ाइल कॉन्फ़िगरेशन संदर्भ

> Sweepy प्रोफाइल द्वारा स्वीकृत प्रत्येक सेटिंग की जानकारी प्राप्त करें, जिसमें खोज फ़िल्टर, रिज़्यूम ट्रैक, नौकरी के स्रोत, रिपोर्ट लेआउट और निर्यात प्रारूप शामिल हैं।

यह पृष्ठ Sweepy प्रोफाइल द्वारा स्वीकृत प्रत्येक सेटिंग की सूची प्रदान करता है। अपना प्रोफाइल संपादित करते समय इसे खुला रखें। मार्गदर्शित विवरण के लिए, [Sweepy की सेटिंग्स सेट करें](https://pvega62.github.io/software/hi/docs/sweepy/setup.md) देखें।

## प्रोफाइल कहाँ स्थित होते हैं

Sweepy, आपकी Sweepy डायरेक्टरी के भीतर स्थित `profiles/` फ़ोल्डर से प्रोफ़ाइल पढ़ता है। प्रत्येक प्रोफ़ाइल YAML प्रारूप में होता है, जो इंडेंटेशन (indentation) एवं कॉलन (colon) के द्वारा संगठित होता है। इसे Notepad, VS Code, या किसी भी अन्य टेक्स्ट एडिटर में खोल सकते हैं।

`config.sample.yaml` या `profiles/paralegal_nyc.yaml` जैसे प्रीसेट से शुरुआत करें। टेम्पलेट की प्रतिलिपि बनाएँ, उसका नाम बदलें और मान संपादित करें:

```powershell title="Terminal"
copy config.sample.yaml profiles\my_search.yaml
notepad profiles\my_search.yaml
```

फिर उस फ़ाइल की ओर इशारा करें:

```powershell title="Terminal"
sweepy --profile profiles/my_search.yaml
```

:::note
प्रोफ़ाइल में आपकी समस्त कॉन्फ़िगरेशन जानकारी होती है। प्रत्येक शहर या भूमिका-समूह के लिए एक प्रोफ़ाइल बनाएँ। Sweepy, प्रोफ़ाइल के बाहर “स्वीप स्टेट” (sweep state) को “डिस्कवरी कैश” (discovery cache), “हिस्ट्री डेटाबेस” (history database) तथा “`logs/`” एवं “`results/`” फ़ोल्डरों में संग्रहीत रखता है।
:::

:::caution
स्पेस का उपयोग करके इंडेंट करें; कभी भी टैब (tab) का उपयोग न करें। YAML टैब को अस्वीकार करता है, और एक भी गलत टैब पूरा प्रोफाइल पढ़ने योग्य नहीं बना देता।
:::

## पूरा प्रोफाइल उदाहरण

नीचे दिया गया उदाहरण एलेक्स का पूरा प्रोफाइल दिखाता है। वे पंक्तियाँ जो `#` से शुरू होती हैं, कमेंट के रूप में कार्य करती हैं, और स्वीपी (Sweepy) उन्हें नजरअंदाज कर देता है:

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
    enabled: true         # पोस्टिंग के बगल में अपनी मुद्रा में वेतन दिखाएँ।
    target: ""            # खाली स्थान प्रोफ़ाइल देश के बाद आता है; या "USD", "CAD"

# ─── वैकल्पिक खोज एपीआई ──────────────────────────
site_search:
  enabled: true           # बिना संग्रहीत कुंजी के लेयर कुछ नहीं करता।
  provider: "brave"       # "brave", "tavily", or "searxng"
  base_url: ""            # केवल खोजने के लिए आवश्यक
  cadence: "weekly"       # "every_sweep", "weekly", or "custom"
  rotate_days: 7          # केवल तब उपयोग करें जब लय "कस्टम" हो।
  queries_per_sweep: 0    # 0 का अर्थ है चयनित लय के लिए एक पूरा पास।
  cache_hours: 24

# ─── कंसोल आउटपुट ───────────────────────────────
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

## प्रत्येक सेटिंग

यदि कोई सेटिंग छोड़ दी जाती है, तो Sweepy डिफ़ॉल्ट मानों का उपयोग करता है। एक उपयोगी “स्वीप” (sweep) के लिए शीर्षक, स्रोत, एवं `search.titles` या `search.sectors` के साथ `search.location`, `search.locations`, या `search.nationwide` की आवश्यकता होती है। यदि `must_have_skills` स्कोरिंग शर्तें प्रदान करता है, तो `resume.path` वैकल्पिक है।

| विभाग | कुंजी | आवश्यक | डिफ़ॉल्ट | विवरण |
|:--------|:----|:--------:|:-------:|:------------|
| शीर्ष स्तर | `name` | नहीं | `"Job Seeker"` | आपका नाम। पीडीएफ रिपोर्ट के शीर्ष में प्रदर्शित होता है। |
| शीर्ष स्तर | `debug` | नहीं | `false` | `true` को `logs/` में रोटेटिंग डीबग लॉग लिखने के लिए सेट करें। |
| `search` | `titles` | हाँ* | `[]` | आपके लक्षित नौकरी के शीर्षक। Sweepy सभी शीर्षकों की एक साथ खोज करता है। यह आवश्यक है, जब तक कि `sectors` सूची को न भर दे। |
| `search` | `sectors` | नहीं | `[]` | मानक व्यावसायिक वर्गीकरण (Standard Occupational Classification – SOC) क्षेत्र कोड। [नौकरी के क्षेत्रों](https://pvega62.github.io/software/hi/docs/sweepy/reference/sectors.md) को देखें। |
| `search` | `sector` | नहीं | `""` | `sectors` का सिंगल-सेक्टर शॉर्टहैंड। |
| `search` | `title_aliases` | नहीं | `{}` | एक शीर्षक से उन शब्दों तक का मानचित्र; उपनाम (aliases) भी क्वेरी (queries) बन जाते हैं। |
| `search` | `exclude_titles` | नहीं | `[]` | ऐसे शीर्षक जो समान लगते हैं लेकिन वास्तव में अलग पद हैं। यह अपवाद केवल तभी लागू होता है जब कोई भी चयनित क्षेत्र उस शीर्षक को नहीं चाहता है। |
| `search` | `location` | हाँ* | `""` | आपका बाजार; इसे `"City, State"` या `"City, Country"` के रूप में भी लिखा जा सकता है। यह आवश्यक है, जब तक कि `locations` या `nationwide` उस खोज को कवर न कर रहे हों। |
| `search` | `locations` | नहीं | `[]` | एक से अधिक जगहों पर संग्रहीत किया जा सकता है। फ़िल्टरिंग के लिए `location` को ओवरराइड करता है। |
| `search` | `primary_location` | नहीं | `""` | वही जगह है जहाँ क्वेरी इंजन खोज करते हैं। यदि वहाँ कुछ नहीं मिलता, तो वे `location` पर जाते हैं; फिर `locations` में पहली प्रविष्टि को देखते हैं; और अगर भी नहीं मिलता, तो `zip` पर जाते हैं। |
| `search` | `country` | नहीं | `""` | दो-अक्षर वाला कोड या देश का नाम। यह Indeed एवं Adzuna इंडेक्स, वैकल्पिक सीड लाइनें, शीर्षक की भाषा, एवं देश का चयन करता है। |
| `search` | `zip` | नहीं | `""` | रेडियस फ़िल्टर के लिए पोस्टल कोड। चेकआउट में संयुक्त राज्य अमेरिका की तालिका शामिल है। `python tools/fetch_geo_data.py --postal <CC>` का उपयोग करके कोई अन्य देश बनाएँ। तालिका में न होने वाला कोड शहर के आधार पर चयन किया जाएगा। |
| `search` | `radius_miles` | No | `0` | त्रिज्या (मील में): `0` का उपयोग करने पर डेटा का विस्तार (एक्सपेंशन) नहीं होगा। |
| `search` | `radius_km` | नहीं | `0` | त्रिज्या (किलोमीटर में). |
| `search` | `radius_unit` | नहीं | देश | `mi` या `km`। कुंजी द्वारा निर्दिष्ट इकाई को ओवरराइड करता है। |
| `search` | `nationwide` | नहीं | कोई जगह नहीं | `true` स्थान फ़िल्टर को नज़रअंदाज़ करता है। मानक रूप से `true` पर लौटता है, जब प्रोफ़ाइल में स्थान का विवरण खाली हो। |
| `search` | `remote_only` | नहीं | `false` | “Set `true`” को केवल रिमोट भूमिकाओं (remote roles) तक सीमित करें। |
| `search` | `include_remote` | नहीं | `true` | “Set `false`” का उपयोग रिमोट भूमिकाओं (remote roles) को हटाने के लिए किया जाता है। |
| `search` | `include_hybrid` | नहीं | `true` | “Set `false`” को हाइब्रिड भूमिकाओं (hybrid roles) को हटाने के लिए सेट करें। |
| `search` | `min_salary` | नहीं | `0` | वार्षिक वेतन की न्यूनतम सीमा, प्रोफ़ाइल वाले देश की मुद्रा में। | `0` फ़िल्टर को निष्क्रिय करता है।
| `search` | `salary_from_description` | नहीं | `true` | जब कोई बोर्ड संरचित वेतन जानकारी प्रकाशित नहीं करता है, तो वेतन सीमाएँ पोस्टिंग टेक्स्ट से पढ़ी जाती हैं। |
| `search` | `shifts` | नहीं | `[]` | इन शिफ्टों को बनाए रखें। अंग्रेजी शब्द जैसे `first`, `second`, `third`, `night`, `rotating` का उपयोग करें। |
| `search` | `schedules` | नहीं | `[]` | इन शेड्यूलों को बनाए रखें। | `full-time`, `part-time`, `weekend`, `seasonal`.
| `search` | `credentials_required` | नहीं | `[]` | ऐसे पोस्टिंग्स को रखें जिनमें इनमें से किसी शब्द का उल्लेख हो। |
| `search` | `credentials_excluded` | नहीं | `[]` | उन पोस्टिंग्स को हटा दें जिनमें इनमें से कोई शब्द हो। |
| `search` | `max_queries` | नहीं | `12` | प्रति स्थान के अनुसार भेजे गए शीर्षक। सीमा से अधिक शीर्षक भी बोर्ड पोस्टिंग्स को पहचानते हैं। |
| `search` | `max_query_pairs` | नहीं | `12` | शीर्षकों पर समय एवं स्थानों की सीमा लगी है। |
| `search` | `max_locale_queries` | No | `4` | प्रत्येक स्वीप (sweep) के दौरान स्थानीय भाषा में लिखे गए शीर्षक भेजे जाते हैं। “`0`” का अर्थ है कि सभी शीर्षक एक साथ भेजे जाते हैं। |
| `search` | `unknown_location` | No | `"keep"` | `keep` में एक ऐसा पोस्टिंग है जिसमें लिखा गया डेटा पढ़ने योग्य नहीं है। `drop` उस पोस्टिंग को हटा देता है। |
| `search` | `locale` | नहीं | देश | शीर्षक भाषा। देश के मैपिंग को ओवरराइड करता है। |
| `search` | `backfill` | नहीं | `true` | उन शीर्ष पदों के पोस्टिंग टेक्स्ट को प्राप्त करें जो बिना किसी शरीर (body) के आए हैं. |
| `search` | `backfill_limit` | नहीं | `40` | प्रत्येक स्वीप (sweep) के दौरान प्राप्त भूमिकाएँ (Roles fetched per sweep during backfill). |
| `resume` | `path` | नहीं | `""` | आपकी रिज्यूमे पीडीएफ या वर्ड फ़ाइल का पथ (DOCX). `must_have_skills` पर स्कोर प्राप्त करने के लिए इसे खाली छोड़ दें। |
| `resume` | `must_have_skills` | नहीं | `[]` | वे शब्द जिन्हें सबसे अधिक अंक मिलते हैं। |
| `resume` | `keywords_weight` | नहीं | `1.0` | कौशल मेल (Skill Matches) के लिए गुणाकार (Multiplier). उच्च मान ओवरलैप (Overlap) को पुरस्कृत करते हैं। |
| `resume` | `synonyms` | नहीं | `[]` | परस्पर-प्रतिस्थापनीय शब्दों के समूह। [रिज्यूमे समानार्थी शब्द](#resume-synonyms) देखें। |
| `resume` | `tracks` | नहीं | `[]` | प्रत्येक “रोल-फैमिली” (Role Family) के लिए केवल एक ही रिज्यूमे। [रिज्यूम ट्रैक्स](#resume-tracks) देखें। |
| `resume.tracks[]` | `name` | हाँ | नहीं उपलब्ध | रिपोर्ट कार्ड पर और ट्रैक बैज में दिखाया गया लेबल। |
| `resume.tracks[]` | `path` | हाँ | नहीं उपलब्ध | उस ट्रैक के रिज्यूमे की PDF फ़ाइल या DOCX फ़ाइल का पथ. |
| `resume.tracks[]` | `color` | नहीं | `#1D4ED8` | बैज का रंग हेक्स कोड के रूप में या रंग-नाम के रूप में (जैसे `navy`)। |
| `resume.tracks[]` | `route_keywords` | नहीं | `[]` | ऐसे कीवर्ड जो किसी पोस्टिंग को इस ट्रैक से जोड़ते हैं। |
| `platforms` | `greenhouse` | नहीं | `true` | ग्रीनहाउस (Greenhouse) में खोजें करें। |
| `platforms` | `ashby` | नहीं | `true` | एश्बी (Ashby) की खोजें चलाएँ। |
| `platforms` | `lever` | नहीं | `true` | “लेवर सर्च” (Lever Searches) चलाएँ। |
| `platforms` | `workable` | नहीं | `true` | कार्ययोग्य खोजें चलाएँ। |
| `platforms` | `smartrecruiters` | नहीं | `true` | SmartRecruiters की खोजें चलाएँ। |
| `platforms` | `workday` | नहीं | `true` | Workday में खोजें करें। |
| `platforms` | `personio` | नहीं | `true` | Personio की खोजें चलाएँ। |
| `platforms` | `recruitee` | नहीं | `true` | रिक्रूटी (Recruitee) की खोजें चलाएँ। |
| `platforms` | `rippling` | नहीं | `true` | “Rippling” खोजें चलाएँ। |
| `platforms` | `aggregators` | नहीं | `false` | Remotive और Adzuna जैसे मुफ्त एग्रीगेटर फीड्स चलाएँ। |
| `platforms` | `custom` | नहीं | `[]` | अतिरिक्त आवेदक पता-ट्रैकिंग प्रणाली (ATS) डोमेन। प्रत्येक प्रविष्टि में `name`, `domain`, और `enabled` आवश्यक हैं। |
| `sources` | `enabled` | नहीं | `["jobspy", "ats"]` | चलाने के लिए इंजन। प्रत्येक इंजन को इंस्टॉल या कॉन्फ़िगर करने के बाद `hirehunt`, `openroles`, `jobdrop`, `free_api`, या `keyed_api` को जोड़ें। [स्रोत और प्लेटफॉर्म](https://pvega62.github.io/software/hi/docs/sweepy/reference/sources-and-platforms.md) देखें। |
| `sources` | `jobspy.linkedin` | नहीं | `true` | `python-jobspy` के माध्यम से LinkedIn पर क्वेरी करें। |
| `sources` | `jobspy.indeed` | नहीं | `true` | `python-jobspy` के माध्यम से Indeed पर क्वेरी करें। |
| `sources` | `jobspy.glassdoor` | नहीं | `true` | `python-jobspy` के माध्यम से Glassdoor पर क्वेरी करें। |
| `sources` | `jobspy.zip_recruiter` | नहीं | `true` | `python-jobspy` के माध्यम से ZipRecruiter पर क्वेरी करें। |
| `sources` | `jobspy.sites` | नहीं | `["linkedin", "indeed", "glassdoor", "zip_recruiter"]` | JobSpy को एक सूची के रूप में प्रदर्शित किया जाता है। यह `jobspy.linkedin` शैली के बूलियन (boolean) मूल्यों की तुलना में प्राथमिकता रखता है। |
| `sources` | `jobspy.fetch_descriptions` | नहीं | `true` | JobSpy के भीतर पूरा पोस्टिंग टेक्स्ट प्राप्त करें। जब `search.backfill` चलता है, तो Sweepy इसे रनटाइम पर अक्षम कर देता है। |
| `sources` | `routing.enabled` | नहीं | `false` | सीखी गई यील्ड का उपयोग करके प्रत्येक साझा बोर्ड को एक इंजन (`jobspy` या `jobdrop`) पर रूट करें और खाली या `429`-थ्रॉटल किए गए बोर्डों को टॉप अप करें। |
| `sources` | `jobspy.proxies` | नहीं | `[]` | प्रॉक्सी लक्ष्य `user:pass@host:port` के रूप में लिखे जाते हैं। प्रॉक्सी क्रेडेंशियल आपके कंप्यूटर पर ही रहते हैं। |
| `sources` | `jobspy.user_agent` | नहीं | `null` | JobSpy अनुरोधों के लिए यूजर एजेंट। बिल्ट-इन Chrome मान का उपयोग करने के लिए इसे छोड़ दें। |
| `sources` | `greenhouse.enabled` | नहीं | `true` | ग्रीनहाउस स्रोत को चालू या बंद करें। |
| `sources` | `seed_lists.enabled` | नहीं | `false` | जब पाठक के पास कोई स्पष्ट लक्ष्य न हो, तो उसे परिष्कृत नियोक्ता सूचियाँ एवं “Built In NYC” श्रेणियाँ पढ़ने की सुविधा दी जाती है। |
| `sources` | `greenhouse.boards` | नहीं | `[]` | ग्रीनहाउस बोर्ड टोकन। यदि सीड लिस्टें सक्षम न हों, तो खाली पढ़ने पर कोई बोर्ड नहीं दिखेगा। |
| `sources` | `greenhouse.discovery` | नहीं | `"standard"` | `broad` | “`boards`” नामों में 619 बंडलित स्लग्स जोड़ता है।
| `sources` | `greenhouse.concurrency` | नहीं | `1` | बोर्ड एक साथ पढ़े जाते हैं। “ब्रॉड मोड” (Broad Mode) का डिफ़ॉल्ट मान `20` है। |
| `sources` | `ashby.enabled` | नहीं | `true` | एश्बी स्रोत को चालू या बंद करें। |
| `sources` | `ashby.orgs` | नहीं | `[]` | एश्बी (Ashby) संगठन के नाम। खाली पढ़ाई कोई परिणाम नहीं देती, जब तक कि “सीड लिस्ट” (seed lists) सक्षम न हों। |
| `sources` | `lever.enabled` | नहीं | `true` | “गेट द लीवर” स्रोत को चालू या बंद करें। |
| `sources` | `lever.companies` | नहीं | `[]` | लीवर कंपनी के टोकन। यदि सीड लिस्टें (seed lists) सक्षम न हों, तो खाली पढ़ाई कोई बोर्ड (board) नहीं दिखाएगी। |
| `sources` | `workable.enabled` | नहीं | `true` | कार्ययोग्य स्रोत को चालू/बंद करें। |
| `sources` | `workable.slugs` | नहीं | `[]` | कार्ययोग्य खाता-नाम (account slugs)। यदि “seed lists” सक्षम न हों, तो खाली पढ़ाई कोई बोर्ड (board) नहीं दिखाएगी। |
| `sources` | `smartrecruiters.enabled` | नहीं | `true` | SmartRecruiters स्रोत को चालू या बंद करें। |
| `sources` | `smartrecruiters.slugs` | नहीं | `[]` | कंपनी पहचानकर्ता। यदि “सीड सूचियाँ” (seed lists) सक्षम न हों, तो खाली मान कोई बोर्ड (board) नहीं पढ़ेगा। |
| `sources` | `smartrecruiters.country` | नहीं | `""` | पाठ को पढ़ने से पहले दो-�क्षरीय ISO देश कोड का फ़िल्टर लागू होता है। |
| `sources` | `smartrecruiters.max_details` | नहीं | `40` | शीर्षक मेल खाने के बाद प्रत्येक नियोक्ता से डेटा प्राप्त किया जाता है। |
| `sources` | `workday.enabled` | नहीं | `true` | Workday स्रोत को चालू या बंद करें। |
| `sources` | `workday.boards` | नहीं | `[]` | `{tenant}.{host}/{site}` प्रविष्टियाँ। खाली पृष्ठ कोई भी जानकारी नहीं दिखाता, जब तक “seed lists” सक्षम न हों। |
| `sources` | `workday.pages` | नहीं | `3` | प्रत्येक बोर्ड पर 20 पोस्टिंगें पढ़ी जाती हैं। |
| `sources` | `workday.search` | नहीं | `true` | प्रत्येक बोर्ड से एक शीर्षक माँगें, जो सूची के अंत तक पहुँचता है। |
| `sources` | `workday.max_searches` | नहीं | `6` | प्रति बोर्ड पूछे गए शीर्षक। |
| `sources` | `workday.max_details` | नहीं | `15` | प्रत्येक स्वीप (sweep) में प्राप्त पोस्टिंग शरीर (posting bodies). |
| `sources` | `workday.max_boards` | नहीं | `40` | बोर्ड “सीड मोड” (seed mode) में पढ़े जाते हैं; सबसे बड़ा पहले पढ़ा जाता है। |
| `sources` | `workday.states` | नहीं | `[]` | स्टेट फिल्टर। “Empty” का मान `search.location` से प्राप्त होता है। |
| `sources` | `personio.enabled` | नहीं | `true` | Personio स्रोत को चालू या बंद करें। केवल उन देशों के नाम पढ़े जाते हैं जिनके लिए यह सुविधा उपलब्ध है। |
| `sources` | `personio.tenants` | नहीं | `[]` | `{tenant}.jobs.personio.de` के सबडोमेन। यदि सीड लिस्ट (seed lists) सक्षम न हों, तो खाली पढ़ाई कोई बोर्ड (board) नहीं दिखाएगी। |
| `sources` | `recruitee.enabled` | नहीं | `true` | रिक्रूटी (Recruitee) के स्रोत को चालू या बंद करें। |
| `sources` | `recruitee.tenants` | नहीं | `[]` | `{tenant}.recruitee.com` के सबडोमेन। यदि सीड लिस्ट (seed lists) सक्षम न हों, तो खाली पढ़ाई कोई बोर्ड (board) नहीं दिखाएगी। |
| `sources` | `rippling.enabled` | नहीं | `true` | “Rippling” स्रोत को चालू या बंद करें। |
| `sources` | `rippling.boards` | नहीं | `[]` | बोर्ड, `api.rippling.com/platform/api/ats/v1/board/{board}/jobs` पर कार्य करता है। खाली बोर्ड पढ़े नहीं जाते, जब तक सीड लिस्ट (seed lists) सक्षम न हों। |
| `sources` | `builtinnyc.enabled` | नहीं | `false` | केवल न्यूयॉर्क के लिए “Built In” स्रोत को सक्षम करें। |
| `sources` | `builtinnyc.categories` | नहीं | `[]` | “Built In NYC” श्रेणी के पथ, जैसे `jobs/legal`। खाली पथ केवल तभी उपयोग में आते हैं जब “seed lists” सक्षम हों। |
| `sources` | `builtinnyc.detail_pages` | नहीं | `false` | प्रत्येक पोस्टिंग का पूरा पाठ उसके विवरण पृष्ठ से पढ़ें। कुछ अनुरोधों के बाद, “Built In” उन पृष्ठों पर चुनौतियाँ उत्पन्न करता है। |
| `sources` | `computrabajo.enabled` | नहीं | `false` | 18 लैटिन अमेरिकी देशों के लिए “Computrabajo” को सक्षम करें जिनकी सेवा प्रदान की जाती है। |
| `sources` | `computrabajo.queries` | नहीं | `[]` | बोर्ड से पूछे गए शीर्षक। “Empty” में क्षेत्र के स्पेनिश शीर्षकों का उपयोग किया गया है। |
| `sources` | `computrabajo.max_searches` | नहीं | `6` | प्रति स्वीप (sweep) पूछे गए शीर्षक। |
| `sources` | `computrabajo.max_details` | नहीं | `16` | प्रत्येक स्वीप (sweep) में पढ़ी गई पोस्टिंग पृष्ठों की संख्या. |
| `sources` | `locale_boards.enabled` | नहीं | `false` | उस राष्ट्रीय बोर्ड को सक्षम करें जो आपके देश की सेवा करता है। नए अंतर्निहित ATS प्रोफाइल उपलब्ध बोर्ड का स्वचालित रूप से चयन करते हैं। |
| `sources` | `locale_boards.sites` | नहीं | `[]` | केवल उन बोर्ड्स तक सीमित करें जिन्हें आप नामित करते हैं। “Empty” का उपयोग प्रोफाइल देश के लिए सभी बोर्ड्स को दिखाने के लिए किया जाता है। |
| `sources` | `locale_boards.queries` | नहीं | `[]` | प्रत्येक बोर्ड से माँगे गए शीर्षक। खाली क्षेत्र के स्थानीय शीर्षकों का उपयोग करता है। |
| `sources` | `locale_boards.max_searches` | नहीं | `6` | प्रत्येक बोर्ड से प्रत्येक स्वीप (sweep) के दौरान पूछे गए शीर्षक। |
| `sources` | `locale_boards.max_details` | नहीं | `8` | प्रत्येक स्वीप (sweep) में पढ़ी गई पोस्टिंग पृष्ठों की संख्या. |
| `sources` | `free_api.enabled` | नहीं | `false` | छह “कीलेबिहिन” (keyless) स्रोतों को चालू करें। |
| `sources` | `free_api.providers` | नहीं | `[]` | पढ़ने के लिए फीड्स: `remotive`, `remoteok`, `arbeitnow`, `jobicy`, `himalayas`, `working_nomads`। स्वीपी (Sweepy) उनमें से कोई भी नहीं पढ़ता है, जब तक आप कोई एक नाम नहीं चुनते। |
| `sources` | `free_api.max_age_days` | No | `0` | इससे पुरानी पोस्टिंग्स को हटा दें। “`0`” हर पोस्टिंग को संरक्षित रखता है। |
| `sources` | `keyed_api.enabled` | नहीं | `false` | चार कुंजी वाले एग्रीगेटर्स को चालू करें। |
| `sources` | `keyed_api.providers` | नहीं | `[]` | पढ़ने के लिए एग्रीगेटर: `adzuna`, `jooble`, `usajobs`, `findwork`। कोई भी एग्रीगेटर तब तक चलता नहीं है जब तक आप उसका नाम नहीं देते। |
| `sources` | `keyed_api.results_per_title` | नहीं | `25` | प्रति शीर्षक अनुरोध की गई पंक्तियाँ। |
| `cache` | `enabled` | नहीं | `true` | स्वीप्स (sweeps) के बीच डिस्कवरी परिणामों (discovery results) का पुन: उपयोग करें। |
| `cache` | `ttl_seconds` | नहीं | `3600` | “Seconds” स्वीपी (Sweepy) पहले से कैश किए गए परिणामों का पुनः उपयोग करता है। |
| `cache` | `path` | नहीं | `null` | कैश डेटाबेस का स्थान। `null`, `~/.sweepy/cache.db` का उपयोग करता है। और `SWEEPY_CACHE_PATH` दोनों को ही ओवरराइड (override) कर देता है। |
| `history` | `enabled` | नहीं | `true` | उन पोस्टिंग्स को छिपाएँ जिनकी रिपोर्ट पहले ही की जा चुकी है। |
| `history` | `retention_days` | नहीं | `4` | “Days Sweepy”, रिपोर्ट की गई पोस्टिंग को दोबारा प्रकट होने से पहले ही छिपा देता है। |
| `history` | `match` | नहीं | `"url+role"` | `url` केवल एक ही पोस्टिंग पते से मेल खाता है। | `url+role` एक ही शीर्षक, कंपनी, एवं अन्य बोर्ड पर स्थिति से भी मेल खाता है।
| `history` | `path` | नहीं | `null` | इतिहास डेटाबेस का स्थान। | `null` का उपयोग `~/.sweepy/history.db` के साथ किया जाता है, और `SWEEPY_HISTORY_PATH` दोनों को ओवरराइड करता है।
| `orchestrator` | `timeout_per_source_seconds` | नहीं | `180` | Sweepy द्वारा इसे रोके जाने से पहले एक स्रोत कुछ सेकंड तक चल सकता है। |
| `orchestrator` | `parallel_engines` | नहीं | `true` | नेटिव ATS डिस्कवरी और वैकल्पिक इंजनों को एक साथ चलाएँ। |
| `orchestrator` | `engine_stagger_seconds` | नहीं | `3` | नेटिव डिस्कवरी के साथ वैकल्पिक इंजन शुरू करने से पहले देरी। |
| `orchestrator` | `circuit_breaker.failure_threshold` | नहीं | `5` | “Sweepy” उस स्रोत को छोड़ देता है यदि कई बार विफलताएँ (Failures) हो जाती हैं। |
| `orchestrator` | `circuit_breaker.cooldown_seconds` | नहीं | `30` | “Sweepy” द्वारा किसी छूटे हुए स्रोत (source) को पुनः प्रयास करने से पहले प्रतीक्षित समय (seconds)। |
| `report` | `style` | नहीं | `"cards"` | रिपोर्ट लेआउट: `cards` या `legacy`. |
| `report` | `cards_per_page` | नहीं | `6` | प्रत्येक PDF पृष्ठ पर रखे गए कार्ड। |
| `report` | `max_cards` | No | `24` | सबसे अधिक कार्डों की संख्या – `0` या उससे कम – हर मैच में दिखाई जाती है। `max_cards` एवं `max_postings` में से कम संख्या ही पृष्ठों की संख्या का निर्धारण करती है। |
| `report` | `max_postings` | नहीं | `300` | स्कोर की सूची में ऊपरी सीमा; यह सीमा PDF तक पहुँचती है। CSV और JSON में प्रत्येक पंक्ति शामिल है। |
| `report` | `destinations` | नहीं | `[]` | ऐसे अतिरिक्त फ़ोल्डर जिन्हें PDF और PNG फ़ाइलों की कॉपी प्राप्त होती है। |
यदि किसी भी कार्ड में कोई कीवर्ड ओवरलैप है, तो | `report` | `assessment` | No | `"agent"` | `agent` रिपोर्ट को ब्लॉक कर देता है। |`keyword` एजेंट के निर्णय के बिना रिपोर्टों की अनुमति देता है।
| `report` | `handoff` | नहीं | `true` | प्रत्येक ब्लॉक किए गए चैनल के लिए PDF में एक पूर्व-भरा गया खोज लिंक जोड़ें। |
| `report` | `handoff_titles` | नहीं | `2` | प्रत्येक हैंडऑफ़ लिंक में शीर्षक लिखे गए हैं। |
| `export` | `format` | नहीं | `"pdf,csv"` | `pdf`, `csv`, `json`, और `png` का कोई भी मिश्रण, अल्पविराम से अलग किया गया। |
| `export` | `output_dir` | नहीं | `"results"` | आपकी रिपोर्ट फाइलों के लिए एक फोल्डर। Sweepy इसे तब बना देता है जब यह अनुपस्थित हो। |
| `export` | `tracking` | नहीं | `true` | CSV में जॉब-ट्रैकिंग कॉलम जोड़ें: `date_applied`, `status`, `interview_stage`, `offer_amount`, `offer_date`, `follow_up_date`, `contact`, और `notes`। Sweepy, आपके द्वारा दिए गए मानों को उसी प्रोफाइल की बाद की स्कैनिंगों के लिए संग्रहीत रखता है। `false` को केवल कच्चे डेटा के लिए सेट करें। |
| `export` | `description_chars` | नहीं | `0` | CSV में संग्रहीत पोस्टिंग टेक्स्ट के अक्षर | `0` पूरी पोस्टिंग को संग्रहीत करता है। एक धनात्मक संख्या वाक्य की सीमा पर लगती है।
| `export` | `timezone` | नहीं | `"local"` | प्रत्येक रिपोर्ट फ़ाइल के नाम में दिनांक एवं समय से अलग कोई अन्य जानकारी (जैसे: क्लॉक) है। `local` मशीन का प्रतिनिधित्व करता है; `UTC` “समन्वित वैश्विक समय” (Coordinated Universal Time) को दर्शाता है; IANA जैसे नाम, `America/New_York` उस क्षेत्र (टाइमज़ोन) का प्रतिनिधित्व करते हैं; तथा `-05:00` जैसे मान, बिना किसी टाइमज़ोन डेटाबेस के भी कार्य कर सकते हैं। विंडोज पर, IANA नामों के लिए `tzdata` पैकेज की आवश्यकता होती है, जिसे Sweepy अपनी आवश्यकताओं के साथ ही इंस्टॉल कर देता है। |
| `report` | `currency_conversion.enabled` | नहीं | `true` | पोस्टिंग द्वारा मुद्रित आंकड़े के बगल में अपनी मुद्रा में पोस्टिंग का वेतन दिखाएँ। |
| `report` | `currency_conversion.target` | नहीं | `""` | परिवर्तित आंकड़े के लिए मुद्रा कोड। Blank प्रोफ़ाइल देश की मुद्रा का उपयोग करता है, और तालिका में कोई मुद्रा न होने वाला देश परत को बंद कर देता है। |
| `site_search` | `enabled` | नहीं | `true` | बोर्ड-स्कोप्ड को चालू करें `site:` खोज जारी रखें। संग्रहीत कुंजी न होने पर परत कुछ नहीं करती। |
| `site_search` | `provider` | नहीं | `"brave"` | `brave`, `tavily`, या `searxng`. |
| `site_search` | `base_url` | नहीं | `""` | आपका SearXNG पता। केवल के लिए आवश्यक `searxng`, जिसे किसी कुंजी की आवश्यकता नहीं है: URL ही प्रमाण-पत्र है, इसलिए यह प्रोफ़ाइल में रहता है जबकि एक Brave या Tavily कुंजी गुप्त भंडार में जाती है। |
| `site_search` | `cadence` | नहीं | `"weekly"` | रोटेशन कितनी बार आगे बढ़ता है: `every_sweep`, `weekly`, या `custom`. |
| `site_search` | `rotate_days` | नहीं | `7` | रोटेशन चरणों के बीच के दिन। केवल तब उपयोग करें जब `cadence` है `custom`. |
| `site_search` | `queries_per_sweep` | नहीं | `0` | प्रति स्वीप क्वेरीज़ की सीमा `0` के लिए `200`. `0` चुने हुए लय के लिए एक पूरे चक्र को दर्शाता है, और एक कैप उन जोड़ों की रिपोर्ट करता है जिन्हें उसने छोड़ा। |
| `site_search` | `cache_hours` | नहीं | `24` | घंटे एक खोज उत्तर का पुन: उपयोग किया जाता है, `0` के लिए `168`. |
| `log` | `console` | नहीं | `"grouped"` | `grouped` स्टेज हेडर और खाली स्रोतों के प्रत्येक समूह की एक पंक्ति प्रिंट करता है, `verbose` प्रत्येक स्रोत, बोर्ड और URL के लिए एक पंक्ति प्रिंट करता है, और `quiet` केवल स्टेज हेडर और समापन ब्लॉक को प्रिंट करता है। |

:::tip
स्रोतों एवं प्लेटफॉर्म समर्थन के बारे में विवरण [Sources and Platforms](https://pvega62.github.io/software/hi/docs/sweepy/reference/sources-and-platforms.md) में उपलब्ध हैं। वहाँ दी गई नियमावली (gating rules) यह समझाती हैं कि `platforms.*` एवं `sources.*` कैसे एक साथ काम करते हैं। वैकल्पिक ब्लॉक्स `hirehunt`, `openroles`, एवं `jobdrop` भी `sources` के अंतर्गत हैं; [कमांड संदर्भ](https://pvega62.github.io/software/hi/docs/sweepy/reference/cli-reference.md) में उन ब्लॉक्स को नियंत्रित करने वाले फ्लैग्स (flags) सूचीबद्ध हैं।
:::

## अंतर्राष्ट्रीय सेटिंग्स

ये सेटिंग्स यह निर्धारित करती हैं कि “स्वीप” (sweep) किसी स्थानीय बाजार का डेटा पढ़ेगा या संयुक्त राज्य अमेरिका का डेटा। [लोकेल संबंधी सूचनाएँ](https://pvega62.github.io/software/hi/docs/sweepy/locale-caveats.md) उन परिवर्तनों को शामिल करती हैं जो संयुक्त राज्य अमेरिका के बाहर होते हैं। और यह तालिका “मैकेनिक्स” (mechanics) को कवर करती है।

| सेटिंग | यह क्या तय करती है | टिप्पणियाँ |
|:--------|:----------------|:------|
| `country` | रूट, गेट, सीड्स, एवं शीर्षक भाषा | `GB` या `United Kingdom` को स्वीकार करता है। यदि यह छोड़ दिया जाता है, तो `location` से निर्धारित किया जाता है। |
| `locations` | हर वह जगह, जहाँ “एरिया फिल्टर” (Area Filter) काम करता रहता है… | फ़िल्टरिंग के लिए `location` को ओवरराइड (override) किया जाता है। क्वेरी इंजनों को अभी भी एक ही उत्तर की आवश्यकता होती है, जो `primary_location` देता है। |
| `radius_km` / `radius_miles` | किसी शहर या डाक कोड के आसपास की दूरी | किसी डाक कोड के लिए उसके संबंधित देश की जानकारी (डेटा टेबल) आवश्यक है। ऐसा शहर जिसमें उपयोगकर्ताओं की संख्या (`radius_km`) शून्य है, “बंडल्ड सिटी लिस्ट” (Bundled City List) का उपयोग करता है। |
| `radius_unit` | `mi` या `km` | कुंजी-नाम द्वारा संकेतित इकाई को ओवरराइड करता है। |
| `nationwide` | क्या “एरिया फिल्टर” (Area Filter) बिल्कुल भी काम करता है? | `true` इसे नजरअंदाज कर देता है। मान डिफ़ॉल्ट रूप से `true` पर सेट होता है, केवल तभी जब प्रोफ़ाइल खाली छोड़ा जाता है। |
| `sectors` | शीर्षक सूची एवं पहचान सूची | [नौकरी के क्षेत्र](https://pvega62.github.io/software/hi/docs/sweepy/reference/sectors.md) में सभी 23 क्षेत्रों की सूची है। |
| `locale` | शीर्षक भाषा | कोई ऐसा कोड जिसमें कोई “सेक्टर ब्लॉक” (sector block) न हो, जैसे `it`, अंग्रेजी में ही रहता है। |

हर बाजार में ये ही सीमाएँ लागू होती हैं। पेम पार्सर (pay parser) तीन प्रकार के प्रतीकों एवं पाँच प्रकार के कोडों को पहचानता है; बाकी सब कुछ `USD` के रूप में माना जाता है। “शिफ्ट” (shift), “शेड्यूल” (schedule) एवं “क्रेडेंशियल” (credential) फ़िल्टर केवल अंग्रेजी शब्दों के साथ मेल खाते हैं। ये सीमाएँ [लोकेल संबंधी निर्देशों](https://pvega62.github.io/software/hi/docs/sweepy/locale-caveats.md) में भी दी गई हैं।

## रिज्यूमे ट्रैक्स \{#resume-tracks\}

“ट्रैक” (Track) वास्तव में एक नामित रिज्यूमे (Resume) है। जब आप दो अलग-अलग पदों/शीर्षकों को लक्षित करते हैं एवं प्रत्येक पद के लिए सही दस्तावेज़ का मूल्यांकन करना चाहते हैं, तो “ट्रैक” का उपयोग करें।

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

प्रत्येक प्रविष्टि में चार फ़ील्ड होते हैं:

- **`name`** ट्रैक को चिह्नित करता है। रिपोर्ट कार्ड में यह लेबल दिखाया जाता है; इसलिए इस पर एक या दो शब्द लिखें।
- **`path`** उस ट्रैक के रिज्यूमे की PDF फ़ाइल को दर्शाता है, जबकि **DOCX** उस ट्रैक की अन्य आवश्यक फ़ाइल को दर्शाता है.
- **`color`** बैज का रंग निर्धारित करता है। `#1D4ED8` जैसा हेक्स कोड, या `navy` जैसा रंग-नाम उपयोग में लाएँ।
- **`route_keywords`** यह तय करता है कि Sweepy किन पोस्टिंग्स को इस ट्रैक में आवंटित करता है।

प्रत्येक पोस्ट में दी गई “कीवर्ड” (keyword) संबंधी जानकारियाँ एक-दूसरे के साथ ओवरलैप (overlap) करती हैं। यह पोस्टिंग के शीर्षक एवं विवरण, तथा प्रत्येक ट्रैक के “`route_keywords`” के बीच “पूर्ण-शब्द संगतियों” (whole-word matches) की गिनती करता है। “Sweepy” उस ट्रैक को पोस्टिंग (posting) सौंपता है जिसमें सबसे अधिक काउंट (count) होता है। जब दो ट्रैक (tracks) बराबर हो जाते हैं, तो “Sweepy” आपकी सूची (list) में दिए गए पहले ट्रैक का उपयोग करता है।

:::tip
`route_keywords` रिज्यूमे पर पोस्टिंग भेजें, और मैच प्रतिशत (match percentage) कभी भी नहीं बदलता। प्रत्येक भूमिका-परिवार (role family) द्वारा अपनी पोस्टिंगों में वास्तव में उपयोग किए जाने वाले वाक्यांशों (phrases) को जोड़ें।
:::

`tracks` को छोड़ दें और Sweepy, `resume.path` को एक निहित ट्रैक के रूप में उपयोग करता है।

## रिज्यूमे के समानार्थी \{#resume-synonyms\}

`resume.synonyms` में ऐसे शब्द समूह होते हैं जिनका एक ही अर्थ होता है। Sweepy, समूह में प्रत्येक शब्द को बाकी शब्दों के समान ही मानता है; इसलिए मेल खाने की प्रक्रिया दोनों तरफ से संभव है। विस्तृत फॉर्मेटिंग जानकारी के लिए [उद्योग-विशिष्ट शब्दों को जोड़ना](https://pvega62.github.io/software/hi/docs/sweepy/guides/resume-tips.md#adding-industry-specific-terms) देखें।

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  synonyms:
    - ["e-discovery", "ediscovery", "electronic discovery"]
    - ["legal research", "case law research"]
    - ["docketing", "case calendaring"]
    - ["legal assistant", "legal secretary"]
    - ["contract review", "contract analysis", "agreement review"]
```

किसी समूह को कम से कम दो शब्द/अवधारणाएँ (terms) आवश्यक होती हैं; अन्यथा “Sweepy” उस समूह को नजरअंदाज कर देता है। “मैचिंग” (Matching) प्रक्रिया में शब्दों के बड़े/छोटे अक्षरों का ध्यान नहीं रखा जाता, एवं सामान्य एकवचनीय (singular) एवं बहुवचनीय (plural) रूपों को भी समान रूप से ही संबोधित किया जाता है। हालाँकि, यह इंजन पूरे वाक्यांशों (phrases) का भी मिलान करता है; इसलिए यदि आप दोनों वाक्यांशों की गिनती करना चाहते हैं, तो उन्हें अलग-अलग शब्दों के रूप में ही सूचीबद्ध करें (जैसे: `legal research` एवं `legal researcher`)।

एलेक्स ने अपने रिज्यूमे में `e-discovery` लिखा है। अब ऐसी पोस्टिंग मिली है जिसमें `electronic discovery` लिखा है, क्योंकि दोनों शब्द एक ही समूह से संबंधित हैं।

:::tip
जब भी आपको एक ही गलती दो बार दिखाई दे, तब एक समूह जोड़ें। पोस्टिंग के शब्द बिल्कुल वैसे ही समूह में अपनी परिभाषा के बगल में कॉपी करें।
:::

## सामान्य फॉर्मेटिंग त्रुटियाँ

अधिकांश खराब प्रोफाइल कुछ सामान्य त्रुटियों के कारण होते हैं।

**विंडोज पथों में फॉरवर्ड स्लैश (forward slash) या डबल बैकस्लैश की आवश्यकता होती है।** YAML एक बैकस्लैश को एस्केप कैरेक्टर (escape character) के रूप में पढ़ता है; ऐसे पथ `C:\Users\Alex` फाइल को नष्ट कर देते हैं।

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  path: "C:/Users/Alex/Documents/Alex_Rivera_Resume.pdf"     # ✅ works
  # path: "C:\\Users\\Alex\\Documents\\Alex_Rivera_Resume.pdf"  # ✅ also works
  # path: "C:\Users\Alex\Documents\Alex_Rivera_Resume.pdf"      # ❌ breaks YAML
```

:::caution
पथ में एक भी बैकस्लैश Sweepy को आपका प्रोफाइल पढ़ने से रोक देता है। सेटअप विजार्ड (setup wizard) आपके लिए फॉरवर्ड स्लैश लिख देता है, इसलिए हाथ से संपादित करते समय उसी शैली का उपयोग करें।
:::

**कमेंट `#` से शुरू होते हैं।** Sweepy, किसी भी पंक्ति में `#` के बाद आने वाली सभी चीजों को नजरअंदाज कर देता है। कमेंटों का उपयोग यह बताने के लिए करें कि कोई मान (value) क्यों महत्वपूर्ण है (जैसा कि उदाहरण प्रोफाइल में किया गया है)।

**इंडेंटेशन (indentation) संरचना को निर्धारित करता है।** प्रत्येक स्तर को दो स्पेस से इंडेंट करें; फाइल में कहीं भी एक टैब (tab) लगने पर YAML का अर्थ बदल जाता है।
