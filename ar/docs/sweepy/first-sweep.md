# تشغيل أول عملية بحث آلي عن وظيفة لديك

> قم بتشغيل أول عملية بحث آلي عن وظيفة، وشاهد كيف يقوم برنامج Sweepy باكتشاف الوظائف وفحصها وتقييمها في الوقت الفعلي.

لقد قمت بإنشاء ملف التكوين الخاص بك؛ في هذا الدليل، ستقوم بتشغيل أول عملية بحث آلي وفتح التقارير الناتجة عنها.

## تشغيل العملية البحثية

1. افتح موجه الأوامر (Terminal) في المجلد الذي يحتوي على نسخة البرنامج المكررة منها (`sweepy`). إذا كنت قد أغلقت موجه الأوامر منذ الخطوة السابقة، فافتحه مرة أخرى وعد إلى الخطوة `sweepy`.

    ```powershell title="ترمينال"
    cd sweepy
    ```

2. قم بتشغيل البرنامج باستخدام ملف التكوين الخاص بك.

    ```powershell title="ترمينال"
    sweepy --profile profiles/paralegal_nyc.yaml
    ```

يحتوي مجلد `profiles` على ملف `paralegal_nyc.yaml`؛ يمكنك أيضًا استخدام الاختصار الموجود في هذا المجلد لتشغيل البرنامج.

```powershell title="ترمينال"
sweepy --run
```

`--run` يعيد استخدام آخر ملف بيانات (profile) قمت بحفظه.

:::tip
إذا قمت بإنشاء ملف التكوين باستخدام أداة المساعد، فقد قام البرنامج بتسميته باسم `profiles/alex_rivera_paralegal.yaml`؛ هذا الاسم يجمع بين اسمك وأول وظيفة حصلت عليها. استخدم هذا المسار بدلاً من الإعدادات الافتراضية المتاحة.
:::

## فهم نتائج موجه الأوامر

يقوم برنامج Sweepy بطباعة رسائل توضيحية عن تقدم العملية أثناء تنفيذها؛ لا حاجة للتفاعل معها، فقط شاهد وانتظر النتائج.

الناتج المعروض في التطبيق التقني أعلاه مأخوذ من عملية فحص أجراها أليكس؛ التفاصيل (الأرقام، أسماء الملفات، النتائج) قد تتغير مع كل عملية جديدة.

```text title="ناتج الترمينال"
================================================================================
Sweepy v4.0.0
Profile: Alex Rivera — Paralegal, Legal Assistant, Litigation Support Specialist, Legal Secretary (New York, NY)
Execution method: cli
================================================================================

[1/5] Loading profile...
  * Profile loaded: profiles/paralegal_nyc.yaml
  * Search titles: Paralegal, Legal Assistant, Litigation Support Specialist, Legal Secretary
  * Location: New York, NY (including remote)

[2/5] Discovering roles...
  * Cross-board duplicate checking: enabled
  -> Searching Greenhouse............... Found 0 postings
  -> Searching Ashby.................... Found 1 postings
  -> Searching Lever.................... Found 0 postings
  -> Searching Workable................. Found 1 postings
  -> Searching SmartRecruiters.......... Found 0 postings
  -> Searching Workday.................. Found 12 postings
  -> Searching Glassdoor................ Found 30 postings
  -> Searching Indeed................... Found 20 postings
  -> Searching LinkedIn................. Found 66 postings
  -> Searching Built In NYC............. Found 19 postings
  * Total discovered: 137 postings
  Coverage gaps (excluded from the counts above):
    [x] zip_recruiter: bot check, so the board answered nothing
  -> Dropped 8 postings outside the area filter

[3/5] Validating URLs...
  -> Checking all 137 links for active status...
  Keeping unverified (HTTP 403): https://www.glassdoor.com/job-listing/j?jl=1010301949473
  Keeping unverified (HTTP 403): https://www.glassdoor.com/job-listing/j?jl=1010301526719
  ...
  * 137 active postings remain (90 unverified)

[4/5] Scoring against resume...
  -> Parsing resume: Alex_Rivera_Resume.pdf
  -> Extracted 46 keywords: Westlaw, LexisNexis, e-discovery, Contract Review, Legal Research, Litigation Support, relativity, document management...
  -> Scoring 137 roles against keywords...
  * Scored all 137 roles (range: 3% — 92%)

[5/5] Generating reports...
  -> Building PDF: 4 pages (24 roles)
  * PDF saved: results\paralegal_nyc_2026-10-21-010656.pdf
  -> Building CSV: 137 rows, 41 columns
  * Tracking: ready to fill in Excel, Sheets, or Notion
  * CSV saved: results\paralegal_nyc_2026-10-21-010656.csv

================================================================================
Sweep Complete!
  Active roles found: 137
  Top match: Litigation Paralegal at Hoagland Longo Moran Dunst Doukas (92%)
  Reports saved to: results
================================================================================
```

تستغرق عملية الفحص بضع دقائق، وذلك حسب سرعة الإنترنت، حالة الكاش (cache)، وعدد المنصات المستخدمة.

يطبع السجل ثلاثة أسطر تغيّر نتيجة:

