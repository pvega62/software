# पेमेंट इंटेंट बनाएँ

> पेमेंट इंटेंट बनाएँ ताकि ग्राहक के चेकआउट एवं भुगतान की पूरी प्रक्रिया को शुरू एवं ट्रैक किया जा सके।

एक `PaymentIntent` बनाया जाता है, ताकि ग्राहक के भुगतान की प्रक्रिया (लाइफसाइकल) को शुरू किया जा सके एवं उसका पालन-पोषण किया जा सके – शुरुआत से लेकर अधिकृति प्राप्त करने तक एवं भुगतान संग्रहीत करने तक।

POST `https://api.stripe.com/v1/payment_intents`

:::note[सुरक्षा]

हमेशा इस कॉल को अपने सर्वर से निष्पादित करें। वापस प्राप्त हुए `client_secret` को अपने क्लाइंट ऐप में प्रसारित करें ताकि स्ट्राइप एलिमेंट्स (Stripe Elements) के माध्यम से कार्ड विवरण एकत्र किए जा सकें। ब्राउज़र कोड में कभी भी सीक्रेट API कुंजियाँ (secret API keys) प्रकट न करें।

:::

## उदाहरण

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

## पैरामीटर

### बॉडी पैरामीटर्स

| पैरामीटर | प्रकार | आवश्यक | विवरण |
|-----------|------|----------|-------------|
| `amount` | पूर्णांक | आवश्यक | मुद्रा की सबसे छोटी इकाई में लेने जाने वाली राशि। | `2120` पास करें ताकि 21.20 डॉलर लिए जा सकें।
| `currency` | स्ट्रिंग | आवश्यक | निचले अक्षरों में लिखा गया तीन-�क्षरीय मुद्रा कोड, जैसे `usd` या `eur`। |
| `automatic_payment_methods` | ऑब्जेक्ट | वैकल्पिक | ग्राहक के स्थान एवं उपकरण के आधार पर समर्थित भुगतान विधियों को डायनामिक रूप से प्रदर्शित करता है। `automatic_payment_methods[enabled]=true` पास करें। |
| `customer` | स्ट्रिंग | वैकल्पिक | मौजूदा ग्राहक ऑब्जेक्ट की पहचान (`cus_123`); ग्राहक से जुड़ने से कार्डों को पुनः उपयोग के लिए सहेजा जा सकता है। |
| `description` | स्ट्रिंग | वैकल्पिक | आंतरिक लेखांकन हेतु लेन-देन का वर्णन करने वाला टेक्स्ट; अधिकतम 1,000 अक्षर। |
| `metadata` | ऑब्जेक्ट | वैकल्पिक | कस्टम संरचित संदर्भों को संग्रहीत करने हेतु कुंजी-मान जोड़े; अधिकतम 50 कुंजियाँ, जिनकी लंबाई 40 अक्षरों तक होनी चाहिए। |
| `capture_method` | स्ट्रिंग | वैकल्पिक | डिफ़ॉल्ट मान `automatic` है; `manual` पास करने पर धन तुरंत अधिकृत किए जाते हैं एवं 7 दिनों तक रोके जा सकते हैं। |
| `confirm` | बूलियन | वैकल्पिक | यदि `true` है, तो जुड़ी हुई भुगतान विधि के साथ PaymentIntent की तुरंत पुष्टि की जाती है। |
| `payment_method` | स्ट्रिंग | वैकल्पिक | PaymentMethod की पहचान (`pm_123`), जिसे इस Intent से सीधे जोड़ा जा सकता है। |
| `expand[]` | स्ट्रिंग का सरणी | वैकल्पिक | संबंधित संसाधनों की पहचान; जैसे `expand[]=latest_charge`। |

## प्रतिक्रियाएँ

