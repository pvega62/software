# تحديث استرداد المبلغ

> تحديث البيانات الوصفية من نوع مفتاح-قيمة المخصصة المرتبطة بسجل الاسترداد الحالي.

يمكنك تحديث هذه البيانات في أي وقت، لكن لا يمكن تغيير مبلغ الاسترداد أو تفاصيل بطاقة الوجهة.

POST `https://api.stripe.com/v1/refunds/{id}`

:::note[بيانات مالية غير قابلة للتغيير]

يمكنك تحديث قيمة المبلغ المسترد (`metadata`) في أي وقت. لا يمكنك تغيير مبلغ المبلغ المسترد أو تفاصيل البطاقة المستخدمة للدفع.

:::

## المعاملات

**cURL**

```bash title="cURL"
curl -X POST https://api.stripe.com/v1/refunds/re_1Nispe2eZvKYlo2Cd31jOCgZ \
  -u "sk_test_51Mz0...:" \
  -H "Idempotency-Key: refund_meta_ticket_8821" \
  -d "metadata[internal_support_ticket]=ticket_8821" \
  -d "metadata[approved_by]=ops_manager_2"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const refund = await stripe.refunds.update(
  're_1Nispe2eZvKYlo2Cd31jOCgZ',
  {
    metadata: {
      internal_support_ticket: 'ticket_8821',
      approved_by: 'ops_manager_2',
    },
  },
  {
    idempotencyKey: 'refund_meta_ticket_8821',
  }
);

console.log('Updated metadata:', refund.metadata);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

refund = stripe.Refund.modify(
    "re_1Nispe2eZvKYlo2Cd31jOCgZ",
    metadata={
        "internal_support_ticket": "ticket_8821",
        "approved_by": "ops_manager_2",
    },
    idempotency_key="refund_meta_ticket_8821",
)

print(f"Updated metadata: {refund.metadata}")
```

## المعلمات

### متغيرات المسار

| المعلمة | النوع | إلزامي | الوصف |
|-----------|------|----------|-------------|
| `id` | نص | إلزامي | معرف فريد للإرجاع، مسبوق بـ `re_`. |

### معلمات الرأس

| المعلمة | النوع | إلزامي | الوصف |
|-----------|------|----------|-------------|
| `Idempotency-Key` | سلسلة | موصى به | مفتاح يُنشئه العميل ويضمن أمان عملية التحديث المعاد تنفيذها. تقوم Stripe بإعادة تشغيل الاستجابة المخزنة لمدة 24 ساعة عندما يتطابق المفتاح مع نص الطلب. |

### معلمات الجسم

| المعلمة | النوع | إلزامي | الوصف |
|-----------|------|----------|-------------|
| `metadata` | كائن | اختياري | أزواج مفتاح-قيمة للاستخدام الداخلي؛ تعيين قيمة فارغة (`""`) لمفتاح معين يؤدي إلى حذف ذلك المفتاح. الحد الأقصى لعدد المفاتيح هو 50. |
| `expand[]` | مصفوفة من السلاسل النصية | اختياري | يحدد الخصائص المتداخلة (المغلفة) في الكائن المُرجع لتوسيعها داخل النص. |

## الردود

| الرمز | الحالة | الوصف |
|------|--------|-------------|
| `200` | موافق | يعيد كائن الاسترداد المحدث. |
| `400` | طلب خاطئ | فشلت عملية التحقق من صحة المعاملات عندما تجاوزت مفاتيح البيانات الوصفية حدود عدد الأحرف. |
| `400` | طلب خاطئ (Bad Request) | تم إعادة استخدام رد من نوع `Idempotency-Key` مع جسم طلب مختلف. |
| `401` | غير مصرح به | المفتاح السري مفقود أو منتهي الصلاحية. |
| `404` | لم يتم العثور على السجل | لا يجد Stripe أي سجل للرد. |
| `409` | تعارض | هناك طلب بنفس الرقم `Idempotency-Key` لا يزال قيد المعالجة. |

### مثال على الاستجابة

`200: OK`

