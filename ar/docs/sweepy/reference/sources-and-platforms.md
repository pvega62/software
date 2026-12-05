# جمع البيانات من المصادر ودعم المنصات

> راجع كل مصدر يقرأه Sweepy، والإعداد الذي يفعّله، وملف البذور الخاص به، وما تكلفته لكل منها من طلبات.

Sweepy لديه أربع محركات مدمجة، وثلاثة محركات اختيارية، و79 لوحة خلف أداة الاختيار. قراء أصحاب العمل يفتحون أنظمة تتبع المتقدمين (ATS) وBuilt In NYC، بينما تغطي 21 قارئًا لوحات وظائف وطنية. الخلاصات بدون مفتاح تنشر JSON، وأربعة مجمّعات تستخدم مفتاحًا مجانيًا. توثّق هذه الصفحة كل مصدر والإعداد الذي يفعّله.

## المحركات المدمجة

| المحرك | ما يقرأه | المفتاح المطلوب | عدد الطلبات لكل جمع بيانات |
|:-------|:--------------|:-----------|:-------------------|
| `jobspy` | LinkedIn، Indeed، Glassdoor، ZipRecruiter، Google Jobs، Bayt، Naukri، BDJobs | لا يوجد | واحد لكل عنوان وظيفة لكل لوحة |
| `ats` | لوحات أصحاب العمل، Computrabajo، اللوحات الوطنية | لا يوجد | واحد لكل لوحة أو صاحب عمل |
| `free_api` | خلاصات عامة تُرجع JSON | لا يوجد | واحد لكل خلاصة |
| `keyed_api` | Adzuna، Jooble، USAJobs، Findwork | مفتاح مجاني لكل مزوّد | واحد لكل عنوان وظيفة لكل مزوّد |

`sources.enabled` تُدرج المحركات التي ستُشغَّل. إذا حُذف المفتاح، فسيشغّل Sweepy `jobspy` بالإضافة إلى قراء ATS الأصليين:

```yaml title="profiles/london.yaml"
sources:
  enabled: [jobspy, ats, keyed_api]
```

## لوحات أصحاب العمل

تفتح قارئات ATS التسع نظام التوظيف مباشرةً، وكل منها تستدعي نقطة نهاية عامة، لذا لا يدخل أي حساب أو متصفح أو بروكسي ضمن الطلب. أما Built In NYC فتقرأ لوحة وظائف عامة بدلاً من ذلك.

| القارئ | مفتاح الإعداد | ملف البذور | نقطة النهاية | سلوك الدول |
|:-------|:-----------|:----------|:---------|:-----------------|
| Greenhouse | `sources.greenhouse` | `data/sources/greenhouse_boards.txt` (30) | `boards-api.greenhouse.io/v1/boards/{board}/jobs?content=true` | البذور غير الموسومة تجيب على كل ملف تعريف |
| Ashby | `sources.ashby` | `data/sources/ashby_orgs.txt` (38) | `api.ashbyhq.com/posting-api/job-board/{org}` | البذور غير الموسومة تجيب على كل ملف تعريف |
| Lever | `sources.lever` | `data/sources/lever_companies.txt` (8) | `api.lever.co/v0/postings/{company}?mode=json` | البذور غير الموسومة تجيب على كل ملف تعريف |
| Workable | `sources.workable` | `data/sources/workable_slugs.txt` (9) | `apply.workable.com/api/v1/widget/accounts/{slug}?details=true` | البذور غير الموسومة تجيب على كل ملف تعريف |
| SmartRecruiters | `sources.smartrecruiters` | `data/sources/smartrecruiters_slugs.txt` (11) | `api.smartrecruiters.com/v1/companies/{slug}/postings` | `country` تصفيات قبل استرجاع الجسم |
| Personio | `sources.personio` | `data/sources/personio_tenants.txt` (6) | `{tenant}.jobs.personio.de/xml?language=en` | تقرأ فقط الدول التي تذكرها بذورها |
| Recruitee | `sources.recruitee` | `data/sources/recruitee_tenants.txt` (3) | `{tenant}.recruitee.com/api/offers/` | تقرأ فقط الدول التي تذكرها بذورها |
| Rippling | `sources.rippling` | `data/sources/rippling_slugs.txt` (1) | `api.rippling.com/platform/api/ats/v1/board/{slug}/jobs` | تقرأ فقط الدول التي تذكرها بذورها |
| Workday | `sources.workday` | `data/sources/workday_boards.txt` (36) | `{tenant}.{host}.myworkdayjobs.com/wday/cxs/{tenant}/{site}/jobs` | تنتهي إحدى البذور بـ `US`، `CA`، أو `ALL` |
| Built In NYC | `sources.builtinnyc` | `data/sources/builtin_categories.txt` (5) | `builtinnyc.com/{category}` | نيويورك فقط |

