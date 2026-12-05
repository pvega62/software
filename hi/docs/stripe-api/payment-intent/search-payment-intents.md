# पेमेंट इंटेंट्स की खोज

> Stripe सर्च क्वेरी भाषा का उपयोग करके ऐतिहासिक पेमेंट इंटेंट्स की खोज करें।

ऐतिहासिक PaymentIntents की खोज, जो संरचित खोज क्लॉज (structured search clauses) से मेल खाती हैं। राशि, मुद्रा, ग्राहक, स्थिति एवं मेटाडेटा के आधार पर फील्ड मैचिंग (field matching) का समर्थन किया जाता है।

GET `https://api.stripe.com/v1/payment_intents/search`

:::warning[संगति विलंबता]

रीयल-टाइम ऑर्डर पूर्ति या लिखने के तुरंत बाद पुष्टि करने वाले फ़्लो के लिए Search API का उपयोग न करें। सर्च इंडेक्सिंग एसिंक्रोनस रूप से चलती है। सामान्य परिचालन में नए रिकॉर्ड एक मिनट के भीतर दिखाई देते हैं। प्लेटफ़ॉर्म पर समस्या आने पर इंडेक्सिंग में एक घंटे तक का विलंब हो सकता है। जब तत्काल सुसंगतता आवश्यक हो, तो [सभी पेमेंट इंटेंट्स की सूची](https://pvega62.github.io/software/hi/docs/stripe-api/payment-intent/list-payment-intents.md) एंडपॉइंट या वेबहुक इवेंट का उपयोग करें।

:::

## उदाहरण

**cURL**

```bash title="cURL"
curl -G -X GET https://api.stripe.com/v1/payment_intents/search \
  -u "sk_test_51Mz0...:" \
  --data-urlencode "query=status:'succeeded' AND metadata['order_id']:'ord_9921'" \
  -d "limit=5"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const results = await stripe.paymentIntents.search({
  query: "status:'succeeded' AND metadata['order_id']:'ord_9921'",
  limit: 5,
});

console.log(`Matched ${results.data.length} payment intents`);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

results = stripe.PaymentIntent.search(
    query="status:'succeeded' AND metadata['order_id']:'ord_9921'",
    limit=5,
)

print(f"Matched {len(results.data)} payment intents")
```

## पैरामीटर

### क्वेरी पैरामीटर

| पैरामीटर | प्रकार (Type) | आवश्यक है या नहीं | विवरण (Description) |
|-----------|------|----------|-------------|
| `query` | स्ट्रिंग | आवश्यक | स्ट्राइप (Stripe) की खोज सिंटैक्स का उपयोग करके खोज क्वेरी स्ट्रिंग दर्ज करें, जैसे `status:'succeeded' AND amount>2000`। |
| `limit` | पूर्णांक | वैकल्पिक | प्रति पृष्ठ लौटाए जाने वाले रिकॉर्डों की संख्या (1 से 100 के बीच); डिफ़ॉल्ट 10 है। |
| `page` | स्ट्रिंग | वैकल्पिक | पेजिनेशन कर्सर; पिछले अनुत्तर से प्राप्त `next_page` टोकन का उपयोग अगले डेटा सेगमेंट को प्राप्त करने हेतु किया जाता है। |
| `expand[]` | स्ट्रिंगों की सूची | वैकल्पिक | मेल खाने वाले ऑब्जेक्टों पर नेस्टेड विशेषताओं (जैसे `expand[]=data.customer`) को प्रदर्शित करता है। |

## प्रतिक्रियाएँ

| कोड (Code) | स्थिति (Status) | विवरण (Description) |
|------|--------|-------------|
| `200` | OK | मेल खाने वाले खोज रिकॉर्ड एवं पेजिनेशन टोकन लौटाता है। |
| `400` | Bad Request | खोज क्वेरी में सिंटैक्स त्रुटि या असमर्थित फ़ील्ड फ़िल्टर है। |
| `401` | अनधिकृत (Unauthorized) | गुप्त कुंजी (Secret Key) लुप्त या समाप्त हो गई है। |

### प्रतिक्रिया का उदाहरण

`200: OK` एंडपॉइंट

```json title="प्रतिक्रिया"
{
  "object": "search_result",
  "data": [
    {
      "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
      "object": "payment_intent",
      "amount": 2120,
      "amount_received": 2120,
      "currency": "usd",
      "customer": "cus_9921",
      "metadata": {
        "order_id": "ord_9921"
      },
      "status": "succeeded",
      "created": 1754447247
    }
  ],
  "has_more": false,
  "next_page": null,
  "total_count": 1,
  "url": "/v1/payment_intents/search"
}
```

### प्रतिक्रिया विशेषताएँ

| विशेषता (Attribute) | प्रकार (Type) | विवरण (Description) |
|-----------|------|-------------|
| `object` | स्ट्रिंग | स्थिर पहचानकर्ता (Constant identifier); हमेशा `search_result` लौटाता है। |
| `data` | ऑब्जेक्टों की सूची (Array of objects) | ऐसे PaymentIntent ऑब्जेक्ट जो खोज प्रश्न (search query) को पूरा करते हैं। |
| `has_more` | बूलियन (Boolean) | यदि अतिरिक्त मेल खाने वाले रिकॉर्ड मौजूद हैं, तो `true` पर सेट किया जाता है। |
| `next_page` | स्ट्रिंग | अगले कॉल पर `page` को पास किया जाने वाला “कर्सर टोकन” (cursor token); यदि कोई अतिरिक्त पृष्ठ नहीं बचे हैं, तो `null` लौटाता है। |
| `total_count` | पूर्णांक (Integer) | मेल खाने वाले रिकॉर्डों की लगभग कुल संख्या। |
| `url` | स्ट्रिंग | संबंधित संसाधन का पता (Relative resource address)। |

## त्रुटि प्रतिक्रियाएँ

| HTTP स्थिति | त्रुटि प्रकार | कोड | समाधान |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `search_query_syntax_error` | उद्धरणों की जोड़ी (quote pairing), बूलियन ऑपरेटर (`AND`, `OR`, `NOT`), एवं फील्ड नामों की जाँच खोज संदर्भ (search reference) के अनुसार की जाती है। |

`400: Bad Request` एंडपॉइंट

```json title="प्रतिक्रिया"
{
  "error": {
    "type": "invalid_request_error",
    "code": "search_query_syntax_error",
    "message": "Malformed search query: unclosed quote at position 18",
    "param": "query"
  }
}
```

## खोज पृष्ठ-निर्देश

खोज पृष्ठ-निर्देश, स्टैंडर्ड Stripe सूची एंडपॉइंट्स (standard Stripe list endpoints) से भिन्न हैं:
- कभी भी सर्च एंडपॉइंट्स (search endpoints) के साथ `starting_after` या `ending_before` का उपयोग न करें।
- प्रतिक्रिया (response) से `next_page` फील्ड को पढ़ें; यदि यह गैर-नल (non-null) है, तो इसे सीधे `page=<next_page>` के रूप में प्रदान करें।
- सर्च कर्सर टोकन (search cursor tokens) 30 मिनट के बाद समाप्त हो जाते हैं।

## संबंधित एंडपॉइंट्स एवं अवधारणाएँ

- [ListPaymentIntents](https://pvega62.github.io/software/hi/docs/stripe-api/payment-intent/list-payment-intents.md) - मानक कर्सर सूची एंडपॉइंट, जिसमें डेटा की तत्काल सुसंगतता होती है।
- [पेजिएशन (Pagination) की अवधारणा](https://pvega62.github.io/software/hi/docs/stripe-api/concepts/pagination.md) – कर्सर की गति की तुलना खोज टोकन (search token) के आधार पर होने वाली पेजिएशन प्रक्रिया से की जाती है।
