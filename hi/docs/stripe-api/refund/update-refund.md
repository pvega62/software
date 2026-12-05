# रिफंड को अपडेट करें

> मौजूदा रिफंड रिकॉर्ड से जुड़े कस्टम की-वैल्यू मेटाडेटा को अपडेट करें।

आप किसी भी समय रिफंड को अपडेट कर सकते हैं; हालाँकि रिफंड की राशि या गंतव्य कार्ड के विवरणों में परिवर्तन नहीं किया जा सकता।

POST `https://api.stripe.com/v1/refunds/{id}`

:::note[अपरिवर्तनीय वित्तीय डेटा]

आप किसी भी समय रिफंड (refund) के दौरान `metadata` को अपडेट कर सकते हैं। हालाँकि, आप रिफंड की राशि या गंतव्य कार्ड (destination card) के विवरणों में परिवर्तन नहीं कर सकते।

:::

## उदाहरण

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

## पैरामीटर

### पथ चर

| पैरामीटर | प्रकार (Type) | आवश्यक है या नहीं | विवरण (Description) |
|-----------|------|----------|-------------|
| `id` | स्ट्रिंग | आवश्यक | रिफंड के लिए अद्वितीय पहचानकर्ता; इसके सामने `re_` प्रत्यय होता है। |

### हेडर पैरामीटर

| पैरामीटर | प्रकार (Type) | आवश्यक है या नहीं | विवरण (Description) |
|-----------|------|----------|-------------|
| `Idempotency-Key` | स्ट्रिंग | अनुशंसित | क्लाइंट-जनरेटेड कुंजी जो पुनः प्रयासित अपडेट को सुरक्षित बनाती है। जब कुंजी एवं अनुरोध-शरीर (request body) मेल खाते हैं, तो Stripe संग्रहीत प्रतिक्रिया (stored response) को 24 घंटों तक पुनः प्रस्तुत करता है। |

### बॉडी पैरामीटर्स

| पैरामीटर | प्रकार (Type) | आवश्यक है या नहीं | विवरण (Description) |
|-----------|------|----------|-------------|
| `metadata` | ऑब्जेक्ट | वैकल्पिक | आंतरिक संदर्भों के लिए कुंजी-मान जोड़े। किसी कुंजी को खाली स्ट्रिंग (`""`) पर सेट करने से वह कुंजी हट जाती है। अधिकतम 50 कुंजियाँ। |
| `expand[]` | स्ट्रिंग्स का सरणी | वैकल्पिक | लौटाए गए ऑब्जेक्ट पर नेस्टेड एट्रिब्यूट्स (nested attributes) की पहचान करता है ताकि उन्हें इनलाइन (inline) विस्तारित किया जा सके। |

## प्रतिक्रियाएँ

| कोड (Code) | स्थिति (Status) | विवरण (Description) |
|------|--------|-------------|
| `200` | ठीक है। | अपडेटेड रिफंड ऑब्जेक्ट (Updated Refund Object) वापस करता है। |
| `400` | खराब अनुरोध (Bad Request) | मेटाडेटा कुंजियाँ (metadata keys) वर्ण सीमा (character limits) से अधिक होने पर पैरामीटर सत्यापन विफल हो गया। |
| `400` | खराब अनुरोध (Bad Request) | पुनः उपयोग किया गया डेटा (`Idempotency-Key`), लेकिन इसमें अलग अनुरोध-शरीर (request body) है। |
| `401` | अनधिकृत (Unauthorized) | गुप्त कुंजी (Secret Key) लुप्त या समाप्त हो गई है। |
| `404` | नहीं मिला | Stripe को कोई मेल खाने वाला रिफंड रिकॉर्ड नहीं मिला। |
| `409` | संघर्ष | वही `Idempotency-Key` वाला अनुरोध अभी भी प्रक्रिया में है। |

### प्रतिक्रिया का उदाहरण

`200: OK` एंडपॉइंट

