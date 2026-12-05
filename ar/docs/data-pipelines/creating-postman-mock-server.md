# إنشاء خادم وهمي لـ Postman

> قم بإعداد خادم وهمي لـ Postman لمحاكاة واجهة برمجة تطبيقات استيعاب سجلات Datadog. اختبر تنسيقات الطلبات وسير عمل المسارات دون إرسال بيانات حقيقية.

يشرح هذا الدليل كيفية استخدام ملفات Postman النموذجية المتوفرة لمحاكاة واجهة برمجة التطبيقات (API) لاستيعاب سجلات Datadog محليًا. يمكنك التحقق من تنسيقات الطلبات واختبار استجابات الأخطاء واتباع أمثلة الدليل العملي دون إرسال البيانات إلى حساب Datadog فعلي.

## المتطلبات المسبقة

- **[Postman](https://www.postman.com/downloads/)** (إصدار سطح المكتب أو الويب).
- ملفات JSON المضمنة في هذا المشروع. نزِّل كل ملف قبل أن تبدأ:

  | ملف | الغرض |
  |---|---|
| [`DataPipeline-Environment.json`](pathname:///software/downloads/mock-postman-json/DataPipeline-Environment.json) | يُعرِّف المتغيرات القابلة لإعادة الاستخدام: `dd_site` و`mock_base_url` و`dd_api_key`. |
| [`DataPipeline-postman-collection.json`](pathname:///software/downloads/mock-postman-json/DataPipeline-postman-collection.json) | يرسل طلبات حقيقية إلى واجهة برمجة تطبيقات استيعاب السجلات في Datadog (`/api/v2/logs`). |
| [`DataPipeline-MockServer-Collection.json`](pathname:///software/downloads/mock-postman-json/DataPipeline-MockServer-Collection.json) | يقوم بتكوين استجابات وهمية لنقاط النهاية نفسها باستخدام خادم وهمي من Postman. |

يمكنك أيضًا [الاطلاع على ملفات النماذج على GitHub](https://github.com/pvega62/software/tree/main/downloads/mock-postman-json).

## 1. استيراد الملفات إلى Postman

1. افتح Postman وانقر على **استيراد**.
2. حدد جميع ملفات JSON الثلاثة التي تم تنزيلها دفعة واحدة.
3. من قائمة البيئة في أعلى اليمين، حدد **بيئة خط أنابيب البيانات**.

بعد استيراد الملفات، تظهر العناصر التالية:

- **مشروع وثائق خط أنابيب البيانات** (مجموعة API حقيقية).
- **خط أنابيب البيانات — مجموعة الخادم الوهمي**.
- **بيئة خط أنابيب البيانات**.

## 2. إنشاء الخادم الوهمي

1. في شريط جانب Postman، افتح قائمة الإضافة، ثم اختر **Mock Server**.
2. حدد **Existing collection**.
3. تحت **Collection**، حدد **Data Pipeline Mock Server Collection**. تحت **Environment**، حدد **Data Pipeline Environment**.
4. حدد **Deploy**.
5. انسخ عنوان mock server من سطح المكتب.

يقوم Postman بإنشاء عنوان خادم وهمي فريد، على سبيل المثال:
`https://a12b34cd-1234-5678.mock.pstmn.io`

## 3. تحديث متغير البيئة

1. انتقل إلى **Environments** > **Data Pipeline Environment**.
2. ابحث عن متغير `mock_base_url`.
3. استبدل العنصر النائب بعنوان الخادم الوهمي الذي تم إنشاؤه:

```text title="mock_base_url"
# Before
https://mock-server-url-from-postman.io

# After
https://a12b34cd-1234-5678.mock.pstmn.io
```

4. احفظ البيئة.

## 4. أرسل أول طلب وهمي

1. افتح **POST /api/v2/logs** داخل **Data Pipeline Mock Server Collection**.
2. تأكد من أن محدد البيئة يعرض **Data Pipeline Environment**.
3. اختر **Send**.

يعيد الخادم الوهمي استجابة محاكاة `202 Accepted` ويعيد تشغيل جسم المثال المحفوظ:

```json title="الاستجابة: 202 مقبول"
{
  "status": "accepted",
  "message": "Log event received by mock server."
}
```

تعيد واجهة Datadog Log Ingestion API الحقيقية `202 Accepted` مع كائن JSON فارغ (`{}`). أما المجموعة الوهمية فتعيد كائنًا مقروءًا لتتأكد من أن الخادم الوهمي استلم الطلب.

## 5. اختبر استجابة خطأ

يرفض Datadog أي حدث يفتقد الحقل المطلوب `message`. لإعادة إنتاج هذا الرفض، احذف حقل `message` من جسم الطلب واختر **Send** مرة أخرى. يقارن Postman الجسم بكل مثال محفوظ ويعيد مثال `400`:

```json title="الاستجابة: 400 طلب خاطئ"
{
  "errors": [
    {
      "detail": "Malformed payload: the 'message' field is required",
      "status": "400",
      "title": "Bad Request"
    }
  ]
}
```

لإرجاع مثال محدد بصرف النظر عن الجسم، أضف رأس `x-mock-response-code` وحدد رمز الحالة الذي تريده، مثل `400`.

يعيد الخادم الوهمي تشغيل مثال محفوظ ولا يتحقق من بيانات الاعتماد أبدًا، لذلك لا يملك استجابة `401` يعيدها. لاختبار مفتاح API مفقود، أزل رأس `DD-API-KEY` وأرسل **POST /api/v2/logs** من **Data Pipeline Documentation Project**. تسرد صفحة [واجهة Log Ingestion API](https://pvega62.github.io/software/ar/docs/data-pipelines/api-ingest-stream.md) الاستجابة لكل رمز خطأ.

## 6. التبديل بين الاختبار المباشر والاختبار الوهمي

تستخدم كلتا المجموعتين نفس ملف البيئة. للتبديل بين الاختبار الحقيقي والاختبار الوهمي
، قم بتغيير المجموعة التي تستخدمها:

| الهدف | المجموعة | متغير العنوان الأساسي |
|---|---|---|
| الاختبار باستخدام Datadog الحقيقي | `DataPipeline-postman-collection.json` | `{{dd_site}}` → `datadoghq.com` |
| الاختبار محليًا أو دون اتصال بالإنترنت | `DataPipeline-MockServer-Collection.json` | `{{mock_base_url}}` → عنوانك الوهمي |

ضع `dd_api_key` في البيئة قبل إرسال طلب حي. تتحقق هذه الطريقة من صيغ الطلب والاستجابة قبل إرسال البيانات إلى حساب Datadog الخاص بك.

## تصور تدفق الطلبات

**مخطط**

```mermaid
sequenceDiagram
    participant Dev as Postman (مستخدم)
    participant Mock as Postman Mock Server
    participant Resp as استجابة مزيفة

    Dev->>Mock: POST /api/v2/logs
    Note right of Dev: الرؤوس: DD-API-KEY, Content-Type
    Note right of Dev: المحتوى: JSON مصفوفة سجلات
    Mock-->>Resp: Evaluate against saved examples
    Resp-->>Dev: Return 202 Accepted or 400/401 error
```

**ASCII**

```text title="ASCII مخطط"
+-----------------------+                       +-----------------------+
|        Postman        |   POST /api/v2/logs   |      Mock Server      |
|       (Client)        | --------------------> |                       |
|                       |                       |  Evaluate request     |
|   - DD-API-KEY header |                       |  against examples     |
|   - JSON log body     | <-------------------- |                       |
|                       |   202 / 400 / 401     |                       |
+-----------------------+                       +-----------------------+
```

## لماذا هذا مهم

يوضح إعداد الخادم الوهمي هذا نفس نمط التحقق الذي تستخدمه عند
تطوير أو توثيق تكامل API حقيقي:

- **تحقق من بنية الطلب** والرؤوس المطلوبة (`DD-API-KEY`، `Content-Type`) قبل إرسال حركة المرور الحية.
- **تأكد من أن حمولات JSON** تتطابق مع المخطط المتوقع — مصفوفة من كائنات السجل، كل منها يحتوي على حقل `message`.
- **اختبر معالجة الأخطاء** (`400`، `401`، `429`) دون استهلاك حصة واجهة برمجة التطبيقات أو تلويث فهرس سجل الإنتاج.
- **تطوير أمثلة التوثيق والتحقق منها** مقابل نقطة النهاية مستقرة وقابلة للتكرار.

ينطبق النمط نفسه عند توثيق **مجموعة أدوات تطوير البرامج (SDK) لـ Galileo**. يمكنك اختبار الوظائف المُجهزة
في دفق سجل `dev` قبل ترقيتها إلى `production`، مع التأكد من تكوين مقاييس التقييم
بشكل صحيح قبل تدفق حركة مرور المستخدمين الحقيقية.

## الخطوات التالية

- [واجهة برمجة تطبيقات استيعاب السجلات](https://pvega62.github.io/software/ar/docs/data-pipelines/api-ingest-stream.md)
- [توجيه سجلات تطبيقات السحابة إلى خط أنابيب معالجة البيانات](https://pvega62.github.io/software/ar/docs/data-pipelines/route-cloud-app-logs-guide.md)
- [نظرة عامة على إمكانيات المراقبة المتوازية](https://pvega62.github.io/software/ar/docs/data-pipelines/before-you-begin.md)
- [تدفقات الأحداث وخطوط أنابيب المراقبة](https://pvega62.github.io/software/ar/docs/data-pipelines/concept-observability-pipelines.md)