| कोड | स्थिति (Status) | विवरण (Description) |
|------|--------|-------------|
| `200` | OK | `status: "requires_payment_method"` के साथ बनाए गए PaymentIntent को वापस करता है। |
| `400` | खराब अनुरोध (Bad Request) | मुद्रा की कमी या अव्याख्येय राशि के कारण पैरामीटर सत्यापन विफल हो गया। |
| `401` | अनधिकृत (Unauthorized) | गुप्त कुंजी (secret key) लुप्त या समाप्त हो गई है। |
| `409` | संघर्ष (Conflict) | इसी आईडेम्पोटेंसी कुंजी (idempotency key) के साथ पहले से ही एक अनुरोध चल रहा है। |

### प्रतिक्रिया उदाहरण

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

### प्रतिक्रिया विशेषताएँ

| विशेषता (Attribute) | प्रकार (Type) | विवरण (Description) |
|-----------|------|-------------|
| `id` | स्ट्रिंग | PaymentIntent के लिए यूनिक पहचानकर्ता, जिसका प्रीफिक्स `pi_` है। |
| `object` | स्ट्रिंग (String) | स्थिर पहचानकर्ता (constant identifier); हमेशा “`payment_intent`” को वापस करता है। |
| `amount` | पूर्णांक (Integer) | कुल शुल्क राशि (in the smallest currency unit). |
| `client_secret` | स्ट्रिंग (String) | “Stripe Elements” द्वारा फ्रंटएंड पर भुगतान की पुष्टि हेतु उपयोग किया जाने वाला अस्थायी क्लाइंट-सीक्रेट (ephemeral client secret). |
| `status` | स्ट्रिंग (String) | वर्तमान लाइफसाइकल-स्थिति; “`requires_payment_method`” पर शुरू होता है, फिर “`processing`” या “`succeeded`” में आगे बढ़ता है। |
| `capture_method` | स्ट्रिंग | या तो `automatic` या `manual`. |
| `metadata` | ऑब्जेक्ट | इस लेन-देन के साथ संग्रहीत कस्टम कुंजी-मान जोड़े. |
| `livemode` | बूलियन | मान `true` लाइव प्रोडक्शन लेन-देनों के लिए है और `false` परीक्षण मोड में है. |

## त्रुटि प्रतिक्रियाएँ

| HTTP स्थिति | त्रुटि प्रकार | कोड | समाधान |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `parameter_invalid_integer` | `amount` को सबसे छोटी मुद्रा इकाई के रूप में पूर्णांक (जैसे `2120`) के रूप में पास करें. |
| `409` | `idempotency_error` | `idempotency_key_in_use` | इस आइडेम्पोटेंसी कुंजी के साथ एक समानांतर अनुरोध चल रहा है; प्रतीक्षा करें और पुनः प्रयास करें. |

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

## आइडेम्पोटेंसी एवं सुरक्षित पुनरावृत्तियाँ

PaymentIntents बनाते समय हमेशा एक `Idempotency-Key` हेडर प्रदान करें। यदि नेटवर्क टाइमआउट अनुरोध को रोक देता है, तो उसी कुंजी के साथ अनुरोध पैकेज को पुनः भेजें। Stripe यह सुनिश्चित करता है कि 24 घंटों की अवधि के भीतर मेल खाने वाले आइडेम्पोटेंसी टोकनों के लिए ग्राहकों से दोबारा शुल्क न लिया जाए।

## संबंधित एंडपॉइंट्स एवं अवधारणाएँ

- [भुगतान स्थापित करने का त्वरित तरीका](https://pvega62.github.io/software/hi/docs/stripe-api/quickstart/accept-a-payment.md): ब्राउज़र में पेमेंट इंटेंट बनाने एवं उसे पुष्टि करने का चरण-दर-चरण ट्यूटोरियल।
- [इडेम्पोटेंसी (Idempotency) की अवधारणा](https://pvega62.github.io/software/hi/docs/stripe-api/concepts/idempotency.md): 24-घंटे की कैश परत (24-hour cache layer) एवं 409 संघर्ष प्रबंधन (409 conflict handling) को समझें।
- [PaymentIntents की सूची](https://pvega62.github.io/software/hi/docs/stripe-api/payment-intent/list-payment-intents.md): ऐतिहासिक पेमेंट इंटेंट्स (historical payment intents) को क्वेरी करें एवं फ़िल्टर करें।
