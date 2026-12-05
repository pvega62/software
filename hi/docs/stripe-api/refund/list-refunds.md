# सभी रिफंडों की सूची

> चार्ज या पेमेंटइंटेंट (PaymentIntent) के आधार पर फ़िल्टर की गई ऐतिहासिक रिफंडों का पृष्ठ-पृष्ठ आधारित संग्रह प्राप्त करें।

आपके खाते पर जारी सभी रिफंड की कर्सर-पेजिनेटेड सूची लौटाता है, जो निर्माण तिथि के अवरोही क्रम में होती है।

GET `https://api.stripe.com/v1/refunds`

:::note[सुरक्षा]
इस कॉल को अपने सर्वर से चलाएँ। क्लाइंट-साइड कोड में गुप्त API कुंजियाँ उजागर न करें।

:::

## उदाहरण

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

## पैरामीटर

### क्वेरी पैरामीटर

| पैरामीटर | प्रकार | आवश्यक है या नहीं | विवरण |
|-----------|------|----------|-------------|
| `limit` | पूर्णांक | वैकल्पिक | वापस किए जाने वाली ऑब्जेक्टों की संख्या (1 से 100 के बीच)। डिफ़ॉल्ट मान 10 है। |
| `starting_after` | स्ट्रिंग | वैकल्पिक | विशिष्ट चार्ज पहचानकर्ता (`re_123`) के आधार पर रिफंडों को फ़िल्टर करें। |
| `ending_before` | स्ट्रिंग | वैकल्पिक | विशिष्ट पेमेंटइंट (`re_123`) के आधार पर रिफंडों को फ़िल्टर करें। |
| `charge` | ऑब्जेक्ट | वैकल्पिक | `ch_123` जैसे तुलना ऑपरेटरों का उपयोग करके यूनिक्स टाइमस्टैम्प के आधार पर रिफंडों को फ़िल्टर करें। |
| `payment_intent` | स्ट्रिंग | वैकल्पिक | केवल उन ही रिफंडों को फ़िल्टर करें जो किसी विशेष PaymentIntent (`pi_123`) के आधार पर जारी किए गए हों। |
| `created` | ऑब्जेक्ट | वैकल्पिक | `created[gte]=1690000000` जैसे तुलना ऑपरेटरों का उपयोग करके यूनिक्स टाइमस्टैम्प के आधार पर परिणामों को फ़िल्टर करें। |
| `expand[]` | स्ट्रिंग्स का सरणी | वैकल्पिक | प्रत्येक लौटाए गए तत्व पर नेस्टेड विशेषताओं को विस्तारित करता है, जैसे `expand[]=data.balance_transaction`। |

## प्रतिक्रियाएँ

| कोड | स्थिति | विवरण |
|------|--------|-------------|
| `200` | अनधिकृत | सीक्रेट कुंजी गायब या समाप्त हो गई है। |
| `400` | खराब अनुरोध | पैरामीटर सत्यापन विफल हो गया (जैसे कि अमान्य सीमा निर्दिष्ट करना)। |
| `401` | अनधिकृत | गुप्त कुंजी लुप्त या समाप्त हो गई है। |

### प्रतिक्रिया का उदाहरण

`200: OK` एंडपॉइंट

```json title="प्रतिक्रिया"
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

### प्रतिक्रिया विशेषताएँ

| विशेषता | प्रकार | विवरण |
|-----------|------|-------------|
| `object` | स्ट्रिंग | स्थिर पहचानक; हमेशा `list` लौटाता है। |
| `data` | ऑब्जेक्टों की सूची | ऐसी सूची जिसमें आपके क्वेरी फ़िल्टरों के अनुरूप रिफंड (Refund) ऑब्जेक्ट होते हैं। |
| `has_more` | बूलियन | यदि वर्तमान खिड़की (`window`) से आगे अतिरिक्त रिकॉर्ड मौजूद हैं, तो इसे `true` पर सेट करें। |
| `url` | स्ट्रिंग | संग्रह (`collection`) का सापेक्ष संसाधन पता (Relative resource address for the collection). |

## त्रुटि प्रतिक्रियाएँ

| HTTP स्थिति | त्रुटि प्रकार | कोड | समाधान |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `parameter_invalid_integer` | `limit` को 1 से 100 के बीच का एक पूर्णांक मान के रूप में पास करें। |

`400: Bad Request` एंडपॉइंट

```json title="प्रतिक्रिया"
{
  "error": {
    "type": "invalid_request_error",
    "param": "limit",
    "message": "Limit must be a number between 1 and 100"
  }
}
```

## संबंधित एंडपॉइंट्स एवं अवधारणाएँ

- [वापसी की प्रक्रिया शुरू करें](https://pvega62.github.io/software/hi/docs/stripe-api/refund/create-refund.md): ग्राहकों को पूर्ण या आंशिक रूप से धन वापस करें।
- [वापसी की राशि प्राप्त करें](https://pvega62.github.io/software/hi/docs/stripe-api/refund/retrieve-refund.md): किसी व्यक्तिगत वापसी के लिए ट्रैकिंग विवरण एवं संदर्भ नंबर देखें।
- [पेजिएशन (`Pagination`) की अवधारणा](https://pvega62.github.io/software/hi/docs/stripe-api/concepts/pagination.md): `starting_after` का उपयोग करके कर्सर को नियंत्रित करने का तरीका।
