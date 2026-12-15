# स्रोत स्क्रैपिंग और प्लेटफ़ॉर्म समर्थन

> Sweepy के खोज इंजनों, नियोक्ता-बोर्ड सेटिंग्स, वैकल्पिक “सीड” सूचियों, एवं अनुरोध लागतों की समीक्षा करें।

स्वीपी (Sweepy) में चार बिल्ट-इन इंजन (built-in engines), तीन वैकल्पिक इंजन (optional engines), एवं पिकर (picker) के पीछे 79 नौकरी बोर्ड (job boards) हैं। नियोक्ता “एप्लिकेंट ट्रैकिंग सिस्टम” एवं “बिल्ट-इन एनवाईसी” (Built In NYC) का उपयोग करते हैं; जबकि 21 अन्य उपकरण (readers) राष्ट्रीय स्तर के नौकरी बोर्डों (national job boards) को कवर करते हैं। “कीलेस फीड्स” (keyless feeds) JSON को प्रकाशित करते हैं, एवं चार एग्रीगेटर (aggregators) मुफ्त में इन जानकारियों को प्राप्त कर सकते हैं। स्वीपी को चलाने के लिए नियोक्ता सूचियों (employer lists) की आवश्यकता नहीं होती; नामित बोर्ड आईडी (named board IDs) सीधे काम करते हैं, एवं `sources.seed_lists.enabled` विशेष रूप से तैयार की गई सूचियों (curated lists) का उपयोग करता है।

## अंतर्निहित इंजन

| इंजन | यह क्या पढ़ता है | आवश्यक कुंजी | प्रति स्वीप (sweep) अनुरोध |
|:-------|:--------------|:-----------|:-------------------|
| `jobspy` | लिंक्डइन, इंडीड, ग्लासडोर, ज़िपरेक्रूटर, गूगल जॉब्स, बायट, नौकरी, बीडीजॉब्स | कोई नहीं | प्रत्येक शीर्षक के लिए एक ही लिंक |
| `ats` | नियोक्ता बोर्ड, कंप्यूट्राबाहो, राष्ट्रीय बोर्ड | कोई नहीं | प्रत्येक बोर्ड या नियोक्ता के लिए एक |
| `free_api` | सार्वजनिक फीड्स जो JSON लौटाते हैं | कोई नहीं | प्रत्येक फीड के लिए एक |
| `keyed_api` | Adzuna, Jooble, USAJobs, Findwork | प्रत्येक प्रदाता के लिए एक मुफ्त कुंजी | प्रत्येक प्रदाता के लिए प्रत्येक शीर्षक के लिए एक |

`sources.enabled` में चलाए जाने वाले इंजनों की सूची होती है। यदि आप इसे छोड़ देते हैं, तो Sweepy JobSpy एवं उस देश के लिए उपलब्ध सभी राष्ट्रीय नौकरी विज्ञापन प्लेटफॉर्मों को सक्षम कर देता है। नौकरी विज्ञापन प्लेटफॉर्मों के नाम देने पर या कस्टमाइज़्ड सूचियों (curated lists) का चयन करने पर, नियोक्ता के एटीएस (ATS – Applicant Tracking System) सॉफ्टवेयर भी चलने लगते हैं।

```yaml title="profiles/london.yaml"
sources:
  enabled: [jobspy, ats, keyed_api]
  seed_lists:
    enabled: false
```

## नियोक्ता बोर्ड

नौ ATS पढ़ने वाले उपकरण सीधे करियर प्रणालियों को खोलते हैं, और प्रत्येक उपकरण एक सार्वजनिक एंडपॉइंट (public endpoint) को कॉल करता है; इसलिए कोई खाता (account), ब्राउज़र (browser) या प्रॉक्सी (proxy) इस प्रक्रिया में शामिल नहीं होता। “Built In NYC” एक सार्वजनिक नौकरी बोर्ड (public job board) को पढ़ता है। “Seed lists” डिफ़ॉल्ट रूप से अक्षम रहती हैं; नियोक्ता-संबंधी जानकारियाँ प्रोफ़ाइल में दी जाती हैं या `sources.seed_lists.enabled: true` का उपयोग करके सेट की जाती हैं।

