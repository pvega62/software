# إنشاء PaymentIntent

> إنشاء PaymentIntent لبدء وتتبع دورة حياة عملية الدفع والتسوية الكاملة للعميل.

يجب تنفيذ هذا الاستدعاء دائمًا من الخادم؛ قم بإرسال القيمة المُرجعة (“`client_secret`”) إلى تطبيق العميل لجمع تفاصيل البطاقة باستخدام أداة Stripe Elements. لا تكشف أبدًا عن مفاتيح الواجهة البرمجية السرية في كود المتصفح.

POST `https://api.stripe.com/v1/payment_intents`

:::note[الأمان]

قم دائمًا بتنفيذ هذا الاستدعاء من خادمك، ثم أرسل القيمة المُرجعة (`client_secret`) إلى تطبيق العميل الخاص بك لجمع تفاصيل البطاقة باستخدام خدمة Stripe Elements. لا تكشف أبدًا عن مفاتيح واجهة برمجة التطبيقات السرية داخل كود المتصفح.

:::

## أمثلة

**cURL**

```bash title="cURL"
curl -X POST https://api.stripe.com/v1/payment_intents \
  -u "sk_test_51Mz0...:" \
  -H "Idempotency-Key: order_checkout_9921_init" \
  -d "amount=2120" \
  -d "currency=usd" \
  -d "automatic_payment_methods[enabled]=true" \
  -d "metadata[order_id]=ord_9921"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const paymentIntent = await stripe.paymentIntents.create(
  {
    amount: 2120,
    currency: 'usd',
    automatic_payment_methods: { enabled: true },
    metadata: { order_id: 'ord_9921' },
  },
  {
    idempotencyKey: 'order_checkout_9921_init',
  }
);

console.log('Client secret:', paymentIntent.client_secret);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

payment_intent = stripe.PaymentIntent.create(
    amount=2120,
    currency="usd",
    automatic_payment_methods={"enabled": True},
    metadata={"order_id": "ord_9921"},
    idempotency_key="order_checkout_9921_init",
)

print(f"Client secret: {payment_intent.client_secret}")
```

## المعلمات

### معلمات الجسم

| المعلمة | النوع | إلزامي | الوصف |
|-----------|------|----------|-------------|
| `amount` | عدد صحيح | إلزامي | المبلغ المطلوب احتسابه بأصغر وحدة نقدية للعملة؛ قم بتمرير القيمة `2120` لاحتساب مبلغ 21.20 دولار. |
| `currency` | نص | إلزامي | رمز عملة مكون من ثلاث أحرف بأحرف صغيرة، مثل `usd` أو `eur`. |
| `automatic_payment_methods` | كائن | اختياري | يعرض طرق الدفع المدعومة بشكل ديناميكي بناءً على موقع العميل والجهاز. يتم تمرير قيمة `automatic_payment_methods[enabled]=true`. |
| `customer` | سلسلة نصية | اختياري | معرف لكائن العميل الموجود (`cus_123`)؛ يسمح بربط العميل لحفظ بياناته وإعادة استخدامها. |
| `description` | نص | اختياري | سلسلة نصية توصف المعاملة لأغراض المحاسبة الداخلية؛ الحد الأقصى 1000 حرف. |
| `metadata` | كائن | اختياري | أزواج من المفتاح والقيمة لتخزين المراجع المُنظمة بشكل مخصص؛ الحد الأقصى 50 مفتاحًا، ويجب ألا تتجاوز أطوال المفاتيح 40 حرفًا. |
| `capture_method` | نص | اختياري | القيمة الافتراضية هي `automatic`؛ يمكن تمرير قيمة `manual` لتأكيد عملية الدفع فورًا والاحتفاظ ببيانات الدفع لمدة تصل إلى 7 أيام. |
| `confirm` | منطقي (Boolean) | اختياري | عندما يكون قيمة `true` صحيحة (true)، يتم محاولة تأكيد PaymentIntent فورًا باستخدام طريقة الدفع المرفقة. |
| `payment_method` | سلسلة نصية | اختياري | معرف طريقة الدفع (`pm_123`) للربط المباشر بهذه النية. |
| `expand[]` | مصفوفة من النصوص | اختياري | تحدد الموارد ذات الصلة بالمعاملة (مثل `expand[]=latest_charge`). |

## الردود

