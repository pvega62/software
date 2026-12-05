# قبول دفعة بالبطاقة الائتمانية

> إنشاء عملية دفع بالبطاقة الائتمانية فعالة من خلال نقطة نهاية الخادم وتأكيد من العميل، ثم التحقق من النتيجة وتنفيذ الطلب.

- **الجمهور المستهدف:** المطورون الذين يرسلون أول دفعة عبر واجهة برمجة تطبيقات Stripe (Stripe API).
- **المتطلبات المسبقة:** حساب في Stripe في وضع الاختبار، مفتاح سري متوفر في البيئة، ونسخة من Node.js 18 أو أحدث.
- **الهدف:** جمع معلومات الدفعة بالبطاقة الائتمانية، قراءة حالتها، وتنفيذ الطلب فقط بعد تأكيد الخادم على عملية الدفع.

بنهاية العملية، سيكون لديك نقطة النهاية خادم (server endpoint) تقوم بإنشاء كائن من نوع PaymentIntent، بالإضافة إلى عميل (client) يؤكد استلام هذا الكائن. جميع النتائج المتحصل عليها تأتي من وضع الاختبار (test mode). تشغيل هذا النظام لا يتطلب أي تكلفة.

## تدفق الطلب

مراحل التنفيذ:

يتم تنفيذ كل مرحلة في مكان واحد، ونوع المفتاح (key type) يتبع الموقع الذي تتم فيه المرحلة.

| المرحلة | يعمل على | بيانات الاعتماد |
|---|---|---|
| إنشاء كائن PaymentIntent | خادمك | المفتاح السري |
| جمع تفاصيل البطاقة | العميل | المفتاح القابل للنشر |
| تأكيد الدفع | العميل | `client_secret` |
| الإبلاغ عن النتيجة | Stripe | توقيع الويبهوك (Webhook signature) |

