# حدود المعدل (Rate Limits) وآليات التأجيل

> حصص استخدام كل اعتماد (Credential)، رأس الطلب “Retry-After” في حالة الرد 429، بالإضافة إلى دورة تأجيل تساعد على التغلب على زيادة الطلبات خلال عطلات نهاية الأسبوع.

يتم تطبيق الحد على كل اعتماد، وليس على الاتصال نفسه؛ عشرة مستخدمين يشاركون في استخدام نفس مفتاح الوصول إلى الخدمة (API Key)، ولا يتأثر استخدام أي منهم بالآخرين.

## ما يُرجعه رد الخدمة 429

```http title="429 عدد كبير جدًا من الطلبات"
HTTP/1.1 429 Too Many Requests
content-type: application/problem+json
retry-after: 12
x-ratelimit-remaining: 0

{
  "type": "https://api.bludhavenpets.com/errors/rate-limited",
  "title": "Rate Limited",
  "status": 429,
  "detail": "The credential exceeded its window. Retry in 12 seconds.",
  "instance": "/animals"
}
```

| الرأس (Header) | المعنى |
|---|---|
| `Retry-After` | عدد الثواني التي يجب الانتظار قبل المحاولة التالية |
| `X-RateLimit-Remaining` | عدد الطلبات المتبقية في النافذة الحالية (يُعرض كـ `0` هنا) |

`Retry-After` | هذا هو الرد من الخادم نفسه؛ يجب الالتزام به بدلاً من تخمين مدة الانتظار، لأن تطبيق وقت ثابت إما يضيع الوقت أو يؤدي إلى فقدان فرصة إجراء الطلب مرة أخرى.

## الحصص المخصصة للاستخدام

| فئة الاعتماد (Credential Class) | النافذة الزمنية (Window) | عدد الطلبات (Requests) |
|---|---|---|
| مفتاح سجل نقاط البيع (POS Register Key) | كل دقيقة (Rolling Minute) | 300 |
| مفتاح وظيفة الخادم | كل دقيقة | 120 |
| رمز المالك الشريك | كل دقيقة | 120 |
| رمز جلسة المتبني | كل دقيقة | 60 |

الرمز “429” هو الرمز الرسمي؛ يجب اعتبار الجدول دليلًا للتخطيط والعناوين كحقائق واقعية.

## لماذا يصل النظام إلى الحد الأقصى؟

النظام الذي يقوم بمزامنة البيانات بعد كل عملية بيع يستهلك كامل حصته في يوم سبت مزدحم؛ ثلاث عادات تساعد في الحفاظ على أداء النظام ضمن الحدود المسموح بها.

- عمليات كتابة بيانات المخزون تتم دفعة واحدة في نهاية كل عملية بيع، بدلاً من إجراء عملية واحدة لكل مسح.
- استخدام جهاز استشاري (“Poll”) للحصول على بيانات من `GET /retail/inventory`؛ الأجهزة التي تقوم باستشارة البيانات لكل شاشة تزيد من حجم الطلب عليها.
- تخزين بيانات الحيوانات في ذاكرة التخزين المؤقت؛ عرض عشرة ملفات فقط يتطلب عملية واحدة للحصول على البيانات.

## آلية التأجيل المناسبة

اقرأ قيمة `Retry-After`، انتظر للوقت المحدد، ثم أضف قيمة عشوائية صغيرة لضمان عدم محاولة العديد من الأجهزة إعادة الكتابة في نفس اللحظة.

```javascript title="Node.js"
async function callWithRetry(request, { attempts = 4 } = {}) {
  for (let attempt = 1; attempt <= attempts; attempt += 1) {
    const response = await request();
    if (response.status !== 429) return response;

    const retryAfter = Number(response.headers.get('retry-after') ?? attempt * 2);
    const jitter = Math.floor(Math.random() * 500);
    await new Promise((resolve) => setTimeout(resolve, retryAfter * 1000 + jitter));

    if (attempt === attempts) return response;
  }
}
```

```python title="Python"
import random
import time

import requests


def call_with_retry(request, attempts=4):
    for attempt in range(1, attempts + 1):
        response = request()
        if response.status_code != 429:
            return response
        retry_after = int(response.headers.get("Retry-After", attempt * 2))
        time.sleep(retry_after + random.uniform(0, 0.5))
    return response
```

كلا الحلقتين تُرجعان القيمة ٤٢٩ بدلاً من أن تُثيرا رسالة خطأ. يحتاج المستخدم الذي استهلك ميزانيته إلى أن يتم تسجيل فشل العملية في السجلات.

## إعادة المحاولة في عملية الكتابة

رمز الخطأ “429” يعني أن المنصة رفضت الطلب قبل تنفيذه. إعادة المحاولة آمنة للحالات `GET` و`PUT` و`DELETE`.

يحتاج كل طلب من نوع `POST` إلى قيمة من نوع `Idempotency-Key` أولاً؛ وإلا فإن محاولة إعادة الكتابة ستؤدي إلى تكرار البيانات المسجلة سابقًا. كما أن طلب من نوع `POST /refunds` يتطلب وجود بيانات الرأس (header) مسبقًا، ويجب إرساله مع باقي طلبات الكتابة لنفس السبب.

## ما يفعله نظام الاختبار

بوابة نظام الاختبار (sandbox gateway) لا تفرض أي حدود على عدد المحاولات؛ فهي تستجيب لكل طلب، مما يسمح للمستخدم باستكشاف واجهة التحكم دون الحاجة إلى مراقبة أي عدادات. رد الطلب `429` موجود بالفعل في الوثائق الرسمية، وبوابة الإنتاج (production gateway) تقوم بإرجاعه.

نظام الاختبار الذي يحد من عدد المحاولات لا يوفر أي معلومات مفيدة حول آليات التعامل مع الأخطاء، لذا فإن هناك اختلافاً متعمداً بين بوابتي الاختبار والإنتاج.

## الإرشادات ذات الصلة

- [تفاصيل الأخطاء والمشاكل](https://pvega62.github.io/software/ar/docs/platform-api/errors.md): جدول يوضح أنواع الأخطاء التي قد تحدث أثناء إعادة المحاولات.
- [التصفح التدريجي للصفحات](https://pvega62.github.io/software/ar/docs/platform-api/pagination.md): غالباً ما يكون سبب حدوث خطأ “429” هو تصفح الصفحات بشكل متكرر.
- [طلبات الاختبار](https://pvega62.github.io/software/ar/docs/platform-api/test-requests.md): شرح للأهداف المختلفة لكل نوع من طلبات الاختبار والقواعد التي تُطبق عليها.
