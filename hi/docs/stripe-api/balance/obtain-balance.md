# शेष राशि प्राप्त करें

> सभी समर्थित मुद्राओं में उपलब्ध नकदी एवं लंबित निपटानों की जानकारी प्राप्त करें।

सभी समर्थित मुद्राओं में उपलब्ध धनराशि और लंबित निपटान के बीच विभाजित वर्तमान खाता शेष प्राप्त करता है।

GET `https://api.stripe.com/v1/balance`

:::note[सुरक्षा]
इस एंडपॉइंट को हमेशा अपने सुरक्षित सर्वर से कॉल करें। क्लाइंट एप्लिकेशनों में कभी भी गुप्त कुंजियाँ प्रकट न करें।

:::

## उदाहरण

**cURL**

```bash title="cURL"
curl -X GET https://api.stripe.com/v1/balance \
  -u "sk_test_51Mz0...:"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const balance = await stripe.balance.retrieve();
console.log('Available USD:', balance.available[0].amount);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

balance = stripe.Balance.retrieve()
print(f"Available USD: {balance.available[0].amount}")
```

## पैरामीटर

### क्वेरी पैरामीटर

| पैरामीटर | प्रकार (Type) | आवश्यक है या नहीं | विवरण (Description) |
|-----------|------|----------|-------------|
| `expand[]` | स्ट्रिंग्स का सरणी | वैकल्पिक | अंतर्निहित ऑब्जेक्ट्स की पहचान करता है जिन्हें इनलाइन विस्तारित किया जा सकता है। अपने खाता प्रकार के लिए समर्थित पथों की पुष्टि API संदर्भ में करें। |

## प्रतिक्रियाएँ

| कोड (Code) | स्थिति (Status) | विवरण (Description) |
|------|--------|-------------|
| `200` | ठीक है (OK) | पूरा बैलेंस ऑब्जेक्ट (Complete balance object) वापस किया जाता है। |
| `401` | अनधिकृत (Unauthorized) | अनुरोध में वैध API कुंजी (valid API key) नहीं थी, या प्रदान की गई कुंजी समाप्त हो चुकी थी। |
| `403` | निषिद्ध (Forbidden) | प्रतिबंधित कुंजी को “बैलेंस” संसाधन (Balance resource) पर पढ़ने की अनुमति नहीं है। |

### प्रतिक्रिया का उदाहरण

`200: OK` एंडपॉइंट

```json title="प्रतिक्रिया"
{
  "object": "balance",
  "available": [
    {
      "amount": 202900,
      "currency": "usd",
      "source_types": {
        "card": 202900
      }
    }
  ],
  "livemode": false,
  "pending": [
    {
      "amount": 42000,
      "currency": "usd",
      "source_types": {
        "card": 42000
      }
    }
  ],
  "instant_available": [
    {
      "amount": 150000,
      "currency": "usd",
      "source_types": {
        "card": 150000
      }
    }
  ],
  "refund_and_dispute_prefunding": {
    "available": [
      {
        "amount": 0,
        "currency": "usd"
      }
    ],
    "pending": [
      {
        "amount": 0,
        "currency": "usd"
      }
    ]
  }
}
```

### प्रतिक्रिया विशेषताएँ

| विशेषता (Attribute) | प्रकार (Type) | विवरण (Description) |
|-----------|------|-------------|
| `object` | स्ट्रिंग (string) | स्थिर पहचानकर्ता (Constant identifier); हमेशा “`balance`” वापस किया जाता है। |
| `available` | ऑब्जेक्टों की सूची (array of objects) | प्रत्येक मुद्रा के लिए हस्तांतरण/भुगतान हेतु उपलब्ध धन; प्रत्येक तत्व में `amount`, `currency`, एवं `source_types` होते हैं। |
| `pending` | ऑब्जेक्टों की सूची (array of objects) | हालिया भुगतानों से अभी तक निपटाए न गए धन (Funds not yet settled from recent payments); बैंक की प्रक्रिया पूरी होने पर धन उपलब्ध हो जाते हैं। |
| `instant_available` | ऑब्जेक्ट्स का सरणी | इंस्टेंट पेमेंट्स (Instant Payouts) में साइन-अप करने पर तुरंत डेबिट कार्ड से भुगतान के लिए योग्य फंड्स। |
| `refund_and_dispute_prefunding` | ऑब्जेक्ट | ग्राहक विवादों एवं चार्जबैक (chargebacks) को कवर करने हेतु पहले से निक्षेपित रिज़र्व (prefunded reserves)。 |
| `livemode` | बूलियन (boolean) | लाइव प्रोडक्शन लेन-देनों के लिए मान `true`, टेस्ट मोड में मान `false`। |

## त्रुटि प्रतिक्रियाएँ

| HTTP स्थिति | त्रुटि प्रकार | कोड | समाधान |
|-------------|------------|------|------------|
| `401` | `invalid_request_error` | `api_key_expired` | स्ट्राइप डैशबोर्ड (Stripe Dashboard) में सीक्रेट कुंजी (secret key) को घुमाएँ, फिर डिप्लॉयमेंट के वातावरण चर (environment variables) को अपडेट करें। |
| `403` | `invalid_request_error` | कोई स्थिर कोड उपलब्ध नहीं है; त्रुटि संदेश में अनुमति की कमी का उल्लेख है। | “बैलेंस” (Balance) रिसोर्स तक पढ़ने की अनुमति दें। |

`401: Unauthorized` एंडपॉइंट

```json title="प्रतिक्रिया"
{
  "error": {
    "type": "invalid_request_error",
    "message": "Invalid API Key provided: sk_test_********************1234"
  }
}
```

## आइडेम्पोटेंसी एवं कैशिंग

- **आइडेम्पोटेंसी (Idempotency):** `GET /v1/balance` डेटा पढ़ता है, इसलिए स्ट्राइप आइडेम्पोटेंसी कुंजियों (idempotency keys) को नज़रअंदाज़ करता है।
- **कैशिंग (Caching):** स्ट्राइप बैलेंस आंकड़े रियल-टाइम में गणना करता है; इस एंडपॉइंट (endpoint) पर लगातार पॉल (poll) न करें। इसके बजाय `balance.available` वेबहुक्स (webhooks) की निगरानी करें।

## संबंधित एंडपॉइंट्स

- [शेष राशि संबंधी लेन-देन प्राप्त करें](https://pvega62.github.io/software/hi/docs/stripe-api/balance/retrieve-balance-transaction.md): निपटाए गए राशियों के पीछे के लेन-देन लेजर (transaction ledger) की जाँच करें।
- [धन प्रवाह की अवधारणा](https://pvega62.github.io/software/hi/docs/stripe-api/concepts/money-flow.md): पाँच-चरणीय निपटान प्रक्रिया (five-stage settlement lifecycle) की समीक्षा करें।
