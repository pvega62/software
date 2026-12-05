# रिफंड बनाएँ

> किसी भुगतान के लिए पूर्ण या आंशिक रिफंड शुरू करें।

कैप्चर किए गए शुल्क या PaymentIntent के लिए पूरा या आंशिक रिफंड जारी करता है। निपटाई गई धनराशि को लेन-देन की मुद्रा में ग्राहक के मूल भुगतान तरीके पर लौटाता है।

POST `https://api.stripe.com/v1/refunds`

:::note[बैलेंस सीमाएँ]
आप कैप्चर किए गए चार्ज की अब तक रिफंड न की गई शेष राशि से अधिक रिफंड नहीं कर सकते। Stripe पहले ही पूरी तरह रिफंड हो चुके चार्ज पर रिफंड अस्वीकार कर देता है, और शेष बैलेंस से अधिक राशि को भी अस्वीकार कर देता है।

:::

## उदाहरण

**cURL**

```bash title="cURL"
curl -X POST https://api.stripe.com/v1/refunds \
  -u "sk_test_51Mz0...:" \
  -H "Idempotency-Key: refund_ord_9921_full" \
  -d "payment_intent=pi_3Rsx4dDtWMrPDtgt0mUrePJ9" \
  -d "amount=2120" \
  -d "reason=requested_by_customer"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const refund = await stripe.refunds.create(
  {
    payment_intent: 'pi_3Rsx4dDtWMrPDtgt0mUrePJ9',
    amount: 2120,
    reason: 'requested_by_customer',
  },
  {
    idempotencyKey: 'refund_ord_9921_full',
  }
);

console.log('Refund status:', refund.status);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

refund = stripe.Refund.create(
    payment_intent="pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
    amount=2120,
    reason="requested_by_customer",
    idempotency_key="refund_ord_9921_full",
)

print(f"Refund status: {refund.status}")
```

## पैरामीटर

### बॉडी पैरामीटर्स

| पैरामीटर | प्रकार (Type) | आवश्यक है या नहीं | विवरण (Description) |
|-----------|------|----------|-------------|
| `payment_intent` | string | Conditional | रिफंड के लिए PaymentIntent की पहचानकर्ता (Identifier): `payment_intent` या `charge` में से कोई एक प्रदान करें। |
| `charge` | string | Conditional | वापस किए जाने वाले शुल्क की पहचान (`ch_123`): `payment_intent` या `charge` में से कोई एक विकल्प दर्ज करें। |
| `amount` | ऑब्जेक्ट | वैकल्पिक | आंतरिक लेखांकन हेतु कुंजी-मान जोड़े (अधिकतम 50 कुंजियाँ, प्रत्येक कुंजी 40 अक्षरों तक); |
| `reason` | स्ट्रिंग | वैकल्पिक | कोड का कारण। अनुमेय मानों में `duplicate`, `fraudulent`, या `requested_by_customer` शामिल हैं। `fraudulent` का चयन करने से भुगतान विधि आपकी “Radar” ब्लॉक सूची में जोड़ दी जाती है। |
| `metadata` | ऑब्जेक्ट | वैकल्पिक | आंतरिक लेखांकन संदर्भों के लिए कुंजी-मान जोड़े। 50 तक कुंजियाँ, जिनकी लंबाई 40 अक्षरों तक सीमित है। |
| `refund_application_fee` | स्ट्रिंग की सूची | वैकल्पिक | वापस किए गए ऑब्जेक्ट में नेस्टेड विशेषताएँ (जैसे `true`)। |
| `reverse_transfer` | बूलियन (Boolean) | वैकल्पिक (Optional) | जब `true` हो, तो कनेक्टेड खाते से रिफंड के अनुपात में हस्तांतरित धन वापस ले लिया जाता है। |
| `expand[]` | स्ट्रिंग्स का सरणी | वैकल्पिक | लौटाए गए ऑब्जेक्ट पर नेस्टेड एट्रिब्यूट्स (nested attributes) को विस्तारित करता है, जैसे `expand[]=balance_transaction`। |

