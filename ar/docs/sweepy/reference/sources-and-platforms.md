# مصادر البيانات ودعم المنصات

> مراجعة محركات البحث في Sweepy، إعدادات لوحات الوظائف، قوائم البيانات الأولية الاختيارية (seed lists)، وتكاليف الطلبات.

يحتوي برنامج Sweepy على أربع محركات مدمجة، وثلاث محركات اختيارية، بالإضافة إلى ٧٩ منصة لعرض الوظائف. يقوم قراء الوظائف التابعون لأصحاب العمل باستخدام أنظمة تتبع المتقدمين (ATS)، بينما تغطي ٢١ منصة أخرى منصات الوظائف على مستوى البلاد. تقوم المصادر غير المشفرة (keyless feeds) بنشر المعلومات بشكل مباشر، وهناك أربع أدوات لتجميع هذه المعلومات مجانًا. لا يحتاج برنامج Sweepy إلى قوائم أصحاب العمل المرفقة؛ يمكن استخدام أسماء المنصات مباشرةً، كما يمكن الاختيار من قوائم مُعدة مسبقًا عبر خيار `sources.seed_lists.enabled`.

## المحركات المدمجة

| المحرك | ما يقرأه | هل يتطلب كلمة مرور؟ | عدد الطلبات لكل عملية بحث؟ |
|:-------|:--------------|:-----------|:-------------------|
| `jobspy` | لينكدإن (LinkedIn), إنديد (Indeed), جلاسدور (Glassdoor), زيبريكروتر (ZipRecruiter), جوجل جوبز (Google Jobs), بايت (Bayt), ناوكري (Naukri), بي دي جوبز (BDJobs) | لا يوجد شرط خاص | عنوان واحد لكل لوحة (title) في كل قائمة. |
| `ats` | لوحات العمل (Employer Boards)، Computrabajo، اللوحات الوطنية (National Boards) | لا يوجد قيود | واحد لكل لوحة أو صاحب عمل |
| `free_api` | المصادر العامة التي تُرجع بياناتًا من نوع JSON | لا شيء محدد | مصدر واحد لكل نوع من البيانات |
| `keyed_api` | Adzuna, Jooble, USAJobs, Findwork | مفتاح مجاني لكل مزود | واحد لكل وظيفة لكل مزود |

`sources.enabled` يحدد المحركات التي سيتم تشغيلها. عند حذف هذا الرمز، يقوم Sweepy بتفعيل JobSpy وأي منصات بحث وطنية تخدم البلد المطلوب البحث فيه. ستتم تشغيل أدوات قراءة نظام إدارة التوظيف (ATS) الخاصة بأصحاب العمل عند ذكر اسم المنصات أو اختيار قوائم مُعدة مسبقًا.

```yaml title="profiles/london.yaml"
sources:
  enabled: [jobspy, ats, keyed_api]
  seed_lists:
    enabled: false
```

## لوحات الوظائف الخاصة بأصحاب العمل

تقوم هذه الأدوات بفتح أنظمة تتبع المتقدمين مباشرةً، دون الحاجة إلى حساب أو متصفح أو بروكسي؛ تقوم أداة Built In NYC بقراءة بيانات لوحات وظائف عامة. يمكن تفعيل قوائم البيانات الأولية عن طريق تحديد أسماء اللوحات في الملف الشخصي أو استخدام خيار `sources.seed_lists.enabled: true`.