| पाठक | कॉन्फ़िगरेशन कुंजी | वैकल्पिक श्रेणी सूची | एंडपॉइंट | देश का व्यवहार |
|:-------|:-----------|:----------|:---------|:-----------------|
| ग्रीनहाउस | `sources.greenhouse` | `data/sources/greenhouse_boards.txt` (30) | `boards-api.greenhouse.io/v1/boards/{board}/jobs` | पहले लिस्टिंग पढ़ता है और केवल मेल खाने वाले टाइटल के लिए `/jobs/{id}` प्राप्त करता है |
| एश्बी | `sources.ashby` | `data/sources/ashby_orgs.txt` (38) | `api.ashbyhq.com/posting-api/job-board/{org}` | “अनटैग्ड सीड्स” हर प्रोफाइल का जवाब देते हैं |
| लीवर | `sources.lever` | `data/sources/lever_companies.txt` (8) | `api.lever.co/v0/postings/{company}?mode=json` | “अनटैग्ड सीड्स” हर प्रोफाइल का जवाब देते हैं |
| कार्ययोग्य | `sources.workable` | `data/sources/workable_slugs.txt` (9) | `apply.workable.com/api/v1/widget/accounts/{slug}?details=true` | “अनटैग्ड सीड्स” प्रत्येक प्रोफाइल का उत्तर देते हैं |
| SmartRecruiters | `sources.smartrecruiters` | `data/sources/smartrecruiters_slugs.txt` (ग्यारह) | `api.smartrecruiters.com/v1/companies/{slug}/postings` | `country` बॉडी फ़ेच से पहले फ़िल्टर, और `sectors` नियोक्ताओं को सीमित करता है |
| Personio | `sources.personio` | `data/sources/personio_tenants.txt` (6) | `{tenant}.jobs.personio.de/xml?language=en` | केवल उन्हीं देशों का नाम पढ़ता है जिनके नाम “सीड्स” (seeds) में हैं |
| रिक्रूटी | `sources.recruitee` | `data/sources/recruitee_tenants.txt` (3) | `{tenant}.recruitee.com/api/offers/` | केवल उन्हीं देशों का नाम पढ़ता है जिनके “सीड्स” (seeds) हैं |
| Rippling | `sources.rippling` | `data/sources/rippling_slugs.txt` (1) | `api.rippling.com/platform/api/ats/v1/board/{slug}/jobs` | केवल उन्हीं देशों का नाम पढ़ता है जिनके “सीड्स” (seeds) हैं |
| वर्कडे | `sources.workday` | `data/sources/workday_boards.txt` (36) | `{tenant}.{host}.myworkdayjobs.com/wday/cxs/{tenant}/{site}/jobs` | एक “सीड” (seed) का अंत `US`, `CA`, या `ALL` से होता है। |
| बिल्ट-इन एनवाईसी | `sources.builtinnyc` | `data/sources/builtin_categories.txt` (5) | `builtinnyc.com/{category}` | केवल न्यूयॉर्क के लिए |

प्रत्येक रीडर अपना `enabled` फ़्लैग, वैकल्पिक बोर्ड आईडी, और एक विवरण बजट लेता है:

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
    max_details: 40
    sectors: ["53"]       # केवल सेक्टर 53 के लिए टैग किए गए नियोक्ताओं को पढ़ता है
  builtinnyc:
    enabled: true
    categories: ["jobs/legal", "jobs/legal/search/paralegal"]
    detail_pages: false
```

### वैकल्पिक सीड सूचियाँ एवं देश टैग

`data/sources/` के अंतर्गत स्थित फ़ाइलों में वैकल्पिक नियोक्ता नाम एवं “Built In NYC” श्रेणी के पथ (paths) होते हैं। खाली लक्ष्य सूचियाँ (empty target lists) कभी भी इन फ़ाइलों को नहीं लोड करतीं, जब तक कि प्रोफ़ाइल में `sources.seed_lists.enabled: true` का सेटिंग न किया गया हो। स्पष्ट बोर्ड आईडी (explicit board IDs) एवं “Built In” श्रेणी के पथ इस सेटिंग के बिना भी कार्य करते हैं। “Greenhouse Broad Discovery” एक अलग, स्पष्ट विकल्प है; `discovery: broad` इसकी समूहित सूची को पढ़ता है।

प्रत्येक “सीड लाइन” (seed line) के अंत में `#` चिह्न हो सकता है। “Sweepy”, इस चिह्न को पोस्टिंग की संख्या एवं देश के नाम के रूप में पढ़ता है, एवं बाकी का कुछ भी नजरअंदाज कर देता है।