| الكود | الحالة | الوصف |
|------|--------|-------------|
| `200` | OK | يُرجع طلب الدفع (PaymentIntent) المنشأ مع قيمة `status: "requires_payment_method"`. |
| `400` | طلب غير صحيح (Bad Request) | فشلت عملية التحقق من المعلمات بسبب عدم وجود عملة محددة أو مبلغ غير قابل للتفسير. |
| `401` | غير مصرح به (Unauthorized) | مفتاح سري غائب أو منتهي الصلاحية. |
| `409` | تعارض (Conflict) | هناك طلب آخر يتم تنفيذه بالفعل باستخدام نفس مفتاح الاستقلالية (idempotency key). |

### مثال على الاستجابة

`200: OK`

```json title="Response"
{
  "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
  "object": "payment_intent",
  "amount": 2120,
  "amount_capturable": 0,
  "amount_received": 0,
  "automatic_payment_methods": {
    "enabled": true
  },
  "capture_method": "automatic",
  "client_secret": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9_secret_7sqfufxuIYiBhbw52Vi51Z47o",
  "confirmation_method": "automatic",
  "created": 1754447247,
  "currency": "usd",
  "customer": null,
  "livemode": false,
  "metadata": {
    "order_id": "ord_9921"
  },
  "status": "requires_payment_method"
}
```

### خصائص الاستجابة

| الخاصية | النوع | الوصف |
|-----------|------|-------------|
| `id` | string | معرف فريد لـ PaymentIntent، مسبوق بـ `pi_`. |
| `object` | string | معرف ثابت؛ يُرجع دائمًا قيمة `payment_intent`. |
| `amount` | integer | المبلغ الإجمالي المطلوب بوحدة العملة الأصغر. |
| `client_secret` | string | كلمة مرور سري مؤقتة تستخدمها خدمة Stripe Elements في الواجهة الأمامية لتأكيد الدفع. |
| `status` | string | الحالة الحالية لدورة حياة الطلب؛ تبدأ بـ `requires_payment_method` قبل التقدم إلى الحالات `processing` أو `succeeded`. |
| `capture_method` | نص | إما `automatic` أو `manual`. |
| `metadata` | كائن | أزواج مفتاح-قيمة مخصصة مخزنة مع هذه المعاملة. |
| `livemode` | قيمة منطقية (boolean) | القيمة هي `true` في المعاملات الحية، و`false` في وضع الاختبار. |

## ردود الفعل على الأخطاء

| HTTP الحالة | نوع الخطأ | الكود | الحل |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `parameter_invalid_integer` | يتم إرسال القيمة `amount` كعدد صحيح بوحدة العملة الأصغر، مثل `2120`. |
| `409` | `idempotency_error` | `idempotency_key_in_use` | هناك طلب متزامن يعمل باستخدام مفتاح الإعادة المحاولة (idempotency key)؛ انتظر ثم حاول مرة أخرى مع تأخير زمني (backoff). |

`400: Bad Request`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "param": "amount",
    "message": "Invalid integer: 21.20. You must provide an integer in cents (e.g. 2120)."
  }
}
```

## مفهوم الإعادة المحاولة الآمنة

يجب دائمًا تضمين رأس الطلب (header) `Idempotency-Key` عند إنشاء PaymentIntents. إذا تم قطع الاتصال بالشبكة أثناء إرسال الطلب، أعد إرسال نفس بيانات الطلب مع نفس المفتاح. تضمن خدمة Stripe عدم فرض رسوم مزدوجة على العملاء لنفس رموز الإعادة المحاولة خلال نافذة زمنية مدتها 24 ساعة.

## نقاط النهاية ذات صلة ومفاهيم ذات صلة

- [دليل سريع لقبول الدفعات](https://pvega62.github.io/software/ar/docs/stripe-api/quickstart/accept-a-payment.md): شرح خطوة بخطوة لإنشاء نية الدفع وتأكيدها في المتصفح.
- مفهوم الاستقرار (Idempotency concept): فهم طبقة التخزين المؤقت لمدة 24 ساعة وكيفية التعامل مع حالات التعارض.
- [قائمة نوايا الدفع](https://pvega62.github.io/software/ar/docs/stripe-api/payment-intent/list-payment-intents.md): الاستعلام عن وتصفية نوايا الدفع التاريخية.
