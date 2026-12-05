# स्क्रैपिंग स्रोत और प्लेटफ़ॉर्म समर्थन

> Sweepy द्वारा पढ़े जाने वाले हर स्रोत, उसे सक्षम करने वाली सेटिंग, उसके पीछे की सीड फ़ाइल, और प्रत्येक की अनुरोधों में लागत की समीक्षा करें।

Sweepy में चार बिल्ट-इन इंजन, तीन वैकल्पिक इंजन, और पिकर के पीछे 79 बोर्ड हैं। एम्प्लॉयर रीडर्स आवेदक ट्रैकिंग सिस्टम (ATS) और Built In NYC खोलते हैं, जबकि 21 रीडर्स राष्ट्रीय नौकरी बोर्डों को कवर करते हैं। कीलेस फ़ीड JSON प्रकाशित करते हैं, और चार एग्रीगेटर एक मुफ़्त की लेते हैं। यह पृष्ठ प्रत्येक स्रोत और उसे सक्षम करने वाली सेटिंग का दस्तावेज़ीकरण करता है।

## बिल्ट-इन इंजन

| इंजन | यह क्या पढ़ता है | आवश्यक की | प्रति स्वीप अनुरोध |
|:-------|:--------------|:-----------|:-------------------|
| `jobspy` | LinkedIn, Indeed, Glassdoor, ZipRecruiter, Google Jobs, Bayt, Naukri, BDJobs | कोई नहीं | प्रत्येक बोर्ड के लिए प्रत्येक शीर्षक पर एक |
| `ats` | एम्प्लॉयर बोर्ड, Computrabajo, राष्ट्रीय बोर्ड | कोई नहीं | प्रत्येक बोर्ड या एम्प्लॉयर पर एक |
| `free_api` | JSON लौटाने वाले सार्वजनिक फ़ीड | कोई नहीं | प्रत्येक फ़ीड पर एक |
| `keyed_api` | Adzuna, Jooble, USAJobs, Findwork | प्रत्येक प्रदाता के लिए एक मुफ़्त की | प्रत्येक प्रदाता के लिए प्रत्येक शीर्षक पर एक |

`sources.enabled` चलाने के लिए इंजनों की सूची देता है। की को छोड़ दें और Sweepy `jobspy` के साथ-साथ नेटिव ATS रीडर्स चलाता है:

```yaml title="profiles/london.yaml"
sources:
  enabled: [jobspy, ats, keyed_api]
```

## एम्प्लॉयर बोर्ड

नौ ATS रीडर सीधे एक करियर सिस्टम खोलते हैं, और प्रत्येक एक सार्वजनिक एंडपॉइंट को कॉल करता है, इसलिए अनुरोध में कोई खाता, ब्राउज़र या प्रॉक्सी शामिल नहीं होता। Built In NYC इसके बजाय एक सार्वजनिक जॉब बोर्ड पढ़ता है।

