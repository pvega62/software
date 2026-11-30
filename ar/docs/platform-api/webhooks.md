# توقيعات ومصادقة الويبهوكس

> قم بمصادقة التوقيعات من رقم HMAC إلى رقم SHA256 في أحداث المنصة الخارجية، وحماية نفسك من هجمات إعادة الإرسال باستخدام الوقت المسجل (timestamps)، واختبر عملية الإرسال من بوابة الساندبوكس (sandbox gateway).

تقوم منصة Blüdhaven Pets بإرسال ويبهوكس غير متزامنة عندما تحدث أحداث دورة حياة الحيوانات خارج دورة الطلب المباشرة.

هناك حدثان تم إرسالهما اليوم:

| الحدث | يتم تنفيذه عندما | تفاصيل الحمولة (Payload Highlights): |
|---|---|---|
| `adoption.hold.expired` | انتهاء فترة احتجاز الحجز بعد 30 دقيقة دون أي طلب من المستخدم | `hold_id`, `animal_id`, `reason` |
| `veterinary.clearance.filed` | تسجيل الطبيب البيطري لشهادة الحيوان، مما يجعله مؤهلاً للاعتماد | `animal_id`, `certificate_number`, `status` |

كل عملية توصيل تتم باستخدام وحدة نقل من نوع HTTP`POST`، تحمل حمولة بيانات من نوع JSON، وتحتوي على توقيع رقمي من نوع HMAC-SHA256 ضمن رأس البيانات (header) من نوع `X-Bludhaven-Signature`.

## لماذا نحتاج إلى مصادقة التوقيعات؟

نقطة انتهاء ويبهوكس عامة تقبل الطلبات الواردة من الإنترنت؛ بدون مصادقة رقمية:

- يمكن للمهاجم تزوير بيانات الحمولة (`adoption.hold.expired`) لإطلاق الحيوانات قبل الوقت المحدد.
- يمكن للمهاجم إدخال حدث مزيف من نوع `veterinary.clearance.filed` لتجاوز إجراءات الحجر الصحي الإلزامية لمرض الكلبية.
- يمكن للمهاجم إعادة تشغيل حمولة بيانات قديمة وسارية المفعول لتسبب معالجة مكررة للبيانات.

يثبت التحقق من التوقيع أن شركة Blüdhaven Pets هي من أنشأت حمولة البيانات هذه، وأن البيانات حديثة.

## تنسيق رأس التوقيع

يحتوي رأس الرسالة (`X-Bludhaven-Signature`) على توقيت (timestamp) وختم أمان عشري (hex digest) من نوع HMAC-SHA256.

```http
X-Bludhaven-Signature: t=1795123456,v1=5d41402abc4b2a76b9719d911017c5926c459992f026a0b72a6a8b1a7f05252b
```

- `t`: توقيت العملية بالثواني عندما وقعت خدمة الواجهة الخلفية على الرسالة.
- `v1`: ملخص عشري صغير من البيانات المتراوحة بين HMAC وSHA256 تم حسابه باستخدام سر توقيع ويبكوت (webhook signing secret) الخاص بك، على أساس البيانات الموجودة في `t={timestamp},v1={raw_body}`.

## التحقق من صحة التوقيع في Node.js

يتطلب التحقق من صحة البيانات **جسم الطلب الخام بالضبط** قبل تحليله بواسطة رمز JSON. فعملية التحليل تغير ترتيب المسافات والمفاتيح، مما يؤدي إلى فشل عملية التحقق الأمني (التشفيري).

```javascript title="verify-webhook.mjs"
import crypto from 'node:crypto';

export function verifyWebhookSignature({ rawBody, signatureHeader, secret, toleranceSeconds = 300 }) {
  if (!signatureHeader) {
    throw new Error('Missing X-Bludhaven-Signature header');
  }

  // 1. Extract timestamp and signature from the header
  const elements = Object.fromEntries(
    signatureHeader.split(',').map((pair) => pair.split('='))
  );

  const timestamp = parseInt(elements.t, 10);
  const expectedSignature = elements.v1;

  if (isNaN(timestamp) || !expectedSignature) {
    throw new Error('Malformed X-Bludhaven-Signature header');
  }

  // 2. Reject replays outside tolerance window (default 5 minutes)
  const currentTime = Math.floor(Date.now() / 1000);
  if (Math.abs(currentTime - timestamp) > toleranceSeconds) {
    throw new Error('Webhook timestamp falls outside tolerance window');
  }

  // 3. Recreate the signed string: t={timestamp},v1={raw_body}
  const signedPayload = `t=${timestamp},v1=${rawBody}`;

  // 4. Compute expected HMAC-SHA256
  const computedSignature = crypto
    .createHmac('sha256', secret)
    .update(signedPayload, 'utf8')
    .digest('hex');

  // 5. Compare in constant time to prevent timing attacks. A digest of the
  // wrong length makes timingSafeEqual throw RangeError, so check the length.
  const computed = Buffer.from(computedSignature, 'hex');
  const expected = Buffer.from(expectedSignature, 'hex');
  const valid =
    computed.length === expected.length &&
    crypto.timingSafeEqual(computed, expected);

  if (!valid) {
    throw new Error('Invalid webhook signature');
  }

  return JSON.parse(rawBody);
}
```

## التحقق من صحة التوقيع في بايثون

