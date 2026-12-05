# توجيه سجلات تطبيقات السحابة إلى خط أنابيب

> دليل خطوة بخطوة لإرسال سجل JSON من تطبيق سحابي إلى واجهة Datadog Log Ingestion API والتحقق من الاستيعاب.

يرسل هذا الدليل سجل JSON واحدًا من تطبيق سحابي إلى واجهة Datadog Log Ingestion API. بعد ذلك تتتبع الحدث في Log Explorer وتوجّهه إلى وجهة.

## تحقّق من الاستيعاب قبل التوجيه

تحقّق من مسار الاستيعاب أولًا. أنشئ قواعد التحليل أو وجّه البيانات إلى أدوات إدارة المعلومات والأحداث الأمنية (SIEM) المكلفة بعد أن تتأكد من وصول الأحداث.
يؤكد سير العمل هذا ثلاثة أمور:
1. أن مفتاح Datadog API الخاص بك يصادِق بنجاح.
2. أن واجهة Log Ingestion API تقبل مصفوفة JSON الخاصة بك.
3. أن الحدث يظهر في Log Explorer.

## قبل أن تبدأ

تأكد من أن لديك:
- **مفتاح Datadog API** بأذونات استيعاب السجلات. تجده في **Organization Settings** → **API Keys**.
- **عنوان موقع Datadog** الخاص بك، مثل `datadoghq.com` أو `ap2.datadoghq.com`.
- **وصول إلى الطرفية** لتشغيل `curl`، أو **Postman**.

## نظرة عامة على خط أنابيب الاستيراد

**رسم تخطيطي**

```mermaid
flowchart LR
    A["تطبيق سحابي"] -->|JSON سجل| B["واجهة برمجة تطبيقات استيعاب السجلات"]
    B --> C{"أنبوب سجلات"}
    C -->|status:ERROR| D["مستكشف السجلات"]
    C -->|لا تطابق| E["فهرس افتراضي"]
```

**ASCII**

```text title="ASCII رسم تخطيطي"
  [Cloud App]
       |
       | JSON Log
       v
  [Log Ingestion API]
       |
       v
{ Log Pipeline }
       |
       +-----------------------+
       |                       |
       v status:ERROR          v No Match
+-----------------------+    +-----------------------+
|     Log Explorer      |    |    Default Index      |
+-----------------------+    +-----------------------+
```

## 1. أنشئ فهرسًا أو اختره

1. انتقل إلى **Logs** > **Configuration** > **Indexes**.
2. اختر **Add Index**، أو اختر الفهرس الذي يخزّن سجلات تطبيق السحابة.
3. سمِّ الفهرس `app-logs`.
4. اضبط مدة الاحتفاظ التي تتطلبها سياسة الامتثال لديك.

## 2. أنشئ حدث سجل نموذجيًا

حاكِ سجل تطبيق سحابي بحفظ المصفوفة التالية باسم `app-log.json`.

```json title="app-log.json"
[
  {
    "message": "Transaction failed: Gateway timeout",
    "ddsource": "java",
    "ddtags": "env:prod,region:us-east-1",
    "hostname": "payments-host-01",
    "service": "payment-gateway",
    "status": "ERROR",
    "timestamp": "2025-11-15T08:30:00Z",
    "transaction_id": "txn_998877",
    "customer_id": "cus_554433"
  }
]
```

:::note
استخدم تنسيق التوقيت العالمي المنسق (UTC) وفق ISO 8601 لقيمة `timestamp`. يحاذي Datadog الجدول الزمني للسجلات في Log Explorer مع هذه القيمة. السجلات التي تفتقد إلى طابع زمني تستخدم وقت الاستيعاب.
:::

## 3. أرسل حدث السجل

استخدم `curl` لإرسال السجل بالطريقة نفسها التي يرسله بها التطبيق.

```bash title="cURL"
export DD_API_KEY="your_datadog_api_key_here"
export DD_SITE="datadoghq.com"

curl -X POST "https://http-intake.logs.$DD_SITE/api/v2/logs" \
  -H "DD-API-KEY: $DD_API_KEY" \
  -H "Content-Type: application/json" \
  -d @app-log.json
```

