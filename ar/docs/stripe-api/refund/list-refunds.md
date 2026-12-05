# قائمة بجميع عمليات الاسترداد

> استرجاع مجموعة من عمليات الاسترداد التاريخية مصفاة حسب نوع الرسوم أو نية الدفع (PaymentIntent).

يعيد قائمة بجميع عمليات الاسترداد الصادرة على حسابك، مقسمة إلى صفحات بالمؤشر ومرتبة حسب تاريخ الإنشاء تنازليًا.

GET `https://api.stripe.com/v1/refunds`

:::note[الأمان]
قم بتنفيذ هذا الاستدعاء من الخادم الخاص بك. تجنب الكشف عن مفاتيح API السرية في كود جانب العميل.

:::

## أمثلة

**cURL**

```bash title="cURL"
curl -X GET "https://api.stripe.com/v1/refunds?limit=3&charge=ch_1NirD82eZvKYlo2CIvbtLWuY" \
  -u "sk_test_51Mz0...:"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const refunds = await stripe.refunds.list({
  limit: 3,
  charge: 'ch_1NirD82eZvKYlo2CIvbtLWuY',
});

console.log(`Fetched ${refunds.data.length} refund records`);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

refunds = stripe.Refund.list(
    limit=3,
    charge="ch_1NirD82eZvKYlo2CIvbtLWuY",
)

print(f"Fetched {len(refunds.data)} refund records")
```

## المعاملات

### معاملات الاستعلام

| المعلمة | النوع | إلزامي | الوصف |
|-----------|------|----------|-------------|
| `limit` | سلسلة نصية | اختياري | معرف العنصر لاسترجاع مجموعة سابقة من السجلات. |
| `starting_after` | نص | اختياري | مؤشر الماوس. قم بتمرير معرف الكائن (`re_123`) للحصول على الجزء التالي من السجلات. |
| `ending_before` | نص | اختياري | مؤشر الماوس. قم بتمرير معرف الكائن (`re_123`) للحصول على الجزء السابق من السجلات. |
| `charge` | نص | اختياري | تصفية المبالغ المستردة لتلك المصروفة ضد معرف رسوم محدد (`ch_123`). |
| `payment_intent` | نص | اختياري | تصفية المبالغ المستردة لتلك الصادرة استنادًا إلى نية دفع محددة (`pi_123`). |
| `created` | كائن | اختياري | تصفية حسب التوقيت الزمني لنظام يونكس باستخدام عوامل مقارنة مثل `created[gte]=1690000000`. |
| `expand[]` | مصفوفة من السلاسل النصية | اختياري | يقوم بتوسيع الخصائص المتداخلة (nested attributes) لكل عنصر مُرجع، مثل `expand[]=data.balance_transaction`. |

## الاستجابات

| الكود | الحالة | الوصف |
|------|--------|-------------|
| `200` | غير مصرح به | مفتاح الواجهة البرمجية السري غير موجود أو منتهي الصلاحية. |
| `400` | طلب خاطئ | فشل في التحقق من صحة المعاملات (مثل تحديد حد غير صحيح). |
| `401` | غير مصرح به | المفتاح السري مفقود أو منتهي الصلاحية. |

### مثال على الاستجابة

`200: OK` نقطة النهاية

```json title="استجابة"
{
  "object": "list",
  "data": [
    {
      "id": "re_1Nispe2eZvKYlo2Cd31jOCgZ",
      "object": "refund",
      "amount": 2120,
      "balance_transaction": "txn_1Nispe2eZvKYlo2CYezqFhEx",
      "charge": "ch_1NirD82eZvKYlo2CIvbtLWuY",
      "created": 1692942318,
      "currency": "usd",
      "payment_intent": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
      "reason": "requested_by_customer",
      "status": "succeeded"
    }
  ],
  "has_more": false,
  "url": "/v1/refunds"
}
```

### خصائص الاستجابة

| الخاصية | النوع | الوصف |
|-----------|------|-------------|
| `object` | نص | معرف ثابت؛ يُرجع دائمًا قيمة `list`. |
| `data` | مصفوفة من الكائنات | مصفوفة تحتوي على كائنات استرداد تتطابق مع معايير الاستعلام الخاصة بك. |
| `has_more` | قيمة منطقية (boolean) | تُعيّن إلى `true` إذا كانت هناك سجلات إضافية خارج نطاق النافذة الحالية. |
| `url` | نص | عنوان المورد النسبي للمجموعة المطلوبة. |

## استجابات الأخطاء

| HTTP الحالة | نوع الخطأ | الكود | الحل |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `parameter_invalid_integer` | يتم تمرير قيمة `limit` كعدد صحيح بين 1 و100. |

`400: Bad Request` نقطة النهاية

```json title="استجابة"
{
  "error": {
    "type": "invalid_request_error",
    "param": "limit",
    "message": "Limit must be a number between 1 and 100"
  }
}
```

## المنافذ والمفاهيم ذات الصلة

- [إنشاء استرداد](https://pvega62.github.io/software/ar/docs/stripe-api/refund/create-refund.md): إصدار استردادات كاملة أو جزئية للعملاء.
- [طلب استرداد المبلغ](https://pvega62.github.io/software/ar/docs/stripe-api/refund/retrieve-refund.md). عرض تفاصيل التتبع وأرقام المرجعية الخاصة بكل طلب استرداد.
- [مفهوم التصفح التدريجي](https://pvega62.github.io/software/ar/docs/stripe-api/concepts/pagination.md): دليل لاستخدام `starting_after` في تحريك المؤشر.
