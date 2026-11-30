# استرداد المبلغ المدفوع

> فحص حالة التسوية، تفاصيل البطاقة المستخدمة في الاسترداد، وأرقام المرجع الخاصة بجهة الاسترداد.

يسترد تفاصيل عملية استرداد أموال موجودة باستخدام معرّفها الفريد.

GET `https://api.stripe.com/v1/refunds/{id}`

:::note[تتبع شبكة البطاقات]

عند استرداد مبالغ الدفع بواسطة البطاقة الائتمانية، تحقق من قيمة `destination_details.card.reference` للحصول على رقم المرجع الخاص بالمؤسسة المصدرة للبطاقة (Acquirer Reference Number – ARN). يمكن للعملاء تقديم هذا الرقم إلى بنوكهم لتتبع عملية الاسترداد في حال تأخرت الأموال عن الفترة القياسية المحددة بخمسة إلى عشر يومًا.

:::

## أمثلة

**cURL**

```bash title="cURL"
curl -X GET https://api.stripe.com/v1/refunds/re_1Nispe2eZvKYlo2Cd31jOCgZ \
  -u "sk_test_51Mz0...:"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const refund = await stripe.refunds.retrieve(
  're_1Nispe2eZvKYlo2Cd31jOCgZ'
);
console.log('Refund status:', refund.status);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

refund = stripe.Refund.retrieve("re_1Nispe2eZvKYlo2Cd31jOCgZ")
print(f"Refund status: {refund.status}")
```

## المعلمات

### متغيرات المسار

| المعلمة | النوع | إلزامي | الوصف |
|-----------|------|----------|-------------|
| `id` | نص | إلزامي | معرف فريد للإسترداد، مسبوق بـ `re_`. |

### معلمات الاستعلام

| المعلمة | النوع | إلزامي | الوصف |
|-----------|------|----------|-------------|
| `expand[]` | مصفوفة من السلاسل النصية | اختياري | يقوم بعرض الموارد ذات الصلة داخل النص نفسه. يدعم استخدام `expand[]=payment_intent` و`expand[]=balance_transaction`. |

## الردود

| الكود | الحالة | الوصف |
|------|--------|-------------|
| `200` | موافق | يُرجع كائن الاسترداد المطلوب. |
| `401` | غير مصرح به | المفتاح السري مفقود أو منتهي الصلاحية. |
| `404` | لم يتم العثور على المطلوب | لا يجد برنامج Stripe أي سجل للاسترداد مطابق. |

### مثال على الرد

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
  "destination_details": {
    "card": {
      "reference": "12345678901234567890123",
      "reference_status": "available",
      "reference_type": "acquirer_reference_number",
      "type": "refund"
    },
    "type": "card"
  },
  "metadata": {},
  "payment_intent": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
  "reason": "requested_by_customer",
  "status": "succeeded"
}
```

### سمات الاستجابة

| الخاصية | النوع | الوصف |
|-----------|------|-------------|
| `id` | سلسلة نصية | معرف فريد للمبلغ المسترد، مسبوق بـ `re_`. |
| `object` | نص | معرف ثابت؛ يُرجع دائمًا قيمة `refund`. |
| `amount` | عدد صحيح | المبلغ الإجمالي المسترد بوحدة العملة الأصغر. |
| `balance_transaction` | نص | معرف سجل المعاملة المنشأ في دفتر حساباتك؛ قابل للتوسيع. |
| `charge` | نص | معرف الرسوم المستردة. |
| `destination_details` | كائن | تفاصيل حول كيفية توجيه Stripe للأموال؛ بالنسبة للاستردادات عبر البطاقات، يحتوي على حالة الإشارة، نوع الشبكة، والـ ARN. |
| `payment_intent` | نص | معرف نية الدفع المرتبطة. |
| `status` | نص | حالة التسوية؛ القيم الممكنة هي `pending`، `requires_action`، `succeeded`، `failed`، أو `canceled`. |

## ردود الخطأ

| HTTP الحالة | نوع الخطأ | الكود | الحل |
|-------------|------------|------|------------|
| `404` | `invalid_request_error` | `resource_missing` | التحقق من وجود معرف الاسترداد في البيئة الحالية. |

`404: Not Found`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "code": "resource_missing",
    "message": "No such refund: re_missing9921",
    "param": "id"
  }
}
```

## نقاط النهاية والمفاهيم ذات الصلة

- [إنشاء استرداد](https://pvega62.github.io/software/ar/docs/stripe-api/refund/create-refund.md): بدء عملية استرداد كاملة أو جزئية.
- [تحديث استرداد](https://pvega62.github.io/software/ar/docs/stripe-api/refund/update-refund.md): تعديل بيانات الوصف لسجلات الاسترداد القائمة.
- [عرض قوائم الاستردادات](https://pvega62.github.io/software/ar/docs/stripe-api/refund/list-refunds.md): عرض سجلات الاستردادات التاريخية.