| اسم الأداة | مفتاح التكوين | قوائم البيانات الأولية الاختيارية | نقطة النهاية (endpoint) | سلوك النظام حسب البلد |
|:-------|:-----------|:----------|:---------|:-----------------|
| Greenhouse | `sources.greenhouse` | `data/sources/greenhouse_boards.txt` (30) | `boards-api.greenhouse.io/v1/boards/{board}/jobs` | يقرأ القائمة أولًا ويجلب `/jobs/{id}` فقط للعناوين المطابقة |
| آشبي | `sources.ashby` | `data/sources/ashby_orgs.txt` (38) | `api.ashbyhq.com/posting-api/job-board/{org}` | البذور غير المصنفة تستجيب لكل ملف شخصي |
| المقبض | `sources.lever` | `data/sources/lever_companies.txt` (8) | `api.lever.co/v0/postings/{company}?mode=json` | البذور غير المصنفة تجيب على كل ملف شخصي |
| قابل للتطبيق | `sources.workable` | `data/sources/workable_slugs.txt` (9) | `apply.workable.com/api/v1/widget/accounts/{slug}?details=true` | البذور غير المصنفة تستجيب لكل ملف شخصيات |
| SmartRecruiters | `sources.smartrecruiters` | `data/sources/smartrecruiters_slugs.txt` (11) | `api.smartrecruiters.com/v1/companies/{slug}/postings` | `country` المرشحات قبل عملية استرداد النص الأساسي، و `sectors` يحد من عدد أرباب العمل |
| Personio | `sources.personio` | `data/sources/personio_tenants.txt` (6) | `{tenant}.jobs.personio.de/xml?language=en` | يقرأ فقط أسماء الدول المتوفرة في قاعدة البيانات. |
| المرشح للتوظيف | `sources.recruitee` | `data/sources/recruitee_tenants.txt` (3) | `{tenant}.recruitee.com/api/offers/` | يقرأ فقط أسماء الدول المذكورة في بياناته |
| Rippling | `sources.rippling` | `data/sources/rippling_slugs.txt` | `api.rippling.com/platform/api/ats/v1/board/{slug}/jobs` | يقرأ فقط أسماء الدول المذكورة في بيانات البذور. |
| Workday | `sources.workday` | `data/sources/workday_boards.txt` (36) | `{tenant}.{host}.myworkdayjobs.com/wday/cxs/{tenant}/{site}/jobs` | ينتهي السيدان بـ `US` أو `CA` أو `ALL` |
| تم البناء في نيويورك | `sources.builtinnyc` | `data/sources/builtin_categories.txt` (5) | `builtinnyc.com/{category}` | متاح فقط في نيويورك |

كل أداة تستخدم علامتها الخاصة (`enabled`)، وأرقام اللوحات الوظيفية الاختيارية، بالإضافة إلى ميزانية محددة لعمليات البحث.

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
    sectors: ["53"]       # يقتصر العرض على أصحاب العمل المصنفين ضمن القطاع 53
  builtinnyc:
    enabled: true
    categories: ["jobs/legal", "jobs/legal/search/paralegal"]
    detail_pages: false
```

### قوائم البذور الاختيارية وعلامات الدول

تحتوي الملفات الموجودة تحت رمز `data/sources/` على أسماء أصحاب العمل اختيارية بالإضافة إلى مسارات تصنيفية خاصة بفئة “Built In NYC”. لا يتم تحميل هذه الملفات أبدًا إلا إذا تم تفعيل الإعداد `sources.seed_lists.enabled: true` في ملف البروفايل؛ أما معرفات المجالس الإدارية ومسارات التصنيف الخاصة بفئة “Built In”، فإنها تعمل بشكل طبيعي حتى بدون تفعيل هذا الإعداد. خيار الاكتشاف الشامل (“Greenhouse Broad Discovery”) يظل اختيارًا منفصلاً يتم تفعيله عن طريق تحديد الرمز `discovery: broad`، حيث يتم عرض قائمة شاملة مجمعة من الملفات ذات الصلة.

يمكن أن تنتهي كل سطر من الأسطر المرقمة بملاحظة تحتوي على الرمز `#`؛ حيث يقوم برنامج Sweepy بقراءة هذه الملاحظة لمعرفة عدد المشاركات المتعلقة بذلك السطر، بالإضافة إلى اسم البلد المكتوب في آخر السطر (مكون من حرفين)، ويتجاهل باقي المحتويات في السطر.

```text title="data/sources/workday_boards.txt"
bmo.wd3/External   # 918 postings, finance, BMO, CA
chipotle.wd5/chipotecareers   # 202 postings, food, Chipotle
```

