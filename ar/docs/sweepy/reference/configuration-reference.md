# مرجع إعدادات الملف الشخصي

> اعرف كل إعداد يقبله ملف Sweepy الشخصي، بما في ذلك مرشحات البحث، مسارات السيرة الذاتية، مصادر الوظائف، تنسيق التقارير، وصيغ التصدير.

هذه الصفحة تسرد كل إعداد يقبله ملف Sweepy الشخصي؛ اتركها مفتوحة أثناء تعديل ملفك الشخصي. للحصول على دليل خطوة بخطوة، راجع [إعداد Sweepy](https://pvega62.github.io/software/ar/docs/sweepy/setup.md).

## مكان تخزين الملفات الشخصية

يقرأ Sweepy الملفات الشخصية من المجلد `profiles/` داخل دليل Sweepy الخاص بك؛ كل ملف شخصي يستخدم صيغة نصية بسيطة مُنظمة باستخدام التبويبات وعلامات الفاصلة (colon). يمكن فتحه باستخدام Notepad، VS Code، أو أي محرر نصوص آخر لديك.

ابدأ من الملف `config.sample.yaml` أو من إعداد مسبق مثل `profiles/paralegal_nyc.yaml`؛ انسخ قالبًا، أعد تسميته، ثم قم بتعديل القيم الموجودة فيه.

```powershell title="طرفية"
copy config.sample.yaml profiles\my_search.yaml
notepad profiles\my_search.yaml
```

بعد ذلك، قم بتوجيه أداة Sweepy نحو هذا الملف.

```powershell title="طرفية"
sweepy --profile profiles/my_search.yaml
```

:::note
يحتوي الملف الشخصي على جميع إعداداتك؛ يمكنك إنشاء عدد من الملفات الشخصية حسب حاجتك (واحد لكل مدينة أو فئة وظيفية). يحتفظ Sweepy بحالة البحث خارج الملف الشخصي، في ذاكرة التخزين المؤقتة، قاعدة بيانات التاريخ، والمجلدين `logs/` و`results/`.
:::

:::caution
استخدم المسافات للتبويب، ولا تستخدم علامات التبويب (tabs)؛ فاستخدام علامة تبويب واحدة قد يجعل الملف الشخصي غير قابل للقراءة.
:::

## مثال كامل لملف شخصي

يوضح المثال أدناه ملف شخصي كامل لشخص يُدعى “أليكس”؛ الأسطر التي تبدأ بـ `#` تعتبر تعليقات ولا يأخذها Sweepy في الاعتبار أثناء عملية البحث.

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

## كل إعداد

يلجأ Sweepy إلى الإعدادات الافتراضية أدناه لأي إعداد تتركه خارجًا. يحتاج المسح المفيد إلى مصدر عنوان ومكان: `search.titles` أو `search.sectors`، بالإضافة إلى `search.location`، `search.locations`، أو `search.nationwide`. `resume.path` اختياري عندما يوفر `must_have_skills` مصطلحات التقييم.

| القسم | المفتاح | إلزامي؟ | القيمة الافتراضية | الوصف |
|:--------|:----|:--------:|:-------:|:------------|
| المستوى الأعلى | `name` | لا | `"Job Seeker"` | اسمك؛ يظهر في رأس تقرير PDF. |
| المستوى الأعلى | `debug` | لا | `false` | قم بتعيين `true` لكتابة سجلات التصحيح (debug logs) بشكل دوري في `logs/`. |
| `search` | `titles` | نعم* | `[]` | عناوين الوظائف التي تستهدفها. يبحث Sweepy في كل عنوان دفعة واحدة. مطلوب ما لم يملأ `sectors` القائمة. |
| `search` | `sectors` | لا | `[]` | رموز قطاع التصنيف المهني القياسي (SOC). راجع [قطاعات الوظائف](https://pvega62.github.io/software/ar/docs/sweepy/reference/sectors.md). |
| `search` | `sector` | لا | `""` | اختصار لقطاع واحد لـ `sectors`. |
| `search` | `title_aliases` | لا | `{}` | خريطة من عنوان واحد إلى الكلمات التي تطابقه أيضًا. تصبح الأسماء المستعارة استعلامات أيضًا. |
| `search` | `exclude_titles` | لا | `[]` | عناوين تبدو متقاربة وهي وظيفة مختلفة. لا ينطبق الاستبعاد إلا عندما لا يرغب أي قطاع مختار في ذلك العنوان. |
| `search` | `location` | نعم* | `""` | سوقك، مكتوبًا على شكل `"City, State"` أو `"City, Country"`. مطلوب ما لم يغطِ `locations` أو `nationwide` البحث. |
| `search` | `locations` | لا | `[]` | أكثر من مكان للحفظ. يتجاوز `location` لأغراض الفلترة. |
| `search` | `primary_location` | لا | `""` | المكان الوحيد الذي تبحث فيه محركات الاستعلام. يلجأ إلى `location`، ثم إلى أول مدخل في `locations`، ثم إلى `zip`. |
| `search` | `country` | لا | `""` | رمز مكون من حرفين أو اسم دولة. يحدد فهرس Indeed وAdzuna، وخطوط البذور، ولغة العنوان، وبوابة الدولة. |
| `search` | `zip` | لا | `""` | رمز بريدي لفلتر النطاق. يشمل الفحص جدول الولايات المتحدة. أنشئ دولة أخرى باستخدام `python tools/fetch_geo_data.py --postal <CC>`. الرمز الذي يفوته الجدول يلجأ إلى المدينة. |
| `search` | `radius_miles` | لا | `0` | نطاق بالأميال. `0` يتخطى التوسيع. |
| `search` | `radius_km` | لا | `0` | نصف قطر بالكيلومترات. |
| `search` | `radius_unit` | لا | دولة | `mi` أو `km`. يتجاوز الوحدة المستنتجة من المفتاح. |
| `search` | `nationwide` | لا | لا مكان | `true` يتجاهل فلتر الموقع. الافتراضي هو `true` فقط عندما يُترك البروفايل فارغًا في خانة المكان. |
| `search` | `remote_only` | لا | `false` | قم بتعيين `true` للاحتفاظ فقط بالأدوار عن بُعد. |
| `search` | `include_remote` | لا | `true` | ضبط `false` لإسقاط الأدوار البعيدة. |
| `search` | `include_hybrid` | لا | `true` | قم بتعيين `false` لإلغاء الأدوار الهجينة. |
| `search` | `min_salary` | لا | `0` | الحد الأدنى للراتب السنوي، يُقرأ بعملة دولة البروفايل. `0` يعطّل الفلتر. |
| `search` | `salary_from_description` | لا | `true` | قراءة نطاقات الأجور من نص الإعلان عندما لا تنشر المنصة أجورًا منظمة. |
| `search` | `shifts` | لا | `[]` | الاحتفاظ بهذه الورديات. المصطلحات الإنجليزية مثل `first`, `second`, `third`, `night`, `rotating`. |
| `search` | `schedules` | لا | `[]` | الاحتفاظ بهذه الجداول الزمنية. `full-time`, `part-time`, `weekend`, `seasonal`. |
| `search` | `credentials_required` | لا | `[]` | الاحتفاظ بالإعلانات التي تذكر أحد هذه المصطلحات. |
| `search` | `credentials_excluded` | لا | `[]` | إسقاط الإعلانات التي تذكر أحد هذه المصطلحات. |
| `search` | `max_queries` | لا | `12` | العناوين المرسلة لكل موقع. العناوين التي تتجاوز الحد لا تزال تعترف بإعلانات المنصة. |
| `search` | `max_query_pairs` | لا | `12` | الحد الأقصى لعدد العناوين مضروبًا في عدد المواقع. |
| `search` | `max_locale_queries` | لا | `4` | عناوين باللغات المحلية تُرسل لكل مسح. `0` يرسل كل واحدة. |
| `search` | `unknown_location` | لا | `"keep"` | `keep` يحتفظ بمنشور يحتوي على مكان غير قابل للقراءة. `drop` يزيله. |
| `search` | `locale` | لا | دولة | لغة العنوان. يتجاوز خريطة الدول. |
| `search` | `backfill` | لا | `true` | استرجاع نص المنشور للوظائف الرئيسية التي وصلت بدون نص. |
| `search` | `backfill_limit` | لا | `40` | الوظائف المسترجعة لكل مسح أثناء إعادة التعبئة. |
| `resume` | `path` | لا | `""` | مسار ملف PDF أو Word لسيرتك الذاتية (DOCX). اتركه فارغًا للحصول على التقييم عبر `must_have_skills`. |
| `resume` | `must_have_skills` | لا | `[]` | المصطلحات التي تحصل على أعلى درجات تقييم. |
| `resume` | `keywords_weight` | لا | `1.0` | معامل لمطابقة المهارات؛ القيم الأعلى توفر مكافآت أفضل في حالة التداخل بين المهارات. |
| `resume` | `synonyms` | لا | `[]` | مجموعات من المصطلحات المتبادلة؛ راجع [مرادفات السيرة الذاتية](#resume-synonyms). |
| `resume` | `tracks` | لا | `[]` | سيرة ذاتية واحدة لكل عائلة مناصب؛ راجع [مسارات السيرة الذاتية](#resume-tracks). |
| `resume.tracks[]` | `name` | نعم | غير متاح | يتم عرض الوسم على بطاقة التقييم وفي شارة المسار. |
| `resume.tracks[]` | `path` | نعم | غير متاح | مسار إلى ملف PDF للسيرة الذاتية أو ملف من نوع DOCX. |
| `resume.tracks[]` | `color` | لا | `#1D4ED8` | لون الشارة كرمز هكس أو اسم لون مثل `navy`. |
| `resume.tracks[]` | `route_keywords` | لا | `[]` | الكلمات المفتاحية التي ترتبط المنشور بمسار معين. |
| `platforms` | `greenhouse` | لا | `true` | تشغيل عمليات بحث Greenhouse. |
| `platforms` | `ashby` | لا | `true` | تشغيل عمليات بحث Ashby. |
| `platforms` | `lever` | لا | `true` | تنفيذ عمليات بحث باستخدام أداة Lever. |
| `platforms` | `workable` | لا | `true` | تنفيذ عمليات بحث باستخدام أداة Workable. |
| `platforms` | `smartrecruiters` | لا | `true` | تشغيل عمليات بحث SmartRecruiters. |
| `platforms` | `workday` | لا | `true` | تشغيل عمليات بحث Workday. |
| `platforms` | `personio` | لا | `true` | تشغيل عمليات بحث Personio. |
| `platforms` | `recruitee` | لا | `true` | تشغيل عمليات بحث Recruitee. |
| `platforms` | `rippling` | لا | `true` | تشغيل عمليات بحث Rippling. |
| `platforms` | `aggregators` | لا | `false` | تشغيل خدمات تجميع بيانات مجانية مثل Remotive وAdzuna. |
| `platforms` | `custom` | لا | `[]` | أنظمة تتبع المتقدمين الإضافية (ATS)؛ كل مدخل يتطلب قيم `name`، `domain`، و`enabled`. |
| `sources` | `enabled` | لا | `["jobspy", "ats"]` | محركات للتشغيل. أضف `hirehunt`، `openroles`، `jobdrop`، `free_api`، أو `keyed_api` بعد تثبيت كل منها أو إعداده. راجع [المصادر والمنصات](https://pvega62.github.io/software/ar/docs/sweepy/reference/sources-and-platforms.md). |
| `sources` | `jobspy.linkedin` | لا | `true` | استعلام LinkedIn عبر `python-jobspy`. |
| `sources` | `jobspy.indeed` | لا | `true` | استعلام Indeed عبر `python-jobspy`. |
| `sources` | `jobspy.glassdoor` | لا | `true` | استعلام Glassdoor عبر `python-jobspy`. |
| `sources` | `jobspy.zip_recruiter` | لا | `true` | استعلام ZipRecruiter عبر `python-jobspy`. |
| `sources` | `jobspy.sites` | لا | `["linkedin", "indeed", "glassdoor", "zip_recruiter"]` | لوحات JobSpy كقائمة. لها الأولوية على قيم المنطقية بصيغة `jobspy.linkedin`. |
| `sources` | `jobspy.fetch_descriptions` | لا | `true` | استرجاع النص الكامل للمنشور لأغراض التقييم؛ حدد قيمة `false` لتسريع عملية الفحص مع درجات أقل. |
| `sources` | `jobspy.proxies` | لا | `[]` | عناوين البروكسي مكتوبة بالشكل المحدد في `user:pass@host:port`؛ بيانات الاعتماد الخاصة بالبروكسي تبقى على جهازك. |
| `sources` | `jobspy.user_agent` | لا | `null` | وكيل المستخدم لطلبات JobSpy. اتركه خاليًا لاستخدام قيمة Chrome المدمجة. |
| `sources` | `greenhouse.enabled` | لا | `true` | تفعيل أو تعطيل مصدر Greenhouse. |
| `sources` | `greenhouse.boards` | لا | `[]` | رموز لوحات Greenhouse. القيمة الفارغة تستخدم افتراضيًا `data/sources/greenhouse_boards.txt`. |
| `sources` | `greenhouse.discovery` | لا | `"standard"` | `broad` يضيف الـ 619 slug المضمّنة إلى أي أسماء `boards`. |
| `sources` | `greenhouse.concurrency` | لا | `1` | تُقرأ اللوحات دفعة واحدة. الوضع الواسع يكون افتراضيًا `20`. |
| `sources` | `ashby.enabled` | لا | `true` | تفعيل أو تعطيل نقطة النهاية Ashby. |
| `sources` | `ashby.orgs` | لا | `[]` | عناوين مختصرة لمنظمات Ashby. الفراغ يستخدم `data/sources/ashby_orgs.txt` كبديل. |
| `sources` | `lever.enabled` | لا | `true` | تشغيل أو إيقاف مصدر “Gate the Lever”. |
| `sources` | `lever.companies` | لا | `[]` | رموز شركة Lever. في حالة الفراغ، يتم العودة إلى `data/sources/lever_companies.txt`. |
| `sources` | `workable.enabled` | لا | `true` | تفعيل أو تعطيل المصدر القابل للاستخدام. |
| `sources` | `workable.slugs` | لا | `[]` | أسماء الحسابات قابلة للاستخدام؛ في حالة عدم توافر أي اسم، يتم استخدام القيمة الافتراضية `data/sources/workable_slugs.txt`. |
| `sources` | `smartrecruiters.enabled` | لا | `true` | تفعيل أو تعطيل نقطة النهاية SmartRecruiters. |
| `sources` | `smartrecruiters.slugs` | لا | `[]` | معرفات الشركات. الفراغ يستخدم `data/sources/smartrecruiters_slugs.txt` كبديل. |
| `sources` | `smartrecruiters.country` | لا | `""` | فلتر رمز بلد ISO المكون من حرفين يُطبق قبل أن يحصل القارئ على جسم إعلان. |
| `sources` | `smartrecruiters.max_details` | لا | `40` | استرجاع أجسام الإعلانات لكل صاحب عمل بعد مطابقة العنوان. |
| `sources` | `workday.enabled` | لا | `true` | تفعيل أو تعطيل نقطة النهاية Workday. |
| `sources` | `workday.boards` | لا | `[]` | مدخلات `{tenant}.{host}/{site}`. الفراغ يستخدم البذور الموثقة الـ36 كبديل. |
| `sources` | `workday.pages` | لا | `3` | صفحات تحتوي على 20 إعلانًا تُقرأ لكل لوحة. |
| `sources` | `workday.search` | لا | `true` | طلب عنوان من كل لوحة، وهو ما يصل إلى إعلان في أسفل القائمة. |
| `sources` | `workday.max_searches` | لا | `6` | عدد العناوين المطلوبة لكل لوحة. |
| `sources` | `workday.max_details` | لا | `15` | أجسام الإعلانات المسترجعة لكل مسح. |
| `sources` | `workday.max_boards` | لا | `40` | اللوحات تُقرأ في وضع البذور، الأكبر أولًا. |
| `sources` | `workday.states` | لا | `[]` | مرشح الحالة. الفارغ يستمده من `search.location`. |
| `sources` | `personio.enabled` | لا | `true` | تفعيل أو تعطيل مصدر Personio. يقرأ فقط الدول التي تسميها بذوره. |
| `sources` | `personio.tenants` | لا | `[]` | النطاقات الفرعية لـ `{tenant}.jobs.personio.de`. |
| `sources` | `recruitee.enabled` | لا | `true` | تفعيل أو تعطيل مصدر Recruitee. |
| `sources` | `recruitee.tenants` | لا | `[]` | النطاقات الفرعية لـ `{tenant}.recruitee.com`. |
| `sources` | `rippling.enabled` | لا | `true` | تفعيل أو تعطيل مصدر Rippling. |
| `sources` | `rippling.boards` | لا | `[]` | عناوين اللوحات في `api.rippling.com/platform/api/ats/v1/board/{board}/jobs`. |
| `sources` | `builtinnyc.enabled` | لا | `true` | تفعيل أو تعطيل مصدر “Built In NYC”. |
| `sources` | `builtinnyc.categories` | لا | `[]` | مسارات فئات “Built In NYC” مثل `jobs/legal`؛ في حالة الفراغ، يتم الرجوع إلى `data/sources/builtin_categories.txt`. |
| `sources` | `builtinnyc.detail_pages` | لا | `false` | قراءة النص الكامل لكل إعلان من صفحة تفاصيله. Built In تواجه هذه الصفحات بعد بضع طلبات. |
| `sources` | `computrabajo.enabled` | لا | `true` | تفعيل أو تعطيل مصدر Computrabajo. يقرأ فقط الدول الـ 18 التي لديها موقع. |
| `sources` | `computrabajo.queries` | لا | `[]` | العناوين المطلوبة للوحة. الفارغ يستخدم عناوين القطاع بالإسبانية. |
| `sources` | `computrabajo.max_searches` | لا | `6` | العناوين المطلوبة لكل جولة استطلاع. |
| `sources` | `computrabajo.max_details` | لا | `16` | عدد صفحات المنشورات المقروءة لكل مسح. |
| `sources` | `locale_boards.enabled` | لا | `false` | قم بتفعيل اللوحات الوطنية الـ21. بوابة البلد تختار اللوحة التي تخدم بحثك. |
| `sources` | `locale_boards.sites` | لا | `[]` | قم بتضييق النطاق إلى اللوحات التي تحددها. الفراغ يستخدم كل اللوحات لبلد الملف الشخصي. |
| `sources` | `locale_boards.queries` | لا | `[]` | العناوين المطلوبة من كل لوحة. الفراغ يستخدم العناوين المحلية للقطاع. |
| `sources` | `locale_boards.max_searches` | لا | `6` | العناوين المطلوبة من كل لوحة لكل مسح. |
| `sources` | `locale_boards.max_details` | لا | `8` | عدد صفحات المنشورات المقروءة لكل مسح. |
| `sources` | `free_api.enabled` | لا | `false` | قم بتفعيل الخلاصات الستة بدون مفتاح. |
| `sources` | `free_api.providers` | لا | `[]` | الخلاصات التي سيتم قراءتها: `remotive`, `remoteok`, `arbeitnow`, `jobicy`, `himalayas`, `working_nomads`. Sweepy لا يقرأ أيًا منها حتى تحدد واحدة. |
| `sources` | `free_api.max_age_days` | لا | `0` | استبعد المنشورات الأقدم من هذا التاريخ. `0` يحتفظ بكل المنشورات. |
| `sources` | `keyed_api.enabled` | لا | `false` | قم بتفعيل مجمعات البيانات الأربعة ذات المفتاح. |
| `sources` | `keyed_api.providers` | لا | `[]` | مجمعات البيانات التي سيتم قراءتها: `adzuna`, `jooble`, `usajobs`, `findwork`. لا يعمل أي منها حتى تحدده. |
| `sources` | `keyed_api.results_per_title` | لا | `25` | عدد الصفوف المطلوبة لكل عنوان. |
| `cache` | `enabled` | لا | `true` | إعادة استخدام نتائج البحث بين عمليات الفحص المختلفة. |
| `cache` | `ttl_seconds` | لا | `3600` | عدد الثواني التي يستغرقها برنامج Sweepy لإعادة استخدام النتائج المخزنة في الذاكرة المؤقتة. |
| `cache` | `path` | لا | `null` | موقع قاعدة بيانات الذاكرة المؤقتة؛ قيمة `null` تستخدم قيمة `~/.sweepy/cache.db`، وقيمة `SWEEPY_CACHE_PATH` تغطي كلاهما. |
| `history` | `enabled` | لا | `true` | إخفاء المنشورات التي تم الإبلاغ عنها سابقًا في عمليات الفحص. |
| `history` | `retention_days` | لا | `4` | يقوم برنامج “Sweepy” بإخفاء المنشورات المبلغ عنها قبل أن تعود للظهور مرة أخرى. |
العبارة “| `history` | `match` | No | `"url+role"` | `url`” تطابق فقط عنوان المنشور نفسه. أما العبارة “| `url+role`” فتطابق أيضًا نفس العنوان والشركة والموقع في لوحة أخرى.
| `history` | `path` | لا | `null` | موقع قاعدة بيانات التاريخ. | `null` يستخدم `~/.sweepy/history.db`، و`SWEEPY_HISTORY_PATH` يغير كلاهما.
| `orchestrator` | `timeout_per_source_seconds` | لا | `180` | قد يستغرق المصدر بضع ثوانٍ قبل أن يتوقف Sweepy عن تشغيله. |
| `orchestrator` | `circuit_breaker.failure_threshold` | لا | `5` | عدد الأخطاء المتتالية قبل أن يتجاهل Sweepy تلك المصدر. |
| `orchestrator` | `circuit_breaker.cooldown_seconds` | لا | `30` | عدد الثواني التي ينتظرها برنامج “Sweepy” قبل أن يحاول مرة أخرى تنفيذ المهمة من المصدر الذي تم تخطيه. |
| `report` | `style` | لا | `"cards"` | تنسيق التقرير: `cards` أو `legacy`. |
| `report` | `cards_per_page` | لا | `6` | بطاقات موضوعة على كل صفحة من ملفات PDF. |
| `report` | `max_cards` | لا | `24` | أعلى عدد من البطاقات. `0` أو أقل يعرض كل مطابقة. الأصغر بين `max_cards` و`max_postings` يحدد عدد الصفحات. |
| `report` | `max_postings` | لا | `300` | حد أعلى لقائمة المسجلة التي تصل إلى PDF. CSV وJSON يحتويان على كل صف. |
| `report` | `destinations` | لا | `[]` | مجلدات إضافية تتلقى نسخًا من ملفات PDF وPNG. |
| `report` | `assessment` | لا | `"agent"` | `agent` يحظر تقريرًا طالما أي بطاقة لديها تداخل كلمات مفتاحية فقط. `keyword` يسمح بتقارير دون أحكام وكيل. |
| `report` | `handoff` | لا | `true` | أضف رابط بحث مسبق التعبئة واحدًا لكل قناة محظورة إلى PDF. |
| `report` | `handoff_titles` | لا | `2` | العناوين المكتوبة في كل رابط تسليم. |
| `export` | `format` | لا | `"pdf,csv"` | أي مزيج من `pdf`، `csv`، `json`، و`png`، مفصولة بفواصل. |
| `export` | `output_dir` | لا | `"results"` | مجلد لملفات التقرير الخاصة بك؛ يقوم برنامج Sweepy بإنشاؤه عندما يكون غائبًا. |
| `export` | `tracking` | لا | `true` | أضف أعمدة تتبع الوظائف إلى ملف CSV: `date_applied`، `status`، `interview_stage`، `offer_amount`، `offer_date`، `follow_up_date`، `contact`، و`notes`. يحتفظ برنامج Sweepy بالقيم التي تدخلها للاستخدام في عمليات المسح اللاحقة لنفس الملف. حدد `false` للبيانات الخام فقط. |
| `export` | `description_chars` | لا | `0` | حروف نص النشر المحفوظة في CSV وJSON. `0` يحفظ النشر كاملاً. رقم موجب يقطع عند حدود الجملة. |
| `export` | `timezone` | لا | `"local"` | يتم إضافة تاريخ ووقت التسجيل في اسم كل تقرير؛ يتبع برنامج `local` إعدادات الجهاز، بينما يستخدم `UTC` التوقيت العالمي الموحد (Coordinated Universal Time)، ويمكن استخدام اسم منطقة زمنية معينة مثل `America/New_York`، كما يمكن استخدام قيمة تعويضية مثل `-05:00` دون الحاجة إلى قاعدة بيانات للتوقيتات. على نظام ويندوز، يحتاج اسم الملف إلى استخدام حزمة `tzdata`، والتي يقوم برنامج Sweepy بتثبيتها مع باقي المكونات اللازمة. |

:::tip
التفاصيل حول المصادر ودعم المنصات تظهر في [المصادر والمنصات](https://pvega62.github.io/software/ar/docs/sweepy/reference/sources-and-platforms.md). قواعد الإغلاق هناك تشرح كيف تعمل `platforms.*` و`sources.*` معًا. الحظر الاختياري `hirehunt`، `openroles`، و`jobdrop` يخضع أيضًا تحت `sources`، و[مرجع سطر الأوامر](https://pvega62.github.io/software/ar/docs/sweepy/reference/cli-reference.md) تسرد الأعلام التي تضبط مفاتيحها.
:::

## مسارات السيرة الذاتية

هذه الإعدادات تحدد ما إذا كان المسح يقرأ سوقًا محليًا أو سوق الولايات المتحدة. [ملاحظات اللغة](https://pvega62.github.io/software/ar/docs/sweepy/locale-caveats.md) تغطي ما يتغير خارج الولايات المتحدة، وهذه الجدولة تغطي الآليات.

| الإعداد | ما يحدده | ملاحظات |
|:--------|:----------------|:------|
| `country` | المسار، البوابة، البذور، ولغة العنوان | يقبل `GB` أو `United Kingdom`. يتم تحديده من `location` عند حذفه. |
| `locations` | كل مكان يحتفظ به فلتر المنطقة | يتجاوز `location` للتصفية. محركات الاستعلام لا تزال بحاجة إلى إجابة واحدة، و`primary_location` يوفرها. |
| `radius_km` / `radius_miles` | المسافة حول مدينة أو رمز بريدي | رمز بريدي يحتاج إلى جدول بلده. مدينة بها `radius_km` تستخدم قائمة المدن المرفقة. |
| `radius_unit` | `mi` أو `km` | يتجاوز الوحدة المستنتجة من اسم المفتاح. |
| `nationwide` | ما إذا كان فلتر المنطقة يُنفَّذ على الإطلاق | `true` يتجاهله. الافتراضي هو `true` فقط عندما يترك الملف الشخصي الحقل فارغًا. |
| `sectors` | قائمة العناوين وقائمة التعرف | [قطاعات الوظائف](https://pvega62.github.io/software/ar/docs/sweepy/reference/sectors.md) تسرد جميعها الـ 23. |
| `locale` | لغة العنوان | رمز لا يحتوي على كتلة قطاع، مثل `it`، يحتفظ بالصيغ القياسية بالإنجليزية. |

تنطبق نفس الحدود في كل سوق. محلل الأجور يتعرف على ثلاثة رموز وخمسة أكواد، وأي شيء آخر ينتقل افتراضيًا إلى `USD`. فلاتر الانتقال والجدول الزمني والمؤهلات تتطابق مع المصطلحات الإنجليزية فقط. كلا الحدودين موجودان في [ملاحظات المنطقة اللغوية](https://pvega62.github.io/software/ar/docs/sweepy/locale-caveats.md).

## تتبع سير العمل \{#resume-tracks\}

يحتوي كل مدخل على أربعة حقول:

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

لا يتم تغيير نسبة التطابق بين المنشور والمسار بعد إرساله؛ يتم أيضًا إضافة العبارات التي تُستخدم فعليًا في المنشورات المتعلقة بكل دور.

- **`name`** هو العنوان الذي يُطلق على المقطوعة. تظهر هذه التسمية في بطاقة التقييم، لذا اكتب كلمة واحدة أو كلمتين.
- الرقم **`path`** يشير إلى ملف سيرة الذاتية (resume) الخاصة بتلك المسار أو الملف من نوع DOCX.
- **`color`** يحدد لون الشارة (badge). استخدم رمزًا هكسادسيًا مثل `#1D4ED8`، أو اسم لون مثل `navy`.
- **`route_keywords`** حدد المنشورات التي يقوم برنامج Sweepy بتعيينها لهذا المسار.

يقوم برنامج Sweepy بتوجيه كل منشور بناءً على تداخل الكلمات المفتاحية؛ حيث يقارن بين عنوان المنشور ووصفه مع قيمة `route_keywords` الموجودة في كل أغنية. يُعيّن Sweppy المنشور إلى الأغنية التي تحتوي على أكبر عدد من التطابقات بين الكلمات المفتاحية، وإذا تساوى عدد التطابقات بين اثنتين من الأغاني، فإنه يستخدم أول أغنية موجودة في القائمة.

:::tip
`route_keywords` إرسال سيرة ذاتية، ولا يتم تغيير نسبة التطابق أبدًا. أضف العبارات التي تستخدمها كل عائلة مناصب فعليًا في إعلاناتها.
:::

اترك `tracks` كما هو، ويستخدم Sweepy قيمة `resume.path` كمسار ضمني واحد.

## مرادفات لكلمة “سيرة ذاتية” \{#resume-synonyms\}

`resume.synonyms` تحتوي على مجموعات من الكلمات التي تعني نفس المعنى؛ يعامل برنامج Sweepy كل كلمة في المجموعة على أنها مساوية للكلمات الأخرى، وبالتالي يمكن إجراء عمليات المطابقة بين أي كلمتين داخل المجموعة. راجع قسم [إضافة المصطلحات الخاصة بالصناعة](https://pvega62.github.io/software/ar/docs/sweepy/guides/resume-tips.md#adding-industry-specific-terms) للحصول على قائمة شاملة بالتنسيقات المطلوبة.

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  synonyms:
    - ["e-discovery", "ediscovery", "electronic discovery"]
    - ["legal research", "case law research"]
    - ["docketing", "case calendaring"]
    - ["legal assistant", "legal secretary"]
    - ["contract review", "contract analysis", "agreement review"]
```

يجب أن يحتوي المجموعة على مصطلحين على الأقل؛ وإلا فإن أداة “Sweepy” تتجاهله. عملية المطابقة لا تأخذ في الاعتبار حالة الأحرف الكبيرة والصغيرة، وتتعامل مع الأشكال الفردية والجمعية العادية. كما أن الأداة تقوم بمطابقة العبارات الكاملة، لذا قم بسرد `legal research` و`legal researcher` كمصطلحين منفصلين إذا كنت تريد أن يتم احتساب كلاهما.

يكتب أليكس الرقم `e-discovery` في سيرته الذاتية. وقد ظهر إعلان يحتوي على الرقم `electronic discovery`، وهو يتطابق مع ما كتبه أليكس، لأن كلا المصطلحين ينتميان إلى نفس المجموعة.

:::tip
أضف مجموعة (group) كلما لاحظت تكرار نفس الخطأ مرتين. انسخ النص الدقيق للمنشور وضعه في المجموعة بجانب المصطلح الخاص بك.
:::

## أخطاء التنسيق الشائعة

معظم المشاكل في البروفايلات تعود إلى بعض الأخطاء الشائعة.

**تحتاج مسارات ويندوز إلى استخدام علامات الفاصلة المائلة للأمام أو علامات الفاصلة المائلة المزدوجة (\).** تقرأ علامة الفاصلة المائلة الواحدة كحرف هروب (escape character)، مما قد يؤدي إلى مشكلات في تنفيذ الأوامر أو فتح الملفات. مثال: `C:\Users\Alex`.

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  path: "C:/Users/Alex/Documents/Alex_Rivera_Resume.pdf"     # ✅ works
  # path: "C:\\Users\\Alex\\Documents\\Alex_Rivera_Resume.pdf"  # ✅ also works
  # path: "C:\Users\Alex\Documents\Alex_Rivera_Resume.pdf"      # ❌ breaks YAML
```

:::caution
وجود علامة سليش غير متوقعة في مسار الملف يمنع برنامج Sweepy من قراءة ملف البروفايل الخاص بك. يقوم مساعد الإعداد (setup wizard) بكتابة علامات سليش موجهة للأمام نيابة عنك، لذا يرجى الحفاظ على نفس الأسلوب أثناء التعديل اليدوي.
:::

**تبدأ التعليقات بـ`#`.** يتجاهل برنامج Sweepy كل ما يأتي بعد علامة `#` في نفس السطر. استخدم التعليقات لشرح سبب أهمية قيمة معينة، تمامًا كما هو موضح في المثال.

**التنسيق يحدد الهيكل:** قم بترتيب كل مستوى من المحتوى بفارق مسافتين (spaces). استخدام زر التبويب (tab) في أي مكان من الملف سيؤدي إلى تغيير تنسيق المحتوى وإنهاء عملية الاستناد إلى رمز YAML.