[معالجة ويبهوكات الدفع](https://pvega62.github.io/software/ar/docs/stripe-api/quickstart/handle-webhooks.md) تغطي المرحلة الأخيرة؛ هذه الصفحة تتوقف عند حالة التأكيد.

## 1. إنشاء PaymentIntent

قم بإنشاء نية دفع واحدة لكل طلب على الخادم؛ يتضمن الرد قيمة `client_secret`، والتي يستخدمها العميل لتأكيد الدفع.

```javascript title="server.js"
import express from "express";

const app = express();
app.use(express.json());

app.post("/create-payment-intent", async (req, res) => {
  const orderId = req.body.orderId;

  if (!orderId) {
    return res.status(400).json({ error: "orderId is required" });
  }

  const params = new URLSearchParams({
    amount: "2120",
    currency: "usd",
    "automatic_payment_methods[enabled]": "true",
    "metadata[order_id]": orderId,
  });

  const response = await fetch("https://api.stripe.com/v1/payment_intents", {
    method: "POST",
    headers: {
      Authorization: `Bearer ${process.env.STRIPE_SECRET_KEY}`,
      "Content-Type": "application/x-www-form-urlencoded",
      "Idempotency-Key": `order-${orderId}`,
    },
    body: params,
  });

  if (!response.ok) {
    const failure = await response.json();
    return res.status(response.status).json({ error: failure.error.message });
  }

  const intent = await response.json();
  res.json({ clientSecret: intent.client_secret });
});

app.listen(4242, () => console.log("Listening on port 4242"));
```

- **`amount` تستخدم أصغر وحدة عملة ممكنة.**`2120` تفرض رسومًا قدرها 21.20 دولارًا، وليس 2,120 دولارًا.
- **`Idempotency-Key` تعيد استخدام معرف الطلب (Order ID).** الطلب المُعاد تنفيذه يُرجع النية الأصلية بدلاً من إنشاء نية جديدة.
- **`metadata[order_id]` تربط النية بالطلب الخاص بك.** معالج الويبهوك يقرأها مباشرة دون الحاجة إلى البحث في قاعدة البيانات.

:::warning
قيمة `client_secret` تخص طلبًا واحدًا فقط؛ لا تسجلها ولا تعيدها لعملاء آخرين.
:::

تأكد من أن نقطة النهاية (endpoint) تستجيب بشكل صحيح قبل كتابة أي كود للعميل.

```bash
curl -X POST http://localhost:4242/create-payment-intent \
  -H "Content-Type: application/json" \
  -d '{"orderId":"ord_8842"}'
```

يتضمن الرد قيمة `clientSecret` تبدأ بـ `pi_` وتحتوي على`_secret_`.

## تأكيد الدفع لدى العميل

قم بتحميل ملف Stripe.js وتأكيد نية الدفع باستخدام بطاقة العميل؛ يتولى Stripe معالجة بيانات البطاقة، لذا لا تتم معالجة رقم البطاقة على خادمك أبدًا.

```html title="checkout.html"
<div id="card-element"></div>
<script src="https://js.stripe.com/v3/"></script>
<script>
  const stripe = Stripe("pk_test_REPLACE_WITH_YOUR_KEY");
  const elements = stripe.elements();
  const cardElement = elements.create("card");
  cardElement.mount("#card-element");

  async function pay() {
    const response = await fetch("/create-payment-intent", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ orderId: "ord_8842" }),
    });

    const { clientSecret } = await response.json();

    const result = await stripe.confirmCardPayment(clientSecret, {
      payment_method: { card: cardElement },
    });

    if (result.error) {
      showDecline(result.error.message, result.error.decline_code);
      return;
    }

    if (result.paymentIntent.status === "succeeded") {
      showConfirmation();
    } else {
      showPending();
    }
  }
</script>
```

حقل `status` هو المسؤول عن تحديد مسار التنفيذ؛ حالة `succeeded` تعني أن الجهة المصدرة وافقت على العملية الدفعية، بينما حالة `requires_action` تعني أن العميل لا يزال بحاجة إلى إكمال خطوة معينة، وستقوم مكتبة Stripe.js بتنفيذ هذه الخطوة في وقت `confirmCardPayment`.

## التحقق من حالة المعاملة على الخادم

يقوم العميل بإبلاغك بنتيجة الدفع، لكن المتصفح قد يقدم معلومات غير دقيقة؛ يمكن لأي شخص فتح أدوات التطوير وإرسال بيانات مزيفة عن حالة الدفع. قم بقراءة بيانات الدفع من خدمة Stripe قبل إرسال المنتج.

```javascript title="server.js"
app.get("/orders/:orderId/status", async (req, res) => {
  const intentId = await lookupIntentId(req.params.orderId);

  const response = await fetch(
    `https://api.stripe.com/v1/payment_intents/${intentId}`,
    { headers: { Authorization: `Bearer ${process.env.STRIPE_SECRET_KEY}` } }
  );

  const intent = await response.json();

  res.json({
    fulfilled: intent.status === "succeeded",
    status: intent.status,
    amountReceived: intent.amount_received,
  });
});
```

قارن أيضًا بين `amount_received` و`amount`. في حالة الاستيلاء الجزئي يبقى `amount_received` أقل من `amount`. ويوضح الفرق المبلغ الذي يجب استرداده أو تحريره.

:::tip
قم بتخزين نتيجة التحقق لمدة بضع ثوانٍ لكل طلب؛ وإلا فإن طلبات الدفع السريعة قد تطلب من خدمة API عدة مرات في الثانية.
:::

## القيام بعملية التسليم فقط عند تأكيد حالة الدفع

خدمة الويبكوت (webhook) المرتبطة بقيمة `payment_intent.succeeded` توفر طريقة أكثر أمانًا لتنفيذ عمليات الدفع؛ فهي تصل مرة واحدة حتى عند إغلاق العميل للنافذة، وتحتوي على توقيع قابل للتحقق.

```javascript title="fulfillment.js"
async function handleSucceeded(intent) {
  const orderId = intent.metadata.order_id;

  if (!orderId) {
    console.warn("No order_id on intent", intent.id);
    return;
  }

  if (intent.amount_received < intent.amount) {
    console.warn("Underpaid intent", intent.id);
    return;
  }

  await markOrderPaid(orderId, intent.id);
}
```

رقم الطلب يأتي من البيانات الوصفية (metadata) التي حددتها في الخطوة الأولى، مما يلغي الحاجة إلى البحث عن معلومات الطلب لاحقًا.

## التعامل مع حالات رفض الدفع

في حالة رفض الدفع، تظل بيانات الطلب كما هي في حقل `requires_payment_method`؛ يمكن للعميل محاولة الدفع مرة أخرى باستخدام بطاقة أخرى.

```javascript title="client.js"
function showDecline(message, code) {
  const copy = {
    insufficient_funds: "That card can't cover this order. Try another card.",
    expired_card: "That card has expired. Add a new one.",
    incorrect_cvc: "The security code doesn't match. Check it and try again.",
  };

  showMessage(copy[code] ?? "That card was declined. Try another payment method.");
}
```

قم بتعيين قيمة `decline_code` إلى نسختك الخاصة بدلاً من عرض النص الأصلي `message`؛ فالنص الأصلي يحدد مُصدر البطاقة ولا يناسب شكل نموذج الدفع.

## اختبر النتائج الأربعة المحتملة

قم بتشغيل كل رقم من أرقام البطاقات الموجودة في قسم [وضع الاختبار وبطاقات الاختبار](https://pvega62.github.io/software/ar/docs/stripe-api/concepts/test-mode.md) وتأكد من سلوكها.

| البطاقة | النتيجة المتوقعة | ما يجب التحقق منه |
|---|---|---|
| `4242 4242 4242 4242` | تمت عملية الدفع بنجاح. | يظهر الحالة كـ `succeeded`، ويتغير وضع الطلب إلى “مدفوع”. |
| `4000 0000 0000 9995` | رفض الطلب بسبب عدم كفاية الأموال. | يتم عرض رسالة الرفض، ويظل الطلب مفتوحًا للمعالجة لاحقًا. |
| `4000 0025 0000 3155` | مطلوب تسجيل الدخول. | تبدأ المهمة، ويستمر التنفيذ بعد ذلك. |
| `4000 0000 0000 0002` | رفض عام من قبل الجهة المعنية. | يتم عرض النسخة الاحتياطية، ولا يتم دفع التكاليف في الوقت المحدد. |

بعد ذلك، قم بإعادة تنفيذ عملية التأكيد باستخدام نفس مفتاح الطلب؛ سيقوم Stripe بإرجاع نفس نتيجة الطلب الأصلية، مما يحافظ على حالة الطلب كـ “مدفوعة مرة واحدة”.

## انتقل إلى الوضع الحي

قم بالانتقال من وضع الاختبار إلى الوضع الحي دفعة واحدة.

1. قم بتبديل زوج مفاتيح الاختبار بالمفاتيح الحقيقية الموجودة في مخزن الأسرار الخاص بالنظام (Production Secret Store).
2. قم بتسجيل نقطة نهاية خدمة الويبهوك (webhook) الخاصة بالإنتاج واحفظ كلمة المرور المستخدمة للتوقيع على الرسائل المرسلة عبر هذه الخدمة.
3. أرسل رسالة شحن بقيمة منخفضة ثم قم برد المبلغ المدفوع.
4. تأكد من جدول الدفعات ومعلومات حساب البنك المسجلة في النظام.
5. قم بتفعيل إشعارات عند استلام ردود من النقطة المحددة بـ `5xx` أو عند فشل عمليات الويبهوك.

## الخطوات التالية

- [معالجة خدمات الويبهوك للدفع](https://pvega62.github.io/software/ar/docs/stripe-api/quickstart/handle-webhooks.md) لتنفيذ الطلبات القادمة من أحداث مؤكدة.
- [طلبات متكافئة](https://pvega62.github.io/software/ar/docs/stripe-api/concepts/idempotency.md) لقواعد إعادة المحاولة الخاصة بالمفتاح.
- [الأخطاء وإعادات المحاولة](https://pvega62.github.io/software/ar/docs/stripe-api/concepts/errors.md) فيما يتعلق بأكواد الرفض وسياسة التأجيل.
- [إنشاء نية دفع (Payment Intent)](https://pvega62.github.io/software/ar/docs/stripe-api/payment-intent/create-payment-intent.md) باستخدام قائمة المعاملات الكاملة.
