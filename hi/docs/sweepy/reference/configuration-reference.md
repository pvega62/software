# प्रोफ़ाइल कॉन्फ़िगरेशन संदर्भ

> Sweepy प्रोफ़ाइल द्वारा स्वीकृत प्रत्येक सेटिंग की जानकारी, जिसमें खोज फ़िल्टर, रिज़्यूम ट्रैक, नौकरी के स्रोत, रिपोर्ट लेआउट एवं निर्यात प्रारूप शामिल हैं।

यह पृष्ठ Sweepy प्रोफ़ाइल द्वारा स्वीकृत प्रत्येक सेटिंग की सूची प्रदान करता है; प्रोफ़ाइल संपादित करते समय इसे खुला रखें। मार्गदर्शित विवरण के लिए [Sweepy की सेटअप प्रक्रिया](https://pvega62.github.io/software/hi/docs/sweepy/setup.md) देखें।

## प्रोफ़ाइल कहाँ संग्रहीत होती हैं?

Sweepy, आपकी Sweepy डायरेक्टरी के अंदर की `profiles/` फ़ोल्डर से प्रोफ़ाइलें पढ़ता है। प्रत्येक प्रोफ़ाइल YAML प्रारूप में होती है, जो इंडेंटेशन एवं कॉलनों द्वारा संगठित होती है। इसे Notepad, VS Code या किसी अन्य टेक्स्ट एडिटर में खोलें।

`config.sample.yaml` से या किसी पूर्वनिर्धारित मान (जैसे `profiles/paralegal_nyc.yaml`) से शुरू करें। एक टेम्पलेट की कॉपी लें, उसका नाम बदलें, और उसमें मौजूद मान संपादित करें।

```powershell title="टर्मिनल"
copy config.sample.yaml profiles\my_search.yaml
notepad profiles\my_search.yaml
```

प्रोफ़ाइल में आपकी समस्त कॉन्फ़िगरेशन जानकारी होती है; जितनी चाहें प्रोफ़ाइलें बनाएँ (प्रत्येक शहर/पद के लिए एक)। Sweepy, प्रोफ़ाइल के अलावा अन्य जगहों (डिस्कवरी कैश, हिस्ट्री डेटाबेस आदि) में भी प्रोफ़ाइल जानकारी संग्रहीत रखता है।

```powershell title="टर्मिनल"
sweepy --profile profiles/my_search.yaml
```

:::note
एक प्रोफ़ाइल में आपकी समस्त कॉन्फ़िगरेशन जानकारी संग्रहीत होती है। आप जितने चाहें प्रोफ़ाइल बना सकते हैं – प्रत्येक शहर या भूमिका-समूह के लिए एक प्रोफ़ाइल। Sweepy, प्रोफ़ाइल के बाहर “स्वीप स्टेट” (sweep state) को “डिस्कवरी कैश” (discovery cache), “हिस्ट्री डेटाबेस” (history database), एवं फ़ोल्डरों `logs/` एवं `results/` में रखता है।
:::

:::caution
अंतर (स्पेस) से इंडेंट करें, कभी भी टैब से नहीं। YAML टैब को अस्वीकार करता है, और एक भी अकेला टैब पूरे प्रोफ़ाइल को अपठनीय बना देता है।
:::

## पूर्ण प्रोफ़ाइल उदाहरण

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
  # Optional. Omit it and Sweepy runs JobSpy plus the native ATS readers.
  enabled: [jobspy, ats, keyed_api]

  jobspy:
    linkedin: true
    indeed: true
    glassdoor: true
    zip_recruiter: true

  # Leave a list empty to fall back to the seed lists in data/sources/.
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

# ─── Exports ──────────────────────────────────────
export:
  format: "pdf,csv,json"  # add "png" for page images
  output_dir: "results"
  tracking: true          # job-tracking columns in the CSV
  description_chars: 1000 # posting excerpt length in the CSV and JSON
  timezone: "local"       # clock behind the report filename stamp
```

## प्रत्येक सेटिंग

Sweepy आपके छोड़े गए किसी भी सेटिंग के लिए नीचे दिए गए डिफ़ॉल्ट मानों पर वापस जाता है। एक उपयोगी स्वीप के लिए शीर्षक स्रोत और एक स्थान: `search.titles` या `search.sectors`, साथ ही `search.location`, `search.locations`, या `search.nationwide` आवश्यक है। जब `must_have_skills` स्कोरिंग शब्द प्रदान करता है तो `resume.path` वैकल्पिक है।

| अनुभाग | कुंजी | आवश्यक | डिफ़ॉल्ट | विवरण |
|:--------|:----|:--------:|:-------:|:------------|
| शीर्ष स्तर | `name` | नहीं | `"Job Seeker"` | आपका नाम। PDF रिपोर्ट हेडर में दिखाई देता है। |
| शीर्ष स्तर | `debug` | नहीं | `false` | `true` को `logs/` में रोटेटिंग डीबग लॉग लिखने के लिए सेट करें। |
| `search` | `titles` | हाँ* | `[]` | आपके लक्षित नौकरी शीर्षक। Sweepy एक साथ सभी शीर्षकों की खोज करता है। जब तक `sectors` सूची न भरे, यह आवश्यक है। |
| `search` | `sectors` | नहीं | `[]` | मानक व्यावसायिक वर्गीकरण (SOC) क्षेत्र कोड। [नौकरी क्षेत्र](https://pvega62.github.io/software/hi/docs/sweepy/reference/sectors.md) देखें। |
| `search` | `sector` | नहीं | `""` | `sectors` के लिए एकल-क्षेत्र संक्षिप्त रूप। |
| `search` | `title_aliases` | नहीं | `{}` | एक शीर्षक से उन शब्दों तक का मैप जो उससे भी मेल खाते हैं। उपनाम भी क्वेरी बन जाते हैं। |
| `search` | `exclude_titles` | नहीं | `[]` | ऐसे शीर्षक जो दिखने में करीब हैं लेकिन अलग नौकरी हैं। बाहर करने का नियम केवल तब लागू होता है जब कोई चुना गया क्षेत्र वह शीर्षक न चाहे। |
| `search` | `location` | हाँ* | `""` | आपका बाज़ार, जिसे `"City, State"` या `"City, Country"` के रूप में लिखा जाता है। जब तक `locations` या `nationwide` खोज को न कवर करे, यह आवश्यक है। |
| `search` | `locations` | नहीं | `[]` | रखने के लिए एक से अधिक स्थान। फ़िल्टरिंग के लिए `location` को ओवरराइड करता है। |
| `search` | `primary_location` | नहीं | `""` | वह एक स्थान जहाँ क्वेरी इंजन खोज करते हैं। पहले `location` पर, फिर `locations` में पहली प्रविष्टि पर, फिर `zip` पर वापस जाता है। |
| `search` | `country` | नहीं | `""` | दो-अक्षरीय कोड या देश का नाम। Indeed और Adzuna इंडेक्स, सीड लाइनें, शीर्षक भाषा, और देश गेट सेट करता है। |
| `search` | `zip` | नहीं | `""` | रेडियस फ़िल्टर के लिए डाक कोड। चेकआउट में संयुक्त राज्य अमेरिका तालिका शामिल है। `python tools/fetch_geo_data.py --postal <CC>` से दूसरा देश बनाएँ। तालिका में न आने वाला कोड शहर पर वापस जाता है। |
| `search` | `radius_miles` | नहीं | `0` | मील में त्रिज्या। `0` विस्तार को छोड़ देता है। |
| `search` | `radius_km` | नहीं | `0` | किलोमीटर में त्रिज्या। |
| `search` | `radius_unit` | नहीं | देश | `mi` या `km`। यह कुंजी द्वारा संकेतित इकाई को ओवरराइड करता है। |
| `search` | `nationwide` | नहीं | कोई स्थान नहीं | `true` स्थान फ़िल्टर को नज़रअंदाज़ करता है। केवल तभी `true` पर डिफ़ॉल्ट होता है जब प्रोफ़ाइल स्थान को खाली छोड़ती है। |
| `search` | `remote_only` | नहीं | `false` | “Set `true`” को केवल रिमोट भूमिकाओं (remote roles) के लिए सेट करें। |
| `search` | `include_remote` | नहीं | `true` | दूरस्थ भूमिकाओं को हटाने के लिए `false` सेट करें। |
| `search` | `include_hybrid` | नहीं | `true` | “हाइब्रिड भूमिकाओं” को हटाने के लिए “Set `false`” का उपयोग करें। |
| `search` | `min_salary` | नहीं | `0` | वार्षिक वेतन न्यूनतम, प्रोफ़ाइल देश की मुद्रा में पढ़ा जाता है। `0` फ़िल्टर को निष्क्रिय करता है। |
| `search` | `salary_from_description` | नहीं | `true` | जब बोर्ड संरचित वेतन प्रकाशित नहीं करता, तो पोस्टिंग पाठ से वेतन सीमाएँ पढ़ें। |
| `search` | `shifts` | नहीं | `[]` | इन शिफ्टों को बनाए रखें। `first`, `second`, `third`, `night`, `rotating` जैसे अंग्रेज़ी शब्द। |
| `search` | `schedules` | नहीं | `[]` | इन शेड्यूलों को बनाए रखें। `full-time`, `part-time`, `weekend`, `seasonal`। |
| `search` | `credentials_required` | नहीं | `[]` | ऐसी पोस्टिंगें बनाए रखें जिनमें इनमें से कोई एक शब्द हो। |
| `search` | `credentials_excluded` | नहीं | `[]` | ऐसी पोस्टिंगें हटा दें जिनमें इनमें से कोई एक शब्द हो। |
| `search` | `max_queries` | नहीं | `12` | प्रति स्थान भेजे गए शीर्षक। सीमा से अधिक शीर्षक फिर भी बोर्ड पोस्टिंगों को पहचानते हैं। |
| `search` | `max_query_pairs` | नहीं | `12` | शीर्षकों और स्थानों के गुणनफल पर ऊपरी सीमा। |
| `search` | `max_locale_queries` | नहीं | `4` | प्रति स्वीप स्थानीय भाषा के शीर्षक भेजे जाते हैं। `0` सभी को भेजता है। |
| `search` | `unknown_location` | नहीं | `"keep"` | `keep` अपठनीय स्थान वाली पोस्टिंग को संरक्षित रखता है। `drop` उसे हटा देता है। |
| `search` | `locale` | नहीं | देश | शीर्षक भाषा। यह देश मैपिंग को ओवरराइड करता है। |
| `search` | `backfill` | नहीं | `true` | बिना बॉडी के आई हुई शीर्ष भूमिकाओं के लिए पोस्टिंग पाठ प्राप्त करें। |
| `search` | `backfill_limit` | नहीं | `40` | बैकफिल के दौरान प्रति स्वीप प्राप्त की गई भूमिकाएँ। |
| `resume` | `path` | नहीं | `""` | आपके रेज़्यूमे PDF या Word (DOCX) फ़ाइल का पथ। `must_have_skills` पर स्कोर करने के लिए इसे खाली छोड़ें। |
| `resume` | `must_have_skills` | नहीं | `[]` | वे शब्द जिन्हें सबसे अधिक अंक मिलते हैं। |
| `resume` | `keywords_weight` | नहीं | `1.0` | कौशल-मेल वाले पदों के लिए गुणाकार। उच्च मानों को अधिक इनाम मिलता है। |
| `resume` | `synonyms` | नहीं | `[]` | परस्पर-प्रतिस्थापनीय शब्दों के समूह। [रिज्यूमे सिंनॉनिम्स](#resume-synonyms) देखें। |
| `resume` | `tracks` | नहीं | `[]` | प्रत्येक भूमिका-परिवार के लिए एक ही रिज्यूमे। [रिज्यूमे ट्रैक्स](#resume-tracks) देखें। |
| `resume.tracks[]` | `name` | हाँ | न/उपलब्ध | यह लेबल रिपोर्ट कार्ड पर एवं ट्रैक-बैज में दिखाया जाता है। |
| `resume.tracks[]` | `path` | हाँ | न/उपलब्ध | उस ट्रैक के रिज्यूमे-PDF या DOCX फ़ाइल का पथ। |
| `resume.tracks[]` | `color` | नहीं | `#1D4ED8` | बैज का रंग हेक्स-कोड या रंग-नाम (जैसे `navy`) के रूप में। |
| `resume.tracks[]` | `route_keywords` | नहीं | `[]` | ऐसे कीवर्ड जो किसी पद को इस ट्रैक से जोड़ते हैं। |
| `platforms` | `greenhouse` | नहीं | `true` | Greenhouse खोजें चलाएँ। |
| `platforms` | `ashby` | नहीं | `true` | Ashby खोजें चलाएँ। |
| `platforms` | `lever` | नहीं | `true` | “लेवर” खोजें चलाएँ। |
| `platforms` | `workable` | नहीं | `true` | “वर्केबल” खोजें चलाएँ। |
| `platforms` | `smartrecruiters` | नहीं | `true` | SmartRecruiters खोजें चलाएँ। |
| `platforms` | `workday` | नहीं | `true` | Workday खोजें चलाएँ। |
| `platforms` | `personio` | नहीं | `true` | Personio खोजें चलाएँ। |
| `platforms` | `recruitee` | नहीं | `true` | Recruitee खोजें चलाएँ। |
| `platforms` | `rippling` | नहीं | `true` | Rippling खोजें चलाएँ। |
| `platforms` | `aggregators` | नहीं | `false` | “रेमोटिव” एवं “एडज़ुना” जैसे मुफ्त एग्रीगेटरों का उपयोग करें। |
| `platforms` | `custom` | नहीं | `[]` | अतिरिक्त आवेदक-ट्रैकिंग प्रणालियाँ (ATS)। प्रत्येक प्रविष्टि में `name`, `domain`, एवं `enabled` आवश्यक हैं। |
| `sources` | `enabled` | नहीं | `["jobspy", "ats"]` | चलाने के लिए इंजन। प्रत्येक को इंस्टॉल या कॉन्फ़िगर करने के बाद `hirehunt`, `openroles`, `jobdrop`, `free_api`, या `keyed_api` जोड़ें। [स्रोत और प्लेटफ़ॉर्म](https://pvega62.github.io/software/hi/docs/sweepy/reference/sources-and-platforms.md) देखें। |
| `sources` | `jobspy.linkedin` | नहीं | `true` | `python-jobspy` के माध्यम से LinkedIn पर क्वेरी करें। |
| `sources` | `jobspy.indeed` | नहीं | `true` | `python-jobspy` के माध्यम से Indeed पर क्वेरी करें। |
| `sources` | `jobspy.glassdoor` | नहीं | `true` | `python-jobspy` के माध्यम से Glassdoor पर क्वेरी करें। |
| `sources` | `jobspy.zip_recruiter` | नहीं | `true` | `python-jobspy` के माध्यम से ZipRecruiter पर क्वेरी करें। |
| `sources` | `jobspy.sites` | नहीं | `["linkedin", "indeed", "glassdoor", "zip_recruiter"]` | JobSpy बोर्ड सूची के रूप में। `jobspy.linkedin` शैली के बूलियन पर प्राथमिकता रखता है। |
| `sources` | `jobspy.fetch_descriptions` | नहीं | `true` | स्कोरिंग हेतु पूरा पोस्टिंग पाठ प्राप्त करें। कम स्कोर वाली पोस्टिंगों के लिए “`false`” का उपयोग करें। |
| `sources` | `jobspy.proxies` | नहीं | `[]` | “Proxy” लक्ष्य “`user:pass@host:port`” के रूप में लिखे जाते हैं। “Proxy” क्रेडेंशियल आपके कंप्यूटर पर ही रहते हैं। |
| `sources` | `jobspy.user_agent` | नहीं | `null` | JobSpy अनुरोधों के लिए यूज़र एजेंट। बिल्ट-इन Chrome मान का उपयोग करने के लिए इसे छोड़ दें। |
| `sources` | `greenhouse.enabled` | नहीं | `true` | Greenhouse स्रोत को चालू या बंद करें। |
| `sources` | `greenhouse.boards` | नहीं | `[]` | Greenhouse बोर्ड टोकन। खाली होने पर `data/sources/greenhouse_boards.txt` पर वापस जाया जाता है। |
| `sources` | `greenhouse.discovery` | नहीं | `"standard"` | `broad` 619 बंडल्ड स्लग्स को किसी भी `boards` नामों में जोड़ता है। |
| `sources` | `greenhouse.concurrency` | नहीं | `1` | बोर्ड एक साथ पढ़े जाते हैं। ब्रॉड मोड डिफ़ॉल्ट रूप से `20` होता है। |
| `sources` | `ashby.enabled` | नहीं | `true` | एश्बी स्रोत को चालू या बंद करें। |
| `sources` | `ashby.orgs` | नहीं | `[]` | एश्बी संगठन स्लग। खाली होने पर `data/sources/ashby_orgs.txt` का उपयोग होता है। |
| `sources` | `lever.enabled` | नहीं | `true` | “गेट द लीवर” (Gate the Lever) को चालू या बंद करें। |
| `sources` | `lever.companies` | नहीं | `[]` | “लीवर कंपनी” (Lever company) के टोकन। खाली होने पर मान्यता `data/sources/lever_companies.txt` को मिलती है। |
| `sources` | `workable.enabled` | नहीं | `true` | कार्ययोग्य स्रोत को चालू/बंद करें। |
| `sources` | `workable.slugs` | नहीं | `[]` | कार्ययोग्य खाता-नाम (account slugs)। खाली होने पर `data/sources/workable_slugs.txt` पर वापस जाया जाता है। |
| `sources` | `smartrecruiters.enabled` | नहीं | `true` | स्मार्टरिक्रूटर्स स्रोत को चालू या बंद करें। |
| `sources` | `smartrecruiters.slugs` | नहीं | `[]` | कंपनी पहचानकर्ता। खाली होने पर `data/sources/smartrecruiters_slugs.txt` का उपयोग होता है। |
| `sources` | `smartrecruiters.country` | नहीं | `""` | रीडर द्वारा पोस्टिंग बॉडी प्राप्त करने से पहले दो-अक्षरी ISO देश कोड फ़िल्टर लागू होता है। |
| `sources` | `smartrecruiters.max_details` | नहीं | `40` | शीर्षक मिलान के बाद प्रत्येक नियोक्ता के लिए बॉडी प्राप्त की जाती है। |
| `sources` | `workday.enabled` | नहीं | `true` | वर्कडे स्रोत को चालू या बंद करें। |
| `sources` | `workday.boards` | नहीं | `[]` | `{tenant}.{host}/{site}` प्रविष्टियाँ। खाली होने पर 36 सत्यापित सीड्स का उपयोग होता है। |
| `sources` | `workday.pages` | नहीं | `3` | प्रति बोर्ड 20 पोस्टिंगों के पृष्ठ पढ़े जाते हैं। |
| `sources` | `workday.search` | नहीं | `true` | प्रत्येक बोर्ड से शीर्षक माँगा जाता है, जो सूची में काफी नीचे स्थित पोस्टिंग तक पहुँचता है। |
| `sources` | `workday.max_searches` | नहीं | `6` | प्रति बोर्ड माँगे गए शीर्षक। |
| `sources` | `workday.max_details` | नहीं | `15` | प्रति स्वीप प्राप्त किए गए पोस्टिंग बॉडी। |
| `sources` | `workday.max_boards` | नहीं | `40` | सीड मोड में पढ़े गए बोर्ड, सबसे बड़ा पहले। |
| `sources` | `workday.states` | नहीं | `[]` | स्टेट फ़िल्टर। खाली होने पर यह `search.location` से निकाला जाता है। |
| `sources` | `personio.enabled` | नहीं | `true` | Personio स्रोत को चालू या बंद करें। यह केवल उन देशों को पढ़ता है जिनका इसके सीड्स में उल्लेख है। |
| `sources` | `personio.tenants` | नहीं | `[]` | `{tenant}.jobs.personio.de` के उपडोमेन। |
| `sources` | `recruitee.enabled` | नहीं | `true` | Recruitee स्रोत को चालू या बंद करें। |
| `sources` | `recruitee.tenants` | नहीं | `[]` | `{tenant}.recruitee.com` के उपडोमेन। |
| `sources` | `rippling.enabled` | नहीं | `true` | Rippling स्रोत को चालू या बंद करें। |
| `sources` | `rippling.boards` | नहीं | `[]` | `api.rippling.com/platform/api/ats/v1/board/{board}/jobs` पर बोर्ड स्लग। |
| `sources` | `builtinnyc.enabled` | नहीं | `true` | “Built In NYC” स्रोत को चालू/बंद करें। |
| `sources` | `builtinnyc.categories` | नहीं | `[]` | “Built In NYC” श्रेणी के पथ, जैसे `jobs/legal`। खाली होने पर `data/sources/builtin_categories.txt` पर वापस जाएँ। |
| `sources` | `builtinnyc.detail_pages` | नहीं | `false` | प्रत्येक पोस्टिंग का पूरा पाठ उसके विवरण पृष्ठ से पढ़ें। Built In कुछ अनुरोधों के बाद उन पृष्ठों को चुनौती देता है। |
| `sources` | `computrabajo.enabled` | नहीं | `true` | Computrabajo स्रोत को चालू या बंद करें। यह केवल उन 18 देशों को पढ़ता है जहाँ एक साइट है। |
| `sources` | `computrabajo.queries` | नहीं | `[]` | बोर्ड से मांगे जाने वाले शीर्षक। खाली होने पर क्षेत्र के स्पेनिश शीर्षक उपयोग किए जाते हैं। |
| `sources` | `computrabajo.max_searches` | नहीं | `6` | प्रति स्वीप माँगे गए शीर्षक। |
| `sources` | `computrabajo.max_details` | नहीं | `16` | प्रति स्वीप पढ़ी गई पोस्टिंग पृष्ठ। |
| `sources` | `locale_boards.enabled` | नहीं | `false` | 21 राष्ट्रीय बोर्ड सक्षम करें। कंट्री गेट आपकी खोज के लिए उपयुक्त बोर्ड चुनता है। |
| `sources` | `locale_boards.sites` | नहीं | `[]` | आपके द्वारा नामित बोर्डों तक सीमित करें। खाली छोड़ने पर प्रोफ़ाइल देश के लिए सभी बोर्ड उपयोग होते हैं। |
| `sources` | `locale_boards.queries` | नहीं | `[]` | प्रत्येक बोर्ड से माँगे गए शीर्षक। खाली छोड़ने पर क्षेत्र के स्थानीय शीर्षक उपयोग होते हैं। |
| `sources` | `locale_boards.max_searches` | नहीं | `6` | प्रति स्वीप प्रत्येक बोर्ड से माँगे गए शीर्षक। |
| `sources` | `locale_boards.max_details` | नहीं | `8` | प्रति स्वीप पढ़ी गई पोस्टिंग पृष्ठ। |
| `sources` | `free_api.enabled` | नहीं | `false` | छह की-लेस फ़ीड सक्षम करें। |
| `sources` | `free_api.providers` | नहीं | `[]` | पढ़ने योग्य फ़ीड: `remotive`, `remoteok`, `arbeitnow`, `jobicy`, `himalayas`, `working_nomads`। आप द्वारा कोई नामित करने तक Sweepy इनमें से कोई भी नहीं पढ़ता। |
| `sources` | `free_api.max_age_days` | नहीं | `0` | इससे पुरानी पोस्टिंग्स हटा दें। `0` हर पोस्टिंग को रखता है। |
| `sources` | `keyed_api.enabled` | नहीं | `false` | चार कीड एग्रीगेटर सक्षम करें। |
| `sources` | `keyed_api.providers` | नहीं | `[]` | पढ़ने योग्य एग्रीगेटर: `adzuna`, `jooble`, `usajobs`, `findwork`। आप द्वारा नामित करने तक कोई भी नहीं चलता। |
| `sources` | `keyed_api.results_per_title` | नहीं | `25` | प्रति शीर्षक अनुरोधित पंक्तियाँ। |
| `cache` | `enabled` | नहीं | `true` | अलग-अलग स्कैनों के बीच परिणामों का पुनः उपयोग करें। |
| `cache` | `ttl_seconds` | नहीं | `3600` | “Sweepy” किसी कैश्ड परिणाम का पुनः उपयोग करता है। |
| `cache` | `path` | नहीं | `null` | कैश डेटाबेस का स्थान। “`null`” “`~/.sweepy/cache.db`” का उपयोग करता है; “`SWEEPY_CACHE_PATH`” दोनों को ओवरराइड करता है। |
| `history` | `enabled` | नहीं | `true` | उन पोस्टिंग्स को छिपाएँ जिनकी रिपोर्ट पहले ही की जा चुकी है। |
| `history` | `retention_days` | नहीं | `4` | “Sweepy”, रिपोर्ट की गई पोस्टिंग को उसके फिर से प्रकाशित होने से पहले ही छिपा देता है। |
| `history` | `match` | नहीं | `"url+role"` | `url` केवल एक ही पोस्टिंग पते से मेल खाता है। | `url+role` उसी शीर्षक, कंपनी, एवं स्थान से भी मेल खाता है (जो किसी अन्य बोर्ड पर है)।
| `history` | `path` | नहीं | `null` | इतिहास डेटाबेस का स्थान। | `null`, `~/.sweepy/history.db` का उपयोग करता है, और `SWEEPY_HISTORY_PATH` दोनों को ओवरराइड करता है।
| `orchestrator` | `timeout_per_source_seconds` | नहीं | `180` | “Sweepy” इसे रोकने से पहले एक स्रोत कुछ सेकंड तक चल सकता है। |
| `orchestrator` | `circuit_breaker.failure_threshold` | नहीं | `5` | “Sweepy” उस स्रोत को छोड़ देता है यदि लगातार विफलताएँ होती हैं। |
| `orchestrator` | `circuit_breaker.cooldown_seconds` | नहीं | `30` | “Sweepy” द्वारा किसी छोड़े गए स्रोत (source) को पुनः प्रयास करने से पहले प्रतीक्षित समय (seconds)। |
| `report` | `style` | नहीं | `"cards"` | रिपोर्ट लेआउट: `cards` या `legacy`. |
| `report` | `cards_per_page` | नहीं | `6` | प्रत्येक PDF पृष्ठ पर रखे गए कार्ड। |
| `report` | `max_cards` | नहीं | `24` | कार्डों की अधिकतम संख्या। `0` या उससे कम हर मेल दिखाता है। `max_cards` और `max_postings` में से छोटी संख्या पृष्ठों की गिनती तय करती है। |
| `report` | `max_postings` | नहीं | `300` | PDF तक पहुँचने वाली स्कोर की गई सूची पर ऊपरी सीमा। CSV और JSON हर पंक्ति ले जाते हैं। |
| `report` | `destinations` | नहीं | `[]` | ऐसे अतिरिक्त फ़ोल्डर जिन्हें PDF एवं PNG फ़ाइलों की कॉपी प्राप्त होती है। |
| `report` | `assessment` | नहीं | `"agent"` | `agent` कोई रिपोर्ट ब्लॉक कर देता है जब किसी भी कार्ड में केवल कीवर्ड ओवरलैप हो। `keyword` ऐजेंट निर्णयों के बिना रिपोर्टों की अनुमति देता है। |
| `report` | `handoff` | नहीं | `true` | प्रत्येक ब्लॉक किए गए चैनल के लिए PDF में एक पूर्व-भरा खोज लिंक जोड़ें। |
| `report` | `handoff_titles` | नहीं | `2` | प्रत्येक हैंडऑफ लिंक में लिखे गए शीर्षक। |
| `export` | `format` | नहीं | `"pdf,csv"` | `pdf`, `csv`, `json`, और `png` का कोई भी मिश्रण, अल्पविराम से अलग किया गया। |
| `export` | `output_dir` | नहीं | `"results"` | आपकी रिपोर्ट फ़ाइलों के लिए एक फ़ोल्डर। Sweepy इसे तब बनाता है जब यह अनुपस्थित हो। |
| `export` | `tracking` | नहीं | `true` | CSV में जॉब-ट्रैकिंग कॉलम जोड़ें: `date_applied`, `status`, `interview_stage`, `offer_amount`, `offer_date`, `follow_up_date`, `contact`, एवं `notes`। Sweepy, आपके द्वारा दर्ज किए गए मानों को बाद की स्कैनिंगों के लिए संग्रहीत रखता है। `false` केवल कच्चे डेटा के लिए है। |
| `export` | `description_chars` | नहीं | `0` | पोस्टिंग पाठ के अक्षर CSV और JSON में सहेजे जाते हैं। `0` पूरी पोस्टिंग सहेजता है। धनात्मक संख्या वाक्य सीमा पर कटौती करती है। |
| `export` | `timezone` | नहीं | `"local"` | प्रत्येक रिपोर्ट फ़ाइल नाम में तारीख और समय के पीछे क्लॉक। `local` मशीन का अनुसरण करता है, `UTC` Coordinated Universal Time फ़िक्स करता है, उस ज़ोन के बाद IANA नाम जैसे `America/New_York` आता है, और `-05:00` जैसा ऑफ़सेट टाइमज़ोन डेटाबेस के बिना काम करता है। Windows पर, IANA नामों के लिए `tzdata` पैकेज चाहिए, जिसे Sweepy अपनी आवश्यकताओं के साथ इंस्टॉल करता है। |

:::tip
स्रोतों और प्लेटफ़ॉर्म समर्थन का विवरण [स्रोत और प्लेटफ़ॉर्म](https://pvega62.github.io/software/hi/docs/sweepy/reference/sources-and-platforms.md) में दिया गया है। वहाँ के गेटिंग नियम बताते हैं कि `platforms.*` और `sources.*` कैसे मिलकर काम करते हैं। वैकल्पिक `hirehunt`, `openroles`, और `jobdrop` ब्लॉक भी `sources` के अंतर्गत आते हैं, और [कमांड-लाइन संदर्भ](https://pvega62.github.io/software/hi/docs/sweepy/reference/cli-reference.md) उनकी कुंजियाँ सेट करने वाले फ़्लैग्स की सूची देता है।
:::

## रिज़्यूमे ट्रैक

ये सेटिंग्स तय करती हैं कि स्वीप स्थानीय बाज़ार पढ़े या संयुक्त राज्य अमेरिका का बाज़ार। [लोकेल संबंधी सावधानियाँ](https://pvega62.github.io/software/hi/docs/sweepy/locale-caveats.md) संयुक्त राज्य अमेरिका के बाहर क्या बदलता है, इस पर विस्तार से बताता है, और यह तालिका इसकी कार्यप्रणाली को कवर करती है।

| सेटिंग | यह क्या तय करती है | टिप्पणियाँ |
|:--------|:----------------|:------|
| `country` | मार्ग, गेट, सीड्स, और शीर्षक भाषा | `GB` या `United Kingdom` स्वीकार करता है। छोड़े जाने पर `location` से निर्धारित होता है। |
| `locations` | वह प्रत्येक स्थान जहाँ क्षेत्र फ़िल्टर लागू रहता है | फ़िल्टरिंग के लिए `location` को ओवरराइड करता है। क्वेरी इंजनों को अभी भी एक उत्तर चाहिए, जो `primary_location` प्रदान करता है। |
| `radius_km` / `radius_miles` | किसी शहर या डाक कोड के आसपास की दूरी | डाक कोड को अपनी देश तालिका की आवश्यकता होती है। `radius_km` वाला शहर बंडल की गई शहर सूची का उपयोग करता है। |
| `radius_unit` | `mi` या `km` | कुंजी नाम से निहित इकाई को ओवरराइड करता है। |
| `nationwide` | यह कि क्षेत्र फ़िल्टर बिल्कुल चलता है या नहीं | `true` इसे नज़रअंदाज़ करता है। केवल तभी `true` का डिफ़ॉल्ट होता है जब प्रोफ़ाइल उस स्थान को खाली छोड़ देती है। |
| `sectors` | शीर्षक सूची और पहचान सूची | [नौकरी क्षेत्र](https://pvega62.github.io/software/hi/docs/sweepy/reference/sectors.md) सभी 23 को सूचीबद्ध करता है। |
| `locale` | शीर्षक भाषा | कोई ऐसा कोड जिसमें क्षेत्र ब्लॉक न हो, जैसे `it`, अंग्रेज़ी कैननिकल्स को बनाए रखता है। |

हर बाज़ार में वही सीमाएँ लागू होती हैं। वेतन पार्सर तीन प्रतीकों और पाँच कोडों को पहचानता है, और बाकी सब `USD` पर वापस जाता है। शिफ्ट, शेड्यूल, और क्रेडेंशियल फ़िल्टर केवल अंग्रेज़ी शब्दों से मेल खाते हैं। दोनों सीमाएँ [लोकेल ध्यान देने योग्य बातें](https://pvega62.github.io/software/hi/docs/sweepy/locale-caveats.md) में दिखाई देती हैं।

## रिज़्यूमे ट्रैक \{#resume-tracks\}

प्रत्येक प्रविष्टि में चार फील्ड होते हैं:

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

Sweepy, पोस्टिंगों को कीवर्डों के ओवरलैप के आधार पर आवंटित करता है। यह पोस्टिंग के शीर्षक एवं विवरण की तुलना प्रत्येक ट्रैक के नाम से करता है; सबसे अधिक मेल खाने वाले ट्रैक को पोस्टिंग आवंटित की जाती है। यदि दो ट्रैक बराबर हों, तो पहले ट्रैक का ही उपयोग किया जाता है।

- **`name`** ट्रैक को लेबल करता है। रिपोर्ट कार्ड में यह लेबल दिखता है, इसलिए एक या दो शब्द लिखें।
- **`path`** उस ट्रैक के रिज्यूमे (resume) की PDF फ़ाइल को दर्शाता है, जबकि **DOCX** उस ट्रैक की अन्य संबंधित फ़ाइल को दर्शाता है.
- **`color`** बैज (badge) का रंग निर्धारित करता है। हेक्स कोड जैसे `#1D4ED8`, या रंग का नाम जैसे `navy` का उपयोग करें।
- **`route_keywords`** यह तय करता है कि Sweepy किन पोस्टिंग्स को इस ट्रैक में आवंटित करे।

स्वीपी (Sweepy) प्रत्येक पोस्टिंग को कीवर्डों के आधार पर वर्गीकृत करता है। यह पोस्टिंग के शीर्षक एवं विवरण में मौजूद पूर्ण-शब्दों की मेल (मैच) की गिनती करता है, एवं उन कीवर्डों को `route_keywords` में दर्ज ट्रैकों (tracks) के साथ तुलना करता है। स्वीपी पोस्टिंग को उस ट्रैक से जोड़ता है जिसमें सबसे अधिक मेल होता है। यदि दो ट्रैक बराबर हों, तो स्वीपी आपकी सूची में पहले आने वाले ट्रैक को चुनता है।

:::tip
`route_keywords` रिज्यूमे में पोस्टिंग भेजने पर, मैच प्रतिशत (match percentage) कभी भी नहीं बदलता। प्रत्येक रोल फैमिली (role family) द्वारा अपनी पोस्टिंग में वास्तव में उपयोग किए जाने वाले वाक्यांशों (phrases) को जोड़ें।
:::

`tracks` को हटा दें, और Sweepy `resume.path` का उपयोग एक अंतर्निहित (इम्प्लिसिट) ट्रैक (track) के रूप में करता है।

## रिज्यूमे के समानार्थी शब्द \{#resume-synonyms\}

`resume.synonyms` में ऐसे शब्द समूह होते हैं जिनका एक ही अर्थ होता है। Sweepy, समूह में प्रत्येक शब्द को बाकी शब्दों के समान ही मानता है; इसलिए मेल (matching) किसी भी दिशा में संभव है। विस्तृत फॉर्मेटिंग जानकारी के लिए [उद्योग-विशिष्ट शब्दों को जोड़ना](https://pvega62.github.io/software/hi/docs/sweepy/guides/resume-tips.md#adding-industry-specific-terms) देखें।

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  synonyms:
    - ["e-discovery", "ediscovery", "electronic discovery"]
    - ["legal research", "case law research"]
    - ["docketing", "case calendaring"]
    - ["legal assistant", "legal secretary"]
    - ["contract review", "contract analysis", "agreement review"]
```

एक समूह में कम से कम दो शब्द होने आवश्यक हैं; अन्यथा “Sweepy” उसे नजरअंदाज कर देता है। “मैचिंग” (Matching) प्रक्रिया मामले की बड़े/छोटे अक्षरों की परवाह नहीं करती, एवं सामान्य एकवचन एवं बहुवचन रूपों को भी समझती है। इंजन पूरे वाक्यांशों का भी मिलान करता है; इसलिए यदि आप दोनों को गिनना चाहते हैं, तो `legal research` एवं `legal researcher` को अलग-अलग शब्दों के रूप में सूचीबद्ध करें।

एलेक्स ने अपने रिज्यूमे में “`e-discovery`” लिखा है। अब एक पोस्टिंग में “`electronic discovery`” भी है, क्योंकि दोनों शब्द एक ही समूह से संबंधित हैं।

:::tip
जब भी आप किसी शब्द/वाक्यांश को दो बार गलत तरीके से लिखते हैं, तो उसे एक नए समूह (group) में डालें। पोस्टिंग में प्रयुक्त सटीक शब्दावली को अपने शब्द/वाक्यांश के बगल में उसी समूह में कॉपी कर दें।
:::

## सामान्य फॉर्मेटिंग त्रुटियाँ

अधिकांश खराब प्रोफाइल कुछ सामान्य त्रुटियों के कारण होते हैं।

**विंडोज पथों में फॉरवर्ड स्लैश (forward slash) या डबल बैकस्लैश की आवश्यकता होती है।** YAML में एक बैकस्लैश को एस्केप कैरेक्टर (escape character) के रूप में पढ़ा जाता है; इसलिए `C:\Users\Alex` जैसा पथ फाइल को नष्ट कर देता है।

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  path: "C:/Users/Alex/Documents/Alex_Rivera_Resume.pdf"     # ✅ works
  # path: "C:\\Users\\Alex\\Documents\\Alex_Rivera_Resume.pdf"  # ✅ also works
  # path: "C:\Users\Alex\Documents\Alex_Rivera_Resume.pdf"      # ❌ breaks YAML
```

:::caution
पथ (path) में एक भी अनचाहा बैकस्लैश (backslash) Sweepy को आपका प्रोफ़ाइल पढ़ने से रोक देता है। सेटअप विजार्ड (setup wizard) आपके लिए फॉरवर्ड स्लैश (forward slash) लिखता है; इसलिए हाथ से संपादित करते समय उसी शैली का उपयोग करें।
:::

**टिप्पणियाँ `#` से शुरू होती हैं।** Sweepy, किसी पंक्ति में `#` के बाद आने वाली सभी चीजों को नजरअंदाज कर देता है। टिप्पणियों का उपयोग इस बात को बताने के लिए करें कि कोई मान (value) क्यों महत्वपूर्ण है, जैसा कि उदाहरण प्रोफ़ाइल (example profile) में किया गया है।

**इंडेंटेशन संरचना निर्धारित करता है।** प्रत्येक स्तर को दो स्पेस से इंडेंट करें। फ़ाइल में कहीं भी एक टैब (tab) लगाने से YAML टूट जाता है।
