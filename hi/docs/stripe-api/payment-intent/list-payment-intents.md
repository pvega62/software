# सभी पेमेंट इंटेंट्स (Payment Intents) की सूची

> कर्सर-आधारित पेजिनेशन (cursor-based pagination) का उपयोग करके ऐतिहासिक पेमेंट इंटेंट्स को क्वेरी एवं फ़िल्टर करें।

PaymentIntent की कर्सर-पेजिनेटेड सूची लौटाता है, जो निर्माण तिथि के अवरोही क्रम में होती है।

GET `https://api.stripe.com/v1/payment_intents`

:::note[सुरक्षा]
हमेशा इस कॉल को अपने सर्वर से ही निष्पादित करें। क्लाइंट-साइड कोड में गुप्त API कुंजियाँ उजागर न करें।

:::

## उदाहरण

**cURL**

```bash title="cURL"
curl -X GET "https://api.stripe.com/v1/payment_intents?limit=3&customer=cus_9921" \
  -u "sk_test_51Mz0...:"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const paymentIntents = await stripe.paymentIntents.list({
  limit: 3,
  customer: 'cus_9921',
});

console.log(`Fetched ${paymentIntents.data.length} records`);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

payment_intents = stripe.PaymentIntent.list(
    limit=3,
    customer="cus_9921",
)

print(f"Fetched {len(payment_intents.data)} records")
```

## पैरामीटर

### क्वेरी पैरामीटर

| पैरामीटर | प्रकार (Type) | आवश्यक है या नहीं | विवरण (Description) |
|-----------|------|----------|-------------|
| `limit` | पूर्णांक | वैकल्पिक | वापस किए जाने वाली ऑब्जेक्टों की संख्या (1 से 100 के बीच)। डिफ़ॉल्ट मान 10 है। |
| `starting_after` | स्ट्रिंग | वैकल्पिक | कर्सर पॉइंटर। इस रिकॉर्ड से पहले बनाए गए परिणामों का अगला हिस्सा प्राप्त करने के लिए एक ऑब्जेक्ट आईडी पास करें। |
| `ending_before` | स्ट्रिंग | वैकल्पिक | कर्सर पॉइंटर। पिछले परिणामों का हिस्सा प्राप्त करने के लिए एक ऑब्जेक्ट आईडी पास करें। |
| `customer` | स्ट्रिंग | वैकल्पिक | परिणामों को फ़िल्टर करके केवल एक विशेष ग्राहक आईडी (Customer ID) से जुड़े PaymentIntents को ही वापस करें। |
| `created` | ऑब्जेक्ट | वैकल्पिक | `created[gte]=1690000000` जैसे तुलना ऑपरेटरों का उपयोग करके यूनिक्स टाइमस्टैम्प (Unix timestamp) के आधार पर परिणामों को फ़िल्टर करें। |
| `expand[]` | स्ट्रिंग्स की सूची | वैकल्पिक | प्रत्येक वापस किए गए तत्व पर नेस्टेड एट्रिब्यूट (nested attributes) को विस्तारित करें, जैसे `expand[]=data.latest_charge`। |

## प्रतिक्रियाएँ

| कोड (Code) | स्थिति (Status) | विवरण (Description) |
|------|--------|-------------|
| `200` | OK | PaymentIntents की पृष्ठ-आधारित सूची (paginated list) वापस करें। |
| `400` | बैड रिक्वेस्ट (Bad Request) | पैरामीटर सत्यापन त्रुटि; जैसे 100 से अधिक की सीमा निर्दिष्ट करना। |
| `401` | अनधिकृत (Unauthorized) | गुप्त कुंजी (Secret Key) लुप्त या समाप्त हो गई है। |

### प्रतिक्रिया का उदाहरण

`200: OK` एंडपॉइंट

```json title="प्रतिक्रिया"
{
  "object": "list",
  "data": [
    {
      "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
      "object": "payment_intent",
      "amount": 2120,
      "amount_received": 2120,
      "currency": "usd",
      "customer": "cus_9921",
      "status": "succeeded",
      "created": 1754447247
    }
  ],
  "has_more": false,
  "url": "/v1/payment_intents"
}
```

### प्रतिक्रिया विशेषताएँ

| विशेषता (Attribute) | प्रकार (Type) | विवरण (Description) |
|-----------|------|-------------|
| `object` | स्ट्रिंग | स्थिर पहचानक (Constant identifier); हमेशा `list` लौटाता है। |
| `data` | ऑब्जेक्टों की सूची | ऐसी सूची जिसमें आपके क्वेरी फ़िल्टरों के अनुरूप PaymentIntent ऑब्जेक्ट होते हैं। |
| `has_more` | बूलियन (Boolean) | यदि वर्तमान खिड़की (window) से आगे अतिरिक्त रिकॉर्ड मौजूद हैं, तो इसे `true` पर सेट करें। |
| `url` | स्ट्रिंग | संग्रह (collection) का सापेक्ष संसाधन पता (Relative resource address for the collection). |

## त्रुटि प्रतिक्रियाएँ

| HTTP स्थिति | त्रुटि प्रकार | कोड | समाधान |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `parameter_invalid_integer` | `limit` को 1 से 100 के बीच का एक पूर्णांक (integer) मान के रूप में पास करें। |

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

## कर्सर पृष्ठ-निर्देशन तंत्र

Stripe पेज नंबरों या ऑफ़सेट के बजाय `starting_after` और `ending_before` के साथ कर्सर-आधारित पेजिनेशन का उपयोग करता है। अगली पेज पर जाने के लिए:
1. अपना प्रारंभिक अनुरोध `limit=100` के साथ करें।
2. यदि `has_more`, `true` के बराबर है, तो `data` सरणी में अंतिम आइटम का `id` पढ़ें।
3. `starting_after=<last_id>` को पास करके एंडपॉइंट को फिर से कॉल करें।

## संबंधित एंडपॉइंट्स एवं अवधारणाएँ

- [एक PaymentIntent बनाएँ](https://pvega62.github.io/software/hi/docs/stripe-api/payment-intent/create-payment-intent.md). चेकआउट लेन-देन शुरू करें।
- [पेजिएशन (Pagination) की अवधारणा](https://pvega62.github.io/software/hi/docs/stripe-api/concepts/pagination.md): कर्सर के अर्थ एवं फिल्टरिंग नियमों पर गहन जानकारी।
- [पेमेंट इंटेंट्स की खोज](https://pvega62.github.io/software/hi/docs/stripe-api/payment-intent/search-payment-intents.md): ऐतिहासिक रिकॉर्डों पर संरचित, Lucene-शैली के खोज प्रश्न चलाएँ।