```text title="data/sources/workday_boards.txt"
bmo.wd3/External   # 918 postings, finance, BMO, CA
chipotle.wd5/chipotecareers   # 202 postings, food, Chipotle
```

- **“seed-list” स्विच, फॉलबैक (fallback) विकल्पों को नियंत्रित करता है.** `sources.seed_lists.enabled: true` को “bundled” एवं “harvested” नियोक्ता सूचियों, साथ ही “Built In NYC” की “bundled” श्रेणियों को पढ़ने के लिए सेट करें। यदि आप केवल नामित बोर्ड आईडी (board IDs) एवं श्रेणी पथों (category paths) का उपयोग करना चाहते हैं, तो इसे “false” पर छोड़ दें।
- **नामित सूची को प्राथमिकता दी जाती है.** जब किसी पाठक के पास बोर्ड आईडी (Board IDs) होते हैं, तो वह उन आईडी को ही पढ़ता है, न कि अपनी सामान्य सूची को।
- **द कंट्री गेट पंक्तियों का चयन करता है।** एक `GB` प्रोफाइल `GB` पंक्तियों के साथ-साथ `ALL` पंक्तियों को भी पढ़ता है; इसलिए लंदन का स्वचालित सिस्टम कभी भी बर्लिन के सिस्टम से पूछताछ नहीं करता।
- **एक “अंटैग” रहित Workday पंक्ति `US` के रूप में पढ़ी जाती है.** शेष नौ प्रारूपों में, “अंटैग” रहित पंक्तियाँ हर प्रोफाइल पर लागू होती हैं.
- **संग्रहीत पूल (Harvested pools) केवल तभी सूची में जोड़े जाते हैं जब उनका उपयोग सक्षम (enabled) हो।** `merge_harvested` प्रोफ़ाइल के देश के लिए `{reader}_harvested.txt` प्रविष्टियाँ जोड़ता है। जब प्रोफ़ाइल में देश का चयन किया जाता है, तो बिना टैग वाली पूल प्रविष्टि हटा दी जाती है।
- **वर्कडे (Workday) को उम्मीदवारों की सूची की आवश्यकता है.** चूँकि कोई सार्वजनिक निर्देशिका मौजूद नहीं है, इसलिए `data/sources/workday_candidates.txt` में 17 क्षेत्रों में 278 नियोक्ता दर्ज हैं। `python tools/probe_workday_seeds.py --merge` प्रत्येक नियोक्ता की जाँच करता है एवं उनके जवाबों को लिखता है।

वर्कडे (Workday) कवरेज के लिए अनुरोध (requests) करता है।

| सेटिंग | डिफ़ॉल्ट | यह क्या बदलती है |
|:--------|:--------|:----------------|
| `boards` | `[]` | यदि “सीड लिस्ट” (seed lists) सक्षम न हों, तो “खाली” (empty) प्रारूप कोई नियोक्ता-सूचियाँ (employer boards) नहीं पढ़ता; “सीड मोड” (seed mode) सक्षम होने पर अधिकतम 36 सत्यापित नियोक्ता-सूचियाँ पढ़ी जाती हैं, जिनमें से सबसे बड़ी पहले प्रदर्शित होती हैं। |
| `pages` | 3 | प्रत्येक पृष्ठ पर 20 पोस्टिंग्स हैं; इसलिए प्रत्येक “बोर्ड” (board) में 60 पंक्तियाँ होंगी। |
| `search` | `true` | बोर्ड से एक शीर्षक (title) का अनुरोध किया जाता है; बोर्ड को उस शीर्षक संबंधी जानकारी सैकड़ों पंक्तियों नीचे मिलती है। |
| `max_searches` | 6 | प्रत्येक बोर्ड के लिए पूछे गए शीर्षक |
| `max_details` | 15 | प्रति स्वीप (sweep) प्राप्त हुए पोस्टिंग बॉडी (posting bodies) |
| `max_boards` | 40 | बोर्ड “सीड मोड” (seed mode) में पढ़े गए |
| `states` | `[]` | “Empty” अपनी स्थिति (“state”) को `search.location` से प्राप्त करता है। |

### कंप्यूट्राबाहो

