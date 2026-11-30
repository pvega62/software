# توسيع الكائنات المتداخلة

> استبدل معرف الكائن بالكائن المتداخل الكامل باستخدام دالة ‘expand’، وأضف معرفاتك الخاصة مع البيانات الوصفية.

تُرجع الاستجابة الكائنات ذات الصلة كمعرفات (IDs)، وليس ككائنات كاملة. يقوم المعامل `expand` بتبديل معرف الكائن المحدد بالكائن الفعلي، لذا فإن طلبًا واحدًا يُرجع البيانات بدلاً من ثلاثة كائنات.

## قراءة استجابة غير موسعة

```json
{
  "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
  "object": "payment_intent",
  "amount": 2120,
  "customer": "cus_QyJ8bT2vLk9mNp",
  "payment_method": "pm_1Rsx4dDtWMrPDtgt"
}
```

يحتوي حقل `customer` على معرف الكائن؛ إدخال هذا المعرف إلى `GET /v1/customers/{id}` يُرجع معلومات العميل، مما يتطلب طلبًا ثانيًا ورحلة بيانات إضافية.

## توسيع الحقل

قم بتمرير القيمة `expand[]` مع اسم الحقل؛ تقوم خدمة Stripe بإرجاع البيانات المطلوبة مباشرةً في النتيجة.

```bash
curl -s -G https://api.stripe.com/v1/payment_intents/pi_3Rsx4dDtWMrPDtgt0mUrePJ9 \
  -u "$STRIPE_SECRET_KEY:" \
  -d "expand[]=customer"
```

```json
{
  "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
  "object": "payment_intent",
  "customer": {
    "id": "cus_QyJ8bT2vLk9mNp",
    "object": "customer",
    "email": "ada@example.com",
    "created": 1735689600
  }
}
```

لا يختفي معرف الكائن؛ بل ينتقل إلى حقل `customer.id`، لذا يظل العميل الذي يقرأ فقط المعرفات قادرًا على العمل بعد إجراء عملية التوسيع.

## توسيع أكثر من مستوى واحد

تُستخدم علامة النقطة (“.”) للوصول إلى الكائنات المتداخلة؛ يُرجع حقل `payment_method.card` تفاصيل طريقة الدفع المتعلقة بالكائن.

```bash
curl -s -G https://api.stripe.com/v1/payment_intents/pi_3Rsx4dDtWMrPDtgt0mUrePJ9 \
  -u "$STRIPE_SECRET_KEY:" \
  -d "expand[]=customer" \
  -d "expand[]=payment_method.card"
```

يتوقف التوسيع عند أربعة مستويات، وكل مستوى إضافي يزيد من عدد عمليات الطلبات اللازمة من جانب Stripe؛ الوصول إلى مستويات أعمق قد يؤدي إلى ظهور خطأ.

| الطلب | النتيجة |
|---|---|
| `expand[]=customer` | كائن العميل الكامل. |
| `expand[]=payment_method.card` | كائن بطاقة الدفع الكامل داخل طريقة الدفع. |
| `expand[]=customer.default_source` | كائن معلومات العميل الكامل. |
| `expand[]=customer.default_source.card.fingerprint` | تم رفض الطلب؛ عملية التوسيع تُرجع كائنات، بينما `fingerprint` قيمة من نوع أحادي (scalar). |

## تحديد وقت التوسيع

عملية التوسيع تؤدي إلى زيادة عدد الطلبات وتأخير في الاستجابة.

| الحالة | استخدم عملية التوسيع إذا لزم الأمر. |
|---|---|
| عرض تفاصيل عملية دفع واحدة مع معلومات العميل | نعم؛ طلب واحد أفضل من طلبين. |
| عرض 100 عملية دفع في تقرير | لا؛ حجم البيانات يتجاوز الحد المفيد. |
| التحقق من حقل معين | لا؛ قراءة البيانات من النقطة النهائية المناسبة. |
| التحقق من عملية دفع في معالج الويبكوك (webhook) | أحيانًا؛ استرجاع الكائن ذي الصلة عند الحاجة. |

