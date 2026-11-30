# قائمة جميع نوايا الدفع

> استعلام وتصفية نوايا الدفع التاريخية باستخدام تقنية التصفح المبنية على مؤشر (cursor-based pagination).

يجب تنفيذ هذا الطلب دائمًا من الخادم؛ لا يجب الكشف عن مفاتيح الواجهة البرمجية السرية في الكود الخاص بالعميل.

GET `https://api.stripe.com/v1/payment_intents`

:::note[الأمان]

احرص دائمًا على تنفيذ هذا الاستدعاء من الخادم الخاص بك. لا تكشف عن مفاتيح API السرية في كود جانب العميل.
:::

## المعاملات

**cURL**

```bash title="cURL"
curl -X GET "https://api.stripe.com/v1/payment_intents?limit=3&customer=cus_9921" \
  -u "sk_test_51Mz0...:"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const paymentIntents = await stripe.paymentIntents.list({
  limit: 3,
  customer: 'cus_9921',
});

console.log(`Fetched ${paymentIntents.data.length} records`);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

payment_intents = stripe.PaymentIntent.list(
    limit=3,
    customer="cus_9921",
)

print(f"Fetched {len(payment_intents.data)} records")
```

## المعلمات

### معلمات الاستعلام

| المعلمة | النوع | إلزامي | الوصف |
|-----------|------|----------|-------------|
| `limit` | عدد صحيح | اختياري | عدد الكائنات المراد إرجاعها، يتراوح بين 1 و100. القيمة الافتراضية هي 10. |
| `starting_after` | نص | اختياري | مؤشر الماوس. قم بتمرير معرف الكائن للحصول على الجزء التالي من النتائج الذي تم إنشاؤه قبل هذا السجل. |
| `ending_before` | نص | اختياري | مؤشر الماوس. قم بتمرير معرف الكائن للحصول على الجزء السابق من النتائج. |
| `customer` | نص | اختياري | فلتر النتائج لإرجاع فقط النوايا الدفعية (PaymentIntents) المرتبطة بمعرف عميل معين. |
| `created` | كائن | اختياري | فلتر النتائج باستخدام خواتم زمنية يونكس باستخدام عوامل مقارنة مثل `created[gte]=1690000000`. |
| `expand[]` | مصفوفة من النصوص | اختياري | يقوم بتوسيع الخصائص المتداخلة لكل عنصر مُرجع، مثل `expand[]=data.latest_charge`. |

## الاستجابات

| الكود | الحالة (Status) | الوصف (Description) |
|------|--------|-------------|
| `200` | OK | يُرجع قائمة مقسمة إلى صفحات من النوايا الدفعية (PaymentIntents). |
| `400` | طلب غير صحيح (Bad Request) | خطأ في التحقق من المعاملات، مثل تحديد حد أكبر من 100. |
| `401` | غير مصرح به (Unauthorized) | مفتاح سري غير موجود أو منتهي الصلاحية. |

### مثال على الاستجابة

`200: OK`

```json title="Response"
{
  "object": "list",
  "data": [
    {
      "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
      "object": "payment_intent",
      "amount": 2120,
      "amount_received": 2120,
      "currency": "usd",
      "customer": "cus_9921",
      "status": "succeeded",
      "created": 1754447247
    }
  ],
  "has_more": false,
  "url": "/v1/payment_intents"
}
```

### خصائص الاستجابة

| الخاصية (Attribute) | النوع (Type) | الوصف (Description) |
|-----------|------|-------------|
| `object` | نص (string) | معرف ثابت؛ يُرجع دائمًا قيمة `list`. |
| `data` | مصفوفة من الكائنات (array of objects) | مصفوفة تحتوي على كائنات من نوع PaymentIntent تتطابق مع معايير الاستعلام الخاصة بك. |
| `has_more` | قيمة منطقية (boolean) | تُعيّن إلى `true` إذا كانت هناك سجلات إضافية خارج نطاق النافذة الحالية. |
| `url` | نص (string) | عنوان المورد النسبي للمجموعة المطلوبة. |

## استجابات الأخطاء

| HTTP الحالة | نوع الخطأ | الكود | الحل |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `parameter_invalid_integer` | يتم تمرير قيمة `limit` كعدد صحيح بين 1 و100. |

`400: Bad Request`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "param": "limit",
    "message": "Limit must be a number between 1 and 100"
  }
}
```

## آلية التصفح التدريجي

تستخدم خدمة Stripe آلية تصفح تدريجي تعتمد على المؤشر (cursor) باستخدام القيم `starting_after` و`ending_before` بدلاً من أرقام الصفحات أو المعاملات التفاضلية. للتصفح للأمام:
1. قم بطلبك الأولي باستخدام `limit=100`.
2. إذا كانت قيمة `has_more` تساوي قيمة `true`، فقرأ المحتوى الموجود في العنصر الأخير من المصفوفة `data` (المشار إليه بـ `id`).
3. اتصل بنقطة النهاية مرة أخرى مع تمرير القيمة `starting_after=<last_id>`.

## نقاط النهاية ومفاهيم ذات صلة

- [إنشاء كائن PaymentIntent](https://pvega62.github.io/software/ar/docs/stripe-api/payment-intent/create-payment-intent.md). بدء عمليات الدفع.
- [مفهوم التصفح الصفحي](https://pvega62.github.io/software/ar/docs/stripe-api/concepts/pagination.md): استكشاف متعمق لدلالات المؤشر (cursor) وقواعد التصفية.
- [البحث عن PaymentIntents](https://pvega62.github.io/software/ar/docs/stripe-api/payment-intent/search-payment-intents.md): تنفيذ استعلامات بحث منظمة على طراز Lucene في السجلات التاريخية.