प्रत्येक लैटिन अमेरिकी देश के लिए एक साइट है; कुल 18 साइटें हैं। पाठक, प्रोफाइल में दी गई देश के आधार पर सबडोमेन बनाता है। लंदन का प्रोफाइल इस नियम से छूटा है। प्रत्येक कार्ड में नियोक्ता, शहर एवं वेतन की जानकारी दी गई है। प्रत्येक पोस्टिंग पृष्ठ पर `schema.org` के साथ नौकरी का पूरा विवरण प्रकाशित होता है।

```yaml title="profiles/madrid.yaml"
sources:
  computrabajo:
    enabled: true
    queries: []        # empty uses the sector's Spanish titles
    max_searches: 6
    max_details: 16
    detail_pages: true
```

## राष्ट्रीय बोर्ड

24 रीडर्स 16 मार्केट्स को कवर करते हैं। प्रत्येक बोर्ड केवल अपने स्वयं के मार्केट के लिए उत्तरदायी होता है। एक निहित ATS सेटअप अपने सर्च देश के लिए उपलब्ध बोर्डों को सक्षम करता है। यदि आप सेट करते हैं `sources.enabled` स्वयं, शामिल करें `ats` और सेट `sources.locale_boards.enabled: true` राष्ट्रीय बोर्डों को पढ़ने के लिए

| कुंजी | बोर्ड | बाजार | दायरा |
|:----|:------|:------- |:------|
| `reed` | रीड | ब्रिटेन | देश |
| `ba` | आर्बेट्सएजेंटुर जॉबजूहे | जर्मनी | देश |
| `jobtech` | आर्बेट्सफॉर्म्डलिंगन | स्वीडन | देश |
| `mcf` | MyCareersFuture | सिंगापुर | देश |
| `bayt` | बायट | संयुक्त अरब अमीरात | देश |
| `jobbank` | जॉब बैंक कनाडा | कनाडा | देश |
| `talentca` | Talent.com कनाडा | कनाडा | देश |
| `eluta` | Eluta | कनाडा | देश |
| `alberta` | Alberta Job Postings | अल्बर्टा | प्रदेश: `AB` केवल |
| `bandana` | Bandana | संयुक्त राज्य अमेरिका | देश, और एक सुलझाने योग्य शहर की आवश्यकता है। |
| `elempleo` | एलिम्पेलो | कोलंबिया | देश |
| `empregos` | Empregos.com.br | ब्राजील | देश |
| `mjm:ng` | MyJobMag | नाइजीरिया | देश |
| `mjm:ke` | MyJobMag | केन्या | देश |
| `mjm:za` | MyJobMag | दक्षिण अफ्रीका | देश |
| `jbm:ng` | जॉबरमैन | नाइजीरिया | देश |
| `jbm:gh` | जॉबमैन | घाना | देश |
| `jwk` | जॉबवेब केन्या | केन्या | देश |
| `cj` | कैरियरजंक्शन | दक्षिण अफ्रीका | देश |
| `tnj` | तनितजॉब्स | ट्यूनीशिया | देश |
| `jobswa` | नौकरियाँ | पश्चिमी ऑस्ट्रेलिया | राज्य: `WA` केवल |
| `qldjob` | स्मार्टजॉब्स क्वींसलैंड | क्वींसलैंड | राज्य: `QLD` केवल |
| `ethical` | नैतिक नौकरियाँ | ऑस्ट्रेलिया | देश |
| `nzgovt` | न्यूजीलैंड सरकार की नौकरियाँ | न्यूजीलैंड | देश |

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

जब यह ब्लॉक बंद रहता है, तो लॉग उस बोर्ड की जानकारी देता है जो आपके मार्केट की सेवा करता है:

```text
Locale board MyCareersFuture serves SG; set sources.locale_boards.enabled: true to read it.
```

विजार्ड उस प्रोफाइल के देश के लिए सभी राष्ट्रीय बोर्डों की सूची प्रदर्शित करता है; प्रत्येक बोर्ड के साथ उसका क्षेत्र (रीजन) भी टैग के रूप में दिया जाता है। उदाहरण के लिए, सिडनी के प्रोफाइल पर “Jobs WA (WA)”, “Ethical Jobs (AU)”, एवं “SmartJobs Queensland (QLD)” दिखाई देते हैं। खोज के दौरान केवल उसी बोर्ड को लागू किया जाता है जो संबंधित शहर को कवर करता है; इसलिए “Ethical Jobs” चलता है, जबकि अन्य दो बोर्ड नजरअंदाज कर दिए जाते हैं।