- **مفتاح “seed-list” يتحكم في خيارات الاستبدال.** قم بتعيين قيمة `sources.seed_lists.enabled: true` إلى “true” لقراءة قوائم أصحاب العمل المجمعة، بالإضافة إلى فئات مدينة نيويورك المدمجة في النظام. إذا تركته على قيمة “false”， فسيتم استخدام أسماء المنصات ومسارات الفئات فقط.
- **تحظى القوائم المسماة بالأولوية.** عندما يمتلك القارئ أرقامًا معينة (board IDs)، فإنه يقرأ تلك الأرقام بدلاً من القائمة العادية المُعدة مسبقًا.
- **تقوم نقطة النهاية باختيار السطور المناسبة.** يقوم البروفيل المشار إليه برمز `GB` بقراءة السطور المشار إليها برمز `GB` بالإضافة إلى السطور المشار إليها برمز `ALL`، لذلك فإن عملية التنظيف في لندن لا تستعلم أبدًا عن بيانات من لوحة تحكم في برلين.
- السطر غير المُعلّم بوسم “Workday” يظهر على شكل `US`. أما الأسطر غير المُعلّمة بأي أوسمة في القراءات التسعة الأخرى، فهي تنطبق على جميع الملفات/الحسابات.
- تُضيف المجموعات المحصودة إلى القائمة المُعدة مسبقًا فقط عند تفعيل هذه الميزة. `merge_harvested` يعني أنه لن يتم إضافة أي بيانات جديدة، بينما `{reader}_harvested.txt` يعني أنه سيتم إضافة بيانات واحدة خاصة بالبلد المحدد في الملف الشخصي. يتم إضافة خط بركة غير مُعلّم (untagged pool line) عندما يحدد الملف الشخصي (profile) دولة معينة.
- تحتاج خدمة Workday إلى قائمة بالمرشحين. نظرًا لعدم وجود أي دليل عام يحتوي على هذه المعلومات، فإن الرمز `data/sources/workday_candidates.txt` يحتوي على بيانات 278 صاحب عمل من 17 قطاعًا مختلفًا. يقوم الرمز `python tools/probe_workday_seeds.py --merge` بالتحقق من صحة كل صاحب عمل ويسجل المعلومات التي أرسلها.

تقوم شركة Workday بتبادل الطلبات المتعلقة بالتغطية (requests for coverage).

| الإعدادات | القيمة الافتراضية | ما يتغير بسببها |
|:--------|:--------|:----------------|
| `boards` | `[]` | لا يتم عرض أي لوحات الوظائف إلا إذا تم تفعيل قوائم البدء (seed lists)؛ عند تفعيل وضع البدء، يتم عرض ما يصل إلى 36 لوحة وظائف مؤكدة، بدءًا من الأكبر حجمًا. |
| `pages` | 3 | يتم عرض 20 إعلانًا في الصفحة، أي 60 صفًا لكل لوحة. |
| `search` | `true` | يطلب من المجلس تحديد عنوان للمنشور، وهذا يؤدي إلى العثور على المنشورات في الصفحات العديدة التالية. |
| `max_searches` | 6 | عدد العناوين المطلوبة لكل لجنة |
| `max_details` | 15 | عدد أجسام المنشورات التي تم استرجاعها في كل عملية مسح |
| `max_boards` | 40 | تم قراءة اللوحات في وضع البذور (Seed Mode). |
| `states` | `[]` | يتم استخراج الحالة من `search.location` |

### Computrabajo

موقع واحد لكل دولة في أمريكا اللاتينية، بإجمالي 18 موقعًا. يقوم القارئ بإنشاء النطاق الفرعي (subdomain) بناءً على اسم الدولة المذكورة في الملف الشخصي (profile). يتم تجاهل هذه الخاصية في حالة ملف شخصي من لندن. يحتوي كل بطاقة (card) على معلومات صاحب العمل والمدينة والراتب. تنشر كل صفحة إعلان عن وظيفة (JobPosting) رابطًا من نوع `schema.org` يحتوي على نص الإعلان بالكامل.

```yaml title="profiles/madrid.yaml"
sources:
  computrabajo:
    enabled: true
    queries: []        # empty uses the sector's Spanish titles
    max_searches: 6
    max_details: 16
    detail_pages: true
```

## المجالس الوطنية

يغطي 24 قارئًا 16 سوقًا. كل لوحة مسؤولة فقط عن سوقها الخاص. يعمل إعداد نظام التداول الآلي (ATS) الضمني على تمكين اللوحات المتاحة لبلد البحث. إذا قمت بتعيين `sources.enabled` أنتَ نفسك، قم بتضمين `ats` ووضع `sources.locale_boards.enabled: true` للاطلاع على لجان الامتحانات الوطنية.