:::tip
قم بتوسيع قيمة `POST` و`GET`، وأرسل قيمة `expand[]` في جسم الطلب (request body) لتجنب القراءة المتكررة بعد إنشاء الكائن.
:::

## التوسيع داخل قائمة

تعمل معلمة `expand[]` على نقاط النهاية القوائم (list endpoints)؛ فتوسيع كائن ذي صلة في صفحة تحتوي على 100 عنصر سيؤدي إلى إعادة ذلك الكائن في كل صف وزيادة حجم الاستجابة. قم بتوسيع القائمة فقط عندما يحتاج كل صف إلى البيانات المتداخلة (nested data).

## أرفق معرفاتك الخاصة باستخدام metadata

تخزن معلمة `metadata` أزواج المفتاح-القيمة (key-value pairs) مع الكائن، واستخدمها لربط كائن من خدمة Stripe بسجل في قاعدة بياناتك الخاصة.

```bash
curl https://api.stripe.com/v1/payment_intents \
  -u "$STRIPE_SECRET_KEY:" \
  -d "amount=2120" \
  -d "currency=usd" \
  -d "metadata[order_id]=ord_8842" \
  -d "metadata[tenant]=acme"
```

```json
{
  "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
  "metadata": {
    "order_id": "ord_8842",
    "tenant": "acme"
  }
}
```

- **الحدود:** 50 زوجًا لكل كائن، 40 حرفًا لكل مفتاح، و500 حرف لكل قيمة.
- **غير مناسب للبيانات السرية:** يمكن لموظفي خدمة Stripe قراءة البيانات الوسيطة، وقد تظهر أيضًا في لوحة التحكم (dashboard) والتصديرات.
- **إزالة البيانات الفارغة:** أرسل سلسلة نصية فارغة لحذف الكائن.
- **قابلة للبحث أحيانًا:** يمكن البحث عن البيانات في لوحة التحكم، لكن مرشحات القوائم عبر الواجهة البرمجية الخاصة بـ API لا تدعم ذلك.

:::warning
احرص على عدم وجود معلومات يمكن التعرف على هوية الأشخاص في البيانات الوسيطة، ما لم تسمح سياسة بياناتك بذلك؛ أسماء العملاء وعناوين البريد الإلكتروني وتفاصيل البطاقات يجب أن تُخزن في الحقول التي توفرها خدمة Stripe.
:::

## تحقق من عملية التوسيع

أرسل الطلب مرتين، مرة واحدة باستخدام `expand[]` ومرة أخرى بدونه، ثم قارن بين قيمة حقل `customer`. الاستجابة غير الموسعة تُرجع سلسلة نصية (string)، بينما الاستجابة الموسعة تُرجع كائنًا يحتوي على حقل `id`.

```bash
curl -s -G https://api.stripe.com/v1/payment_intents/pi_3Rsx4dDtWMrPDtgt0mUrePJ9 \
  -u "$STRIPE_SECRET_KEY:" \
  -d "expand[]=customer" | jq '.customer | type'
```

الناتج هو: `"object"`. عند إزالة العلامة، يتم طباعة الأمر نفسه وهو: `"string"`.

## الخطوات التالية

- [التصفح التدريجي للمجموعات مع إمكانية التوسعة](https://pvega62.github.io/software/ar/docs/stripe-api/concepts/pagination.md).
- [استرجاع معاملة رصيد](https://pvega62.github.io/software/ar/docs/stripe-api/balance/retrieve-balance-transaction.md) لحقل قابل للتوسعة وهو: `source`.
- [إنشاء نية دفع](https://pvega62.github.io/software/ar/docs/stripe-api/payment-intent/create-payment-intent.md) لمعلمة الجسم (body parameter) وهي: `expand[]`.