![विज़ार्ड का ऑस्ट्रेलिया के लिए राष्ट्रीय-बोर्ड समूह, जिसमें Jobs WA को WA टैग के साथ, Ethical Jobs को AU टैग के साथ, और SmartJobs क्वींसलैंड को QLD टैग के साथ सूचीबद्ध किया गया है।](../screenshots/sweepy-13-national-boards.png)

`mcf`, `bayt`, `nzgovt`, एवं `jobswa` को विशेष देखभाल की आवश्यकता है; प्रत्येक पाठक अपने ही मामले को संभालता है। `mcf`, `bayt`, एवं `nzgovt`, टाइमआउट (timeout) की अवधि को बढ़ाते हैं; जबकि `jobswa`, पाँच “छिपे हुए फील्ड” (hidden fields) एवं उत्तरों (answers) को “टर्बो स्ट्रीम” (Turbo Stream) के माध्यम से प्रस्तुत करता है। ऐसा बोर्ड जो “बॉट चेक” (Bot Check) का परिणाम वापस करता है, कोई खाली/शून्य बाजार की सूचना देने के बजाय कोई विशिष्ट त्रुटि (Named Error) उत्पन्न करता है। [लोकेल संबंधी सूचनाएँ](https://pvega62.github.io/software/hi/docs/sweepy/locale-caveats.md) प्रत्येक बोर्ड (board) की विशिष्ट विशेषताओं/असामान्यताओं की सूची प्रदान करती हैं।

बोर्ड-विशिष्ट पार्सर और ट्रांसपोर्ट से जुड़ी बारीकियाँ:

- **`eluta`** प्रति घंटा दरों पर `/hr` दिखाता है और वार्षिक वेतन पर इकाई छोड़ देता है। रीडर परिमाण से इकाई का अनुमान लगाता है। सर्वर Python का डिफ़ॉल्ट DHE सिफ़र सूट भी अस्वीकार करता है। Sweepy सुरक्षा स्तर घटाने के बजाय DHE के बिना एक TLS कॉन्टेक्स्ट माउंट करता है।
- **`alberta`** नियोक्ता फ़ील्ड छोड़ देता है क्योंकि प्रांत ही नियोक्ता है। यह `regions: ("AB",)` घोषित करता है। Toronto प्रोफ़ाइल इसे वैसे ही छोड़ देता है जैसे Sydney के लिए Jobs WA।
- **`bandana`** भौगोलिक बाउंडिंग बॉक्स से क्वेरी करता है और खोज पंक्तियों से टाइटल छोड़ देता है। रीडर एक US शहर के केंद्र को जियोकोड करता है और टाइटल निकालने के लिए अधिकतम बारह पोस्टिंग पेज पढ़ता है। बिना स्थान या गैर-US शहर शून्य पंक्तियाँ लौटाते हैं।

## मुफ्त फीड्स

ये एंडपॉइंट्स JSON को बिना किसी कुंजी (key) के प्रकाशित करते हैं:

| प्रदाता | बोर्ड |
|:---------|:------|
| `remotive` | रेमोटिव |
| `remoteok` | रिमोटओके |
| `arbeitnow` | Arbeitnow |
| `jobicy` | जॉबिसी |
| `himalayas` | हिमालय |
| `working_nomads` | वर्किंग नोमाड्स |

```yaml title="profiles/remote.yaml"
sources:
  free_api:
    enabled: true
    providers: [jobicy, remoteok, working_nomads]
    max_age_days: 0    # 0 keeps every posting
```

डिफ़ॉल्ट रूप से यह विकल्प बंद होता है, क्योंकि प्रत्येक फीड (feed) एक संक्षिप्त तारीखीय अवधि के लिए ही डेटा प्रकाशित करता है। प्रत्येक स्कीप (sweep) में प्रत्येक फीड से केवल एक ही अनुरोध (request) किया जा सकता है; और वह फीड जो अनुत्तर देना बंद कर देता है, “स्किप” (skip) के रूप में लॉग हो जाता है।

## की-आधारित एग्रीगेटर्स \{#keyed-aggregators\}

Adzuna, Jooble, USAJobs, और Findwork प्रत्येक कोड कुंजी (key) मुफ्त में उपलब्ध कराते हैं। प्रत्येक कुंजी एक वातावरण चर (environment variable) से प्राप्त होती है, न कि प्रोफ़ाइल से; इससे क्रेडेंशियल (credentials) को किसी साझा फ़ाइल में संग्रहीत नहीं करना पड़ता।

| प्रदाता | चर | लागू होता है |
|:---------|:----------|:-----------|
| `adzuna` | `ADZUNA_APP_ID`, `ADZUNA_APP_KEY` | 19 देश, प्रत्येक का अपना सूचकांक है |
| `jooble` | `JOOBLE_API_KEY` | कोई भी देश |
| `usajobs` | `USAJOBS_API_KEY`, `USAJOBS_EMAIL` | संयुक्त राज्य अमेरिका की संघीय भर्ती प्रक्रिया |
| `findwork` | `FINDWORK_API_TOKEN` | कोई भी देश |

```yaml title="profiles/london.yaml"
sources:
  keyed_api:
    enabled: true
    providers: [adzuna, jooble]
    results_per_title: 25
```

ऐसा प्रदाता जिसे आप बिना उसकी कुंजी (key) के सक्षम कर देते हैं, पहले अनुरोध (request) से पहले ही सभी कार्य रोक देता है; तथा यह वेरिएबल (variable) का नाम भी निर्धारित करता है। `sweepy --check-keys` आपके वातावरण (environment) में मौजूद सभी कुंजियों (keys) को प्रिंट करता है, जबकि `sweepy --check-keys --live` प्रत्येक सेवा (service) से तीन वास्तविक डेटा-पंक्तियाँ माँगता है।

एज़ुना (Adzuna) इंडेक्स में प्रोफाइल के देश की जानकारी खोजता है। यदि देश उसके 19 देशों में से नहीं है, तो पाठक एज़ुना का उपयोग नहीं करता एवं `no site for NG` को दर्ज करता है। इसके बाद एज़ुना अमेरिकी इंडेक्स पर वापस नहीं जाता।

## एग्रीगेटर इंजन

`jobspy` से `python-jobspy` तक के आठ बोर्ड पढ़े जाते हैं:

| बोर्ड | रिच |
|:------|:------|
| लिंक्डइन | वर्ल्डवाइड |
| Indeed | 252 देशों में से 71 देशों के लिए एक वेबसाइट |
| ग्लासडोर | केवल संयुक्त राज्य अमेरिका |
| ZipRecruiter | केवल संयुक्त राज्य अमेरिका में |
| गूगल जॉब्स | वहाँ, जहाँ प्रोफ़ाइल में देश का विवरण है |
| बायट | मध्य पूर्व |
| नौकरी | भारत |
| BDJobs | बांग्लादेश |

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  routing:
    enabled: true
  jobspy:
    sites: [linkedin, indeed, glassdoor, zip_recruiter]
    proxies: []          # opt-in, read from this file only
    fetch_descriptions: false
```

`sources.routing.enabled: true` सेट करने पर प्रत्येक साझा बोर्ड को `jobspy` और `jobdrop` के बीच एक मालिक मिलता है, जो `data/sources/routing_yields.json` में सीखी गई यील्ड का उपयोग करता है। जब कोई मालिक कुछ नहीं लौटाता या HTTP `429` से टकराता है, तो Sweepy उस बोर्ड को साथी इंजन पर टॉप अप करता है। प्रत्येक टॉप-अप 3 टाइटल और प्रति टाइटल 30 सेकंड तक सीमित है, और उन साथी इंजनों को छोड़ देता है जो उसी स्वीप में पहले ही `429` से टकरा चुके हैं।

### वैकल्पिक इंजन \{#optional-engines\}

वैकल्पिक इंजन स्वतः ही इंस्टॉल हो जाते हैं। प्रत्येक इंजन केवल मौजूदा इंजनों को प्रतिस्थापित नहीं करता, बल्कि नए “बोर्ड” (boards) जोड़ता है।

| इंजन | बोर्ड | इंस्टॉल करने से पहले |
|:-------|:-------|:-------------------|
| `hirehunt` | लिंक्डइन, इंडीड (Indeed), नौकरी (Naukri), इंटर्नशाला (Internshala), अनस्टॉप (Unstop), गूगल कैरियर्स (Google Careers), अमेज़न (Amazon), मेटा (Meta), एप्पल (Apple), नेटफ्लिक्स (Netflix), माइक्रोसॉफ्ट (Microsoft) | कोई नहीं (None) |
| `openroles` | ग्रीनहाउस (Greenhouse), लेवर (Lever), एश्बी (Ashby), और वर्कडे (Workday) जैसे बोर्ड | A `companies` सूची |
| `jobdrop` | 33 बोर्ड, जिनमें Google, Wellfound, iCIMS, Dice, और USAJobs शामिल हैं | `--allow-engine-conflicts` | JobSpy के साथ

```powershell title="Terminal"
sweepy --install-engines all
```

`all` सेट, JobDrop को नजरअंदाज कर देता है; इस कारण `curl-cffi<0.8` “पिंग” हो जाता है, जबकि JobSpy को `curl_cffi>=0.16.2` की आवश्यकता होती है। इसे अलग से ही इंस्टॉल करें।

```powershell title="Terminal"
sweepy --install-engines jobdrop --allow-engine-conflicts
```

सेटअप विजार्ड का “डाउनलोड जॉब इंजन” (Download Job Engines) विकल्प वही इंस्टॉलेशन प्रक्रिया चलाता है। फिर उस इंजन को `sources.enabled` के अंतर्गत सूचीबद्ध करें एवं उसके विकल्प सेट करें:

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  enabled: [jobspy, ats, openroles]
  openroles:
    ats: [greenhouse, lever, ashby, workday]
    companies: ["figma", "stripe", "notion"]
```

## प्रवेश नियम

जब दोनों स्विच चालू होते हैं, तो रीडर भी चालू हो जाता है:

1. `sources.enabled` अपने इंजन का नाम बताता है; यदि प्रोफ़ाइल में कुछ कुंजी (key) न हो, तो Sweepy `jobspy` एवं `ats` को चलाता है।
2. यदि `sources.<reader>.enabled` सत्य है एवं `platforms.<reader>` भी सत्य है (अर्थात् दोनों का अस्तित्व है), तो यह कथन सत्य है।

दोनों “रीडर गेट” (reader gates) डिफ़ॉल्ट रूप से “true” पर होते हैं, लेकिन वे नौकरदाताओं का चयन नहीं करते। `sources.seed_lists.enabled`, प्रबंधित/संपादित नौकरदाता सूचियों को नियंत्रित करता है। `platforms` ब्लॉक, उन प्रोफ़ाइलों के लिए अभी भी मौजूद है जो `sources` की “सीड सूचियों” (seed lists) के विकास से पहले लिखे गए थे; नए प्रोफ़ाइलों को `sources` में ही लिखा जाना चाहिए।

“Built In NYC” एवं “Glassdoor” इस पैटर्न का उल्लंघन करते हैं।

- “Built In NYC” में कोई `platforms.builtinnyc` कुंजी नहीं है; इसलिए `sources.builtinnyc.enabled` ही सब कुछ तय करता है।
- **Glassdoor**, `python-jobspy` के माध्यम से कार्य करता है एवं `sources.jobspy.glassdoor` का सम्मान करता है। कोई `platforms.glassdoor` कुंजी मौजूद नहीं है।

## कस्टम प्लेटफॉर्म्स

स्वीपी (Sweepy) में `platforms.custom` से कम आईडी वाले नौकरियों के लिए कोई रीडर (reader) उपलब्ध नहीं है। यह इंजन (engine) जो भी नौकरी का लिंक (job link) पाता है, उसे आपके डोमेन (domains) के साथ तुलना करता है एवं मेल खाने वाले नौकरियों को अपनी रिपोर्ट डायरेक्टरी (report directory) में भेज देता है।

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

| फील्ड | आवश्यक | यह क्या करता है |
|:------|:--------:|:-------------|
| `name` | **हाँ** | “Sweepy” लेबल रिपोर्टों में प्रदर्शित होता है |
| `domain` | **हाँ** | डोमेन या पथ की प्रत्येक नौकरी लिंक के साथ तुलना की जाती है |
| `enabled` | No | `false` उस प्रविष्टि (entry) को संरक्षित रखता है, लेकिन मैच (match) को छोड़ देता है। |

## अनुरोध लागत

प्रत्येक बोर्ड या नियोक्ता के लिए एक अनुरोध की लागत होती है; साथ ही, प्रत्येक क्वेरी इंजन पर प्रत्येक शीर्षक के लिए भी एक अतिरिक्त अनुरोध की लागत होती है। पूरा बजट इसी विभाजन के आधार पर तय किया जाता है।

- `max_queries` (12) – प्रति स्थान, अधिकतम शीर्षकों की संख्या।
- `max_query_pairs` (12) – शीर्षकों एवं स्थानों के गुणनफल की सीमा।
- `max_searches` (6) – प्रति राष्ट्रीय बोर्ड एवं प्रति Workday बोर्ड, अधिकतम शीर्षकों की संख्या।
- `max_details` – प्रति पाठक, डेटा प्राप्त करने हेतु आवश्यक अनुरोधों की संख्या।

23 क्षेत्रों का चयन करने पर लगभग 190 शीर्षक प्राप्त होते हैं; क्वेरी बजट के तहत केवल 12 शीर्षक प्राप्त होते हैं, जबकि बाकी 178 शीर्षक बोर्ड के पाठकों द्वारा पहले से ही प्राप्त किए जा चुके होते हैं (प्रत्येक शीर्षक के लिए एक अनुरोध की लागत होती है)। लॉग में ऐसा ही उल्लेख है।

```text
  * Query budget: 12 of 190 titles go to the search engines; the other 178 still recognize board postings.
```

`SWEEPY_SOURCE_DELAY` – अनुरोधों के बीच का अंतराल; डिफ़ॉल्ट रूप से 0.2 सेकंड है। यदि “सीड लिस्ट” (seed list) का उपयोग किया जाता है, तो प्रक्रिया तेज़ी से पूरी हो जाती है।

## प्लेटफॉर्म संगतता

Sweepy, HTML एवं JSON प्रारूपों को बिना किसी विशेष ब्राउज़र के पढ़ सकता है।

| प्लेटफॉर्म प्रकार | उदाहरण | संगतता | सीमाएँ |
|:--------------|:---------|:--------------|:--------|
| **पब्लिक एटीएस JSON** | ग्रीनहाउस (Greenhouse), एशबी (Ashby), लेवर (Lever), वर्केबल (Workable), स्मार्टरिक्रूटर्स (SmartRecruiters), पर्सोनियो (Personio), रिक्रूटी (Recruitee), रिपलिंग (Rippling), वर्कडे | **पूरी तरह से समर्थित (Fully Supported)** | एक पेलोड टाइटल और स्थान देता है। Ashby, Lever, Workable, Personio और Recruitee बॉडी भी लौटाते हैं। Greenhouse मेल खाने वाले टाइटल के लिए `/jobs/{id}` प्राप्त करता है। SmartRecruiters और Workday बॉडी अलग से प्राप्त करते हैं, जो `max_details` से सीमित है। Rippling तब तक टाइटल पर स्कोर करता है जब तक बैकफ़िल पेज नहीं पढ़ लेता |
| **सर्वर-द्वारा प्रस्तुत HTML** | बिल्ट-इन एनवाईसी, रीड, बेट, कैरियरजंक्शन | **समर्थित** | पोस्टिंग शरीर को दूसरा अनुरोध की आवश्यकता हो सकती है, जो `max_details` द्वारा सीमित है |
| **प्रमाणीकृत पोर्टल (auth-walled portals)** | Handshake, कॉर्पोरेट इंट्रानेट | **असमर्थित** | इनके लिए सत्र कुकीज़ (session cookies) या SSO प्रमाण-पत्र (SSO credentials) आवश्यक हैं। |
| **बॉट-सुरक्षित बोर्ड (bot-walled boards)** | SEEK, CareerOne, I Work for NSW, NEOGOV, hh.ru, Wuzzuf | **अस्वीकृत** | ऐसे बोर्डों से कोई जानकारी प्राप्त नहीं होती; ऐसी स्थिति में एक त्रुटि संदेश प्रदर्शित होता है। |

यदि कोई बोर्ड कोई पाठक नहीं रखता, तो भी वह रिपोर्ट में दिखाई देता है; ऐसे बोर्डों का डोमेन `platforms.custom` के तहत पंजीकृत करना आवश्यक है ताकि उनकी जानकारी अलग डायरेक्टरी में संग्रहीत हो सके।
