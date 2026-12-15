# إعداد Sweepy

> قم بإعداد ملف التكوين الخاص بك باستخدام ملف YAML أو مساعد الإعداد التفاعلي.

لقد قمت بتثبيت تطبيق Sweepy. الآن، تحتاج إلى إنشاء ملف شخصي (profile). يقوم هذا الدليل بإنشاء ذلك الملف الشخصي ويبدأ أول عملية جمع بيانات (sweep) لديك.

يحدد ملف التكوين الموقع المستهدف، وأسماء الوظائف التي سيتم البحث عنها، بالإضافة إلى السيرة الذاتية التي سيتم استخدامها لتقييم تلك الوظائف.

الملف الشخصي (profile) هو ملف نصي صغير بتنسيق YAML؛ يُنظم البيانات باستخدام الترتيب، وعلامات الفاصلة (:)، وانقطاعات الأسطر. لا حاجة لكتابة أي كود: إذا كنت تستطيع قراءة قائمة المشتريات، فيمكنك قراءة هذا الملف أيضًا.

## الخيار أ: تشغيل مساعد الإعداد التفاعلي

يقوم مساعد الإعداد (Setup Wizard) بإنشاء ملف تكوين صالح للاستخدام من خلال الإجابات البسيطة التي يقدمها المستخدم. كما يقوم بفتح منصة البحث (Search Launchpad) قبل عرض الاستبيان، ويكتب ملف التكوين نيابة عن المستخدم.

قم بتشغيل هذا الأمر:

```powershell title="محطة النهاية (Terminal)"
sweepy --setup
```

يقوم البرنامج السحري (Wizard) بطباعة شعاره، ثم يظهر لوحة التشغيل (Launchpad). تُظهر السطر المخصص للحالة (Status Line) أسفل الأزرار المستخدمة معلومات الملف المُحمّل، مثل `Current profile: Alex Rivera  /  4 titles  /  Ready`؛ وفي حالة عدم وجود أي ملفات محمّلة بعد، يتم عرض رقم `Current profile: none loaded  /  build one to start`.

يعرض لوحة التشغيل ستة أزرار:

يحتوي [مرجع الأوامر](https://pvega62.github.io/software/ar/docs/sweepy/reference/cli-reference.md) على قائمة بالخيارات (العلامات) المتاحة لكل وظيفة أو أمر.

إليكم ناتج سطر الأوامر من أول جلسة لأليكس باستخدام الويزارد، حيث تم استخدام مسار **Build Profile**:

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
```powershell title="أسئلة البروفيل (Profile questions)"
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

يعرض القائمة المتاحة للاختيار الألواح التي يمكن لبرنامج Sweepy البحث فيها، مصنفة حسب الأداة (engine) المسؤولة عن قراءة بيانات كل لوح. تأتي كل مجموعة من هذه المجموعات بعد المجموعات الأربع المدمجة مسبقًا في البرنامج.

![أداة اختيار اللوحة في المعالج التي تسرد مجموعات jobspy و ats و free_api و keyed_api، مع تحديد موجزات jobspy وقارئات ats بشكل افتراضي](./screenshots/sweepy-12-board-picker.png)

:::tip
يمكن إعادة تشغيل الأمر `sweepy --setup` في أي وقت لإنشاء ملف تعريف جديد أو تعديل ملف تعريف موجود. يقوم البرنامج بتخزين التغييرات في الملف الذي يحدده المستخدم، دون التأثير على الملفات الأخرى.

لتخطي خطوة "Launchpad" وتعديل الملف الشخصي المحفوظ مباشرةً، استخدم العلامة `--profile`:

```powershell title="محطة النهاية (Terminal)"
sweepy --setup --profile profiles/paralegal_nyc.yaml
```

:::

## الخيار ب: تعديل ملف الإعدادات يدويًا

لكتابة إعداداتك مباشرةً، قم بنسخ القالب النموذجي وافتحه في محرر نص عادي مثل Notepad أو VS Code. تجنب استخدام برامج معالجة النصوص، لأنها قد تستبدل الاقتباسات المستقيمة بالاقتباسات المنحنية وتفسد قيم مثل YAML.

**Windows**

```powershell title="محطة النهاية (Terminal)"
copy config.sample.yaml profiles\alex_rivera_paralegal.yaml
notepad profiles\alex_rivera_paralegal.yaml
```

**نظام التشغيل macOS / لينكس (macOS / Linux)**

```bash title="محطة النهاية (Terminal)"
cp config.sample.yaml profiles/alex_rivera_paralegal.yaml
open profiles/alex_rivera_paralegal.yaml    # macOS
# or: nano profiles/alex_rivera_paralegal.yaml   # Linux
```

### ملف تعريف أليكس

يقوم المساعد (Wizard) بكتابة هذا الملف في المسار `profiles/alex_rivera_paralegal.yaml`. الأسطر التي تبدأ ب`#` هي تعليقات؛ فهي تشرح كل إعداد، ويتجاهلها برنامج Sweepy. يقوم Sweepy بتعيين قيم افتراضية لأي قسم أو إعداد تتركه خاليًا.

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
  seed_lists:
    enabled: false
  routing:
    enabled: true

  jobspy:
    sites: [linkedin, indeed, glassdoor, zip_recruiter]
    request_delay_seconds: 1
    fetch_descriptions: false

  greenhouse:
    enabled: true
    boards: []           # e.g. ["relativity", "rocketlawyer"]; empty requires seed_lists.enabled: true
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
**في ويندوز:** استخدم علامتي السلسلة المعكوستين (`\\`) أو السلسلة الأمامية (`/`) في مسارات الوصول (YAML). استخدام علامة سلسلة واحدة (`\`) يتسبب في تلف تنسيق المحتوى (YAML).

✅ الصحيح: `"C:\\Users\\Alex\\Documents\\resume.pdf"` أو `"C:/Users/Alex/Documents/resume.pdf"`

❌ غير صحيح: `"C:\Users\Alex\Documents\resume.pdf"`
:::

## استخدام الملفات الشخصية المحددة مسبقًا

يحتوي Sweepy على إعدادات مسبقة جاهزة للاستخدام موجودة في المجلد `profiles/`؛ تغطي هذه الإعدادات الثمانية البحثات الشائعة، بينما يغطي قالب واحد جميع المجالات المهنية.

| الملف | مسار المهنة | ما يتم البحث عنه |
|:-----|:------------|:-----------------|
| `paralegal_nyc.yaml` | القانون | مساعد قانوني، متخصص دعم التقاضي، سكرتير قانوني |
| `frontend_developer.yaml` | هندسة البرمجيات | مطور واجهة المستخدم، مطور React |
| `tech_writer.yaml` | الكتابة التقنية | 23 وظيفة، من كاتب تقني إلى مدير الترجمة |
| `healthcare.yaml` | الرعاية الصحية | 29 قطاعًا مهنيًا مع تسعة أسماء وظائف معترف بها |
| `retail.yaml` | التجزئة | 41 قطاعًا مهنيًا مع ثمانية أسماء وظائف معترف بها |
| `warehouse_ops.yaml` | اللوجستيات | 53 قطاعًا مهنيًا مع سبعة أسماء وظائف معترف بها |
| `london.yaml` | المبيعات في بريطانيا | القطاع 41، `London, UK`، مع التسميات المحلية البريطانية |
| `k_jenkins_teacher.yaml` | التعليم | معلم |
| `template_custom.yaml` | أي مجال مهني | أمثلة على أسماء الوظائف؛ كل إعدادة مصحوبة بتعليق. |

لاستخدام إعداد مسبق، قم بتمرير اسم الملف عند تشغيل أداة Sweepy.

```powershell title="محطة النهاية (Terminal)"
sweepy --profile profiles/frontend_developer.yaml
```

:::tip
يمكنك إنشاء عدد من البروفايلات حسب رغبتك؛ احفظ إعدادًا مختلفًا لكل تنوع من أسماء الوظائف أو مدينة مستهدفة، وقم بالتبديل بينها فورًا باستخدام علامة `--profile`.
:::

## صندوق أدوات «سويبي»

يؤثر إعدادان في «صندوق الأدوات» على مقدار ما تنفقه «Sweepy» ومقدار ما تطبعه.

**إعداد البحث عبر واجهة برمجة التطبيقات (API)** يقوم بتخزين مفتاح مزود البحث حتى يتمكن Sweepy من البحث عن إعلانات الوظائف على نطاقات مواقع التوظيف التي لا تدرجها أي قائمة. يطلب المعالج تحديد مزود الخدمة، ويأخذ المفتاح في نافذة مخفية، ويقوم باستعلام مباشر واحد للتحقق من صحته، وعندها فقط يقوم بتخزينه في مخزن الأسرار بنظام التشغيل الخاص بك. ولا يقوم أبدًا بكتابة المفتاح في ملف التعريف. السؤال الأخير يتعلق بوتيرة الاستخدام، مع عرض تكلفتها:

```text
How often should each job board be checked?
  > Every sweep      all 7 boards each run   ~84 queries/sweep, ~2,520/month
    Weekly rotation  ~1 board each run       ~12 queries/sweep,   ~360/month
    Custom interval  every N days            shown once N is entered
```

اختر وتيرة الدفع التي تناسبك. حيث يقوم نظام التناوب الأسبوعي على ملف تعريف يومي بفحص كل لوحة خلال أسبوع واحد، لتغطية حوالي 1/7 من الاستفسارات. `sweepy --forget-search-key` يحذف المفتاح المخزّن.

**تفاصيل إخراج المسح** تحدد مقدار ما يُطبع في عملية المسح. `Grouped` يكتب عناوين المراحل وسطرًا واحدًا للمصادر التي لم تُرجع أي نتائج، `Verbose` يكتب سطراً واحداً لكل مصدر ولوحة ورابط، و `Quiet` يكتب عناوين المراحل والكتلة الختامية فقط. ويتوفر الخيار نفسه في كل عملية تشغيل على النحو التالي: `--verbose-sources` أو `-q`.

## الخيار ج: الأتمتة باستخدام تطبيق Antigravity لسطح المكتب

تطبيق Antigravity المجاني لوكلاء الذكاء الاصطناعي؛ يتصل بـ Sweepy باستخدام بروتوكول Model Context Protocol (MCP)، مما يسمح لك بالبحث عن وظائف عبر الدردشة دون فتح سطر الأوامر.

### لماذا استخدام Sweepy من خلال MCP

* **تحليل المؤهلات:** يقرأ برنامج Gemini وصفات الوظائف بأكملها ويحدد المهارات المفقودة، بينما يقوم تشغيل سطر الأوامر بمطابقة الكلمات المفتاحية بالضبط.
* **استخدام حصتك المخصصة:** يستهلك التطبيق حصتك القياسية من حساب Google، مما يتجنب الاشتراكات في خدمات الـ API الخارجية.
* **إجراء عمليات البحث من خلال الدردشة:** اصف الوظائف المستهدفة، وسيقوم تطبيق Antigravity بإنشاء البروفايل وتقرير PDF النهائي نيابة عنك.

### مقارنة الطرق

| الميزة | الخيار أ (الواجهة السهلة) | الخيار ب (التعديل اليدوي باستخدام YAML) | الخيار ج (Antigravity MCP) |
| :--- | :--- | :--- | :--- |
| **الواجهة المستخدمة** | سطر أوامر (CLI) | محرر نصوص | واجهة مستخدم سطح المكتب |
| **إعداد البروفايل** | استبيان موجه | تعديل يدوي للملفات | أوامر باستخدام علامة `/sweepy` |
| **طريقة التقييم** | تطابق الكلمات المفتاحية | تطابق الكلمات المفتاحية | مطابقة المؤهلات المعنوية |
| **تكلفة خدمات الذكاء الاصطناعي الخارجية** | لا شيء | لا شيء | لا شيء (يستخدم حصة حساب Google) |
| **Prerequisites** | وقت تشغيل بايثون | وقت تشغيل بايثون | وقت تشغيل لغة بايثون (Python Runtime) + سطح مكتب “أنتيجرافيتي” (Antigravity Desktop). |

### الإعداد السريع

يتطلب تثبيت برنامج Sweepy في بيئة Antigravity قطعتين رئيسيتين: خادم MCP لأدوات البحث، والاختصار `/sweepy` الذي يُستخدم لتشغيل البرنامج.

:::note[تنزيل Antigravity]
قم بتنزيل أحدث إصدار من تطبيق “Antigravity” من الصفحة الرسمية للتطبيق ([Antigravity Page](https://antigravity.google)).
:::

#### الطريقة الأولى: اسأل الوكيل

افتح تطبيق Antigravity على سطح المكتب، بدأ محادثة، وأرسل هذا الطلب:

> *"إعداد Sweepy نيابة عني: قم بتسجيل خادم MCP المحلي الخاص به الذي يعمل على `python <PATH_TO_SWEEPY>/server.py` وقم بتثبيت المهارة من `<PATH_TO_SWEEPY>/skills/sweepy`."*

يقوم برنامج “Antigravity” بكتابة ملفات الإعدادات وإضافتها إلى نظامك، بالإضافة إلى ملفات المهارات (skill files).

#### الطريقة الثانية: الإعداد اليدوي

اتبع هذه الخطوات لتكوين التطبيق بنفسك:

1. **إضافة خادم MCP**:
   - في برنامج Antigravity لسطح المكتب، افتح **الإعدادات** (أيقونة الترس) > **خوادم MCP**.
   - إضافة خادم Sweepy:
     - **الاسم**: `sweepy`
     - **الأمر**: `python`
     - **الوسائط**: `["<PATH_TO_SWEEPY>/server.py"]`

2. **قم بتثبيت المهارة.** ملف المهارة يسمح باستخدام اختصار قائمة `/sweepy`.
   - افتح مجلد المهارات (Skills) في جهاز الكمبيوتر الخاص بك:
     - **ويندوز**: اضغط على <kbd>Win</kbd>+<kbd>R</kbd>، ثم أدخل `%USERPROFILE%\.gemini\config\skills`.
     - في برنامج Finder على نظام macOS، اضغط على كل من الأزرار <kbd> و⟦Cmd</kbd> و<kbd> و⟦Shift</kbd> و<kbd> و⟦G</kbd>، ثم أدخل الرقم `~/.gemini/config/skills`.
   - انسخ المجلد `sweepy` مباشرةً من المجلد `sweepy/skills/sweepy` إلى المجلد `skills`.
   - أعد تشغيل تطبيق Antigravity لسطح المكتب.

3. **قم بتنفيذ بحثك.** اكتب `/sweepy` في المحادثة، أو اطلب ذلك مباشرةً:
   > > *"إنشاء ملف شخصي من سيرتي الذاتية الموجودة في `C:/path/to/resume.pdf`، والبحث عن وظائف قانونية بدوام جزئي عن بعد، ثم تشغيل أول عملية بحث لي.*"

لتكوين عملاء آخرين مثل VS Code، قم بقراءة [مرجع التكامل مع MCP](https://pvega62.github.io/software/ar/docs/sweepy/reference/mcp-integration.md).

## تحديد المصادر التي يبحث فيها برنامج Sweepy عن وظائف

لا يحتاج برنامج Sweepy إلى ملفات بيانات من صاحب العمل؛ يمكن للملف الشخصي أن يحتوي على أسماء مثل Greenhouse، Ashby، Lever، Workable، SmartRecruiters، Workday، Personio، Recruitee، أو Rippling مباشرةً. قم بتعيين قيمة `sources.seed_lists.enabled: true` لإضافة القوائم المختارة اختياريًا. تستخدم الملفات الشخصية الجديدة خدمة JobSpy والقوائم الوطنية المتاحة حسب بلد البحث.

تتطلب بعض المنصات (مثل HireHunt، OpenRoles، وJobDrop) تنزيل بيانات إضافية قبل البدء بالبحث؛ تتعارض خدمة JobDrop مع اعتمادات خدمة JobSpy أثناء التثبيت. يمكن تثبيت هذه المنصات عبر خيار “Download job engines” في واجهة التكوين.

يمكن للحساب الموجود خارج الولايات المتحدة استخدام 24 لوحة إعلانية وطنية، و18 موقعًا تابعًا لـ Computrabajo، وفهرس Adzuna لـ 19 دولة. ويقوم Sweepy بتوجيه كل مصدر فقط إلى الأسواق التي يخدمها. يمكنك تمكين Computrabajo أو موجزات البيانات المحددة عندما تتناسب مع بحثك.

تشرح صفحة [المصادر والمنصات](https://pvega62.github.io/software/ar/docs/sweepy/reference/sources-and-platforms.md) المنصات الاختيارية، ملفات البيانات اللازمة، وتفاصيل التوافق بينها.

لقد اكتمل إعداد حسابك… حان الوقت لـ [تشغيل عملية البحث الأولى](https://pvega62.github.io/software/ar/docs/sweepy/first-sweep.md).