| المفتاح | اللوحة | السوق | النطاق |
|:----|:------|:------- |:------|
| `reed` | ريد | بريطانيا | البلد |
| `ba` | وكالة توظيف للبحث عن عمل | ألمانيا | البلد |
| `jobtech` | Arbetsformedlingen | السويد | البلد |
| `mcf` | MyCareersFuture | سنغافورة | البلد |
| `bayt` | بايت | الإمارات العربية المتحدة | البلد |
| `jobbank` | بنك الوظائف في كندا | كندا | البلد |
| `talentca` | Talent.com كندا | كندا | البلد |
| `eluta` | Eluta | كندا | البلد |
| `alberta` | Alberta Job Postings | ألبرتا | المقاطعة: `AB` فقط |
| `bandana` | Bandana | الولايات المتحدة | البلد، ويجب تحديد مدينة يمكن تحديدها |
| `elempleo` | إليمپليو | كولومبيا | البلد |
| `empregos` | Empregos.com.br | البرازيل | البلد |
| `mjm:ng` | MyJobMag | نيجيريا | البلد |
| `mjm:ke` | MyJobMag | كينيا | البلد |
| `mjm:za` | MyJobMag | جنوب أفريقيا | البلد |
| `jbm:ng` | Jobberman | نيجيريا | البلد |
| `jbm:gh` | Jobberman | غانا | البلد |
| `jwk` | Jobweb Kenya | كينيا | البلد |
| `cj` | CareerJunction | جنوب أفريقيا | البلد |
| `tnj` | Tanitjobs | تونس | البلد |
| `jobswa` | وظائف في غرب أستراليا | غرب أستراليا | الولاية: `WA` فقط |
| `qldjob` | SmartJobs Queensland | كوينزلاند | الولاية: `QLD` فقط |
| `ethical` | وظائف أخلاقية | أستراليا | البلد |
| `nzgovt` | وظائف حكومية في نيوزيلندا | نيوزيلندا | البلد |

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

طالما أن هذا الكتلة (block) مغلقة، فإن السجل (log) يُظهر المعلومات المتعلقة باللوحة (board) التي تخدم سوقك:

```text
Locale board MyCareersFuture serves SG; set sources.locale_boards.enabled: true to read it.
```

يقوم البرنامج بعرض قائمة بجميع المنصات الوطنية المتاحة في بلد المستخدم، مع تحديد منطقة كل منصة. على سبيل المثال، يظهر لمستخدم من سيدني منصات مثل “Jobs WA” (واشنطن) و“Ethical Jobs” (أستراليا) و“SmartJobs Queensland” (كوينزلاند). أثناء عملية البحث، يتم تنفيذ الاستعلام فقط على المنصات التي تغطي المدينة المحددة؛ لذلك تتم تنفيذ منصة “Ethical Jobs” بينما تتم تجاهل المنصتين الأخريين.

![مجموعة اللوحات الوطنية الخاصة بالمعالج لأستراليا، والتي تضم Jobs WA مع علامة WA، وEthical Jobs مع علامة AU، وSmartJobs كوينزلاند مع علامة QLD](../screenshots/sweepy-13-national-boards.png)