```json title="Response"
{
  "id": "re_1Nispe2eZvKYlo2Cd31jOCgZ",
  "object": "refund",
  "amount": 2120,
  "balance_transaction": "txn_1Nispe2eZvKYlo2CYezqFhEx",
  "charge": "ch_1NirD82eZvKYlo2CIvbtLWuY",
  "created": 1692942318,
  "currency": "usd",
  "metadata": {
    "internal_support_ticket": "ticket_8821",
    "approved_by": "ops_manager_2"
  },
  "payment_intent": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
  "reason": "requested_by_customer",
  "status": "succeeded"
}
```

### خصائص الاستجابة

| الخاصية | النوع | الوصف |
|-----------|------|-------------|
| `id` | نص | معرف فريد للرد، مسبوق بـ `re_`. |
| `object` | نص | معرف ثابت؛ يُرجع دائمًا قيمة `refund`. |
| `amount` | عدد صحيح | المبلغ المردود بالكامل بوحدة العملة الأصغر. |
| `metadata` | كائن | أزواج من الكلمات والقيم مخزنة في هذا السجل. |
| `status` | نص | حالة التسوية؛ القيم الممكنة هي `pending`, `requires_action`, `succeeded`, `failed`, أو `canceled`. |

## استجابات الأخطاء

| HTTP الحالة | نوع الخطأ | الكود | الحل |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `metadata_key_too_long` | يجب ألا تتجاوز أسماء مفاتيح البيانات 40 حرفًا. |
| `404` | `invalid_request_error` | `resource_missing` | تحقق من وجود معرف الرد في البيئة الحالية. |
| `400` | `idempotency_error` | لا يوجد معلومات إضافية. تنص الرسالة على أن المفتاح ينتمي إلى مجموعة معاملات مختلفة. | يجب إعادة استخدام نفس المفتاح فقط لنفس البيانات؛ أي تغيير في البيانات يتطلب مفتاحًا جديدًا. |
| `409` | `idempotency_error` | لا شيء متاح حاليًا. تشير الرسالة إلى أن الطلب قيد المعالجة. | انتظر حتى ينتهي الطلب السابق، ثم اقرأ نتيجته. |

`400: Bad Request`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "code": "metadata_key_too_long",
    "message": "Metadata keys can be at most 40 characters.",
    "param": "metadata"
  }
}
```

## خاصية التكرار

قد يبدو إعادة المحاولة آمنة، لكنها قد تؤدي إلى تكرار العملية أو تغيير البيانات.

- انقطاع الاتصال قد يخفي نتيجة العملية، وإعادة المحاولة قد تؤدي إلى تغيير البيانات بشكل غير متوقع.
- انتهاء الوقت في نهاية الشبكة قد يؤدي إلى تنفيذ طلبين ببيانات مختلفة؛ الطلب الأحدث قد يغير البيانات السابقة، ولا يمكن معرفة أي البيانات كانت صحيحة.

أرسل رسالة `Idempotency-Key` مع كل عملية تحديث؛ يقوم Stripe بتخزين الاستجابة لمدة 24 ساعة، ثم يعيدها عندما يتطابق المفتاح والمحتوى المرسل. يجب إنشاء مفتاح جديد لكل تغيير مقترح، مثل `refund_meta_ticket_8821`؛ قيمة البيانات الجديدة تتطلب مفتاحًا جديدًا.

يُرجع المنفذ النهائي رسالة `409 Conflict` طالما كان هناك طلب سابق باستخدام نفس المفتاح قيد التنفيذ؛ انتظر اكتمال ذلك الطلب قبل قراءة النتيجة. عند إعادة استخدام نفس المفتاح مع محتوى مختلف، سيُرجع المنفذ رسالة `400` مع قيمة `idempotency_error`، لأن الاستجابة المخزنة لم تعد تعكس ما طلبته.

## المنافذ والمفاهيم ذات الصلة

- [استرداد المبلغ](https://pvega62.github.io/software/ar/docs/stripe-api/refund/retrieve-refund.md): تفقد تفاصيل متابعة عملية الاسترداد لحالات الاسترداد القائمة.
- [إنشاء استرداد](https://pvega62.github.io/software/ar/docs/stripe-api/refund/create-refund.md): بدء عملية استرداد جديدة للعميل.
- [التوسعة والبيانات الوصفية](https://pvega62.github.io/software/ar/docs/stripe-api/concepts/expansion.md): فهم حدود الحجم وترميز الأحرف لحقول البيانات الوصفية.