كل قارئ يأخذ علمه الخاص `enabled`، وقائمة بذور، وميزانية تفاصيل:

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

### كيف تعمل البذور ووسوم الدول

قد تنتهي كل سطر بذور بملاحظة `#`. يقرأ Sweepy الملاحظة لعدد المنشورات الذي أثبت السطر ولوسم دولة مكوّن من حرفين في النهاية، ويتجاهل الباقي.

```text title="data/sources/workday_boards.txt"
bmo.wd3/External   # 918 postings, finance, BMO, CA
chipotle.wd5/chipotecareers   # 202 postings, food, Chipotle
```

- **إذا كانت القائمة فارغة، يُستخدم ملف البذور المنسق افتراضيًا.** `boards: []` يقرأ الملف. وتحل قائمة ذات اسم محله.
- **بوابة الدولة تختار الأسطر.** يقرأ ملف تعريف `GB` الأسطر `GB` بالإضافة إلى الأسطر `ALL`، لذا فإن مسح لندن لا يستعلم أبدًا عن لوحة برلين.
- **سطر Workday غير الموسوم يُقرأ كـ `US`.** أما السطر غير الموسوم في بقية القراء التسعة فينطبق على كل ملف تعريف.
- **مجموعات المحصودة توسّع القائمة المنسقة.** يضيف `merge_harvested` مدخلات `{reader}_harvested.txt` لدولة ملف التعريف. ويحذف سطر مجموعة غير موسوم عندما يحدد ملف التعريف دولة، لأن لوحة غير معروفة تكلف طلبًا يلغيه فلتر المنطقة لاحقًا.
- **تحتاج Workday إلى قائمة مرشحين.** ولأنه لا يوجد دليل عام، يحتفظ `data/sources/workday_candidates.txt` بـ 278 صاحب عمل عبر 17 قطاعًا. يتحقق `python tools/probe_workday_seeds.py --merge` من كل واحد منهم مباشرة ويكتب اللوحات التي أجابت.

تبادل Workday الطلبات مقابل التغطية:

| الإعداد | الافتراضي | ما يغيّره |
|:--------|:--------|:----------------|
| `boards` | `[]` | القائمة الفارغة تقرأ البذور المؤكدة الـ 36، بدءًا بأكبر لوحة أولًا |
| `pages` | 3 | 20 منشورًا لكل صفحة، أي 60 صفًا لكل لوحة |
| `search` | `true` | يطلب من اللوحة عنوانًا، وهو ما يعثر على المنشورات بعد مئات الصفوف |
| `max_searches` | 6 | عناوين يُطلبها لكل لوحة |
| `max_details` | 15 | أجسام المنشورات التي تُسترجع لكل مسح |
| `max_boards` | 40 | لوحات تُقرأ في وضع البذرة |
| `states` | `[]` | الحالة الفارغة تستمد حالتها من `search.location` |

### Computrabajo

موقع واحد لكل دولة أمريكية لاتينية، إجمالًا 18. يبني القارئ النطاق الفرعي من دولة الملف الشخصي. الملف الشخصي من لندن يتخطاه. كل بطاقة تسرد صاحب العمل والمدينة والأجر. كل صفحة منشور تنشر `schema.org` JobPosting بالنص الكامل.

```yaml title="profiles/madrid.yaml"
sources:
  computrabajo:
    enabled: true
    queries: []        # empty uses the sector's Spanish titles
    max_searches: 6
    max_details: 16
    detail_pages: true
```

