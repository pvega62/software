# रिफंड प्राप्त करें

> जारी किए गए रिफंड की सेटलमेंट स्थिति, डेस्टिनेशन कार्ड विवरण एवं एक्वायरर रेफरेंस नंबर की जाँच करें।

एक अद्वितीय पहचानकर्ता द्वारा मौजूदा रिफंड का विवरण प्राप्त करता है।

GET `https://api.stripe.com/v1/refunds/{id}`

:::note[कार्ड नेटवर्क ट्रैकिंग]

कार्ड भुगतानों की वापसी करते समय, `destination_details.card.reference` में दिए गए “Acquirer Reference Number (ARN)” की जाँच करें। यदि धनराशि मानक पाँच से दस दिनों की प्रक्रिया समय सीमा के बाद भी उपलब्ध न हो, तो ग्राहक अपने बैंक को यह संदर्भ नंबर प्रदान कर सकते हैं ताकि उनके क्रेडिट का पता लिया जा सके।

:::

## उदाहरण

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

## पैरामीटर

### पथ चर

| पैरामीटर | प्रकार | आवश्यक | विवरण |
|-----------|------|----------|-------------|
| `id` | स्ट्रिंग | आवश्यक | रिफंड के लिए अद्वितीय पहचानकर्ता; इसके सामने `re_` प्रत्यय होता है। |

### क्वेरी पैरामीटर

| पैरामीटर | प्रकार | आवश्यक | विवरण |
|-----------|------|----------|-------------|
| `expand[]` | स्ट्रिंग्स का सरणी | वैकल्पिक | संबंधित संसाधनों को इनलाइन खोलता है। `expand[]=payment_intent` और `expand[]=balance_transaction` का समर्थन करता है। |

## प्रतिक्रियाएँ

| कोड | स्थिति | विवरण |
|------|--------|-------------|
| `200` | ठीक है। | अनुरोधित रिफंड ऑब्जेक्ट वापस किया जाता है। |
| `401` | अनधिकृत | गायब या समाप्त हुआ गुप्त कुंजी। |
| `404` | नहीं मिला | Stripe को कोई मेल खाने वाला रिफंड रिकॉर्ड नहीं मिला। |

### प्रतिक्रिया उदाहरण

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

### प्रतिक्रिया विशेषताएँ

| एट्रिब्यूट | प्रकार | विवरण |
|-----------|------|-------------|
| `id` | स्ट्रिंग | रिफंड के लिए यूनिक पहचानकर्ता; इसके सामने `re_` प्रीफिक्स है। |
| `object` | स्ट्रिंग | स्थिर पहचानकर्ता (Constant identifier); हमेशा `refund` लौटाता है। |
| `amount` | पूर्णांक (Integer) | कुल वापस की गई राशि, सबसे छोटी मुद्रा इकाई में। |
| `balance_transaction` | स्ट्रिंग | आपके खाते के लेजर (ledger) में बनाए गए लेन-देन रिकॉर्ड (transaction record) का आईडी; विस्तारयोग्य (expandable)। |
| `charge` | स्ट्रिंग | वापस की गई राशि संबंधी जानकारी का आईडी। |
| `destination_details` | ऑब्जेक्ट (Object) | स्ट्राइप (Stripe) द्वारा धनराशि के निर्देशों का विवरण; कार्ड वापसी (card refund) के लिए, इसमें संदर्भ स्थिति (reference status), नेटवर्क प्रकार (network type) एवं ARN शामिल है। |
| `payment_intent` | स्ट्रिंग | संबंधित भुगतान इरादे (payment intent) का आईडी। |
| `status` | स्ट्रिंग | निपटान की स्थिति; संभावित मान: `pending`, `requires_action`, `succeeded`, `failed`, या `canceled`। |

## त्रुटि प्रतिक्रियाएँ

| HTTP स्थिति | त्रुटि प्रकार | कोड | समाधान |
|-------------|------------|------|------------|
| `404` | `invalid_request_error` | `resource_missing` | यह सत्यापित करें कि वापसी संबंधी आईडी (refund identifier) वर्तमान वातावरण (current environment) में मौजूद है। |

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

## संबंधित एंडपॉइंट और अवधारणाएँ

- [वापसी की प्रक्रिया शुरू करें](https://pvega62.github.io/software/hi/docs/stripe-api/refund/create-refund.md): पूर्ण या आंशिक रिफंड (refund) की प्रक्रिया शुरू करें।
- [वापसी का अपडेट करें](https://pvega62.github.io/software/hi/docs/stripe-api/refund/update-refund.md): मौजूदा वापसी रिकॉर्डों पर मेटाडेटा में संशोधन करें।
- [रिफंडों की सूची](https://pvega62.github.io/software/hi/docs/stripe-api/refund/list-refunds.md): ऐतिहासिक रिफंड जानकारियाँ देखें।
