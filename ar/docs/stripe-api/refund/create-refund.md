# إنشاء استرداد

> بدء عملية استرداد كامل أو جزئي لمعاملة دفع تمت الموافقة عليها.

يصدر استردادًا كاملًا أو جزئيًا لعملية تحصيل أو PaymentIntent تم تأكيده. يعيد الأموال المسوّاة إلى طريقة دفع العميل الأصلية بعملة المعاملة.

POST `https://api.stripe.com/v1/refunds`

:::note[حدود الرصيد]

لا يمكن استرداد أكثر من الرصيد غير المسترد من المعاملة. ترفض خدمة Stripe طلبات الاسترداد للمعاملات التي تم استردادها بالفعل بالكامل، كما ترفض الطلبات التي تتجاوز الرصيد المتبقي.

:::

## أمثلة

**cURL**

```bash title="cURL"
curl -X POST https://api.stripe.com/v1/refunds \
  -u "sk_test_51Mz0...:" \
  -H "Idempotency-Key: refund_ord_9921_full" \
  -d "payment_intent=pi_3Rsx4dDtWMrPDtgt0mUrePJ9" \
  -d "amount=2120" \
  -d "reason=requested_by_customer"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const refund = await stripe.refunds.create(
  {
    payment_intent: 'pi_3Rsx4dDtWMrPDtgt0mUrePJ9',
    amount: 2120,
    reason: 'requested_by_customer',
  },
  {
    idempotencyKey: 'refund_ord_9921_full',
  }
);

console.log('Refund status:', refund.status);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

refund = stripe.Refund.create(
    payment_intent="pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
    amount=2120,
    reason="requested_by_customer",
    idempotency_key="refund_ord_9921_full",
)

print(f"Refund status: {refund.status}")
```

## المعاملات

### معاملات الجسم

| المعلمة | النوع | إلزامي | الوصف |
|-----------|------|----------|-------------|
| `payment_intent` | نص | شرطي | معرف لنية الدفع (PaymentIntent) لإجراء عملية استرداد؛ يجب توفير إما `payment_intent` أو `charge`. |
| `charge` | نص | شرطي | معرف الرسوم المراد استردادها (`ch_123`). قم بتوفير إما `payment_intent` أو `charge`. |
| `amount` | عدد صحيح | اختياري | مبلغ الاسترداد بأصغر وحدة نقدية، مثل “2120” لمبلغ 21.20 دولار. يمكن تجاهل هذا المعامل لاسترداد كامل رصيد الفاتورة المتبقي. |
| `reason` | نص | اختياري | رمز السبب. القيم المسموحة هي `duplicate`، `fraudulent`، أو `requested_by_customer`. اختيار `fraudulent` يضيف طريقة الدفع إلى قائمة كتل Radar الخاصة بك. |
| `metadata` | كائن | اختياري | أزواج مفتاح-قيمة للاستخدام في الحسابات الداخلية. يمكن تضمين ما يصل إلى 50 مفتاحًا، ويجب ألا يتجاوز طول كل مفتاح 40 حرفًا. |
| `refund_application_fee` | منطقي (boolean) | اختياري | عندما يكون القيمة `true`، يتم استرداد رسوم تطبيق المنصة بشكل متناسب إلى الحساب المتصل. |
| `reverse_transfer` | منطقي (boolean) | اختياري | عندما يكون قيمة `true` صحيحة (true)، يتم استرداد الأموال المحولة من الحساب المتصل بنسبة تتناسب مع مبلغ الاسترداد. |
| `expand[]` | مصفوفة من السلاسل النصية | اختياري | يقوم بتوسيع الخصائص المتداخلة (المغلفة) في الكائن المُرجع، مثل `expand[]=balance_transaction`. |

## الاستجابات

| الكود | الحالة | الوصف |
|------|--------|-------------|
| `200` | موافق | يعيد كائن الاسترداد المنشأ بقيمة `status: "succeeded"` أو `"pending"`. |
| `400` | طلب خاطئ | فشلت عملية التحقق من صحة المعاملات عندما تجاوز مبلغ الاسترداد الرصيد المتبقي. |
| `401` | غير مصرح به | المفتاح السري مفقود أو منتهي الصلاحية. |
| `409` | نزاع | نزاع في خصائص “التكرار الذاتي” (Idempotency) ناتج عن محاولة استرداد متزامنة. |

### مثال على الاستجابة

`200: OK` نقطة النهاية

```json title="استجابة"
{
  "id": "re_1Nispe2eZvKYlo2Cd31jOCgZ",
  "object": "refund",
  "amount": 2120,
  "balance_transaction": "txn_1Nispe2eZvKYlo2CYezqFhEx",
  "charge": "ch_1NirD82eZvKYlo2CIvbtLWuY",
  "created": 1692942318,
  "currency": "usd",
  "metadata": {},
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
| `balance_transaction` | نص | معرف سجل المعاملة المتعلقة بتحريك الأموال؛ قابل للتوسيع. |
| `charge` | نص | معرف الرسوم التي تم استردادها. |
| `payment_intent` | نص | معرف نية الدفع التي تم استردادها. |
| `reason` | نص | رمز السبب المقدم عند إنشاء الطلب أو `null`. |
| `status` | نص | حالة التسوية؛ القيم الممكنة هي `pending`، `requires_action`، `succeeded`، `failed`، أو `canceled`. |

## استجابات الأخطاء

| HTTP الحالة | نوع الخطأ | الكود | الحل |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `charge_already_refunded` | تحقق من حالة الرسوم في قاعدة البيانات المحلية؛ رصيد الرسوم يساوي صفرًا بالفعل. |
| `400` | `invalid_request_error` | `amount_too_large` | حدد مبلغًا أقل أو يساوي رصيد الرسوم غير المرتد. |

`400: Bad Request` نقطة النهاية

```json title="استجابة"
{
  "error": {
    "type": "invalid_request_error",
    "code": "charge_already_refunded",
    "message": "The charge you are attempting to refund has already been refunded."
  }
}
```

## خاصية التكرار ومزامنة الويبهوك

يجب دائمًا تضمين رأس الطلب (`Idempotency-Key`) عند بدء عملية الاسترداد؛ إذا انقطع الاتصال بالشبكة قبل أن يتلقى العميل استجابة برقم 200، أعد إرسال الطلب نفسه. تضمن خدمة Stripe عدم إصدار استردادات مكررة لنفس المعاملات خلال فترة 24 ساعة. استمع إلى إشارات الويبهوك (`charge.refunded`) لتحديث حالة الطلبات بشكل غير متزامن.

## المنافذ والمفاهيم ذات الصلة

- [قائمة عمليات الاسترداد](https://pvega62.github.io/software/ar/docs/stripe-api/refund/list-refunds.md): استرجاع بيانات عمليات الاسترداد التاريخية بشكل متدرج.
- [استرجاع معلومات استرداد معين](https://pvega62.github.io/software/ar/docs/stripe-api/refund/retrieve-refund.md): عرض أرقام التتبع وتفاصيل التسوية لعملية استرداد محددة.
- [مفهوم تدفق الأموال](https://pvega62.github.io/software/ar/docs/stripe-api/concepts/money-flow.md): مراجعة إجراءات الاحتفاظ بالرسوم وتعديلات الرصيد في حالات الاسترداد.
