# مرجع إعدادات الملف الشخصي

> ابحث عن جميع الإعدادات التي يقبلها ملف تعريف المستخدم في Sweepy، بما في ذلك مرشحات البحث، مسارات السيرة الذاتية، مصادر الوظائف، تنسيق التقارير، وتنسيقات التصدير.

تحتوي هذه الصفحة على قائمة بكل الإعدادات التي يقبلها ملف التعريف الخاص ببرنامج Sweepy. اتركها مفتوحة أثناء تعديل ملف التعريف الخاص بك. للحصول على دليل خطوة بخطوة، راجع [إعداد Sweepy](https://pvega62.github.io/software/ar/docs/sweepy/setup.md).

## أين توجد الملفات الشخصية

يقوم برنامج Sweepy بقراءة الملفات من المجلد `profiles/` الموجود داخل دليل Sweepy الخاص بك. كل ملف يتبع تنسيق نص عادي، ويتم تنظيم محتوياته باستخدام التبويبات وعلامات الثلاثية (colon). يمكن فتح هذه الملفات باستخدام برنامج Notepad، VS Code، أو أي محرر نصوص آخر متاح لديك.

ابدأ من الرمز `config.sample.yaml` أو من قيمة محددة مسبقًا مثل `profiles/paralegal_nyc.yaml`. قم بنسخ قالب، غير اسمه، ثم قم بتعديل القيم الموجودة فيه.

```powershell title="المحطة الطرفية (Terminal)"
copy config.sample.yaml profiles\my_search.yaml
notepad profiles\my_search.yaml
```

ثم اشير إلى تلك الملف باستخدام أداة التنظيف (sweep).

```powershell title="Terminal"
sweepy --profile profiles/my_search.yaml
```

:::note
يحتوي الملف الشخصي (profile) على جميع إعداداتك. قم بإنشاء ملف شخصي واحد لكل مدينة أو مجموعة من الأدوار. يقوم برنامج Sweepy بتخزين حالة عمليات التنظيف (sweep state) خارج الملف الشخصي، في ذاكرة التخزين المؤقت للاكتشاف (discovery cache)، وقاعدة بيانات التاريخ (history database)، بالإضافة إلى المجلدات `logs/` و`results/`.
:::

:::caution
قم بالترقيم باستخدام المسافات، ولا تستخدم أزرار التبويب (tabs) أبدًا؛ زر التبويب الواحد الخاطئ قد يجعل الملف غير قابل للقراءة.
:::

## مثال على ملف البروفيل الكامل

يوضح المثال أدناه السيرة الذاتية الكاملة لأليكس. الأسطر التي تبدأ بـ `#` تعتبر تعليقات، ويتجاهلها برنامج Sweepy:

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
    enabled: true         # اعرض الراتب بعملتك بجانب المنشور
    target: ""            # يُلي اسم البلد في الملف التعريفي فراغ؛ أو "USD" أو "CAD"

# ─── واجهة برمجة تطبيقات البحث الاختيارية ──────────────────────────
site_search:
  enabled: true           # في حالة عدم وجود مفتاح مخزّن، لا تقوم الطبقة بأي شيء
  provider: "brave"       # "brave", "tavily", or "searxng"
  base_url: ""            # مطلوب فقط لأغراض البحث
  cadence: "weekly"       # "every_sweep", "weekly", or "custom"
  rotate_days: 7          # يُستخدم فقط عندما يكون الإيقاع «مخصصًا»
  queries_per_sweep: 0    # 0 تعني دورة كاملة واحدة للإيقاع المختار
  cache_hours: 24

# ─── إخراج وحدة التحكم ───────────────────────────────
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

## كل إعداد

في حالة ترك أي إعدادات غير محددة، يعتمد برنامج Sweepy على الإعدادات الافتراضية. يحتاج أي عملية تنظيف فعالة إلى مصدر للعنوان ومكان معين: `search.titles` أو `search.sectors`، بالإضافة إلى `search.location` أو `search.locations` أو `search.nationwide`. يكون استخدام `resume.path` اختياريًا عند توفير معايير التقييم من خلال `must_have_skills`.

| القسم | المفتاح | إلزامي | القيمة الافتراضية | الوصف |
|:--------|:----|:--------:|:-------:|:------------|
| المستوى الأعلى | `name` | لا | `"Job Seeker"` | اسمك. يظهر في رأس تقرير PDF. |
| المستوى الأعلى | `debug` | لا | `false` | قم بتعيين `true` لكتابة سجلات التصحيح التدريجية في `logs/`. |
| `search` | `titles` | نعم* | `[]` | أسماء الوظائف التي تستهدفها؛ يقوم برنامج Sweepy بالبحث عن جميع هذه الأسماء دفعة واحدة. ضروري ما لم يتم ملء القائمة باستخدام خيار `sectors`. |
| `search` | `sectors` | لا | `[]` | أكواد قطاعات التصنيف المهني القياسي (Standard Occupational Classification – SOC). راجع [قطاعات العمل](https://pvega62.github.io/software/ar/docs/sweepy/reference/sectors.md). |
| `search` | `sector` | لا | `""` | اختصار لـ`sectors` يشير إلى قطاع واحد فقط. |
| `search` | `title_aliases` | لا | `{}` | خريطة تربط بين عنوان معين والكلمات التي تتطابق معه؛ الأسماء المستعارة (aliases) تُعتبر أيضًا استعلامات (queries). |
| `search` | `exclude_titles` | لا | `[]` | العناوين التي تبدو متشابهة ولكنها تشير إلى وظائف مختلفة. يتم استثناء هذه الحالات فقط عندما لا يرغب أي قطاع محدد في استخدام ذلك العنوان. |
| `search` | `location` | نعم* | `""` | السوق الخاص بك، يُكتب إما كـ `"City, State"` أو `"City, Country"`. مطلوب ما لم تغطِ عمليات البحث الخيارات `locations` أو `nationwide`. |
| `search` | `locations` | لا | `[]` | أكثر من مكان للحفظ؛ يغلب على خيار `location` في عمليات التصفية. |
| `search` | `primary_location` | لا | `""` | المكان الوحيد الذي تبحث فيه محركات الاستعلامات؛ إذا فشلت، يتم اللجوء إلى `location`، ثم أول عنصر في `locations`، ثم `zip`. |
| `search` | `country` | لا | `""` | رمز مكون من حرفين أو اسم دولة؛ يحدد فهرسات مواقع Indeed وAdzuna، والسطور الأساسية (seed lines)، ولغة العنوان، وبوابة الدخول إلى البيانات الخاصة بالدولة. |
| `search` | `zip` | لا | `""` | رمز البريد الخاص بفلتر المسافة؛ يشمل عملية الدفع جدول الولايات المتحدة الأمريكية. قم بإنشاء جدول لبلد آخر باستخدام `python tools/fetch_geo_data.py --postal <CC>`؛ إذا فشل النظام في العثور على الرمز، يتم الرجوع إلى معلومات المدينة. |
| `search` | `radius_miles` | لا | `0` | نصف قطر بالأميال. | `0` يتجاهل عملية التوسيع.
| `search` | `radius_km` | لا | `0` | نصف قطر بالكيلومترات. |
| `search` | `radius_unit` | لا | country | `mi` أو `km`. يغير وحدة القياس المحددة بواسطة المفتاح. |
| `search` | `nationwide` | لا | لا يوجد مكان محدد؛ | `true` يتجاهل فلتر الموقع. يتم استخدام القيمة الافتراضية `true` فقط عندما يترك المستخدم المكان فارغًا في البروفيل. |
| `search` | `remote_only` | لا | `false` | حدد | `true` للاحتفاظ فقط بالوظائف عن بُعد.
| `search` | `include_remote` | No | `true` | قم بتعيين قيمة `false` لإلغاء الأدوار البعيدة (remote roles). |
| `search` | `include_hybrid` | لا | `true` | يجب تعيين القيمة `false` بحيث تلغي الأدوار الهجينة (hybrid roles). |
| `search` | `min_salary` | لا | `0` | الحد الأدنى للراتب السنوي، مكتوب بعملة دولة الملف الشخصي. | `0` يعطل خاصية التصفية.
| `search` | `salary_from_description` | لا | `true` | يتم قراءة نطاقات الرواتب من نص الإعلان عندما لا تنشر الشركة بيانات رواتب منظمة. |
| `search` | `shifts` | لا | `[]` | احتفظ بهذه التغييرات في جدول الورديات. المصطلحات الإنجليزية مثل `first`، `second`، `third`، `night`، `rotating` يجب أن تُحتفظ كما هي. |
| `search` | `schedules` | لا | `[]` | احتفظ بهذه الجداول الزمنية. | `full-time`, `part-time`, `weekend`, `seasonal`.
| `search` | `credentials_required` | لا | `[]` | احتفظ بالمنشورات التي تحتوي على أي من هذه المصطلحات. |
| `search` | `credentials_excluded` | لا | `[]` | ارفض الإعلانات التي تحتوي على أي من هذه المصطلحات. |
| `search` | `max_queries` | لا | `12` | عدد العناوين المرسلة حسب الموقع؛ العناوين التي تتجاوز الحد المسموح به لا تزال تُعتبر ضمن إعلانات المنصة. |
| `search` | `max_query_pairs` | لا | `12` | هناك حد أقصى لعدد المرات التي يمكن فيها استخدام نفس العنوان مع مواقع مختلفة. |
| `search` | `max_locale_queries` | لا | `4` | يتم إرسال عناوين اللغة المحلية مع كل عملية مسح. | `0` يتم إرسال جميعها.
| `search` | `unknown_location` | لا | `"keep"` | `keep` يحتفظ بالمنشور الذي يحتوي على مكان غير قابل للقراءة. | `drop` يزيله.
| `search` | `locale` | لا | البلد | لغة العنوان. يتغلب على تعيين البلد المحدد مسبقًا. |
| `search` | `backfill` | لا | `true` | استرجاع نص الإعلانات للوظائف الرئيسية التي وصلت بدون محتوى (body). |
| `search` | `backfill_limit` | لا | `40` | الأدوار المسترجعة خلال عملية التعبئة الخلفية (backfill). |
| `resume` | `path` | لا | `""` | مسار ملف سيرتك الذاتية بصيغة PDF أو Word (DOCX). اتركه فارغًا إذا كنت تريد الحصول على نقطة في الخانة `must_have_skills`. |
| `resume` | `must_have_skills` | لا | `[]` | المصطلحات التي تحصل على أعلى درجة تقييم. |
| `resume` | `keywords_weight` | لا | `1.0` | معامل لتحديد مدى تطابق المهارات؛ القيم الأعلى تمنح مكافآت أكبر في حالة التداخل بين المهارات. |
| `resume` | `synonyms` | لا | `[]` | مجموعات من المصطلحات المتبادلة. راجع [مرادفات السيرة الذاتية](#resume-synonyms). |
| `resume` | `tracks` | لا | `[]` | سيرة ذاتية واحدة لكل مجموعة مناصب. راجع [مسارات السير الذاتية](#resume-tracks). |
| `resume.tracks[]` | `name` | نعم | غير متاح | يظهر الوصف على بطاقة التقييم وفي شارة المسار. |
| `resume.tracks[]` | `path` | نعم | غير متوفر | مسار ملف سيرة الذاتية (PDF) الخاصة بذلك المرشح، أو ملف DOCX. |
| `resume.tracks[]` | `color` | لا | `#1D4ED8` | لون الشارة كرمز هكساديسيمالي أو اسم لون مثل `navy`. |
| `resume.tracks[]` | `route_keywords` | لا | `[]` | الكلمات المفتاحية التي تُخصص إعلانًا لهذا المسار. |
| `platforms` | `greenhouse` | لا | `true` | تشغيل عمليات بحث في Greenhouse. |
| `platforms` | `ashby` | لا | `true` | تشغيل عمليات بحث في Ashby. |
| `platforms` | `lever` | لا | `true` | تشغيل عمليات بحث في Lever. |
| `platforms` | `workable` | لا | `true` | تشغيل عمليات بحث قابلة للتنفيذ. |
| `platforms` | `smartrecruiters` | لا | `true` | تشغيل عمليات بحث في SmartRecruiters. |
| `platforms` | `workday` | لا | `true` | تشغيل عمليات بحث في Workday. |
| `platforms` | `personio` | لا | `true` | تشغيل عمليات بحث في Personio. |
| `platforms` | `recruitee` | لا | `true` | تشغيل عمليات بحث عن المرشحين. |
| `platforms` | `rippling` | لا | `true` | تشغيل عمليات بحث من نوع “Rippling”. |
| `platforms` | `aggregators` | لا | `false` | قم بتشغيل مصادر البيانات المجانية مثل Remotive وAdzuna. |
| `platforms` | `custom` | لا | `[]` | أنظمة تتبع المتقدمين الإضافية (ATS). كل مدخل يحتوي على`name`،`domain`، و`enabled`. |
| `sources` | `enabled` | لا | `["jobspy", "ats"]` | محركات يجب تشغيلها. أضف `hirehunt`، `openroles`، `jobdrop`، `free_api`، أو `keyed_api` بعد تثبيت أو تكوين كل منها. راجع [المصادر والمنصات](https://pvega62.github.io/software/ar/docs/sweepy/reference/sources-and-platforms.md). |
| `sources` | `jobspy.linkedin` | لا | `true` | استعلام عن LinkedIn من خلال `python-jobspy`. |
| `sources` | `jobspy.indeed` | لا | `true` | استعلام عبر Indeed باستخدام `python-jobspy`. |
| `sources` | `jobspy.glassdoor` | لا | `true` | استعلام Glassdoor عبر `python-jobspy`. |
| `sources` | `jobspy.zip_recruiter` | لا | `true` | استعلام ZipRecruiter عبر `python-jobspy`. |
| `sources` | `jobspy.sites` | لا | `["linkedin", "indeed", "glassdoor", "zip_recruiter"]` | يعرض JobSpy البيانات كقائمة، وله الأولوية على صيغة القيم المنطقية المكتوبة باستخدام `jobspy.linkedin`. |
| `sources` | `jobspy.fetch_descriptions` | لا | `true` | جلب نص الإعلان الكامل داخل JobSpy. يُعطّل Sweepy ذلك وقت التشغيل عند تشغيل `search.backfill`. |
| `sources` | `routing.enabled` | لا | `false` | توجيه كل لوحة مشتركة إلى محرك واحد (`jobspy` أو `jobdrop`) باستخدام العوائد المتعلّمة، واستكمال اللوحات الفارغة أو المقيّدة بـ `429`. |
| `sources` | `jobspy.proxies` | لا | `[]` | تُكتب أهداف البروكسي على الشكل `user:pass@host:port`. بيانات اعتماد البروكسي تبقى على جهازك. |
| `sources` | `jobspy.user_agent` | لا | `null` | وكيل المستخدم لطلبات JobSpy؛ يتم تجاهله لاستخدام القيمة الافتراضية الخاصة بمتصفح Chrome. |
| `sources` | `greenhouse.enabled` | لا | `true` | تشغيل أو إيقاف مصدر البيانات في “الصوبة” (Greenhouse). |
| `sources` | `seed_lists.enabled` | لا | `false` | عرض قوائم أصحاب العمل المختارة بعناية وفئات “Built In NYC” عندما لا يكون لدى القارئ أهداف محددة. |
| `sources` | `greenhouse.boards` | لا | `[]` | رموز لوحات Greenhouse. لا يتم عرض أي لوحات إلا إذا تم تفعيل قوائم البذور (seed lists). |
| `sources` | `greenhouse.discovery` | لا | `"standard"` | يضيف `broad` الـ 619 اسمًا المختصر المجمَّع إلى أي أسماء يحددها `boards`. |
| `sources` | `greenhouse.concurrency` | لا | `1` | يتم قراءة اللوحات (Boards) دفعة واحدة. الوضع الافتراضي للوضع العريض هو `20`. |
| `sources` | `ashby.enabled` | لا | `true` | تفعيل أو إيقاف مصدر Ashby. |
| `sources` | `ashby.orgs` | لا | `[]` | أسماء المؤسسات في نظام Ashby؛ القراءة الفارغة لا تعرض أي لوحات إلا إذا تم تفعيل قوائم البذور (seed lists). |
| `sources` | `lever.enabled` | لا | `true` | تشغيل أو إيقاف مصدر “Gate the Lever”. |
| `sources` | `lever.companies` | لا | `[]` | رموز شركة Lever. القراءة الفارغة لا تعرض أي لوحات إلا إذا تم تفعيل قوائم البذور (seed lists). |
| `sources` | `workable.enabled` | لا | `true` | تفعيل أو تعطيل المصدر القابل للاستخدام. |
| `sources` | `workable.slugs` | لا | `[]` | أسماء الحسابات قابلة للاستخدام؛ عدم عرض أي لوحات إلا إذا تم تفعيل قوائم البدء (seed lists). |
| `sources` | `smartrecruiters.enabled` | لا | `true` | تفعيل أو تعطيل مصدر SmartRecruiters. |
| `sources` | `smartrecruiters.slugs` | لا | `[]` | معرفات الشركات. لا يتم عرض أي لوحات إلا إذا تم تفعيل قوائم البذور (seed lists). |
| `sources` | `smartrecruiters.country` | لا | `""` | يتم تطبيق فلتر رمز الدولة بحروفين وفقًا لمعيار ISO قبل أن يقوم القارئ بالحصول على محتوى الإعلان. |
| `sources` | `smartrecruiters.max_details` | لا | `40` | يتم استرجاع البيانات من كل صاحب عمل بعد مطابقة العنوان الوظيفي. |
| `sources` | `workday.enabled` | لا | `true` | تفعيل أو تعطيل مصدر بيانات Workday. |
| `sources` | `workday.boards` | لا | `[]` | `{tenant}.{host}/{site}` | لا توجد بيانات. لا يتم عرض أي لوحات إلا إذا تم تفعيل قوائم البدء (seed lists).
| `sources` | `workday.pages` | لا | `3` | يتم عرض 20 إعلانًا في كل صفحة. |
| `sources` | `workday.search` | لا | `true` | اطلب من كل مجلس عنوانًا، ويجب أن يكون هذا العنوان في أسفل القائمة. |
| `sources` | `workday.max_searches` | لا | `6` | عدد العناوين المطلوبة لكل لجنة. |
| `sources` | `workday.max_details` | لا | `15` | عدد أجسام المنشورات المسترجعة في كل عملية مسح. |
| `sources` | `workday.max_boards` | لا | `40` | يتم عرض اللوحات في وضع “seed mode”، بدءًا من الأكبر حجمًا. |
| `sources` | `workday.states` | لا | `[]` | فلتر الحالة (State filter). القيمة الفارغة تُستمد من `search.location`. |
| `sources` | `personio.enabled` | لا | `true` | تفعيل أو تعطيل مصدر Personio؛ يقرأ فقط أسماء الدول المتاحة في قاعدة البيانات. |
| `sources` | `personio.tenants` | لا | `[]` | النطاقات الفرعية لـ `{tenant}.jobs.personio.de`. لا يتم عرض أي لوحات إلا إذا تم تفعيل قوائم البذور (seed lists). |
| `sources` | `recruitee.enabled` | لا | `true` | تفعيل أو تعطيل مصدر بيانات المتقدمين للتوظيف. |
| `sources` | `recruitee.tenants` | لا | `[]` | النطاقات الفرعية لـ `{tenant}.recruitee.com`. لا يتم عرض أي لوحات إلا إذا تم تفعيل قوائم البذور (seed lists). |
| `sources` | `rippling.enabled` | لا | `true` | تفعيل أو إيقاف مصدر الإشارات (“Rippling”). |
| `sources` | `rippling.boards` | لا | `[]` | يقوم البرنامج بقراءة المعلومات من اللوحات (boards) المحددة في `api.rippling.com/platform/api/ats/v1/board/{board}/jobs`. لا تتم قراءة أي لوحات إلا إذا تم تفعيل قوائم البدء (seed lists). |
| `sources` | `builtinnyc.enabled` | لا | `false` | قم بتفعيل مصدر “Built In” المخصص لمدينة نيويورك فقط. |
| `sources` | `builtinnyc.categories` | لا | `[]` | مسارات فئات “Built In NYC” مثل `jobs/legal`؛ يتم استخدام الفئات الفارغة فقط عند تفعيل قوائم البذور (seed lists). |
| `sources` | `builtinnyc.detail_pages` | لا | `false` | قراءة النص الكامل لكل إعلان من صفحة تفاصيله. يتم معالجة هذه الصفحات تلقائيًا بعد عدد معين من الطلبات. |
| `sources` | `computrabajo.enabled` | لا | `false` | تفعيل خدمة Computrabajo في الـ18 دولة أمريكية لاتينية التي تخدمها. |
| `sources` | `computrabajo.queries` | لا | `[]` | الألقاب المطلوبة من المجلس… الاستخدامات الفارغة تستخدم الألقاب الإسبانية الخاصة بالقطاع. |
| `sources` | `computrabajo.max_searches` | لا | `6` | عدد العناوين المطلوبة في كل عملية مسح. |
| `sources` | `computrabajo.max_details` | لا | `16` | عدد الصفحات التي تم قراءتها في كل عملية مسح. |
| `sources` | `locale_boards.enabled` | لا | `false` | قم بتفعيل المجلس الوطني الذي يخدم بلدك؛ تقوم البروفايلات الافتراضية لنظام ATS باختيار المجلس المتاح تلقائيًا. |
| `sources` | `locale_boards.sites` | لا | `[]` | اضغط على الألواح التي تريدها؛ الخيار “Empty” يستخدم جميع الألواح لبلد الملف الشخصي. |
| `sources` | `locale_boards.queries` | لا | `[]` | الألقاب المطلوبة من كل مجلس إدارة؛ في الحالات الفارغة، يتم استخدام الألقاب المحلية للقطاع. |
| `sources` | `locale_boards.max_searches` | لا | `6` | العناوين المطلوبة من كل لوحة خلال كل عملية مسح. |
| `sources` | `locale_boards.max_details` | لا | `8` | عدد الصفحات التي تم قراءتها في كل عملية مسح. |
| `sources` | `free_api.enabled` | لا | `false` | قم بتشغيل المصادر الستة غير المزودة بأزرار. |
| `sources` | `free_api.providers` | لا | `[]` | المصادر التي يقرأها Sweepy: `remotive`, `remoteok`, `arbeitnow`, `jobicy`, `himalayas`, `working_nomads`. لن يقرأ Sweppy أيًا منها إلا إذا حددت واحدة بشكل خاص. |
| `sources` | `free_api.max_age_days` | لا | `0` | يتم حذف المنشورات الأقدم من هذا التاريخ. | `0` يتم الاحتفاظ بكل المنشورات.
| `sources` | `keyed_api.enabled` | لا | `false` | قم بتشغيل أدوات التجميع ذات الأربعة مفاتيح. |
| `sources` | `keyed_api.providers` | لا | `[]` | مجمعات البيانات (Aggregators) للقراءة: `adzuna`، `jooble`، `usajobs`، `findwork`. لا يتم تشغيل أي منها إلا بعد تحديده اسمه. |
| `sources` | `keyed_api.results_per_title` | لا | `25` | عدد الصفوف المطلوبة لكل عنوان. |
| `cache` | `enabled` | لا | `true` | إعادة استخدام نتائج البحث بين عمليات المسح المختلفة. |
| `cache` | `ttl_seconds` | لا | `3600` | يعيد “Sweepy” استخدام النتيجة المخزنة مؤقتًا. |
| `cache` | `path` | No | `null` | موقع قاعدة بيانات الكاش (Cache Database Location): يستخدم الخيار `null` القيمة المحددة في الخيار `~/.sweepy/cache.db`، بينما يقوم الخيار `SWEEPY_CACHE_PATH` بتغيير كلتا القيمتين. |
| `history` | `enabled` | لا | `true` | إخفاء الإعلانات التي تم الإبلاغ عنها بالفعل في عمليات التنظيف السابقة. |
| `history` | `retention_days` | لا | `4` | يقوم تطبيق Sweepy بإخفاء الإعلانات المبلغ عنها قبل أن تظهر مرة أخرى. |
| `history` | `match` | لا | `"url+role"` | `url` يتطابق فقط مع عنوان الإعلان نفسه. | `url+role` يتطابق أيضًا مع نفس العنوان والشركة والموقع المذكورين في لوحة إعلانات أخرى.
| `history` | `path` | لا | `null` | موقع قاعدة بيانات التاريخ. | `null` يستخدم `~/.sweepy/history.db`، و`SWEEPY_HISTORY_PATH` يغير كلاهما.
| `orchestrator` | `timeout_per_source_seconds` | لا | `180` | يمكن أن تعمل المصدر لثوانٍ قبل أن يتوقف برنامج Sweepy عنه. |
| `orchestrator` | `parallel_engines` | لا | `true` | تشغيل الاكتشاف الأصلي لـ ATS والمحركات الاختيارية بالتوازي. |
| `orchestrator` | `engine_stagger_seconds` | لا | `3` | تأخير قبل تشغيل المحركات الاختيارية بالتوازي مع الاكتشاف الأصلي. |
| `orchestrator` | `circuit_breaker.failure_threshold` | لا | `5` | في حالة حدوث عدة أخطاء متتالية، يتوقف برنامج Sweepy عن استخدام هذا المصدر. |
| `orchestrator` | `circuit_breaker.cooldown_seconds` | لا | `30` | عدد الثواني التي ينتظرها برنامج Sweepy قبل أن يحاول مرة أخرى تنفيذ الطلب من المصدر الذي تم تخطيه. |
| `report` | `style` | لا | `"cards"` | تنسيق التقرير: `cards` أو `legacy`. |
| `report` | `cards_per_page` | لا | `6` | بطاقات موضوعة على كل صفحة PDF. |
| `report` | `max_cards` | لا | `24` | أعلى عدد من البطاقات. القيمة `0` أو أقل تشير إلى جميع المباريات؛ أصغر قيمتين بين `max_cards` و`max_postings` تحدد عدد الصفحات. |
| `report` | `max_postings` | لا | `300` | الحد الأقصى لعدد العناصر في القائمة المُحتسبة التي يتم تضمينها في ملف PDF؛ ملفات CSV وJSON تحتوي على جميع الصفوف. |
| `report` | `destinations` | لا | `[]` | مجلدات إضافية تتلقى نسخًا من ملفات PDF وPNG. |
| `report` | `assessment` | لا | `"agent"` | يحظر `agent` التقرير طالما توجد أي بطاقة تتضمن تداخلًا في الكلمات المفتاحية وحدها. يسمح `keyword` بالتقارير دون تدخل من الوكيل. |
| `report` | `handoff` | لا | `true` | أضف رابط بحث مملوء مسبقًا لكل قناة محظورة إلى ملف PDF. |
| `report` | `handoff_titles` | لا | `2` | العناوين مكتوبة داخل كل رابط تسليم. |
| `export` | `format` | لا | `"pdf,csv"` | أي مزيج من `pdf`، `csv`، `json`، و`png`، مفصولة بفواصل. |
| `export` | `output_dir` | لا | `"results"` | مجلد لملفات التقرير الخاصة بك؛ يقوم برنامج Sweepy بإنشاؤه عندما يكون غائبًا. |
| `export` | `tracking` | لا | `true` | أضف أعمدة تتبع الوظائف إلى ملف CSV: `date_applied`, `status`, `interview_stage`, `offer_amount`, `offer_date`, `follow_up_date`, `contact`, و`notes`. يحتفظ برنامج Sweepy بالقيم التي تدخلها لاستخدامها في عمليات المسح اللاحقة لنفس الملف. حدد `false` للبيانات الخام فقط. |
| `export` | `description_chars` | لا | `0` | أحرف نص المنشور مخزنة في ملف CSV، و`0` تقوم بحفظ المنشور بأكمله. الرقم الموجب يشير إلى نقطة انتهاء الجملة. |
| `export` | `timezone` | لا | `"local"` | التوقيت المعروض في ملفات التقارير متأخر عن التوقيت الفعلي. يتبع الرمز “`local`” أداء الآلة، بينما يشير الرمز “`UTC`” إلى التوقيت العالمي المنسق (Coordinated Universal Time). يلي ذلك اسم المنطقة الزمنية، مثل الرمز “`America/New_York`”، ويتم استخدام قيمة تعديل زمني (offset) مثل الرمز “`-05:00`” دون الحاجة إلى قاعدة بيانات للمناطق الزمنية. في نظام ويندوز، تحتاج أسماء الملفات من النوع IANA إلى حزمة البرمجيات `tzdata`، وتقوم أداة Sweepy بتثبيت هذه الحزمة مع جميع المكونات اللازمة لتشغيلها. |
| `report` | `currency_conversion.enabled` | لا | `true` | اعرض راتب الوظيفة بعملتك المحلية بجانب الرقم المطبوع في إعلان الوظيفة. |
| `report` | `currency_conversion.target` | لا | `""` | رمز العملة للرقم المحوَّل. إذا تُرك الحقل فارغًا، تُستخدم عملة البلد المحدد في ملف التعريف، أما إذا كان البلد غير مدرج في الجدول، فسيتم إيقاف تشغيل الطبقة. |
| `site_search` | `enabled` | لا | `true` | قم بتحويل نطاق اللوحة إلى `site:` استمر في البحث. في حالة عدم وجود مفتاح مخزّن، لا تقوم الطبقة بأي إجراء. |
| `site_search` | `provider` | لا | `"brave"` | `brave`، `tavily`، أو `searxng`. |
| `site_search` | `base_url` | لا | `""` | عنوان SearXNG الخاص بك. مطلوب فقط من أجل `searxng`، وهو ما لا يحتاج إلى مفتاح: فعنوان URL هو بيانات الاعتماد نفسها، لذا يبقى في الملف الشخصي بينما يُخزَّن مفتاح Brave أو Tavily في مخزن السر. |
| `site_search` | `cadence` | لا | `"weekly"` | كم مرة يتقدم الدوران: `every_sweep`، `weekly`، أو `custom`. |
| `site_search` | `rotate_days` | لا | `7` | عدد الأيام الفاصلة بين خطوات الدوران. تُستخدم فقط عندما `cadence` هو `custom`. |
| `site_search` | `queries_per_sweep` | لا | `0` | الحد الأقصى لعدد الاستعلامات في كل عملية مسح، `0` إلى `200`. `0` يعني تمريرة كاملة واحدة للإيقاع المختار، ويُشير الحد الأقصى إلى الأزواج التي تم تخطيها. |
| `site_search` | `cache_hours` | لا | `24` | عدد المرات التي يتم فيها إعادة استخدام إجابة البحث، `0` إلى `168`. |
| `log` | `console` | لا | `"grouped"` | `grouped` تطبع عناوين المراحل وسطرًا واحدًا لكل مجموعة من المصادر الفارغة، `verbose` تطبع سطراً واحداً لكل مصدر ولوحة وعنوان URL، و `quiet` تقوم بطباعة عناوين المراحل والكتلة الختامية فقط. |

:::tip
تفاصيل المصادر ودعم المنصات موجودة في قسم [المصادر والمنصات](https://pvega62.github.io/software/ar/docs/sweepy/reference/sources-and-platforms.md). تشرح قواعد التحكم هناك كيفية عمل المكونات `platforms.*` و`sources.*` معًا. الأقسام الاختيارية `hirehunt`، `openroles`، و`jobdrop` موجودة أيضًا تحت قسم `sources`، وتحتوي [مرجع الأوامر](https://pvega62.github.io/software/ar/docs/sweepy/reference/cli-reference.md) على قائمة بالخيارات (flags) التي تحدد وظائف هذه المكونات.
:::

## إعدادات دولية

تحدد هذه الإعدادات ما إذا كانت عملية المسح ستشمل السوق المحلي أم سوق الولايات المتحدة الأمريكية. توضح [ملاحظات الموقع الجغرافي](https://pvega62.github.io/software/ar/docs/sweepy/locale-caveats.md) التغييرات التي قد تحدث خارج الولايات المتحدة، بينما يشرح هذا الجدول الآليات المتعلقة بعملية المسح نفسها.

| الإعدادات | ما تحدده | ملاحظات |
|:--------|:----------------|:------|
| `country` | المسار (Route)، بوابة الدخول (Gate)، البيانات المستخدمة في العملية (Seeds)، ولغة عنوان الملف (Title Language) | يقبل قيمتين: `GB` أو `United Kingdom`؛ يتم تحديد القيمة الصحيحة تلقائيًا من قيمة `location` إذا تم تجاهلها. |
| `locations` | كل المواقع التي يحافظ عليها مرشح المنطقة (Area Filter). | يتم استبدال القيمة `location` لأغراض التصفية. ما زالت محركات الاستعلام بحاجة إلى إجابة واحدة، وهي ما توفرها القيمة `primary_location`. |
| `radius_km` / `radius_miles` | المسافة حول مدينة أو رمز بريدي | يحتاج رمز البريد إلى جدول يحدد البلد المقابل له؛ أما المدن التي تحمل الرقم `radius_km`، فيتم استخدام قائمة المدن المضمنة معه. |
| `radius_unit` | `mi` أو `km` | يغير الوحدة المفترضة من قبل اسم المفتاح. |
| `nationwide` | هل يتم تنفيذ فلتر المنطقة أصلاً؟ | `true` يتم تجاهله. يتم استخدام القيمة الافتراضية `true` فقط عندما يترك المستخدم المعلومات الخاصة بالمنطقة فارغة. |
| `sectors` | قائمة العناوين وقائمة التعرف | [قطاعات العمل](https://pvega62.github.io/software/ar/docs/sweepy/reference/sectors.md) تحتوي على جميع الـ 23 قطاعًا. |
| `locale` | لغة العنوان | الكود الذي لا يحتوي على أي بيانات قطاعية، مثل `it`، يجب أن يُحفظ بالشكل الأصلي الإنجليزي. |

تنطبق نفس القيود في كل سوق. يتعرف محلل الرواتب على ثلاثة رموز وخمسة أكواد، وأي شيء آخر يتم التعامل معه باستخدام الرمز `USD`. تتطابق مرشحات التغيير والجدول الزمني والبيانات المصرح بها فقط مع المصطلحات الإنجليزية. تظهر هذه القيود في قسم [تحذيرات المنطقة الزمنية](https://pvega62.github.io/software/ar/docs/sweepy/locale-caveats.md).

## مسارات السيرة الذاتية \{#resume-tracks\}

"التراك" (Track) هو سيرة ذاتية مُسماة؛ استخدمها عندما تستهدف منصبين أو ألقابًا مختلفين وتريد أن يتم تقييم كل إعلان وفقًا للوثيقة المناسبة لكل منصب.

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

كل مدخل يتكون من أربعة حقول:

- **`name`** تُستخدم لتسمية المسار (track). تظهر هذه العلامة في كارتة التقييم، لذا اكتب كلمة أو كلمتين لوصفه.
- يشير **`path`** إلى ملف سيرة الذاتية (PDF) الخاصة بتلك المسار، أو إلى الملف المحدد بـ **DOCX**.
- **`color`** يحدد لون الشارة (badge). استخدم رمزًا هكسادسيًا مثل `#1D4ED8`، أو اسم لون مثل `navy`.
- **`route_keywords`** حدد أي الإعلانات يقوم برنامج Sweepy بتخصيصها لهذا المسار.

يقوم برنامج Sweepy بتصنيف كل منشور حسب تداخل الكلمات المفتاحية؛ أي يحسب مدى تطابق الكلمات الكاملة بين عنوان المنشور ووصفه مع الكلمات الموجودة في قائمة `route_keywords` لكل مسار (track). يُعيّن Sweppy المنشور إلى المسار الذي يحتوي على أكبر عدد من هذه التطابقات. وإذا تساوى عدد التطابقات بين مسارين، فإن البرنامج يستخدم أول مسار موجود في القائمة.

:::tip
`route_keywords` إرسال سيرة ذاتية، ولا يتم تغيير نسبة التطابق أبدًا. أضف العبارات التي تستخدمها كل عائلة مناصب فعليًا في إعلاناتها.
:::

اترك `tracks` كما هو، ويستخدم Sweepy `resume.path` كمسار ضمني واحد.

## مرادفات لكلمة "سيرة ذاتية" \{#resume-synonyms\}

`resume.synonyms` تحتوي على مجموعات من الكلمات التي تعني نفس المعنى؛ يعامل برنامج Sweepy كل كلمة في المجموعة على أنها مساوية للكلمات الأخرى، وبالتالي يمكن إجراء عمليات المطابقة بأي طريقة. راجع قسم [إضافة المصطلحات الخاصة بالصناعة](https://pvega62.github.io/software/ar/docs/sweepy/guides/resume-tips.md#adding-industry-specific-terms) للحصول على قائمة شاملة بالتنسيقات المطلوبة.

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  synonyms:
    - ["e-discovery", "ediscovery", "electronic discovery"]
    - ["legal research", "case law research"]
    - ["docketing", "case calendaring"]
    - ["legal assistant", "legal secretary"]
    - ["contract review", "contract analysis", "agreement review"]
```

يجب أن يحتوي المجموعة على مصطلحين على الأقل؛ وإلا فإن أداة Sweepy ستتجاهله. عملية المطابقة لا تأخذ في الاعتبار حالة الأحرف الكبيرة والصغيرة، وتتعامل مع الأشكال الفردية والجمعية العادية. كما أن الأداة تقوم بمطابقة العبارات الكاملة، لذا يجب إدراج `legal research` و`legal researcher` كمصطلحين منفصلين إذا كنت تريد احتساب كلاهما.

يكتب أليكس الرقم `e-discovery` في سيرته الذاتية. وقد ظهر إعلان يحتوي على الرقم `electronic discovery`، وهذا يعني أن هذين المصطلحين ينتميان إلى نفس المجموعة.

:::tip
أضف مجموعة (group) كلما لاحظت تكرار نفس الخطأ مرتين. انسخ النص الدقيق للإعلان وضعه في المجموعة بجانب المصطلح الخاص بك.
:::

## أخطاء التنسيق الشائعة

معظم الملفات التي تحتوي على أخطاء تعود إلى بعض الأسباب الشائعة.

**تحتاج مسارات ويندوز إلى فواصل للأمام أو فواصل مزدوجة (\).** تُفسر الفاصلة المنفردة (\) كحرف هروب في لغة Markdown. مثلاً، المسار `C:\Users\Alex` قد يؤدي إلى مشكلة في قراءة الملف.

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  path: "C:/Users/Alex/Documents/Alex_Rivera_Resume.pdf"     # ✅ works
  # path: "C:\\Users\\Alex\\Documents\\Alex_Rivera_Resume.pdf"  # ✅ also works
  # path: "C:\Users\Alex\Documents\Alex_Rivera_Resume.pdf"      # ❌ breaks YAML
```

:::caution
وجود فاصلة منفردة واحدة في المسار يمنع برنامج Sweepy من قراءة ملفك الشخصي. يقوم معالج الإعدادات (setup wizard) بإضافة فواصل للأمام نيابة عنك، لذا احرص على استخدام نفس الأسلوب عند التعديل يدويًا.
:::

**تبدأ التعليقات بـ `#`.** يتجاهل برنامج Sweepy كل ما يأتي بعد `#` في نفس السطر. استخدم التعليقات لشرح سبب أهمية قيم معينة، كما هو موضح في المثال.

**تحدد التباينات هيكل الملف.** قم بتبديل كل مستوى من مستويات الملف بمسافتين، واستخدام زر التبويب (tab) في أي مكان داخل الملف لتجنب تغيير ترتيب الفواصل.