## اللوحات الوطنية

21 قارئًا يغطون 15 دولة. كل لوحة تجيب فقط عن سوقها الخاص، والكتلة بأكملها معطلة افتراضيًا. الملف الشخصي الأمريكي يتخطاها.

| المفتاح | اللوحة | السوق |
|:----|:------|:-------|
| `reed` | Reed | بريطانيا |
| `ba` | Arbeitsagentur Jobsuche | ألمانيا |
| `jobtech` | Arbetsformedlingen | السويد |
| `mcf` | MyCareersFuture | سنغافورة |
| `bayt` | Bayt | الإمارات العربية المتحدة |
| `jobbank` | Job Bank Canada | كندا |
| `talentca` | Talent.com Canada | كندا |
| `elempleo` | Elempleo | كولومبيا |
| `empregos` | Empregos.com.br | البرازيل |
| `mjm:ng` | MyJobMag | نيجيريا |
| `mjm:ke` | MyJobMag | كينيا |
| `mjm:za` | MyJobMag | جنوب أفريقيا |
| `jbm:ng` | Jobberman | نيجيريا |
| `jbm:gh` | Jobberman | غانا |
| `jwk` | Jobweb Kenya | كينيا |
| `cj` | CareerJunction | جنوب أفريقيا |
| `tnj` | Tanitjobs | تونس |
| `jobswa` | Jobs WA | أستراليا الغربية |
| `qldjob` | SmartJobs Queensland | كوينزلاند |
| `ethical` | Ethical Jobs | أستراليا |
| `nzgovt` | NZ Government Jobs | نيوزيلندا |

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

بينما يظل الحجر غير مفعّل، تُسجّل السجلات لوحة السوق التي تخدمك:

```text
Locale board MyCareersFuture serves SG; set sources.locale_boards.enabled: true to read it.
```

يعرض المعالج كل لوحة وطنية في بلد ملف التعريف، مع وسم المنطقة لكل منها. يرى ملف تعريف سيدني Jobs WA (WA) وEthical Jobs (AU) وSmartJobs Queensland (QLD). عند البحث، لا تقرأ بوابة المنطقة إلا اللوحة التي تغطي المدينة، لذا يعمل Ethical Jobs وتُسجّل اللوحتان الحكوميتان تخطيًا.

![مجموعة اللوحات الوطنية للمعالج لأستراليا، تُدرج Jobs WA بوسم WA، وEthical Jobs بوسم AU، وSmartJobs Queensland بوسم QLD](../screenshots/sweepy-13-national-boards.png)