### الاستجابة المتوقعة

```json title="استجابة"
{}
```

تعني الاستجابة `202 Accepted` مع جسم JSON فارغ أن واجهة Log Ingestion API قبِلت الحمولة.

## 4. تحقّق من السجل في Log Explorer

1. افتح **Log Explorer**.
2. صفِّ النتائج على `service:payment-gateway`.
3. اختر **Live Tail**.

يظهر الحدث خلال ثوانٍ:

```text title="إخراج ذيل مباشر"
[ERROR] 2025-11-15T08:30:00Z service=payment-gateway msg="Transaction failed..."
```

## 5. وجّه السجلات إلى وجهة

أنشئ خط أنابيب يطابق أحداث الخطأ:

1. انتقل إلى **Logs** > **Configuration** > **Pipelines**.
2. اختر **New Pipeline**.
3. اضبط استعلام التصفية على `status:ERROR`.
4. سمِّ خط الأنابيب `error-routing`.
5. اختر **Save**.

أرسل الطلب نفسه مرة أخرى. يطابق خط الأنابيب الحدث، لذا يمكنك اتخاذ إجراء بشأنه.

- أرشِف السجلات المطابقة بفتح **Logs** > **Configuration** > **Archives** وإنشاء أرشيف `s3-archive` يستهدف دلو S3 الخاص بك.
- نبِّه على السجلات المطابقة بإنشاء مراقب سجلات باستعلام `status:ERROR`، ثم وجّه الإشعارات إلى قناة Slack.

## 6. حسِّن خط الأنابيب

أضف معالجات إلى خط الأنابيب بعد نجاح التدفق:
- **Remapper** ينقل `customer_id` إلى سمة تُستخدم في التقسيم والتصفية بسهولة.
- **Grok Parser** يستخرج رموز الأخطاء أو معرفات المعاملات من سلاسل `message` الخام.
- **Lookup Processor** يضيف وسم `team_owner` من اسم `service`.
- **Sensitive Data Scanner** يحجب `customer_id` عندما يحتوي على معلومات تعريف شخصية (PII).

## استكشاف وإصلاح المشاكل

| المشكلة / رمز الحالة | السبب المحتمل / الحل |
| :--- | :--- |
| `401 Unauthorized` | أضف رأس `DD-API-KEY`. |
| `403 Forbidden` | تحقق من أن مفتاح API يملك أذونات استيعاب السجلات. |
| `400 Bad Request` | تحقق من صحة بناء JSON، وأرسل الحمولة كمصفوفة JSON. |
| `413 Payload Too Large` | قسّم الدفعة، أو اضغط الحمولة باستخدام `Content-Encoding: gzip`. |
| `Log not in Log Explorer` | تحقق من وجود مرشح في خط الأنابيب يستبعد الحدث، ثم تحقق من مرشح الفهرس. |
| `Timestamp out of order` | أرسل طوابع زمنية بتنسيق ISO 8601 UTC، مثل `2025-11-15T08:30:00Z`، خلال 18 ساعة من الحدث. |

## الخطوات التالية

- [واجهة برمجة تطبيقات استيعاب السجلات](https://pvega62.github.io/software/ar/docs/data-pipelines/api-ingest-stream.md)
- [تدفقات الأحداث وخطوط أنابيب المراقبة](https://pvega62.github.io/software/ar/docs/data-pipelines/concept-observability-pipelines.md)
- [نظرة عامة على إمكانيات المراقبة المتوازية](https://pvega62.github.io/software/ar/docs/data-pipelines/before-you-begin.md)
- [إنشاء خادم وهمي لـ Postman](https://pvega62.github.io/software/ar/docs/data-pipelines/creating-postman-mock-server.md)
- جرّب إرسال أنواع مختلفة من السجلات، مثل سجلات الأجهزة الافتراضية وسجلات الحاويات وأحداث API.