## प्रतिक्रियाएँ

| कोड (Code) | स्थिति (Status) | विवरण (Description) |
|------|--------|-------------|
| `200` | ठीक है | बनाए गए रिफंड (Refund) ऑब्जेक्ट को `status: "succeeded"` या `"pending"` के साथ वापस करता है। |
| `400` | Conflict | एक ही समय में किए गए रिफंड प्रयासों से संघर्ष होता है। |
| `401` | अनधिकृत (Unauthorized) | गुप्त कुंजी (Secret Key) लुप्त या समाप्त हो गई है। |
| `409` | संघर्ष | समानांतर रिफंड प्रयास से हुआ अद्वितीयकता (Idempotency) संघर्ष। |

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
  "metadata": {},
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
| `balance_transaction` | स्ट्रिंग | धन-स्थानांतरण दर्शाने वाले लेन-देन का पहचानकर्ता। |
| `charge` | स्ट्रिंग | रिफंड की गई राशि का पहचानकर्ता। |
| `payment_intent` | स्ट्रिंग | रिफंड की गई भुगतान इच्छा का पहचानकर्ता। |
| `reason` | स्ट्रिंग | बनाते समय प्रदान किया गया कारण-कोड, या “`null`”。 |
| `status` | स्ट्रिंग | निपटान की स्थिति; मान “`pending`”, “`requires_action`”, “`succeeded`”, “`failed`” या “`canceled`” होते हैं। |

## त्रुटि प्रतिक्रियाएँ

| HTTP स्थिति | त्रुटि प्रकार | कोड | समाधान |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `charge_already_refunded` | अपने स्थानीय डेटाबेस में शुल्क-स्थिति की जाँच करें; शुल्क-शेष राशि पहले ही शून्य है। |
| `400` | `invalid_request_error` | `amount_too_large` | शेष अनरिफंडित शुल्क-शेष से कम या बराबर राशि निर्दिष्ट करें। |

`400: Bad Request` एंडपॉइंट

```json title="प्रतिक्रिया"
{
  "error": {
    "type": "invalid_request_error",
    "code": "charge_already_refunded",
    "message": "The charge you are attempting to refund has already been refunded."
  }
}
```

## आइडेम्पोटेंसी एवं वेबफ़ुक समन्वय

रिफंड शुरू करते समय हमेशा “`Idempotency-Key`” हेडर प्रदान करें। यदि क्लाइंट 200 प्रतिक्रिया प्राप्त करने से पहले नेटवर्क कनेक्टिविटी टूट जाती है, तो वही अनुरोध पुनः भेजें। स्ट्राइप (Stripe) सुनिश्चित करता है कि 24 घंटों की अवधि के भीतर समान कुंजियों के लिए दोहराए गए रिफंड नहीं जाएँगे। “`charge.refunded`” वेबफ़ुक्स (webhooks) को सुनकर ऑर्डर-स्थितियों को असिंक्रोनस रूप से अपडेट करें।

## संबंधित एंडपॉइंट्स एवं अवधारणाएँ

- [रिफंडों की सूची](https://pvega62.github.io/software/hi/docs/stripe-api/refund/list-refunds.md): पृष्ठों में विभाजित ऐतिहासिक रिफंड डेटा प्राप्त करें।
- [रिफंड प्राप्त करें](https://pvega62.github.io/software/hi/docs/stripe-api/refund/retrieve-refund.md): किसी विशेष रिफंड संबंधी ट्रैकिंग-नंबर एवं निपटान-विवरण देखें।
- [धन-प्रवाह की अवधारणा](https://pvega62.github.io/software/hi/docs/stripe-api/concepts/money-flow.md): रिफंड-घटनाओं पर शुल्क-धारण एवं शेष-राशि-समायोजनों की समीक्षा करें।