| रीडर | कॉन्फ़िग कुंजी | सीड फ़ाइल | एंडपॉइंट | देश व्यवहार |
|:-------|:-----------|:----------|:---------|:-----------------|
| Greenhouse | `sources.greenhouse` | `data/sources/greenhouse_boards.txt` (30) | `boards-api.greenhouse.io/v1/boards/{board}/jobs?content=true` | अनटैग्ड सीड्स हर प्रोफ़ाइल का उत्तर देते हैं |
| Ashby | `sources.ashby` | `data/sources/ashby_orgs.txt` (38) | `api.ashbyhq.com/posting-api/job-board/{org}` | अनटैग्ड सीड्स हर प्रोफ़ाइल का उत्तर देते हैं |
| Lever | `sources.lever` | `data/sources/lever_companies.txt` (8) | `api.lever.co/v0/postings/{company}?mode=json` | अनटैग्ड सीड्स हर प्रोफ़ाइल का उत्तर देते हैं |
| Workable | `sources.workable` | `data/sources/workable_slugs.txt` (9) | `apply.workable.com/api/v1/widget/accounts/{slug}?details=true` | अनटैग्ड सीड्स हर प्रोफ़ाइल का उत्तर देते हैं |
| SmartRecruiters | `sources.smartrecruiters` | `data/sources/smartrecruiters_slugs.txt` (11) | `api.smartrecruiters.com/v1/companies/{slug}/postings` | `country` बॉडी फ़ेच से पहले फ़िल्टर करता है |
| Personio | `sources.personio` | `data/sources/personio_tenants.txt` (6) | `{tenant}.jobs.personio.de/xml?language=en` | केवल उन देशों को पढ़ता है जिनका उल्लेख इसके सीड्स में है |
| Recruitee | `sources.recruitee` | `data/sources/recruitee_tenants.txt` (3) | `{tenant}.recruitee.com/api/offers/` | केवल उन देशों को पढ़ता है जिनका उल्लेख इसके सीड्स में है |
| Rippling | `sources.rippling` | `data/sources/rippling_slugs.txt` (1) | `api.rippling.com/platform/api/ats/v1/board/{slug}/jobs` | केवल उन देशों को पढ़ता है जिनका उल्लेख इसके सीड्स में है |
| Workday | `sources.workday` | `data/sources/workday_boards.txt` (36) | `{tenant}.{host}.myworkdayjobs.com/wday/cxs/{tenant}/{site}/jobs` | एक सीड `US`, `CA`, या `ALL` से समाप्त होता है |
| Built In NYC | `sources.builtinnyc` | `data/sources/builtin_categories.txt` (5) | `builtinnyc.com/{category}` | केवल न्यूयॉर्क |

प्रत्येक रीडर अपना स्वयं का `enabled` फ्लैग, एक सीड सूची, और एक विवरण बजट लेता है:

```yaml title="profiles/paralegal_nyc.yaml"
sources:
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
  builtinnyc:
    enabled: true
    categories: ["jobs/legal", "jobs/legal/search/paralegal"]
    detail_pages: false
```

### सीड्स और कंट्री टैग्स कैसे काम करते हैं

प्रत्येक सीड पंक्ति के अंत में `#` नोट हो सकता है। Sweepy उस नोट को पंक्ति को सिद्ध करने वाली पोस्टिंग गिनती और अंत में आने वाले दो अक्षरों वाले देश के लिए पढ़ता है, और शेष को नजरअंदाज करता है।

```text title="data/sources/workday_boards.txt"
bmo.wd3/External   # 918 postings, finance, BMO, CA
chipotle.wd5/chipotecareers   # 202 postings, food, Chipotle
```

- **खाली सूची के लिए क्यूरेटेड सीड फ़ाइल का उपयोग होता है।** `boards: []` फ़ाइल को पढ़ता है। एक नामित सूची इसकी जगह लेती है।
- **कंट्री गेट पंक्तियों का चयन करता है।** एक `GB` प्रोफ़ाइल `GB` पंक्तियों के साथ-साथ `ALL` पंक्तियों को भी पढ़ती है, इसलिए लंदन स्वीप कभी भी बर्लिन बोर्ड को क्वेरी नहीं करता।
- **बिना टैग वाली Workday पंक्ति को `US` के रूप में पढ़ा जाता है।** अन्य नौ रीडर्स पर बिना टैग वाली पंक्ति प्रत्येक प्रोफ़ाइल पर लागू होती है।
- **हार्वेस्ट किए गए पूल क्यूरेटेड सूची का विस्तार करते हैं।** `merge_harvested` प्रोफ़ाइल देश के लिए `{reader}_harvested.txt` प्रविष्टियाँ जोड़ता है। जब प्रोफ़ाइल देश सेट करता है, तो यह बिना टैग वाली पूल पंक्ति को हटा देता है, क्योंकि अज्ञात बोर्ड के लिए एक अनुरोध लगता है जिसे बाद में एरिया फ़िल्टर फेंक देता है।
- **Workday को एक उम्मीदवार सूची की आवश्यकता होती है।** चूँकि कोई सार्वजनिक डायरेक्टरी मौजूद नहीं है, `data/sources/workday_candidates.txt` 17 क्षेत्रों में 278 नियोक्ताओं को रखता है। `python tools/probe_workday_seeds.py --merge` प्रत्येक की लाइव सत्यापन करता है और उन बोर्डों को लिखता है जिन्होंने उत्तर दिया।