```json title="प्रतिक्रिया"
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

### प्रतिक्रिया विशेषताएँ

| विशेषता (Attribute) | प्रकार (Type) | विवरण (Description) |
|-----------|------|-------------|
| `id` | स्ट्रिंग | रिफंड के लिए यूनिक पहचानकर्ता; इसके सामने `re_` प्रीफिक्स है। |
| `object` | स्ट्रिंग | स्थिर पहचानकर्ता (Constant identifier); हमेशा `refund` लौटाता है। |
| `amount` | पूर्णांक (Integer) | कुल वापस की गई राशि, सबसे छोटी मुद्रा इकाई में। |
| `metadata` | ऑब्जेक्ट | इस रिकॉर्ड पर संग्रहीत कस्टम कुंजी-मान जोड़े। |
| `status` | स्ट्रिंग | निपटान की स्थिति; संभावित मान: `pending`, `requires_action`, `succeeded`, `failed`, या `canceled`। |

## त्रुटि प्रतिक्रियाएँ

| HTTP स्थिति | त्रुटि प्रकार | कोड | समाधान |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `metadata_key_too_long` | मेटाडेटा कुंजियों के नाम 40 अक्षरों से कम होने चाहिए। |
| `404` | `invalid_request_error` | `resource_missing` | यह सत्यापित करें कि वापसी संबंधी आईडी (refund identifier) वर्तमान वातावरण (current environment) में मौजूद है। |
| `400` | `idempotency_error` | कुछ नहीं; संदेश बताता है कि कुंजी किसी अन्य पैरामीटर सेट से संबंधित है। | एक ही बॉडी के लिए केवल एक कुंजी का उपयोग करें; बदले गए बॉडी के लिए नई कुंजी की आवश्यकता है। |
| `409` | `idempotency_error` | कोई परिणाम नहीं। संदेश में कहा गया है कि एक अनुरोध प्रक्रिया में है। | पहले अनुरोध के पूरा होने का इंतज़ार करें, फिर उसका परिणाम पढ़ें। |

`400: Bad Request` एंडपॉइंट

```json title="प्रतिक्रिया"
{
  "error": {
    "type": "invalid_request_error",
    "code": "metadata_key_too_long",
    "message": "Metadata keys can be at most 40 characters.",
    "param": "metadata"
  }
}
```

## इडेम्पोटेंसी

अपडेट को दोबारा करना सुरक्षित लग सकता है, लेकिन ऐसा नहीं है; दोबारा करने से डेटा डुप्लिकेट हो सकता है या मौजूदा डेटा ओवरराइट हो सकता है।

- कनेक्शन टूटने से परिणाम छिप जाता है, और बिना जानकारी के दोबारा प्रयास करने से डेटा फिर से लिखा जाता है।
- नेटवर्क में टाइमआउट होने से दो अलग-अलग मेटाडेटा वाले अनुरोध प्रक्रिया में रह जाते हैं; बाद का अनुरोध पहले वाले को ओवरराइट कर देता है, और यह पता नहीं चल पाता कि कौन-सा मान सही है।

हर अपडेट पर `Idempotency-Key` भेजें; स्ट्राइप प्रतिक्रिया 24 घंटों तक संग्रहीत रखता है, फिर जब कुंजी एवं बॉडी मेल खाते हैं तो उसे पुनः प्रस्तुत करता है। प्रत्येक परिवर्तन के लिए नई कुंजी बनाएँ (जैसे `refund_meta_ticket_8821`); नया मेटाडेटा मान का मतलब है कि नई कुंजी की आवश्यकता है।

जब पहले अनुरोध चल रहा हो, तो एंडपॉइंट (endpoint) `409 Conflict` लौटाता है; पहले अनुरोध के पूरा होने का इंतज़ार करें, फिर परिणाम पढ़ें। जब एक ही कुंजी के साथ अलग बॉडी का उपयोग किया जाता है, तो एंडपॉइंट `400` एवं `idempotency_error` लौटाता है, क्योंकि संग्रहीत प्रतिक्रिया अब आपके अनुरोध का वर्णन नहीं करती।

## संबंधित एंडपॉइंट्स एवं अवधारणाएँ

- [वापसी की राशि प्राप्त करें](https://pvega62.github.io/software/hi/docs/stripe-api/refund/retrieve-refund.md): मौजूदा वापसी के लिए विस्तृत जानकारी देखें।
- [वापसी की राशि बनाएँ](https://pvega62.github.io/software/hi/docs/stripe-api/refund/create-refund.md): ग्राहक के लिए नई वापसी प्रक्रिया शुरू करें।
- [विस्तार एवं मेटाडेटा](https://pvega62.github.io/software/hi/docs/stripe-api/concepts/expansion.md): मेटाडेटा फील्डों की सीमाएँ एवं कैरेक्टर एन्कोडिंग को समझें।