```python title="verify_webhook.py"
import hmac
import hashlib
import time
import json

def verify_webhook(raw_bytes: bytes, sig_header: str, secret: str, tolerance: int = 300) -> dict:
    parts = dict(item.split("=", 1) for item in sig_header.split(","))
    timestamp = int(parts.get("t", 0))
    expected_hex = parts.get("v1", "")

    if abs(time.time() - timestamp) > tolerance:
        raise ValueError("Timestamp outside acceptable replay window")

    signed_data = f"t={timestamp},v1=".encode("utf-8") + raw_bytes
    computed_hex = hmac.new(secret.encode("utf-8"), signed_data, hashlib.sha256).hexdigest()

    if not hmac.compare_digest(computed_hex, expected_hex):
        raise ValueError("Signature mismatch")

    return json.loads(raw_bytes.decode("utf-8"))
```

## اختبار عملية الإرسال في بيئة الاختبار

يوفر بوابة الصندوق الرملي (sandbox gateway) نقطة النهاية لتوجيه الاختبارات (test dispatch endpoint). حيث تقوم بتوقيع البيانات المرسلة (payload) وإرجاع رؤوس الطلبات (headers). قم بتوجيه جهاز الاستقبال (receiver) إلى هذه النقطة لاختبار معالجة التوقيعات دون الحاجة إلى انتظار أي أحداث في الخلفية.

تُعرض نفس الدعوة في وحدة “Webhooks” ضمن واجهة التحكم. قم باختيار خادم “Browser demo” وأرسل البيانات إليه. يتم توقيع النموذج التوضيحي في وقت الطلب باستخدام السر المنشور، لذا يجب أن يتطابق الرأس (header) الذي تنسخه من واجهة التحكم مع القيمة `whsec_sandbox_bludhaven_test_secret_9981`. أما البيانات المخزنة مسبقًا فإنها تحتوي على توقيت زمني قديم وقيمة مختلفة (digest).

```bash
curl -X POST https://sandbox.bludhaven-pets.workers.dev/webhooks/test-dispatch \
  -H "Content-Type: application/json" \
  -o webhook-dispatch.json
```

لا ترسل أي بيانات أخرى (body)؛ سيقوم البوابة (gateway) بتوقيع البيانات بالكامل كحمولة (payload). قم بإرسال القيمة `{"event": "veterinary.clearance.filed"}`، وستصبح هذه القيمة نفسها الحمولة (payload).

```json title="webhook-dispatch.json"
{
  "dispatched": true,
  "event": "adoption.hold.expired",
  "secret_used": "whsec_sandbox_bludhaven_test_secret_9981",
  "headers": {
    "Content-Type": "application/json",
    "X-Bludhaven-Signature": "t=1795123456,v1=5d41402abc4b...",
    "X-Bludhaven-Timestamp": "1795123456"
  },
  "payload": {
    "id": "evt_wh_901ab2cd",
    "event": "adoption.hold.expired",
    "created_at": "2026-11-19T13:30:00Z",
    "data": {
      "hold_id": "hld_a8f90b",
      "animal_id": "pet_krypto_210",
      "reason": "30_MINUTE_WINDOW_LAPSED"
    }
  },
  "verification_guide": {
    "scheme": "HMAC-SHA256",
    "signed_template": "t={timestamp},v1={raw_body}",
    "header_format": "t={timestamp},v1={hex_signature}"
  }
}
```

تحتوي الاستجابة على السر المستخدم للتوقيع (signing secret)، والتوقيع الناتج عن العملية (computed signature)، بالإضافة إلى الحمولة نفسها (payload). قم بفحص هذه البيانات باستخدام أداة التحقق (verifier) الموجودة في مستودع العمليات (sandbox worker repository).

```bash
node scripts/verify-webhook.mjs webhook-dispatch.json
```

```text title="Output"
event             adoption.hold.expired
secret            whsec_sandbox_bludhaven_test_secret_9981
signature header  t=1795123456,v1=5d41402a...
computed header   t=1795123456,v1=5d41402a...
signature match   YES
delivery age      2s (tolerance 300s): fresh

PASS: HMAC-SHA256 signature verified.
```

يقوم المدقق بقراءة الاستجابة من ملف وإعادة حساب “الملخص” (digest). لا يجب تمرير البيانات عبر متغيرات في واجهة الأوامر أو سلاسل نصية من نوع `node -e`. إذا تم التعامل مع الاقتباسات بشكل خاطئ، فإن البيانات المتداخلة من نوع JSON قد تؤدي إلى حدوث أخطاء، مما ينتج عنه الحصول على قيمة `ReferenceError` بدلاً من النتيجة الصحيحة.

قم بتغيير حرف واحد من المحتوى (البيانات)، وسيخرج برنامج التحقق من صحة البيانات (المُعرف باسم “المُحقق”) برمز `FAIL: signature does not match` بدلاً من `1`.

كما أن أداة التحقق ترفض البيانات التي تتجاوز عمرها 300 ثانية، مما يؤدي إلى إغلاق نافذة إعادة التشغيل (replay window). قم بإرسال القيمة `--ignore-age` عند إعادة تشغيل البيانات المخزنة مسبقًا.

## الدروس ذات الصلة

- [نموذج المجال](https://pvega62.github.io/software/ar/docs/platform-api/domain-model.md) - آلة حالات انتقال الحالة ومحفزات دورة حياة الاعتماد.
- [المصادقة ونطاقات الوصول](https://pvega62.github.io/software/ar/docs/platform-api/authentication.md) - إدارة مفاتيح الواجهة البرمجية وبيانات المصادقة من نوع OAuth.