Workday कवरेज के लिए अनुरोधों का आदान-प्रदान करता है:

| सेटिंग | डिफ़ॉल्ट | यह क्या बदलता है |
|:--------|:--------|:----------------|
| `boards` | `[]` | खाली मान 36 सत्यापित सीड्स को पढ़ता है, सबसे बड़ा बोर्ड पहले |
| `pages` | 3 | प्रति पृष्ठ 20 पोस्टिंग, इसलिए प्रति बोर्ड 60 पंक्तियाँ |
| `search` | `true` | बोर्ड से शीर्षक माँगता है, जो सैकड़ों पंक्तियों नीचे पोस्टिंग्स खोजता है |
| `max_searches` | 6 | प्रति बोर्ड माँगे गए शीर्षक |
| `max_details` | 15 | प्रति स्वीप प्राप्त किए गए पोस्टिंग बॉडी |
| `max_boards` | 40 | सीड मोड में पढ़े गए बोर्ड |
| `states` | `[]` | खाली राज्य को `search.location` से प्राप्त करता है |

### Computrabajo

प्रत्येक लैटिन अमेरिकी देश के लिए एक साइट, कुल 18। पाठक प्रोफ़ाइल देश से सबडोमेन बनाता है। लंदन प्रोफ़ाइल इसे छोड़ देती है। प्रत्येक कार्ड नियोक्ता, शहर और वेतन सूचीबद्ध करता है। प्रत्येक पोस्टिंग पृष्ठ पूरे बॉडी के साथ एक `schema.org` JobPosting प्रकाशित करता है।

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

21 पाठक 15 देशों को कवर करते हैं। प्रत्येक बोर्ड केवल अपने ही बाज़ार के लिए उत्तर देता है, और पूरा ब्लॉक डिफ़ॉल्ट रूप से बंद होता है। अमेरिकी प्रोफ़ाइल इसे छोड़ देती है।

| कुंजी | बोर्ड | बाज़ार |
|:----|:------|:-------|
| `reed` | Reed | ब्रिटेन |
| `ba` | Arbeitsagentur Jobsuche | जर्मनी |
| `jobtech` | आर्बेट्सफॉर्मेडलिंगेन | स्वीडन |
| `mcf` | मायकैरियर्सफ्यूचर | सिंगापुर |
| `bayt` | बेट | संयुक्त अरब अमीरात |
| `jobbank` | जॉब बैंक कनाडा | कनाडा |
| `talentca` | टैलेंट.कॉम कनाडा | कनाडा |
| `elempleo` | एलेम्प्लियो | कोलंबिया |
| `empregos` | एम्प्रेगोस.कॉम.बीआर | ब्राज़ील |
| `mjm:ng` | मायजॉबमैग | नाइजीरिया |
| `mjm:ke` | मायजॉबमैग | केन्या |
| `mjm:za` | मायजॉबमैग | दक्षिण अफ्रीका |
| `jbm:ng` | जॉबरमैन | नाइजीरिया |
| `jbm:gh` | जॉबरमैन | घाना |
| `jwk` | Jobweb Kenya | केन्या |
| `cj` | CareerJunction | दक्षिण अफ्रीका |
| `tnj` | Tanitjobs | ट्यूनीशिया |
| `jobswa` | Jobs WA | पश्चिमी ऑस्ट्रेलिया |
| `qldjob` | SmartJobs Queensland | क्वींसलैंड |
| `ethical` | Ethical Jobs | ऑस्ट्रेलिया |
| `nzgovt` | NZ Government Jobs | न्यूज़ीलैंड |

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

जब ब्लॉक बंद रहता है, तो लॉग आपके बाज़ार को सेवा देने वाला बोर्ड रिपोर्ट करता है:

```text
Locale board MyCareersFuture serves SG; set sources.locale_boards.enabled: true to read it.
```

विज़ार्ड प्रोफ़ाइल के देश के हर राष्ट्रीय बोर्ड को उसके क्षेत्र के टैग के साथ सूचीबद्ध करता है। सिडनी की प्रोफ़ाइल को Jobs WA (WA), Ethical Jobs (AU), और SmartJobs Queensland (QLD) दिखते हैं। खोज के समय क्षेत्र फ़िल्टर केवल वही बोर्ड पढ़ता है जो उस शहर को कवर करता है, इसलिए Ethical Jobs चलता है और दोनों राज्य बोर्ड लॉग में छोड़े जाने की सूचना देते हैं।

