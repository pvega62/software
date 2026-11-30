# مرجع إعدادات الملف الشخصي

> اعرف كل إعداد يقبله ملف Sweepy الشخصي، بما في ذلك مرشحات البحث، مسارات السيرة الذاتية، مصادر الوظائف، تنسيق التقارير، وصيغ التصدير.

هذه الصفحة تسرد كل إعداد يقبله ملف Sweepy الشخصي؛ اتركها مفتوحة أثناء تعديل ملفك الشخصي. للحصول على دليل خطوة بخطوة، راجع [إعداد Sweepy](https://pvega62.github.io/software/ar/docs/sweepy/setup.md).

## أين توجد ملفات التكوين

يقرأ Sweepy الملفات الشخصية من المجلد `profiles/` داخل دليل Sweepy الخاص بك؛ كل ملف شخصي يستخدم صيغة نصية بسيطة مُنظمة باستخدام التبويبات وعلامات الفاصلة (colon). يمكن فتحه باستخدام Notepad، VS Code، أو أي محرر نصوص آخر لديك.

ابدأ من الملف `config.sample.yaml` أو من إعداد مسبق مثل `profiles/paralegal_nyc.yaml`؛ انسخ قالبًا، أعد تسميته، ثم قم بتعديل القيم الموجودة فيه.

```powershell title="Terminal"
copy config.sample.yaml profiles\my_search.yaml
notepad profiles\my_search.yaml
```

بعد ذلك، قم بتوجيه أداة Sweepy نحو هذا الملف.

```powershell title="Terminal"
sweepy --profile profiles/my_search.yaml
```

:::note
يحتوي الملف الشخصي على جميع إعداداتك؛ يمكنك إنشاء عدد من الملفات الشخصية حسب حاجتك (واحد لكل مدينة أو فئة وظيفية). يحتفظ Sweepy بحالة البحث خارج الملف الشخصي، في ذاكرة التخزين المؤقتة، قاعدة بيانات التاريخ، والمجلدين `logs/` و`results/`.
:::

:::caution
استخدم المسافات للتبويب، ولا تستخدم علامات التبويب (tabs)؛ فاستخدام علامة تبويب واحدة قد يجعل الملف الشخصي غير قابل للقراءة.
:::

## مثال على ملف تعريف كامل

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

  # Your target market.
  location: "New York, NY"

  # true keeps remote roles only. false keeps remote, hybrid, and on-site roles.
  remote_only: false

  # false removes hybrid roles from every report.
  include_hybrid: true

  # Annual salary floor. Use 0 to skip salary filtering.
  min_salary: 65000

  # true reads pay from the posting text when a board omits structured pay.
  salary_from_description: true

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
platforms:
  greenhouse: true
  ashby: true
  lever: true
  workable: true
  aggregators: false

  # Extra ATS domains. Sweepy labels matching postings with this name.
  custom:
    - name: "SmartRecruiters"
      domain: "smartrecruiters.com"
      enabled: true
    - name: "Breezy HR"
      domain: "breezy.hr"
      enabled: true

# ─── Sources ──────────────────────────────────────
sources:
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
  max_cards: 24           # 0 or less shows every match
  destinations: []        # extra folders for a copy of the PDF
  assessment: "agent"     # "keyword" accepts reports without agent judgments

# ─── Exports ──────────────────────────────────────
export:
  format: "pdf,csv,json"  # add "png" for page images
  output_dir: "results"
  tracking: true          # job-tracking columns in the CSV
  description_chars: 1000 # posting excerpt length in the CSV and JSON
  timezone: "local"       # clock behind the report filename stamp
```

## كل إعداد

في حالة تجاهلك لأي إعداد، يعتمد Sweepy على القيم الافتراضية. لا يزال من الضروري وجود الملفات `search.titles` و`search.location` و`resume.path` للحصول على نتائج بحث مفيدة.

| القسم | المفتاح | إلزامي؟ | القيمة الافتراضية | الوصف |
|:--------|:----|:--------:|:-------:|:------------|
| المستوى الأعلى | `name` | لا | `"Job Seeker"` | اسمك؛ يظهر في رأس تقرير PDF. |
| المستوى الأعلى | `debug` | لا | `false` | قم بتعيين `true` لكتابة سجلات التصحيح (debug logs) بشكل دوري في `logs/`. |
| `search` | `titles` | نعم | `[]` | أسماء الوظائف التي تبحث عنها؛ يقوم Sweepy بالبحث عن جميع هذه الأسماء دفعة واحدة. |
| `search` | `location` | نعم | `""` | السوق الذي تركز عليه؛ يتم كتابته كـ `"City, State"`. |
| `search` | `remote_only` | لا | `false` | قم بتعيين `true` للاحتفاظ فقط بالأدوار عن بُعد. |
| `search` | `include_hybrid` | لا | `true` | قم بتعيين `false` لإلغاء الأدوار الهجينة. |
| `search` | `min_salary` | لا | `0` | الحد الأدنى للراتب السنوي. | `0` يعطل التصفية.
| `search` | `salary_from_description` | لا | `true` | يتم قراءة نطاقات الرواتب من نص الإعلان عندما لا تنشر اللوحة (board) بيانات الرواتب المنظمة. قم بتعيين `false` لاستخدام الحقول المنظمة فقط. |
| `resume` | `path` | نعم | `""` | مسار ملف سيرتك الذاتية بصيغة PDF أو Word (DOCX)؛ يقوم Sweepy بقراءة النص لتقييم النتائج، وينقله أداة MCP`get_jobs` إلى مساعدك. |
| `resume` | `must_have_skills` | لا | `[]` | المصطلحات التي تحصل على أعلى درجات تقييم. |
| `resume` | `keywords_weight` | لا | `1.0` | معامل لمطابقة المهارات؛ القيم الأعلى توفر مكافآت أفضل في حالة التداخل بين المهارات. |
| `resume` | `synonyms` | لا | `[]` | مجموعات من المصطلحات المتبادلة؛ راجع [مرادفات السيرة الذاتية](#مرادفات-السيرة-الذاتية). |
| `resume` | `tracks` | لا | `[]` | سيرة ذاتية واحدة لكل عائلة مناصب؛ راجع [مسارات السيرة الذاتية](#مسارات-السيرة-الذاتية). |
| `resume.tracks[]` | `name` | نعم | غير متاح | يتم عرض الوسم على بطاقة التقييم وفي شارة المسار. |
| `resume.tracks[]` | `path` | نعم | غير متاح | مسار إلى ملف PDF للسيرة الذاتية أو ملف من نوع DOCX. |
| `resume.tracks[]` | `color` | لا | `#1D4ED8` | لون الشارة كرمز هكس أو اسم لون مثل `navy`. |
| `resume.tracks[]` | `route_keywords` | لا | `[]` | الكلمات المفتاحية التي ترتبط المنشور بمسار معين. |
| `platforms` | `greenhouse` | لا | `true` | تنفيذ عمليات بحث باستخدام أداة Greenhouse. |
| `platforms` | `ashby` | لا | `true` | تنفيذ عمليات بحث باستخدام أداة Ashby. |
| `platforms` | `lever` | لا | `true` | تنفيذ عمليات بحث باستخدام أداة Lever. |
| `platforms` | `workable` | لا | `true` | تنفيذ عمليات بحث باستخدام أداة Workable. |
| `platforms` | `aggregators` | لا | `false` | تشغيل خدمات تجميع بيانات مجانية مثل Remotive وAdzuna. |
| `platforms` | `custom` | لا | `[]` | أنظمة تتبع المتقدمين الإضافية (ATS)؛ كل مدخل يتطلب قيم `name`، `domain`، و`enabled`. |
| `sources` | `jobspy.linkedin` | لا | `true` | الاستعلام عن المعلومات من LinkedIn باستخدام أداة `python-jobspy`. |
| `sources` | `jobspy.indeed` | لا | `true` | الاستعلام عن المعلومات من Indeed باستخدام أداة `python-jobspy`. |
| `sources` | `jobspy.glassdoor` | لا | `true` | استعلم عن Glassdoor من خلال `python-jobspy`. |
| `sources` | `jobspy.zip_recruiter` | لا | `true` | استعراض بيانات ZipRecruiter عبر `python-jobspy`. |
| `sources` | `greenhouse.enabled` | لا | `true` | تشغيل أو إيقاف مصدر الدفيئة. |
| `sources` | `greenhouse.boards` | لا | `[]` | رموز لوحة البيئة الزراعية (Greenhouse Board). في حالة الفراغ، يتم الرجوع إلى `data/sources/greenhouse_boards.txt`. |
| `sources` | `ashby.enabled` | لا | `true` | تفعيل أو إيقاف مصدر “Ashby”. |
| `sources` | `ashby.orgs` | لا | `[]` | أسماء المنظمات في نظام آشبي (Ashby). في حالة الفراغ، يتم استخدام القيمة `data/sources/ashby_orgs.txt` كبديل. |
| `sources` | `lever.enabled` | لا | `true` | تشغيل أو إيقاف مصدر “Gate the Lever”. |
| `sources` | `lever.companies` | لا | `[]` | رموز شركة Lever. في حالة الفراغ، يتم العودة إلى `data/sources/lever_companies.txt`. |
| `sources` | `workable.enabled` | لا | `true` | تفعيل أو تعطيل المصدر القابل للاستخدام. |
| `sources` | `workable.slugs` | لا | `[]` | أسماء الحسابات قابلة للاستخدام؛ في حالة عدم توافر أي اسم، يتم استخدام القيمة الافتراضية `data/sources/workable_slugs.txt`. |
| `sources` | `builtinnyc.enabled` | لا | `true` | تفعيل أو تعطيل مصدر “Built In NYC”. |
| `sources` | `builtinnyc.categories` | لا | `[]` | مسارات فئات “Built In NYC” مثل `jobs/legal`؛ في حالة الفراغ، يتم الرجوع إلى `data/sources/builtin_categories.txt`. |
| `sources` | `builtinnyc.detail_pages` | لا | `false` | قراءة النص الكامل لكل منشور من صفحة التفاصيل الخاصة به. يقوم برنامج “Sweepy” باسترجاع المنشور واحدًا تلو الآخر بعد عدد معين من الطلبات، ثم يتوقف عند أول منشور يواجه مشكلة؛ لا يزال يعرض اسم الشركة والموقع والراتب. |
| `sources` | `enabled` | لا | `["jobspy", "ats"]` | محركات يمكن تشغيلها؛ أضف `hirehunt`، `openroles`، `jobdrop`، أو `apify` بعد تثبيت كل محرك. راجع [المصادر والمنصات](https://pvega62.github.io/software/ar/docs/sweepy/reference/sources-and-platforms.md). |
| `sources` | `jobspy.sites` | لا | `["linkedin", "indeed", "glassdoor", "zip_recruiter"]` | عرض قوائم المنشورات على شكل لوحات (JobSpy Boards)؛ هذا يأخذ الأولوية على القيم البوليانية المحددة في `jobspy.linkedin`. |
| `sources` | `jobspy.fetch_descriptions` | لا | `true` | استرجاع النص الكامل للمنشور لأغراض التقييم؛ حدد قيمة `false` لتسريع عملية الفحص مع درجات أقل. |
| `sources` | `jobspy.proxies` | لا | `[]` | عناوين البروكسي مكتوبة بالشكل المحدد في `user:pass@host:port`؛ بيانات الاعتماد الخاصة بالبروكسي تبقى على جهازك. |
| `sources` | `jobspy.user_agent` | لا | `null` | وكيل المستخدم (User Agent) لطلبات JobSpy؛ يمكن تركه دون تغيير لاستخدام القيمة الافتراضية الخاصة بمتصفح Chrome. |
| `cache` | `enabled` | لا | `true` | إعادة استخدام نتائج البحث بين عمليات الفحص المختلفة. |
| `cache` | `ttl_seconds` | لا | `3600` | عدد الثواني التي يستغرقها برنامج Sweepy لإعادة استخدام النتائج المخزنة في الذاكرة المؤقتة. |
| `cache` | `path` | لا | `null` | موقع قاعدة بيانات الذاكرة المؤقتة؛ قيمة `null` تستخدم قيمة `~/.sweepy/cache.db`، وقيمة `SWEEPY_CACHE_PATH` تغطي كلاهما. |
| `history` | `enabled` | لا | `true` | إخفاء المنشورات التي تم الإبلاغ عنها سابقًا في عمليات الفحص. |
| `history` | `retention_days` | لا | `4` | يقوم برنامج “Sweepy” بإخفاء المنشورات المبلغ عنها قبل أن تعود للظهور مرة أخرى. |
| `history` | `match` | لا | `"url+role"` | يتطابق `url` فقط مع عنوان منشور مطابق تمامًا. أما `url+role` فيتطابق أيضًا مع نفس العنوان والشركة والموقع في لوحة أخرى. |
| `history` | `path` | لا | `null` | موقع قاعدة بيانات التاريخ. | `null` يستخدم `~/.sweepy/history.db`، و`SWEEPY_HISTORY_PATH` يغير كلاهما.
| `orchestrator` | `timeout_per_source_seconds` | لا | `180` | قد يستغرق المصدر بضع ثوانٍ قبل أن يتوقف Sweepy عن تشغيله. |
| `orchestrator` | `circuit_breaker.failure_threshold` | لا | `5` | عدد الأخطاء المتتالية قبل أن يتجاهل Sweepy تلك المصدر. |
| `orchestrator` | `circuit_breaker.cooldown_seconds` | لا | `30` | عدد الثواني التي ينتظرها برنامج “Sweepy” قبل أن يحاول مرة أخرى تنفيذ المهمة من المصدر الذي تم تخطيه. |
| `report` | `style` | لا | `"cards"` | تنسيق التقرير: `cards` أو `legacy`. |
| `report` | `cards_per_page` | لا | `6` | بطاقات موضوعة على كل صفحة من ملفات PDF. |
| `report` | `max_cards` | لا | `24` | أعلى عدد من البطاقات؛ القيمة `0` أو أقل تعرض جميع نتائج المطابقة. |
| `report` | `destinations` | لا | `[]` | مجلدات إضافية تتلقى نسخًا من ملفات PDF وPNG. |
| `report` | `assessment` | لا | `"agent"` | يمنع `agent` إصدار تقرير ما دامت أي بطاقة تعتمد على تداخل الكلمات المفتاحية وحده. ويسمح `keyword` بإصدار التقارير دون أحكام الوكيل. |
| `export` | `format` | لا | `"pdf,csv"` | أي مزيج من `pdf`، `csv`، `json`، و`png`، مفصولة بفواصل. |
| `export` | `output_dir` | لا | `"results"` | مجلد لملفات التقرير الخاصة بك؛ يقوم برنامج Sweepy بإنشاؤه عندما يكون غائبًا. |
| `export` | `tracking` | لا | `true` | أضف أعمدة تتبع الوظائف إلى ملف CSV: `date_applied`، `status`، `interview_stage`، `offer_amount`، `offer_date`، `follow_up_date`، `contact`، و`notes`. يحتفظ برنامج Sweepy بالقيم التي تدخلها للاستخدام في عمليات المسح اللاحقة لنفس الملف. حدد `false` للبيانات الخام فقط. |
| `export` | `description_chars` | لا | `1000` | يتم حفظ أحرف نص المنشور في ملف CSV وفي المكان المحدد بـ JSON؛ يقوم برنامج Sweepy بقطع النص عند نهاية الجملة، بينما يقوم `0` بحفظ النص بأكمله. |
| `export` | `timezone` | لا | `"local"` | يتم إضافة تاريخ ووقت التسجيل في اسم كل تقرير؛ يتبع برنامج `local` إعدادات الجهاز، بينما يستخدم `UTC` التوقيت العالمي الموحد (Coordinated Universal Time)، ويمكن استخدام اسم منطقة زمنية معينة مثل `America/New_York`، كما يمكن استخدام قيمة تعويضية مثل `-05:00` دون الحاجة إلى قاعدة بيانات للتوقيتات. على نظام ويندوز، يحتاج اسم الملف إلى استخدام حزمة `tzdata`، والتي يقوم برنامج Sweepy بتثبيتها مع باقي المكونات اللازمة. |

:::tip
تفاصيل دعم المصادر والمنصات موجودة في قسم [المصادر والمنصات](https://pvega62.github.io/software/ar/docs/sweepy/reference/sources-and-platforms.md)؛ توضح هذه التفاصيل كيفية عمل خيارات `platforms.*` و`sources.*` معًا. الخيارات الاختيارية `hirehunt`، `openroles`، `jobdrop`، و`apify` موجودة أيضًا تحت قسم `sources`، ويقوم [دليل الأوامر](https://pvega62.github.io/software/ar/docs/sweepy/reference/cli-reference.md) بسرد القيم المستخدمة لتعيين هذه الخيارات.
:::

## مسارات السيرة الذاتية

المسار هو سيرة ذاتية ذات اسم محدد. استخدم المسارات عندما تستهدف وظيفتين أو لقبين مختلفين وترغب في تقييم كل طلب توظيف بناءً على الوثيقة المناسبة.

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

## مرادفات السيرة الذاتية

`resume.synonyms` تحتوي على مجموعات من الكلمات التي تعني نفس المعنى؛ يعامل برنامج Sweepy كل كلمة في المجموعة على أنها مساوية للكلمات الأخرى، وبالتالي يمكن إجراء عمليات المطابقة بين أي كلمتين داخل المجموعة. راجع قسم [إضافة المصطلحات الخاصة بالصناعة](https://pvega62.github.io/software/ar/docs/sweepy/guides/resume-tips.md#إضافة-مصطلحات-خاصة-بالقطاع) للحصول على قائمة شاملة بالتنسيقات المطلوبة.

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
