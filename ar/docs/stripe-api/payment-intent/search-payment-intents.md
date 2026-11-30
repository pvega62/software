# البحث عن نوايا الدفع

> استخدم لغة استعلامات البحث الخاصة بـ Stripe للبحث في سجلات نوايا الدفع التاريخية.

استعلامات عن نوايا الدفع التاريخية (PaymentIntents) التي تتطابق مع شروط البحث المنظمة؛ يدعم المطابقة بين الحقول في مجالات المبلغ، العملة، العميل، الحالة، والبيانات الوصفية.

GET `https://api.stripe.com/v1/payment_intents/search`

:::warning[زمن استجابة الاتساق]

لا تستخدم واجهة برمجة التطبيقات (API) للبحث في عمليات تنفيذ الطلبات في الوقت الفعلي أو لتأكيد العمليات بعد إتمامها. فإن عملية فهرسة نتائج البحث تتم بشكل غير متزامن؛ حيث تظهر السجلات المنشأة حديثًا خلال دقيقة واحدة في ظروف التشغيل الطبيعية. أما أثناء حدوث مشاكل في المنصة، فقد يصل تأخير عملية الفهرسة إلى ساعة كاملة. في حالات الحاجة إلى توافق فوري في البيانات، استخدم نقطة النهاية [ListPaymentIntents](https://pvega62.github.io/software/ar/docs/stripe-api/payment-intent/list-payment-intents.md) أو أحداث الويبكوت (webhook events).

:::

## أمثلة

**cURL**

```bash title="cURL"
curl -G -X GET https://api.stripe.com/v1/payment_intents/search \
  -u "sk_test_51Mz0...:" \
  --data-urlencode "query=status:'succeeded' AND metadata['order_id']:'ord_9921'" \
  -d "limit=5"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const results = await stripe.paymentIntents.search({
  query: "status:'succeeded' AND metadata['order_id']:'ord_9921'",
  limit: 5,
});

console.log(`Matched ${results.data.length} payment intents`);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

results = stripe.PaymentIntent.search(
    query="status:'succeeded' AND metadata['order_id']:'ord_9921'",
    limit=5,
)

print(f"Matched {len(results.data)} payment intents")
```

## المعلمات

### معلمات الاستعلام

| المعلمة | النوع | إلزامي | الوصف |
|-----------|------|----------|-------------|
| `query` | نص | إلزامي | سلسلة استعلام البحث باستخدام صيغة بحث Stripe، مثل `status:'succeeded' AND amount>2000`. |
| `limit` | عدد صحيح | اختياري | عدد السجلات المراد إرجاعها في كل صفحة (بين 1 و100)؛ القيمة الافتراضية هي 10. |
| `page` | سلسلة نصية | اختياري | مؤشر التصفح (Pagination cursor)؛ يجب توفير الرمز `next_page` الذي يتم إرجاعه في الاستجابة السابقة للحصول على الجزء التالي من البيانات. |
| `expand[]` | مصفوفة من السلاسل النصية | اختياري | يُستخدم لتوسيع الخصائص المتداخلة في الكائنات المطابقة، مثل `expand[]=data.customer`. |

## الردود

| الكود | الحالة (Status) | الوصف (Description) |
|------|--------|-------------|
| `200` | OK | يُرجع السجلات المطابقة لعملية البحث بالإضافة إلى رموز التصفح. |
| `400` | طلب غير صحيح (Bad Request) | يحتوي استعلام البحث على خطأ في الصيغة أو يحتوي على فلتر غير مدعوم. |
| `401` | غير مصرح به (Unauthorized) | مفتاح سري غير موجود أو منتهي الصلاحية. |

### مثال على الاستجابة

`200: OK`

```json title="Response"
{
  "object": "search_result",
  "data": [
    {
      "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
      "object": "payment_intent",
      "amount": 2120,
      "amount_received": 2120,
      "currency": "usd",
      "customer": "cus_9921",
      "metadata": {
        "order_id": "ord_9921"
      },
      "status": "succeeded",
      "created": 1754447247
    }
  ],
  "has_more": false,
  "next_page": null,
  "total_count": 1,
  "url": "/v1/payment_intents/search"
}
```

### سمات الاستجابة

| الخاصية (Attribute) | النوع (Type) | الوصف (Description) |
|-----------|------|-------------|
| `object` | سلسلة نصية | معرف ثابت؛ يُرجع دائمًا قيمة `search_result`. |
| `data` | مصفوفة من الكائنات | كائنات من نوع PaymentIntent تتوافق مع استعلام البحث. |
| `has_more` | قيمة منطقية (boolean) | تُعيّن إلى `true` إذا كانت هناك سجلات إضافية مطابقة. |
| `next_page` | سلسلة نصية | رمز المؤشر (cursor token) الذي يتم تمريره إلى الدالة `page` في الاستدعاءات اللاحقة؛ يُرجع قيمة `null` عندما لا تتبقى صفحات إضافية. |
| `total_count` | عدد صحيح (integer) | العدد التقريبي للسجلات المطابقة. |
| `url` | سلسلة نصية | عنوان المورد النسبي (relative resource address). |

## استجابات الخطأ

| HTTP الحالة | نوع الخطأ | الكود | طريقة الحل |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `search_query_syntax_error` | التحقق من تطابق الاقتباسات، وعوامل المنطق (`AND`، `OR`، `NOT`)، وأسماء الحقول مع بيانات البحث. |

`400: Bad Request`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "code": "search_query_syntax_error",
    "message": "Malformed search query: unclosed quote at position 18",
    "param": "query"
  }
}
```

## قواعد ترقيم صفحات البحث

تختلف طريقة تصفح النتائج في هذا النظام عن نقاط النهاية القوائم القياسية في خدمة Stripe.
- لا تستخدم أبدًا رموز `starting_after` أو `ending_before` مع نقاط النهاية للبحث (search endpoints).
- اقرأ قيمة حقل `next_page` من الاستجابة؛ إذا كانت غير فارغة، قدمها مباشرة كـ `page=<next_page>`.
- تنتهي صلاحية رموز المؤشر (cursor tokens) بعد 30 دقيقة.

## نقاط النهاية والمفاهيم ذات الصلة

- [قائمة PaymentIntents](https://pvega62.github.io/software/ar/docs/stripe-api/payment-intent/list-payment-intents.md) – نقطة النهاية قياسية لعرض قائمة المؤشرات مع توافق بيانات فوري.
- [مفهوم التصفح التدريجي (Pagination)](https://pvega62.github.io/software/ar/docs/stripe-api/concepts/pagination.md) – قارن حركة المؤشر مع طريقة تصفح البيانات باستخدام رموز البحث.