- **`Country: US`** يسمّي المسار الذي اختاره Sweepy. بلد فارغ يُقرأ كـ `undetermined`، وSweepy يطلب من Indeed الولايات المتحدة.
- **`Location filter`** يطبع النصف قطر، والرمز البريدي، وعدد الأماكن القريبة التي أضافها دليل الأسماء الجغرافية.
- **`Coverage gaps`** يسمّي كل مصدر لم يُجب بشيء. لوحة خلف فحص البوت تظهر هنا بدلاً من أن تختفي ضمن العدد الإجمالي.

### مراحل عملية الفحص

| المرحلة | ما يحدث | ما يجب مراقبته |
|:------|:-------------|:------------------|
| **تحميل ملف البيانات** | يقرأ ملف الإعدادات الخاص بك (YAML) | يتأكد من أن عناوينك وموقعك تتطابق مع بيانات الملف |
| **الاكتشاف** | يرسل طلبات بحث إلى كل نظام لتتبع المتقدمين | يعرض عدد المنشورات الخام التي أرجعها كل منصة |
| **التحقق من صحة الروابط** | يتم فحص كل رابط، ثم إزالة المنشورات التي لم تعد صالحة للاستخدام | يتم الاحتفاظ بالمنشورات غير القابلة للتحقق من صحتها ووضع علامة عليها بـ `unverified` |
| **التقييم** | يستخرج المصطلحات من سيرتك الذاتية ويقيّم كل دور | يعرض عدد مرات ظهور المصطلح ونطاق التقييم |
| **التوليد (Generation)** | يقوم بإنشاء دليل بطاقات PDF، وتصدير البيانات بصيغة CSV، بالإضافة إلى أي صيغ أخرى ممكنة | يعرض مسارات الملفات التي يحفظ فيها المحرك تقاريرك |

:::note
يقوم برنامج “Sweepy” بحذف المنشور عندما تعيد المنصة صفحة خطأ من نوع 404، سواء كانت خطأ صارمة (hard 404) أو خطأ غير صارمة، وكذلك عند فشل الاتصال بالمنصة.
حدود التقييم، وحظر الروبوتات، وأخطاء الخادم المؤقتة، وانتهاء المدة (timeouts) لا تثبت شيئًا عن عملية النشر نفسها.
في بعض الحالات، قد تُرجع رسائل خطأ مثل 401، 403، 408، 425، 429، 500، 502، 503، أو 504، أو قد لا يتم الحصول على أي رد على الإطلاق.
يقوم برنامج Sweepy بتخزين البيانات المنشورة أثناء عملية البحث ويعلّم على تلك البيانات رمز `unverified`.
:::

## تحديد موقع ملفاتك

بعد اكتمال عملية البحث، قم بفتح المجلد `results` الموجود في مكان تثبيت برنامج Sweepy.

```powershell title="ترمينال"
Get-ChildItem results
```

يعرض هذا المجلد الملفات التي تحمل تاريخ ووقت عملية البحث؛ يتم تسجيل وقت العملية وفقًا للتوقيت الزمني المحدد بواسطة رمز `export.timezone`، والذي يكون افتراضيًا مطابقًا لتوقيت جهازك.

```text title="ناتج الترمينال"
    Directory: C:\Users\Alex\sweepy\results

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a---          10/21/2026 1:06 AM          19065 paralegal_nyc_2026-10-21-010656.pdf
-a---          10/21/2026 1:06 AM         215694 paralegal_nyc_2026-10-21-010656.csv
```

:::tip[فتح سريع على Windows]
انقر نقرتين متتاليتين على ملف PDF في مستكشف الملفات، أو قم بتنفيذ الأمر التالي في سطر الأوامر لفتحه فورًا.

```powershell title="ترمينال"
start results\paralegal_nyc_2026-10-21-010656.pdf
```
:::

## تنفيذ عمليات البحث اليومية

يدعم برنامج Sweepy إجراء عمليات بحث يومية؛ قم بتنفيذ نفس الأمر كل صباح للعثور على المنشورات الجديدة.

```powershell title="ترمينال"
sweepy --run
```

تقوم كل عملية بحث بتسجيل تاريخ ووقت العملية على اسم الملف، لذا لن تتم مسح النتائج السابقة أبدًا. عندما لا تظهر أي منشورات جديدة، يقوم البرنامج بعرض رمز `No new postings since your last sweep` ويترك الملف `results` دون تغيير. مع مرور الوقت، يتم تجميع تاريخ كامل لعمليات البحث الخاصة بك في المجلد `results`.

:::tip[أتمتة عمليات البحث اليومية]
على نظام ويندوز، يمكنك إنشاء مهمة مجدولة لتنفيذ عملية البحث كل صباح الساعة 8:00 صباحًا؛ على نظامي macOS ولينكس، استخدم أداة `cron` لتنفيذ العملية. توفر [المراجع المتعلقة بسطر الأوامر](https://pvega62.github.io/software/ar/docs/sweepy/reference/cli-reference.md#schedule-daily-runs) شرحًا لكلا الطريقتين.
:::

لقد أكملت أول عملية بحث آلية لك؛ الآن، قم بفتح ملف PDF ومراجعة نتائج البحث والأشارات الملونة المرتبطة بها.

**[افتح تقرير نتائج البحث الخاص بك](https://pvega62.github.io/software/ar/docs/sweepy/understanding-results.md).**
