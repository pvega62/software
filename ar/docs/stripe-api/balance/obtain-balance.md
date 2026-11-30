# استرجاع الرصيد

> استرجاع المبالغ النقدية المتاحة للسداد والمعاملات قيد المعالجة بجميع العملات المدعومة.

يجب دائمًا استدعاء هذه النقطة النهائية من خادمك الآمن؛ لا تكشف أبدًا عن المفاتيح السرية في التطبيقات العميلة.

GET `https://api.stripe.com/v1/balance`

:::note[الأمان]

احرص دائمًا على الاتصال بهذه النقطة النهائية من خادمك الآمن. ولا تكشف أبدًا عن المفاتيح السرية في تطبيقات العميل.
:::

## المعاملات

**cURL**

```bash title="cURL"
curl -X GET https://api.stripe.com/v1/balance \
  -u "sk_test_51Mz0...:"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const balance = await stripe.balance.retrieve();
console.log('Available USD:', balance.available[0].amount);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

balance = stripe.Balance.retrieve()
print(f"Available USD: {balance.available[0].amount}")
```

## المعلمات

### المعاملة | النوع | إلزامي/اختياري | الوصف

| المعلمة | النوع | إلزامية | الوصف |
|-----------|------|----------|-------------|
| `expand[]` | مصفوفة من السلاسل النصية | اختياري | يحدد الكائنات المتداخلة التي يمكن توسيعها داخل النص. يرجى التأكد من المسارات المدعومة وفقًا لنوع حسابك في وثائق الواجهة البرمجية (API). |

## الاستجابات

| الكود | الحالة | الوصف |
|------|--------|-------------|
| `200` | مقبول | يعيد كائن الرصيد الكامل. |
| `401` | غير مصرح به | لم يتم توفير مفتاح API صالح أو تم توفير مفتاح سري منتهي الصلاحية. |
| `403` | ممنوع | المفتاح المحظور لا يمتلك صلاحيات القراءة على مورد الرصيد. |

### مثال على الاستجابة

`200: OK`

```json title="Response"
{
  "object": "balance",
  "available": [
    {
      "amount": 202900,
      "currency": "usd",
      "source_types": {
        "card": 202900
      }
    }
  ],
  "livemode": false,
  "pending": [
    {
      "amount": 42000,
      "currency": "usd",
      "source_types": {
        "card": 42000
      }
    }
  ],
  "instant_available": [
    {
      "amount": 150000,
      "currency": "usd",
      "source_types": {
        "card": 150000
      }
    }
  ],
  "refund_and_dispute_prefunding": {
    "available": [
      {
        "amount": 0,
        "currency": "usd"
      }
    ],
    "pending": [
      {
        "amount": 0,
        "currency": "usd"
      }
    ]
  }
}
```

### خصائص الاستجابة

| الخاصية | النوع | الوصف |
|-----------|------|-------------|
| `object` | نص | معرف ثابت؛ يُرجع دائمًا قيمة `balance`. |
| `available` | مصفوفة من الكائنات | الأموال المتاحة للتحويل أو السحب بكل عملة؛ كل عنصر يحتوي على `amount`، `currency`، و`source_types`. |
| `pending` | مصفوفة من الكائنات | الأموال غير المستحقة بعد من المدفوعات الأخيرة بكل عملة؛ تصبح متاحة بعد إتمام عملية التسوية البنكية. |
| `instant_available` | مجموعة من الكائنات | الأموال المؤهلة للسحب فورًا عبر بطاقة الائتمان عند الاشتراك في خدمة “Instant Payouts”. |
| `refund_and_dispute_prefunding` | كائن واحد | احتياطيات مدفوعة مقدمًا لتغطية النزاعات وعمليات الاسترداد. |
| `livemode` | قيمة منطقية (boolean) | القيمة هي `true` في المعاملات الحية، و`false` في وضع الاختبار. |

## ردود الفعل على الأخطاء

| HTTP الحالة | نوع الخطأ | الكود | طريقة الحل |
|-------------|------------|------|------------|
| `401` | `invalid_request_error` | `api_key_expired` | قم بتدوير المفتاح السري في لوحة تحكم Stripe، ثم قم بتحديث متغيرات بيئة النشر. |
| `403` | `invalid_request_error` | لا يوجد كود مستقر؛ رسالة الخطأ تشير إلى عدم وجود صلاحية. | منح المفتاح API المقيد صلاحية القراءة على مورد Balance. |

`401: Unauthorized`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "message": "Invalid API Key provided: sk_test_********************1234"
  }
}
```

## خاصية التكرارية والتخزين المؤقت

- **خاصية التكرارية (Idempotency):** يقوم `GET /v1/balance` بقراءة البيانات، لذا يتجاهل Stripe مفاتيح التكرارية.
- **التخزين المؤقت (Caching):** تقوم Stripe بحساب أرقام الرصيد في الوقت الفعلي؛ لا تقم بطلب هذه البيانات بشكل متكرر في حلقة تنفيذية متكررة. راقب الـ webhooks المتعلقة بـ `balance.available` بدلاً من ذلك.

## النقاط النهائية ذات الصلة

- [استرجاع معاملة رصيد](https://pvega62.github.io/software/ar/docs/stripe-api/balance/retrieve-balance-transaction.md): فحص دفتر المعاملات الأساسي الخاص بالمبالغ المستحقة الدفع.
- [مفهوم تدفق الأموال](https://pvega62.github.io/software/ar/docs/stripe-api/concepts/money-flow.md): مراجعة دورة حياة التسوية المكونة من خمس مراحل.