تحتاج العناصر `mcf`، `bayt`، `nzgovt`، و`jobswa` إلى معالجة خاصة، وكل قارئ يتعامل مع حالتها بشكل منفصل. أما العناصر `mcf`، `bayt`، و`nzgovt` فإنها تزيد من مدة انتظار التنفيذ (timeout)، بينما يقوم العنصر `jobswa` بعرض خمسة حقول مخفية ويقدم الإجابات باستخدام تقنية Turbo Stream. اللوحة التي تُرجع نتائج فحص الروبوت (bot check) تُظهر رسالة خطأ محددة بدلاً من إعلان أن السوق فارغ. تحتوي قائمة [التنبيهات المتعلقة بالإعدادات المحلية](https://pvega62.github.io/software/ar/docs/sweepy/locale-caveats.md) على معلومات حول الخصائص الفريدة لكل لوحة.

خصوصيات المحلل والنقل الخاصة بكل لوحة:

- **`eluta`** يطبع `/hr` على الأجور بالساعة ويحذف الوحدات من الرواتب السنوية. يستنتج القارئ الوحدة من المقدار. كما يرفض الخادم مجموعة تشفير DHE الافتراضية في Python. يُهيّئ Sweepy سياق TLS بدون DHE بدلًا من خفض مستوى الأمان.
- **`alberta`** يحذف حقل صاحب العمل لأن المقاطعة هي صاحب العمل. يعلن `regions: ("AB",)`. يتخطاه ملف تعريف Toronto تمامًا كما يتخطى Jobs WA حالة Sydney.
- **`bandana`** يستعلم حسب المربع المحيط الجغرافي ويحذف العناوين من صفوف البحث. يحدد القارئ الموقع الجغرافي لمركز مدينة أمريكية ويقرأ حتى اثنتي عشرة صفحة إعلان لاستخراج العناوين. المدن التي تعذّر تحديد موقعها أو المدن غير الأمريكية تُرجع صفر صفوف.

## المصادر المجانية

تنشر هذه النقاط النهائية (endpoints) القيمة JSON دون أي مفتاح (key).

| مزود الخدمة | المنصة |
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

هذا القسم غير مفعّل بشكل افتراضي لأن كل مصدر ينشر نافذة زمنية قصيرة؛ يتم إرسال طلب واحد فقط لكل مصدر في كل عملية جمع بيانات، وإذا توقف أحد المصادر عن الاستجابة، يتم تسجيل ذلك.

## مجمعو البيانات \{#keyed-aggregators\}

Adzuna، Jooble، USAJobs، وFindwork توفرون مفتاحًا مجانيًا لكل منهم؛ يأتي كل مفتاح من متغير بيئي وليس من ملف التسجيل الشخصي، مما يحافظ على سرية بيانات الاعتماد.

| مزود الخدمة | المتغيرات | ينطبق على |
|:---------|:----------|:-----------|
| `adzuna` | `ADZUNA_APP_ID`, `ADZUNA_APP_KEY` | 19 دولة، كل دولة لها فهرسها الخاص |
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

إذا تم تفعيل مزود خدمة دون استخدام مفتاحه، يتوقف عملية جمع البيانات قبل الطلب الأول؛ يعرض `sweepy --check-keys` المفاتيح المتاحة في البيئة، بينما يطلب `sweepy --check-keys --live` من كل خدمة إرسال ثلاث صفوف حقيقية من البيانات.

تقوم خدمة Adzuna بالبحث في الفهرس عن معلومات بلد المستخدم. إذا لم يكن البلد ضمن قائمة الـ ١٩ بلدًا المدعومة، يتم تخطي استخدام خدمة Adzuna ويتم تسجيل رمز `no site for NG`. ولا تلجأ الخدمة إلى الفهرس الأمريكي كبديل.

## محركات مجمعة البيانات

`jobspy` يقرأ ثماني لوحات (boards) حتى `python-jobspy`:

| المنصة | Reach |
|:------|:------|
| LinkedIn | عالميًا |
| Indeed | موقع توظيف لـ 71 دولة من أصل 252 دولة |
| Glassdoor | فقط في الولايات المتحدة |
| ZipRecruiter | فقط في الولايات المتحدة |
| Google Jobs | إذا كانت دولة الملف الشخصي مدعومة على موقع Google. |
| بيت | الشرق الأوسط |
| نوكري | الهند |
| BDJobs | بنغلاديش |

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  routing:
    enabled: true
  jobspy:
    sites: [linkedin, indeed, glassdoor, zip_recruiter]
    proxies: []          # opt-in, read from this file only
    fetch_descriptions: false
```

يؤدي تعيين `sources.routing.enabled: true` إلى منح كل لوحة مشتركة مالكًا واحدًا بين `jobspy` و`jobdrop`، باستخدام العوائد المتعلّمة في `data/sources/routing_yields.json`. عندما لا يعيد المالك شيئًا أو يتلقى HTTP `429`، يستكمل Sweepy تلك اللوحة على المحرك الشقيق. يقتصر كل استكمال على 3 عناوين و30 ثانية لكل عنوان، ويتخطى المحركات الشقيقة التي تلقّت `429` بالفعل في الجولة نفسها.

### المحركات الاختيارية \{#optional-engines\}

تُثبت المحركات الاختيارية بشكل منفصل، وكل منها يضيف لوحات جديدة دون أن يحل محل أي لوحات موجودة مسبقًا.

| المحرك | اللوحات | قبل التثبيت |
|:-------|:-------|:-------------------|
| `hirehunt` | لينكدإن (LinkedIn), إنديد (Indeed), ناوكري (Naukri), شاين (Shine), إنترنشالا (Internshala), أمازون (Amazon), ميتا (Meta), أبل (Apple), نتفليكس (Netflix), مايكروسوفت (Microsoft) | لا يوجد شيء آخر |
| `openroles` | لوحات Greenhouse، Lever، Ashby، وWorkday التي تحددها | قائمة `companies` |
| `jobdrop` | 33 لوحة إدارة، من ضمنها Google، Wellfound، iCIMS، Dice، وUSAJobs | `--allow-engine-conflicts` بالإضافة إلى JobSpy |

```powershell title="المحطة الطرفية"
sweepy --install-engines all
```

مجموعة `all` تتجاهل خطوة “JobDrop”، والتي تؤدي إلى تثبيت قيمة `curl-cffi<0.8` في النظام، بينما يحتاج برنامج “JobSpy” إلى استخدام القيمة `curl_cffi>=0.16.2`. يجب تثبيت برنامج “JobSpy” بشكل منفصل.

```powershell title="المحطة الطرفية"
sweepy --install-engines jobdrop --allow-engine-conflicts
```

خيار **تنزيل محركات الوظائف** (Download job engines) في معالج الإعدادات يقوم بنفس عمليات التثبيت. بعد ذلك، قم بسرد هذه المحركات تحت `sources.enabled` وضبط إعداداتها:

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  enabled: [jobspy, ats, openroles]
  openroles:
    ats: [greenhouse, lever, ashby, workday]
    companies: ["figma", "stripe", "notion"]
```

## قواعد التحكم في الوصول

يتم تشغيل القارئ عندما يتم الضغط على كلا المفاتيح في نفس الوقت:

1. يُطلق اسم “`sources.enabled`” على محرك Sweepy، بينما يتضمن البروفيل المستخدم في Sweepy كل من الأمرين “`jobspy`” و“`ats`”.
2. إذا كانت قيمة `sources.<reader>.enabled` صحيحة وقيمة `platforms.<reader>` صحيحة، فإن النتيجة هي صحيحة.

كلا بوابتي القراءة مضبوطتان افتراضيًا على القيمة “true”، لكنهما لا تختاران أصحاب العمل. يتحكم المؤشر `sources.seed_lists.enabled` في قوائم أصحاب العمل المُعدة مسبقًا. يظل الكود `platforms` ساريًا للملفات التي تم إنشاؤها قبل أن يتم توسيع قوائم أصحاب العمل في المؤشر `sources`، ويجب على الملفات الجديدة استخدام المؤشر `sources`.

"Built In NYC" و"Glassdoor" يخالفان هذا النمط:

- لا يوجد مفتاح `platforms.builtinnyc` مرتبط بـ **Built In NYC**، لذا يتم اتخاذ القرار من قبل المفتاح `sources.builtinnyc.enabled` وحده.
- يتم تنفيذ العملية عبر معلمة `python-jobspy` ويتم احترام قواعد معلمة `sources.jobspy.glassdoor`. لا توجد معلمة `platforms.glassdoor`.

## المنصات المخصصة

لا يحتوي برنامج Sweepy على أداة لقراءة الروابط الموجودة تحت الرقم `platforms.custom`؛ حيث يقوم المحرك بمقارنة كل رابط وظيفة يكتشفه مع نطاقاتك (domains) ويرسل النتائج المطابقة إلى دليل التقارير الخاص به.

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

| المجال       | إلزامي        | ما يفعله            |
|:------|:--------:|:-------------|
| `name` | **نعم** | يظهر العنوان “Sweepy” في التقارير. |
| `domain` | **نعم** | يتم مقارنة النطاق أو المسار مع كل رابط وظيفة |
| `enabled` | لا | `false` يحافظ على المدخل ويتجاهل المطابقة. |

## تكلفة الطلب

تكلفة عملية التنظيف (المسح) تتطلب طلبًا واحدًا لكل لوحة أو صاحب عمل، بالإضافة إلى طلب واحد لكل وظيفة مذكورة في محرك الاستعلامات. يتم حساب الميزانية بناءً على هذا التقسيم.

- `max_queries` (12) عناوين بأحرف كبيرة لكل موقع.
- `max_query_pairs` (12) تمثل مجموع عناوين المنتجات وأماكن توفرها.
- `max_searches` (6): عناوين بأحرف كبيرة لكل مجلس وطني ولكل مجلس تابع لشركة Workday.
- `max_details` يحدد عدد المعلومات التي يتم استرجاعها لكل قارئ.

يقوم اختيار يشمل ٢٣ قطاعًا بإرسال حوالي ١٩٠ وظيفة؛ أما استعلام الميزانية فيرسل ١٢ وظيفة فقط، بينما تستمر الـ ١٧٨ وظيفة الأخرى في الظهور نتيجة عمليات البحث من قبل قراء المنصة، وكل طلب يُكلّف صاحب العمل مبلغًا واحدًا بغض النظر عن الوظيفة المطلوبة. هذا ما يذكره السجل.

```text
  * Query budget: 12 of 190 titles go to the search engines; the other 178 still recognize board postings.
```

يحدد الرمز `SWEEPY_SOURCE_DELAY` وقت التوقف بين الطلبات، والقيمة الافتراضية هي 0.2 ثانية. إذا اخترت استخدام قوائم البذور (seed lists)، فإن عملية المعالجة تكتمل بشكل أسرع لأن القوائم أصغر حجمًا.

## توافق المنصات

يقوم برنامج Sweepy بقراءة القيم HTML وJSON دون الحاجة إلى متصفح بدون واجهة مستخدم (headless browser).

| نوع المنصة | أمثلة | التوافق | ملاحظات |
|:--------------|:---------|:--------------|:--------|
| **نظام إدارة التوظيف العام (ATS) JSON** | Greenhouse, Ashby, Lever, Workable, SmartRecruiters, Personio, Recruitee, Rippling, Workday | **مدعوم بشكل كامل** | توفّر حمولة واحدة العنوان والمكان. تعيد Ashby وLever وWorkable وPersonio وRecruitee أيضًا نص الإعلان. يجلب Greenhouse المسار `/jobs/{id}` للعناوين المطابقة. يجلب SmartRecruiters وWorkday نصوص الإعلانات بشكل منفصل، بحدّ تحدده `max_details`. يمنح Rippling درجات بناءً على العنوان إلى أن يقرأ الاستكمال الصفحة |
| **تم تقديمه بواسطة الخادمHTML** | مدمج في نيويورك (Built In NYC)، ريد (Reed)، بايت (Bayt)، كاريرجانكشن (CareerJunction) | **مدعوم** | قد يحتاج جسم الإعلان إلى طلب ثانٍ، ويتم تحديده بواسطة `max_details` |
| **البوابات المحمية بأنظمة أمان (Auth-walled portals)** | شبكات الشركات الداخلية (corporate intranets) | **غير مدعومة** | تتطلب ملفات تعريف الدورة (session cookies) أو بيانات اعتماد موحدة (SSO credentials). |
| **لوحات محمية بالروبوتات (Bot-walled boards)** | SEEK, CareerOne, I Work for NSW, NEOGOV, hh.ru, Wuzzuf | **تم رفض الوصول** | يتم استبدال النتيجة الفارغة برسالة خطأ محددة، وتظل هذه اللوحات غير متاحة للعامة بشكل متعمد. |

لوحة لا تحتوي على أي محتوى يظهر في التقرير حتى عندما يتم تضمينها بواسطة أداة تجميع المحتويات (aggregator). قم بتسجيل اسم نطاق هذه اللوحة تحت `platforms.custom` لتوجيه جميع المنشورات المتعلقة بها إلى دليلها الخاص.