![ऑस्ट्रेलिया के लिए विज़ार्ड का राष्ट्रीय-बोर्ड समूह, जिसमें WA टैग के साथ Jobs WA, AU टैग के साथ Ethical Jobs, और QLD टैग के साथ SmartJobs Queensland सूचीबद्ध हैं](../screenshots/sweepy-13-national-boards.png)

`mcf`, `bayt`, `nzgovt`, और `jobswa` को विशेष संसाधन की आवश्यकता है, और प्रत्येक पाठक अपना मामला स्वयं संभालता है। `mcf`, `bayt`, और `nzgovt` टाइमआउट को बढ़ाते हैं, और `jobswa` पाँच छिपे हुए फ़ील्ड पोस्ट करता है और Turbo Stream के साथ उत्तर देता है। जो बोर्ड बॉट चेक लौटाता है, वह खाली बाज़ार रिपोर्ट करने के बजाय एक नामित त्रुटि उठाता है। [लोकेल संबंधी सावधानियाँ](https://pvega62.github.io/software/hi/docs/sweepy/locale-caveats.md) प्रत्येक बोर्ड की विशेषताओं की सूची देता है।

## मुफ़्त फ़ीड

ये एंडपॉइंट्स कोई कुंजी के बिना JSON प्रकाशित करते हैं:

| प्रदाता | बोर्ड |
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

ब्लॉक डिफ़ॉल्ट रूप से बंद है क्योंकि प्रत्येक फ़ीड एक छोटी तारीख़ विंडो प्रकाशित करता है। प्रत्येक स्वीप में प्रत्येक फ़ीड के लिए एक अनुरोध, और जो फ़ीड उत्तर देना बंद कर देता है वह स्किप दर्ज करता है।

## कुंजीकृत एग्रीगेटर्स \{#keyed-aggregators\}

Adzuna, Jooble, USAJobs, और Findwork प्रत्येक एक मुफ़्त कुंजी जारी करते हैं। प्रत्येक कुंजी प्रोफ़ाइल के बजाय एक एनवायरनमेंट वेरिएबल से आती है, जिससे क्रेडेंशियल्स कोई साझा फ़ाइल में नहीं आते।

| प्रदाता | वेरिएबल्स | लागू होता है |
|:---------|:----------|:-----------|
| `adzuna` | `ADZUNA_APP_ID`, `ADZUNA_APP_KEY` | 19 देश, प्रत्येक का अपना सूचकांक |
| `jooble` | `JOOBLE_API_KEY` | कोई भी देश |
| `usajobs` | `USAJOBS_API_KEY`, `USAJOBS_EMAIL` | संयुक्त राज्य अमेरिका संघीय भर्ती |
| `findwork` | `FINDWORK_API_TOKEN` | कोई भी देश |

```yaml title="profiles/london.yaml"
sources:
  keyed_api:
    enabled: true
    providers: [adzuna, jooble]
    results_per_title: 25
```

जिस प्रदाता को आप उसकी कुंजी के बिना सक्षम करते हैं, वह पहले अनुरोध से पहले स्वीप को रोक देता है और चर का नाम देता है। `sweepy --check-keys` आपके वातावरण में मौजूद कुंजियाँ प्रिंट करता है, और `sweepy --check-keys --live` प्रत्येक सेवा से तीन वास्तविक पंक्तियाँ माँगता है।

Adzuna प्रोफ़ाइल देश के लिए सूचकांक की पूछताछ करता है। अपने 19 देशों के बाहर, पाठक Adzuna को छोड़ देता है और `no site for NG` दर्ज करता है। यह अमेरिकी सूचकांक पर वापस नहीं जाता।

## एग्रीगेटर इंजन

`jobspy` `python-jobspy` के माध्यम से आठ बोर्ड पढ़ता है:

| बोर्ड | पहुँच |
|:------|:------|
| LinkedIn | विश्वव्यापी |
| Indeed | 252 देशों में से 71 देशों के लिए एक देश-विशिष्ट साइट |
| Glassdoor | केवल संयुक्त राज्य अमेरिका |
| ZipRecruiter | केवल संयुक्त राज्य अमेरिका |
| Google Jobs | जहाँ प्रोफ़ाइल देश के लिए साइट मौजूद हो |
| Bayt | मध्य पूर्व |
| Naukri | भारत |
| BDJobs | बांग्लादेश |

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  jobspy:
    linkedin: true
    indeed: true
    glassdoor: true
    zip_recruiter: true
    proxies: []          # opt-in, read from this file only
    fetch_descriptions: true
```

### वैकल्पिक इंजन \{#optional-engines\}

वैकल्पिक इंजन अपने आप इंस्टॉल होते हैं। प्रत्येक बिल्ट-इन को बदलने के बजाय बोर्ड जोड़ता है:

| इंजन | बोर्ड | इंस्टॉल करने से पहले |
|:-------|:-------|:-------------------|
| `hirehunt` | LinkedIn, Indeed, Naukri, Shine, Internshala, Unstop, Google Careers, Amazon, Meta, Apple, Netflix, Microsoft | कोई नहीं |
| `openroles` | Greenhouse, Lever, Ashby, और Workday बोर्ड जिन्हें आप नाम देते हैं | एक `companies` सूची |
| `jobdrop` | 33 बोर्ड, जिनमें Google, Wellfound, iCIMS, Dice, और USAJobs शामिल हैं | `--allow-engine-conflicts` JobSpy के साथ |

```powershell title="टर्मिनल"
sweepy --install-engines all
```

`all` सेट JobDrop को छोड़ देता है, जो `curl-cffi<0.8` को पिन करता है जबकि JobSpy को `curl_cffi>=0.16.2` की आवश्यकता होती है। इसे अकेले इंस्टॉल करें:

```powershell title="टर्मिनल"
sweepy --install-engines jobdrop --allow-engine-conflicts
```

सेटअप विजार्ड का **Download job engines** विकल्प वही इंस्टॉल चलाता है। फिर `sources.enabled` के अंतर्गत इंजन की सूची बनाएँ और उसके विकल्प सेट करें:

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  enabled: [jobspy, ats, openroles]
  openroles:
    ats: [greenhouse, lever, ashby, workday]
    companies: ["figma", "stripe", "notion"]
```

## गेटिंग नियम

जब दोनों स्विच लगे रहते हैं तो एक रीडर चलता है:

1. `sources.enabled` अपने इंजन का नाम देता है, या प्रोफ़ाइल उस कुंजी को छोड़ देती है और Sweepy `jobspy` तथा `ats` चलाता है।
2. `sources.<reader>.enabled` सत्य है और `platforms.<reader>` सत्य है, जहाँ दोनों मौजूद हों।

दोनों डिफ़ॉल्ट रूप से सत्य होते हैं। `platforms` ब्लॉक उन प्रोफ़ाइलों के लिए बना रहता है जो `sources` ने अपने सीड्स बढ़ाने से पहले लिखी गई थीं, और नई प्रोफ़ाइलों को `sources` लिखना चाहिए।

Built In NYC और Glassdoor इस पैटर्न को तोड़ते हैं:

- **Built In NYC** में कोई `platforms.builtinnyc` कुंजी नहीं है, इसलिए `sources.builtinnyc.enabled` अकेले निर्णय लेता है।
- **Glassdoor** `python-jobspy` से गुज़रता है और `sources.jobspy.glassdoor` का सम्मान करता है। कोई `platforms.glassdoor` कुंजी मौजूद नहीं है।

## कस्टम प्लेटफ़ॉर्म

`platforms.custom` के अंतर्गत ऐसा बोर्ड पंजीकृत करें जिसके लिए Sweepy के पास कोई रीडर न हो। इंजन अपने द्वारा खोजे गए प्रत्येक नौकरी लिंक की आपके डोमेन के साथ तुलना करता है और मिलान को अपनी रिपोर्ट डायरेक्टरी में भेजता है।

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

| फ़ील्ड | आवश्यक | यह क्या करता है |
|:------|:--------:|:-------------|
| `name` | **हाँ** | रिपोर्टों में दिखने वाला Sweepy लेबल |
| `domain` | **हाँ** | प्रत्येक जॉब लिंक के साथ तुलना किया जाने वाला डोमेन या पथ |
| `enabled` | नहीं | `false` प्रविष्टि को बनाए रखता है और मैच को छोड़ देता है |

## अनुरोध लागत

एक स्वीप प्रति बोर्ड या नियोक्ता एक अनुरोध लेता है, साथ ही क्वेरी इंजन पर प्रति शीर्षक एक अनुरोध। प्रत्येक बजट इस विभाजन से निकलता है:

- `max_queries` (12) प्रति स्थान शीर्षकों की सीमा निर्धारित करता है।
- `max_query_pairs` (12) शीर्षकों और स्थानों के गुणनफल की सीमा निर्धारित करता है।
- `max_searches` (6) प्रति राष्ट्रीय बोर्ड और प्रति Workday बोर्ड शीर्षकों की सीमा निर्धारित करता है।
- `max_details` प्रति पाठक बॉडी फेचों की सीमा निर्धारित करता है।

23-क्षेत्र चयन लगभग 190 शीर्षक भेजता है। क्वेरी बजट 12 भेजता है और शेष 178 अभी भी बोर्ड पाठकों से पोस्टिंग्स को पहचानते हैं, जिनकी लागत शीर्षक की परवाह किए बिना प्रति नियोक्ता एक अनुरोध होती है। लॉग ऐसा ही कहता है:

```text
  * Query budget: 12 of 190 titles go to the search engines; the other 178 still recognize board postings.
```

`SWEEPY_SOURCE_DELAY` अनुरोधों के बीच विराम सेट करता है और डिफ़ॉल्ट रूप से 0.2 सेकंड होता है। छोटी सीड सूचियाँ जल्दी पूरी होती हैं, इसलिए जब स्वीप धीमा लगे तो पहले उन्हें ही कम करें।

## प्लेटफ़ॉर्म संगतता

Sweepy, हेडलेस ब्राउज़र के बिना HTML और JSON पढ़ता है।

| प्लेटफ़ॉर्म प्रकार | उदाहरण | संगतता | चेतावनियाँ |
|:--------------|:---------|:--------------|:--------|
| **पब्लिक ATS JSON** | Greenhouse, Ashby, Lever, Workable, SmartRecruiters, Personio, Recruitee, Rippling, Workday | **पूरी तरह समर्थित** | एक पेलोड शीर्षक और स्थान प्रदान करता है। Greenhouse, Ashby, Lever, Workable, Personio और Recruitee भी बॉडी लौटाते हैं। SmartRecruiters और Workday इसे अलग से प्राप्त करते हैं, `max_details` द्वारा सीमित। Rippling शीर्षक पर स्कोर करता है जब तक कि बैकफिल पृष्ठ न पढ़े |
| **सर्वर-रेंडर्ड HTML** | Built In NYC, Reed, Bayt, CareerJunction | **समर्थित** | एक पोस्टिंग बॉडी के लिए दूसरा अनुरोध आवश्यक हो सकता है, `max_details` द्वारा सीमित |
| **ऑथ-वॉल्ड पोर्टल्स** | Handshake, कॉर्पोरेट इंट्रानेट | **असमर्थित** | इनके लिए सेशन कुकीज़ या SSO क्रेडेंशियल्स आवश्यक हैं |
| **बॉट-वॉल्ड बोर्ड्स** | SEEK, CareerOne, I Work for NSW, NEOGOV, hh.ru, Wuzzuf | **अस्वीकृत** | एक नामित त्रुटि खाली परिणाम की जगह लेती है, और बोर्ड डिज़ाइन के अनुसार बाहर ही रहता है |

जब कोई एग्रीगेटर इसे शामिल करता है, तो बिना रीडर वाला बोर्ड भी रिपोर्ट में दिखाई देता है। उन पोस्टिंग्स को अपने ही डायरेक्टरी में रूट करने के लिए इसका डोमेन `platforms.custom` के अंतर्गत पंजीकृत करें।
