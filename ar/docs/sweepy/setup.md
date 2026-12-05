# إعداد Sweepy

> قم بإعداد ملف التكوين الخاص بك باستخدام ملف التكوين YAML أو المساعد التفاعلي للإعداد.

لقد قمت بتثبيت Sweepy! الآن تحتاج إلى ملف تكوين؛ هذا الدليل سيساعدك في إنشاء ذلك الملف وبدء أول عملية بحث لديك.

ملف التكوين يحدد الموقع المستهدف، أسماء الوظائف التي تريد البحث عنها، والسيرة الذاتية التي سيتم استخدامها لتقييم تلك الوظائف.

ملف التكوين عبارة عن ملف نصي صغير بصيغة YAML؛ يتم تنظيم البيانات فيه باستخدام التبويبات وعلامات الفاصلة (:) وانقطاعات الأسطر. لا حاجة لكتابة أي كود؛ إذا كنت تستطيع قراءة قائمة المشتريات، فيمكنك قراءة محتويات ملف التكوين.

## الخيار أ: تشغيل المساعد التفاعلي للإعداد

يقوم المساعد التفاعلي بإنشاء ملف تكوين من إجاباتك، ثم يفتح واجهة البحث ويكتب ملف التكوين نيابةً عنك.

اضغط على الأمر التالي لتشغيل المساعد:

```powershell title="طرفية"
sweepy --setup
```

يقوم البرنامج بطباعة شعاره، ثم يعرض واجهة التشغيل (launchpad). تُظهر السطر الموجود أسفل الأزرار المستخدمة معلومات الملف المحمل، مثل `Current profile: Alex Rivera  /  4 titles  /  Ready`؛ وفي حالة عدم وجود أي ملفات محملة، يتم عرض رقم `Current profile: none loaded  /  build one to start`.

تحتوي واجهة البحث على ستة أزرار:

يحتوي [مرجع الأوامر](https://pvega62.github.io/software/ar/docs/sweepy/reference/cli-reference.md) على شرح لكل خيار متاح في واجهة البحث.

فيما يلي ناتج سطر الأوامر من أول جلسة استخدام لـ “الساحر” (Wizard) الخاصة بـ أليكس، حيث تم استخدام مسار **Build Profile**:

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
```powershell title="أسئلة الملف الشخصي"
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

يعرض المحدد لوحات Sweepy التي يمكن البحث فيها، مجمّعة تحت المحرك الذي يقرأ كلًا منها؛ وتتبع كل مجموعة لمحرك اختياري المجموعات الأربع المدمجة.

![محدد لوحات الساحر يعرض مجموعات jobspy وats وfree_api وkeyed_api، مع خيارات feeds لـ jobspy وقراءات ats مفعّلة افتراضيًا](./screenshots/sweepy-12-board-picker.png)

:::tip
يمكن إعادة تشغيل أمر `sweepy --setup` في أي وقت لإنشاء ملف تكوين جديد أو تعديل ملف تكوين موجود؛ يقوم “الساحر” بكتابة التغييرات في الملف الذي يحدده ولا يؤثر ذلك على الملفات الأخرى.

لتخطي خطوة البدء وتعديل ملف تكوين محفوظ مباشرةً، قم باستخدام العلامة `--profile`.

```powershell title="طرفية"
sweepy --setup --profile profiles/paralegal_nyc.yaml
```

:::

## الخيار ب: تعديل ملف التكوين يدويًا

لإدخال إعداداتك مباشرةً، قم بنسخ القالب النموذجي وفتحه في محرر نص عادي مثل Notepad أو VS Code؛ تجنب استخدام برامج معالجة النصوص، لأنها قد تغير أشكال الاقتباسات وتتسبب في مشاكل في أوامر مثل YAML.

**Windows**

```powershell title="طرفية"
copy config.sample.yaml profiles\alex_rivera_paralegal.yaml
notepad profiles\alex_rivera_paralegal.yaml
```

**macOS / Linux**

```bash title="طرفية"
cp config.sample.yaml profiles/alex_rivera_paralegal.yaml
open profiles/alex_rivera_paralegal.yaml    # macOS
# or: nano profiles/alex_rivera_paralegal.yaml   # Linux
```

### ملف تكوين أليكس

يقوم “الساحر” بكتابة محتويات هذا الملف في المسار `profiles/alex_rivera_paralegal.yaml`؛ الأسطر التي تبدأ بـ `#` هي تعليقات ولا يأخذها “Sweepy” في الاعتبار؛ كما يقوم “Sweepy” بتعيين قيم افتراضية لأي قسم أو إعداد لم تحدده.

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

  jobspy:
    linkedin: true
    indeed: true
    glassdoor: true
    zip_recruiter: true

  greenhouse:
    enabled: true
    boards: []           # empty reads data/sources/greenhouse_boards.txt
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
**على نظام ويندوز:** استخدم علامتي الاقتباس المتقاطعتين (`\\`) أو الاقتباس المستقيم (`/`) في مسارات الوصول إلى الملفات؛ استخدام علامة اقتباس واحدة (`\`) قد يتسبب في مشاكل في تنسيق الملف.

✅ الصيغة الصحيحة: `"C:\\Users\\Alex\\Documents\\resume.pdf"` أو `"C:/Users/Alex/Documents/resume.pdf"`

❌ الصيغة الخاطئة: `"C:\Users\Alex\Documents\resume.pdf"`
:::

## استخدام ملفات التكوين المحددة مسبقًا

يحتوي مجلد `profiles/` على ملفات تكوين جاهزة للاستخدام؛ هذه الملفات تغطي عمليات البحث الشائعة.

| الملف | مسار المسار المهني | ما يبحث عنه |
|:-----|:------------|:-----------------|
| `paralegal_nyc.yaml` | الشؤون القانونية | مساعد قانوني، متخصص دعم التقاضي، سكرتير قانوني |
| `frontend_developer.yaml` | هندسة البرمجيات | مطور واجهة المستخدم الأمامية، مطور React، مهندس تصميم واجهة المستخدم |
| `tech_writer.yaml` | الكتابة التقنية | 23 مسمى وظيفيًا، من كاتب تقني إلى مدير ترجمة المحتوى |
| `healthcare.yaml` | الرعاية الصحية | القطاع 29: تسعة مسميات وظيفية و52 اسم دور معترف به |
| `retail.yaml` | التجزئة | القطاع 41: ثمانية مسميات وظيفية و45 اسم دور معترف به |
| `warehouse_ops.yaml` | اللوجستيات | القطاع 53: سبعة مسميات وظيفية و37 اسم دور معترف به |
| `london.yaml` | المبيعات في بريطانيا | القطاع 41، `London, UK`، مع المسميات المحلية البريطانية |
| `k_jenkins_teacher.yaml` | التعليم | معلم |
| `template_custom.yaml` | أي مسار وظيفي | أمثلة على ألقاب يمكن استبدالها؛ كل إعداد مصحوب بتعليق. |

لاستخدام إعداد مسبق، قم بتمرير اسم الملف عند تشغيل أداة Sweepy.

```powershell title="طرفية"
sweepy --profile profiles/frontend_developer.yaml
```

:::tip
يمكنك إنشاء عدد من الملفات حسب رغبتك؛ احفظ ملفًا مختلفًا لكل تنويع لقب وظيفي أو مدينة مستهدفة، وقم بالتبديل بينها فورًا باستخدام علامة `--profile`.
:::

## الخيار ج: الأتمتة باستخدام تطبيق Antigravity

تطبيق Antigravity مجاني لوكلاء الذكاء الاصطناعي؛ يتصل بأداة Sweepy عبر بروتوكول Model Context Protocol (MCP)، مما يسمح بالبحث عن وظائف دون فتح سطر الأوامر.

### لماذا استخدام أداة Sweepy مع بروتوكول MCP؟

* **تحليل المؤهلات:** يقوم تطبيق Gemini بقراءة وصفات الوظائف بالكامل وتحديد المهارات المفقودة، بينما يقوم تشغيل سطر الأوامر بمطابقة الكلمات المفتاحية بالضبط.
* **استخدام حصتك المخصصة:** يتم استهلاك الحصة المخصصة لحسابك في Google داخل تطبيق Antigravity، مما يجنب الحاجة إلى اشتراكات خدمات خارجية.
* **يتم توجيه عمليات البحث من خلال المحادثة.* يتم وصف الأدوار المستهدفة في رسالة محادثية، ومن ثم يقوم برنامج Antigravity بإنشاء البروفيل والتقرير النهائي بصيغة PDF.

### مقارنة الطرق

| الميزة | الخيار أ (الواجهة السهلة) | الخيار ب (التعديل اليدوي باستخدام YAML) | الخيار ج (برنامج Antigravity MCP) |
| :--- | :--- | :--- | :--- |
| **الواجهة** | سطر الأوامر (Terminal CLI) | محرر نصوص | واجهة مستخدم رسومية لسطح المكتب |
| **إعداد البروفيل** | استبيان موجه | تعديل يدوي للملفات | استخدام أوامر أو رموز `/sweepy` |
| **طريقة التقييم** | تطابق الكلمات المفتاحية | تطابق الكلمات المفتاحية | مطابقة المعاني الدلالية |
| **تكلفة استخدام النماذج الذكية الخارجية** | لا شيء | لا شيء | لا شيء (يستخدم حصة حساب جوجل) |
| **المتطلبات الأساسية** | بيئة تشغيل بايثون | بيئة تشغيل بايثون | بيئة تشغيل بايثون + برنامج Antigravity لسطح المكتب |

### الإعداد السريع

يتطلب إعداد برنامج Sweepy في برنامج Antigravity عنصرين رئيسيين: خادم MCP لأدوات البحث وأداة `/sweepy` لإنشاء اختصارات سريعة.

:::note[تنزيل Antigravity]
نزّل أحدث إصدار من [صفحة Antigravity الرسمية](https://antigravity.google).
:::

#### الطريقة الأولى: اطلب المساعدة من البرنامج

قم بفتح تطبيق Antigravity لسطح المكتب، بدء محادثة، وأرسل الرسالة التالية:

> > *"قم بإعداد برنامج Sweepy لي: سجل خادم MCP المحلي الخاص به (الذي يعمل على `python <PATH_TO_SWEEPY>/server.py`) وقم بتثبيت المهارات المطلوبة من مصدر `<PATH_TO_SWEEPY>/skills/sweepy`."*

يقوم Antigravity بكتابة إعدادات النظام وإضافة ملفات المهارة إلى النظام الخاص بك.

#### الطريقة الثانية: الإعداد اليدوي

اتبع الخطوات التالية لتكوين التطبيق بنفسك:

1. **أضف خادم MCP**:
   - في سطح مكتب Antigravity، افتح **الإعدادات** (رمز الترس) > **خوادم MCP**.
   - إضافة خادم Sweepy:
     - **الاسم**: `sweepy`
     - **الأمر**: `python`
     - **الوسائط**: `["<PATH_TO_SWEEPY>/server.py"]`

2. **قم بتثبيت المهارة.** ملف المهارة يسمح باستخدام اختصار القائمة `/sweepy`.
   - افتح مجلد “Skills” الموجود على جهاز الكمبيوتر الخاص بك.
     - **على نظام ويندوز**: اضغط على <kbd>Win</kbd>+<kbd>R</kbd>، ثم أدخل `%USERPROFILE%\.gemini\config\skills`.
     - **على نظام ماك أوس**: في تطبيق البحث (Finder)، اضغط على <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>G</kbd>، ثم أدخل `~/.gemini/config/skills`.
   - انسخ المجلد `sweepy` مباشرةً من الموقع `sweepy/skills/sweepy` إلى المجلد `skills`.
   - أعد تشغيل تطبيق Antigravity.

3. **قم بالبحث الخاص بك**: اكتب `/sweepy` في شريط الدردشة، أو اطلب ذلك مباشرةً.
   > > *"قم بإنشاء ملف تعريفي من سيرتي الذاتية الموجودة في الموقع `C:/path/to/resume.pdf`، وابحث عن وظائف ككاتب تقني عن بعد، ثم قم بأول عملية بحث لديك.*"

لتكوين عملاء آخرين مثل VS Code، اقرأ دليل التكامل [MCP](https://pvega62.github.io/software/ar/docs/sweepy/reference/mcp-integration.md).

## تحقق من المواقع التي يبحث فيها Sweepy عن الوظائف

يقرأ Sweepy عشر لوحات لأصحاب العمل افتراضيًا؛ وتغطي القراءات Greenhouse وAshby وLever وWorkable وSmartRecruiters وWorkday وPersonio وRecruitee وRippling وBuilt In NYC. ويعود كل قارئ إلى قائمة بذور مختارة بعناية. ويقوم الملف الشخصي الجديد بإرسال طلبات في أول تشغيل له. وتمر feeds المجمّع من LinkedIn وIndeed وGlassdoor وZipRecruiter عبر `python-jobspy` عندما يفعّل ملفك الشخصي هذه الخيارات.

تضيف المحركات الاختيارية لوحات؛ فكل من HireHunt وOpenRoles وJobDrop يتطلب تنزيلًا. ويحتاج OpenRoles إلى قائمة شركات قبل تشغيله، كما يتعارض JobDrop مع ربط اعتماد JobSpy. وخيار **تنزيل محركات الوظائف** في معالج الإعداد يقوم بتثبيتها.

يحصل الملف الشخصي خارج الولايات المتحدة على 21 لوحة وطنية، و18 موقعًا لـ Computrabajo، وفهرس Adzuna لـ 19 دولة؛ وتكون اللوحات الوطنية غير مفعّلة افتراضيًا، ويختار بوابة الدولة اللوحة التي تخدم بحثك.

لقد تم إعداد ملفك الشخصي بالفعل؛ حان الوقت لـ[تنفيذ أول عملية تنظيف](https://pvega62.github.io/software/ar/docs/sweepy/first-sweep.md) لديك.

لقد تم إعداد ملفك الشخصي بالفعل؛ حان الوقت لـ[تنفيذ أول عملية تنظيف](https://pvega62.github.io/software/ar/docs/sweepy/first-sweep.md) لديك.
