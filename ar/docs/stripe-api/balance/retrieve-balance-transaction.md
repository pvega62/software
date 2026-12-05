# استرجاع تفاصيل معاملة رصيد

> فحص المبالغ الإجمالية، تفاصيل رسوم المعالجة، والمبالغ الصافية لكل حدث محاسبي فردي.

تسترجع نقطة النهاية هذه سجل معاملة رصيد بواسطة المعرّف. تسجل كل معاملة رصيد الحركة المالية الدقيقة لعملية شحن أو استرداد أو دفع أو نزاع، ولا يتغير السجل بعد إنشائه. وعندما تتغير حالة عملية شحن أو يكتمل استرداد، تنشئ منصة Stripe سجلاً جديداً بدلاً من تعديل السجل القديم.

GET `https://api.stripe.com/v1/balance_transactions/{id}`

:::note[ثبات دفتر الأستاذ]
لا تتغير معاملة الرصيد أبدًا بعد أن تقوم Stripe بإنشائها. وعندما تتغير حالة عملية تحصيل أو تكتمل عملية استرداد، تقوم Stripe بإنشاء معاملة رصيد جديدة بدلاً من تعديل المعاملة القديمة.

:::

## أمثلة

**cURL**

```bash title="cURL"
curl -X GET https://api.stripe.com/v1/balance_transactions/txn_1NirD82eZvKYlo2CIvbtLWuY \
  -u "sk_test_51Mz0...:"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const txn = await stripe.balanceTransactions.retrieve(
  'txn_1NirD82eZvKYlo2CIvbtLWuY'
);
console.log(`Net amount: ${txn.net} ${txn.currency}`);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

txn = stripe.BalanceTransaction.retrieve("txn_1NirD82eZvKYlo2CIvbtLWuY")
print(f"Net amount: {txn.net} {txn.currency}")
```

## المعاملات

### متغيرات المسار

| المعلمة | النوع | إلزامي | الوصف |
|-----------|------|----------|-------------|
| `id` | نص | إلزامي | معرف المعاملة المتعلقة بالرصيد، يبدأ بالرمز `txn_`. |

### معاملات الاستعلام

| المعلمة | النوع | إلزامي | الوصف |
|-----------|------|----------|-------------|
| `expand[]` | مصفوفة من السلاسل النصية | اختياري | يقوم بتوسيع الكائنات ذات الصلة داخل النتيجة؛ يدعم استخدام `expand[]=source` لإرجاع كائن الشحن أو الاسترداد الكامل. |

## الاستجابات

| الكود | الحالة | الوصف |
|------|--------|-------------|
| `200` | موافق | يعيد كائن معاملة الرصيد. |
| `400` | طلب غير صالح | أرسل العميل معرّف معاملة مشوّهًا أو معامل `expand` غير صالح. |
| `401` | غير مصرح به | المفتاح السري مفقود أو منتهي الصلاحية. |
| `404` | غير موجود | لا يوجد معرّف معاملة مطابق في الحساب. |

### مثال على الاستجابة

`200: OK`

```json title="استجابة"
{
  "id": "txn_1NirD82eZvKYlo2CIvbtLWuY",
  "object": "balance_transaction",
  "amount": 2120,
  "available_on": 1693028800,
  "created": 1692942400,
  "currency": "usd",
  "description": "Payment for invoice inv_9921",
  "exchange_rate": null,
  "fee": 91,
  "fee_details": [
    {
      "amount": 91,
      "application": null,
      "currency": "usd",
      "description": "Stripe processing fees",
      "type": "stripe_fee"
    }
  ],
  "net": 2029,
  "reporting_category": "charge",
  "source": "ch_1NirD82eZvKYlo2CIvbtLWuY",
  "status": "available",
  "type": "charge"
}
```

### خصائص الاستجابة

| الخاصية | النوع | الوصف |
|-----------|------|-------------|
| `id` | نص | معرف فريد لسجل المعاملة، مسبوق بـ `txn_`. |
| `object` | نص | معرف ثابت؛ يُرجع دائمًا قيمة `balance_transaction`. |
| `amount` | عدد صحيح | المبلغ الإجمالي للمعاملة بأصغر وحدة نقدية؛ الأرقام الموجبة تمثل الأموال الواردة، والأرقام السالبة تمثل الاستردادات أو المدفوعات. |
| `available_on` | توقيت | توقيت من نظام يونكس الذي يشير إلى موعد توافر الأموال للدفع. |
| `created` | توقيت | توقيت من نظام يونكس الذي يشير إلى موعد إنشاء حدث المعاملة بواسطة خدمة Stripe. |
| `currency` | سلسلة نصية | رمز عملة مكون من ثلاثة أحرف بأحرف صغيرة، مثل `usd`. |
| `fee` | عدد صحيح | إجمالي رسوم المعالجة التي تخصمها خدمة Stripe، بأصغر وحدة نقدية. |
| `fee_details` | مصفوفة من الكائنات | تفاصيل تفصيلية للمصاريف، تشمل نسب المعالجة الخاصة بخدمة Stripe ورسوم التطبيق. |
| `net` | عدد صحيح | التأثير الصافي للمعاملة، حسب الفرق بين `amount` و`fee`. |
| `reporting_category` | نص | فئة تصنيفية للمعاملة، تشمل `charge` أو `refund` أو `payout`. |
| `source` | نص | معرف المورد الأصلي للمعاملة (`ch_`، `re_`، `po_`)؛ يمكن توسيع هذا المعرف لعرض المعلومات الكاملة عن الكائن. |
| `status` | نص | حالة التسوية؛ القيم هي `available` أو `pending`. |

## استجابات الأخطاء

| HTTP الحالة | نوع الخطأ | الكود | الحل |
|-------------|------------|------|------------|
| `404` | `invalid_request_error` | `resource_missing` | التحقق من وجود الهوية `txn_` في بيئتك الحالية (وضع التشغيل الحي مقابل وضع الاختبار). |

`404: Not Found`

```json title="استجابة"
{
  "error": {
    "type": "invalid_request_error",
    "code": "resource_missing",
    "message": "No such balance transaction: txn_invalid9999",
    "param": "id"
  }
}
```

## خاصية التكرارية والمطابقة

- لا تنطبق خاصية التكرارية على عمليات القراءة.
- بالنسبة لمطابقة البيانات المالية، احسب إجمالي المبالغ المستحقة الدفع عن طريق جمع قيم `net` لجميع المعاملات، بدلاً من تتبع التكاليف مباشرةً.

## نقاط النهاية ذات الصلة

- [استرجاع الرصيد](https://pvega62.github.io/software/ar/docs/stripe-api/balance/obtain-balance.md): عرض المبالغ النقدية المستحقة الدفع والمعلقة.
- [مفهوم تدفق الأموال](https://pvega62.github.io/software/ar/docs/stripe-api/concepts/money-flow.md): تفاصيل حساب الرسوم وجداول زمنية للتسويات.