`mcf`, `bayt`, `nzgovt`, و`jobswa` تحتاج إلى معالجة خاصة، وكل قارئ يتعامل مع حالته الخاصة. `mcf`, `bayt`, و`nzgovt` يمدّدان وقت الانتظار، و`jobswa` ينشر خمسة حقول مخفية ويُجيب بتدفق Turbo. اللوحة التي تُرجع فحص بوت تُثير خطأً مسمّى بدلًا من الإبلاغ عن سوق فارغ. [ملاحظات المنطقة](https://pvega62.github.io/software/ar/docs/sweepy/locale-caveats.md) تُدرج الخصائص الغريبة لكل لوحة.

## خلاصات مجانية

تنشر نقاط النهاية هذه JSON دون مفتاح:

| المزود | اللوحة |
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

الكتلة غير مفعّلة افتراضيًا لأن كل خلاصة تنشر نافذة تاريخية قصيرة. طلب واحد لكل خلاصة لكل مسح، والخلاصة التي تتوقف عن الاستجابة تسجّل تخطيًا.

## مجمّعات مفتاحية \{#keyed-aggregators\}

Adzuna, Jooble, USAJobs, و Findwork كل منها يصدر مفتاحًا مجانيًا. كل مفتاح يأتي من متغير بيئة بدلًا من الملف الشخصي، مما يبقي بيانات الاعتماد خارج ملف مشترك.

| المزود | المتغيرات | ينطبق على |
|:---------|:----------|:-----------|
| `adzuna` | `ADZUNA_APP_ID`, `ADZUNA_APP_KEY` | 19 دولة، لكل منها مؤشر خاص بها |
| `jooble` | `JOOBLE_API_KEY` | أي دولة |
| `usajobs` | `USAJOBS_API_KEY`, `USAJOBS_EMAIL` | التوظيف الفيدرالي في الولايات المتحدة |
| `findwork` | `FINDWORK_API_TOKEN` | أي دولة |

```yaml title="profiles/london.yaml"
sources:
  keyed_api:
    enabled: true
    providers: [adzuna, jooble]
    results_per_title: 25
```

مزود تُفعّله دون مفتاحه يوقف المسح قبل أول طلب ويسمّي المتغير. `sweepy --check-keys` يطبع المفاتيح الموجودة في بيئتك، و`sweepy --check-keys --live` يطلب من كل خدمة ثلاث صفوف حقيقية.

Adzuna تستعلم عن المؤشر لدولة الملف الشخصي. خارج دوله الـ19، يتخطى القارئ Adzuna ويسجّل `no site for NG`. ولا يلجأ إلى المؤشر الأمريكي كبديل.

## محركات المجمّع

`jobspy` يقرأ ثمان لوحات عبر `python-jobspy`:

| اللوحة | الوصول |
|:------|:------|
| LinkedIn | عالمي |
| Indeed | موقع خاص بدولة واحدة من أصل 252 دولة |
| Glassdoor | الولايات المتحدة فقط |
| ZipRecruiter | الولايات المتحدة فقط |
| Google Jobs | حيث يوجد موقع لبلد الملف الشخصي |
| Bayt | الشرق الأوسط |
| Naukri | الهند |
| BDJobs | بنغلاديش |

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

### محركات اختيارية \{#optional-engines\}

تُثبّت المحركات الاختيارية بشكل منفصل. كل منها يضيف لوحات بدلاً من استبدال واحدة مدمجة:

| المحرك | اللوحات | قبل التثبيت |
|:-------|:-------|:-------------------|
| `hirehunt` | LinkedIn, Indeed, Naukri, Shine, Internshala, Unstop, Google Careers, Amazon, Meta, Apple, Netflix, Microsoft | لا شيء |
| `openroles` | لوحات Greenhouse, Lever, Ashby, وWorkday التي تحددها | قائمة `companies` |
| `jobdrop` | 33 لوحة، بما في ذلك Google, Wellfound, iCIMS, Dice, وUSAJobs | `--allow-engine-conflicts` إلى جانب JobSpy |

```powershell title="طرفية"
sweepy --install-engines all
```

مجموعة `all` تتخطى JobDrop، الذي يثبّت `curl-cffi<0.8` بينما يحتاج JobSpy إلى `curl_cffi>=0.16.2`. ثبّته بمفرده:

```powershell title="طرفية"
sweepy --install-engines jobdrop --allow-engine-conflicts
```

خيار **تنزيل محركات الوظائف** في معالج الإعداد ينفّذ نفس عمليات التثبيت، ثم أدرج المحرك تحت `sources.enabled` وضَع خياراته:

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  enabled: [jobspy, ats, openroles]
  openroles:
    ats: [greenhouse, lever, ashby, workday]
    companies: ["figma", "stripe", "notion"]
```

## قواعد الحجب

يُشغَّل القارئ عندما يكون كلا المفتاحين مضغوطين:

1. `sources.enabled` يسمّي محركه، أو يتجاهل الملف الشخصي المفتاح فيُشغِّل Sweepy لـ `jobspy` بالإضافة إلى `ats`.
2. `sources.<reader>.enabled` صحيح و`platforms.<reader>` صحيح، شريطة وجود كليهما.

كلاهما افتراضيًا صحيح؛ يبقى كتلة `platforms` سارية للملفات الشخصية المكتوبة قبل أن يوسّع `sources` بذوره، وينبغي للملفات الشخصية الجديدة أن تكتب `sources`.

Built In NYC وGlassdoor يخرجان عن هذا النمط:

- **Built In NYC** لا يحتوي على مفتاح `platforms.builtinnyc`، لذا `sources.builtinnyc.enabled` يقرر وحده.
- **Glassdoor** يمر عبر `python-jobspy` ويحترم `sources.jobspy.glassdoor`؛ لا يوجد مفتاح `platforms.glassdoor`.

## منصات مخصصة

سجّل لوحة لا يملك Sweepy لها قارئ تحت `platforms.custom`؛ يقارن المحرك كل رابط وظيفة يكتشفه مع نطاقاتك ويرسل مطابقة إلى دليل تقريره الخاص.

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

| الحقل | مطلوب | ما يفعله |
|:------|:--------:|:-------------|
| `name` | **نعم** | التسمية Sweepy المعروضة في التقارير |
| `domain` | **نعم** | النطاق أو المسار المقارن مع كل رابط وظيفة |
| `enabled` | لا | `false` يحتفظ بالمدخل ويتخطى المطابقة |

## تكلفة الطلب

عملية المسح تكلف طلبًا واحدًا لكل لوحة أو صاحب عمل، بالإضافة إلى طلب واحد لكل عنوان وظيفة في محرك الاستعلامات. كل ميزانية تنبع من هذا التقسيم:

- `max_queries` (12) يحد من عدد العناوين لكل موقع.
- `max_query_pairs` (12) يحد من حاصل ضرب العناوين والمواقع.
- `max_searches` (6) يحد من عدد العناوين لكل لوحة وطنية ولكل لوحة Workday.
- `max_details` يحد من عمليات استرجاع النص الكامل لكل قارئ.

اختيار 23 قطاعًا يرسل نحو 190 عنوانًا وظيفة. ميزانية الاستعلام ترسل 12، والـ178 المتبقية لا تزال تتعرف على إعلانات الوظائف من قراء اللوحات، وهي تكلف طلبًا واحدًا لكل صاحب عمل بغض النظر عن العنوان. السجل يؤكد ذلك:

```text
  * Query budget: 12 of 190 titles go to the search engines; the other 178 still recognize board postings.
```

`SWEEPY_SOURCE_DELAY` يحدد فترة التوقف بين الطلبات ويكون الافتراضي 0.2 ثانية. قوائم البذور الأصغر تنتهي أسرع، لذا قم بتقليصها أولًا عندما تبدو عملية المسح بطيئة.

## توافق المنصة

يقرأ Sweepy HTML وJSON دون متصفح بدون واجهة.

| نوع المنصة | أمثلة | التوافق | ملاحظات |
|:--------------|:---------|:--------------|:--------|
| **ATS عام JSON** | Greenhouse, Ashby, Lever, Workable, SmartRecruiters, Personio, Recruitee, Rippling, Workday | **مدعوم بالكامل** | حمولة واحدة توفر العنوان والمكان. Greenhouse, Ashby, Lever, Workable, Personio, وRecruitee تُرجع أيضًا النص الرئيسي. SmartRecruiters وWorkday يسترجعانه بشكل منفصل، محدودًا بـ `max_details`. Rippling يُحسّن على العنوان حتى يقرأ backfill الصفحة |
| **مُعاد توليده على الخادم HTML** | Built In NYC, Reed, Bayt, CareerJunction | **مدعوم** | قد يتطلب نص إعلان طلبًا ثانيًا، محدودًا بـ `max_details` |
| **بوابات محمية بالمصادقة** | Handshake, شبكات داخلية للشركات | **غير مدعوم** | هذه تحتاج إلى ملفات تعريف جلسة أو بيانات اعتماد SSO |
| **لوحات محمية بالروبوتات** | SEEK, CareerOne, I Work for NSW, NEOGOV, hh.ru, Wuzzuf | **مرفوض** | خطأ مسمى يحل محل نتيجة فارغة، واللوحة تبقى خارج النطاق حسب التصميم |

لوحة بدون قارئ لا تزال تظهر في تقرير عندما يتضمنها مجمّع. سجّل نطاقها تحت `platforms.custom` لتوجيه تلك الإعلانات إلى مجلدها الخاص.
