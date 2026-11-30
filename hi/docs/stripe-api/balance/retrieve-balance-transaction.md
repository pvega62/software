# बैलेंस लेन-देन प्राप्त करें

> किसी व्यक्तिगत लेजर घटना के लिए कुल राशि, प्रसंस्करण शुल्क का विवरण, एवं शुद्ध निपटान जानें।

स्ट्राइप द्वारा बनाए गए बैलेंस लेन-देन में कभी भी परिवर्तन नहीं किया जाता। जब किसी शुल्क की स्थिति बदलती है या रिफंड पूरा हो जाता है, तो स्ट्राइप पुराने लेन-देन को संपादित करने के बजाय एक नया लेन-देन बनाता है।

GET `https://api.stripe.com/v1/balance_transactions/{id}`

:::note[लेजर की अपरिवर्तनीयता]

Stripe द्वारा बनाए जाने के बाद एक बैलेंस लेनदेन कभी नहीं बदलता। जब कोई चार्ज स्थिति बदलता है या कोई रिफंड पूरा होता है, तो Stripe पुराने लेनदेन को संपादित करने के बजाय एक नया बैलेंस लेनदेन लिखता है।
:::

## पैरामीटर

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

## पैरामीटर

### पथ चर

| पैरामीटर | प्रकार (Type) | आवश्यक है या नहीं | विवरण (Description) |
|-----------|------|----------|-------------|
| `id` | स्ट्रिंग | आवश्यक | बैलेंस लेन-देन का पहचानकर्ता, जो `txn_` प्रीफिक्स से शुरू होता है। |

### क्वेरी पैरामीटर

| पैरामीटर | प्रकार (Type) | आवश्यक है या नहीं | विवरण (Description) |
|-----------|------|----------|-------------|
| `expand[]` | स्ट्रिंग्स की सूची (Array of Strings) | वैकल्पिक (Optional) | संबंधित ऑब्जेक्ट्स को इनलाइन विस्तारित करता है; `expand[]=source` का उपयोग पूरे “Charge” या “Refund” ऑब्जेक्ट को वापस करने के लिए किया जा सकता है। |

## प्रतिक्रियाएँ

| कोड (Code) | स्थिति (Status) | विवरण (Description) |
|------|--------|-------------|
| `200` | OK | बैलेंस लेन-देन ऑब्जेक्ट (Balance Transaction Object) वापस करता है। |
| `400` | बैड रिक्वेस्ट (Bad Request) | क्लाइंट ने अवैध लेन-देन आईडी या अमान्य पैरामीटर भेजा। |
| `401` | अनधिकृत (Unauthorized) | गुप्त कुंजी (Secret Key) लुप्त या समाप्त हो गई है। |
| `404` | नहीं मिला (Not Found) | खाते में कोई मेल खाने वाला लेन-देन आईडी नहीं है। |

### प्रतिक्रिया का उदाहरण

`200: OK`

```json title="Response"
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

### प्रतिक्रिया विशेषताएँ

| विशेषता (Attribute) | प्रकार (Type) | विवरण (Description) |
|-----------|------|-------------|
| `id` | स्ट्रिंग (string) | लेन-देन रिकॉर्ड का यूनिक पहचानक; पूर्वसर्ग “`txn_`” होता है। |
| `object` | स्ट्रिंग (string) | स्थिर पहचानक; हमेशा “`balance_transaction`” लौटाता है। |
| `amount` | पूर्णांक (integer) | लेजर में हुए लेन-देन की कुल राशि (सबसे छोटी मुद्रा इकाई में); धनात्मक संख्याएँ आगमन धन को दर्शाती हैं, ऋणात्मक संख्याएँ वापसी/भुगतान को। |
| `available_on` | टाइमस्टैम्प (timestamp) | यूनिक्स एपोक टाइमस्टैम्प; यह दर्शाता है कि धन कब भुगतान के लिए उपलब्ध हो जाता है। |
| `created` | टाइमस्टैम्प (timestamp) | यूनिक्स एपोक टाइमस्टैम्प; यह दर्शाता है कि स्ट्राइप (Stripe) ने लेजर इवेंट कब जनरेट किया। |
| `currency` | स्ट्रिंग (string) | लोअरकेस में तीन अक्षरों का मुद्रा कोड (जैसे “`usd`”)। |
| `fee` | पूर्णांक (integer) | स्ट्राइप द्वारा काटी गई कुल प्रसंस्करण शुल्क (सबसे छोटी मुद्रा इकाई में)। |
| `fee_details` | ऑब्जेक्ट्स की सूची (array of objects) | शुल्कों का विस्तृत विवरण; स्ट्राइप की प्रसंस्करण शुल्क एवं ऐप शुल्क शामिल है। |
| `net` | पूर्णांक (integer) | शुद्ध लेजर प्रभाव; यह “`amount`” में से “`fee`” को घटाकर निकाला जाता है। |
| `reporting_category` | स्ट्रिंग (string) | लेखांकन वर्गीकरण; “`charge`”, “`refund`” या “`payout`” शामिल है। |
| `source` | स्ट्रिंग (string) | मूल संसाधन का पहचानक (“`ch_`”, “`re_`”, “`po_`”); पूरा ऑब्जेक्ट देखा जा सकता है। |
| `status` | स्ट्रिंग | निपटान की स्थिति। मान `available` या `pending` होते हैं। |

## त्रुटि प्रतिक्रियाएँ

| HTTP स्थिति | त्रुटि प्रकार | कोड | समाधान |
|-------------|------------|------|------------|
| `404` | `invalid_request_error` | `resource_missing` | यह सुनिश्चित करें कि `txn_` आईडी आपके वर्तमान वातावरण (लाइव या परीक्षण मोड) में मौजूद है। |

`404: Not Found`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "code": "resource_missing",
    "message": "No such balance transaction: txn_invalid9999",
    "param": "id"
  }
}
```

## इडेम्पोटेंसी एवं समायोजन

- इडेम्पोटेंसी पढ़ने के ऑपरेशनों पर लागू नहीं होती।
- वित्तीय समायोजन के लिए, शुल्कों का प्रत्यक्ष ट्रैकिंग करने के बजाय, लेन-देनों में उल्लिखित `net` को जोड़कर कुल शुद्ध निपटान राशि की गणना करें।

## संबंधित एंडपॉइंट्स

- [शेष राशि प्राप्त करें](https://pvega62.github.io/software/hi/docs/stripe-api/balance/obtain-balance.md): समायोजित एवं लंबित मुद्रा राशियों का समूहीकृत विवरण देखें।
- [धन प्रवाह की अवधारणा](https://pvega62.github.io/software/hi/docs/stripe-api/concepts/money-flow.md): शुल्क गणनाओं एवं निपटान समय-सीमाओं का विस्तृत विवरण।
