# वेबहुक सिग्नेचर एवं सत्यापन

> आउटबाउंड प्लेटफॉर्म इवेंट्स पर HMAC-SHA256 सिग्नेचरों का सत्यापन करें, टाइमस्टैम्प के साथ रिप्ले हमलों से सुरक्षित रहें, एवं सैंडबॉक्स गेटवे से डिस्पैच का परीक्षण करें।

ब्लूडहेवन पेट्स प्लेटफॉर्म, जीवन-चक्र इवेंट्स (life-cycle events) के दौरान (जो सीधे HTTP अनुरोध चक्र से बाहर होते हैं), असिंक्रोनस वेबहुक्स (asynchronous webhooks) प्रदान करता है।

आज दो इवेंट डिस्पैच हुए:

| इवेंट | जब फायर किया गया | पेलोड हाइलाइट्स |
|---|---|---|
| `adoption.hold.expired` | 30 मिनट बाद बिना किसी आवेदन के बुकिंग समाप्त हो जाती है | `hold_id`, `animal_id`, `reason` |
| `veterinary.clearance.filed` | नगरपालीय पशुचिकित्सक द्वारा प्रमाणन दर्ज किया जाता है; जिससे जानवर का गोद लेना संभव हो जाता है | `animal_id`, `certificate_number`, `status` |

प्रत्येक डिलीवरी, HTTP `POST` के रूप में भेजी जाती है; इसमें JSON पेलोड एवं `X-Bludhaven-Signature` हेडर में HMAC-SHA256 हस्ताक्षर होते हैं।

## सिग्नेचरों का सत्यापन क्यों करें?

एक सार्वजनिक वेबहुक एंडपॉइंट (public webhook endpoint), इंटरनेट से आने वाले ट्रैफ़िक को स्वीकार करता है। बिना क्रिप्टोग्राफिक सत्यापन के:

- हमलावर, पशुओं को समय से पहले रिहा करने हेतु `adoption.hold.expired` इवेंट को नकल सकता है।
- हमलावर, अनिवार्य रेबीज क्वारंटीने को दरकिनार करने के लिए एक नकली `veterinary.clearance.filed` इवेंट इंजेक्ट कर सकता है।
- हमलावर, पुराने, वैध पेलोड को दोबारा चला सकता है जिससे डुप्लिकेट प्रोसेसिंग हो सकती है।

हस्ताक्षर सत्यापन से पता चलता है कि ब्लूडहेवन पेट्स (Blüdhaven Pets) ने उस पेलोड को तैयार किया है एवं कि डिलीवरी ताज़ी है।

## हस्ताक्षर हेडर का प्रारूप…

`X-Bludhaven-Signature` हेडर में एक UNIX टाइमस्टैम्प एवं एक HMAC-SHA256 हेक्स डाइजेस्ट होता है:

```http
X-Bludhaven-Signature: t=1795123456,v1=5d41402abc4b2a76b9719d911017c5926c459992f026a0b72a6a8b1a7f05252b
```

- `t`: गेटवे द्वारा डिलीवरी पर हस्ताक्षर किए जाने के समय का UNIX एपॉक टाइमस्टैम्प सेकंड में।
- `v1`: आपके वेबहुक साइनिंग सीक्रेट का उपयोग करके `t={timestamp},v1={raw_body}` पर गणना किया गया छोटे अक्षरों वाला हेक्साडेसिमल HMAC-SHA256 डाइजेस्ट।

## हस्ताक्षर की पुष्टि Python में भी की जा सकती है।

सैंडबॉक्स में परीक्षण किया जा सकता है; सैंडबॉक्स गेटवे एक परीक्षण एंडपॉइंट प्रदान करता है। यह एक वास्तविक पेलोड पर हस्ताक्षर करता है एवं हेडर वापस करता है।

```javascript title="verify-webhook.mjs"
import crypto from 'node:crypto';

export function verifyWebhookSignature({ rawBody, signatureHeader, secret, toleranceSeconds = 300 }) {
  if (!signatureHeader) {
    throw new Error('Missing X-Bludhaven-Signature header');
  }

  // 1. Extract timestamp and signature from the header
  const elements = Object.fromEntries(
    signatureHeader.split(',').map((pair) => pair.split('='))
  );

  const timestamp = parseInt(elements.t, 10);
  const expectedSignature = elements.v1;

  if (isNaN(timestamp) || !expectedSignature) {
    throw new Error('Malformed X-Bludhaven-Signature header');
  }

  // 2. Reject replays outside tolerance window (default 5 minutes)
  const currentTime = Math.floor(Date.now() / 1000);
  if (Math.abs(currentTime - timestamp) > toleranceSeconds) {
    throw new Error('Webhook timestamp falls outside tolerance window');
  }

  // 3. Recreate the signed string: t={timestamp},v1={raw_body}
  const signedPayload = `t=${timestamp},v1=${rawBody}`;

  // 4. Compute expected HMAC-SHA256
  const computedSignature = crypto
    .createHmac('sha256', secret)
    .update(signedPayload, 'utf8')
    .digest('hex');

  // 5. Compare in constant time to prevent timing attacks. A digest of the
  // wrong length makes timingSafeEqual throw RangeError, so check the length.
  const computed = Buffer.from(computedSignature, 'hex');
  const expected = Buffer.from(expectedSignature, 'hex');
  const valid =
    computed.length === expected.length &&
    crypto.timingSafeEqual(computed, expected);

  if (!valid) {
    throw new Error('Invalid webhook signature');
  }

  return JSON.parse(rawBody);
}
```

## प्राप्तकर्ता को इस एंडपॉइंट की ओर निर्देशित करें ताकि बैकग्राउंड इवेंट की प्रतीक्षा किए बिना ही हस्ताक्षर प्रक्रिया का परीक्षण किया जा सके।

```python title="verify_webhook.py"
import hmac
import hashlib
import time
import json

def verify_webhook(raw_bytes: bytes, sig_header: str, secret: str, tolerance: int = 300) -> dict:
    parts = dict(item.split("=", 1) for item in sig_header.split(","))
    timestamp = int(parts.get("t", 0))
    expected_hex = parts.get("v1", "")

    if abs(time.time() - timestamp) > tolerance:
        raise ValueError("Timestamp outside acceptable replay window")

    signed_data = f"t={timestamp},v1=".encode("utf-8") + raw_bytes
    computed_hex = hmac.new(secret.encode("utf-8"), signed_data, hashlib.sha256).hexdigest()

    if not hmac.compare_digest(computed_hex, expected_hex):
        raise ValueError("Signature mismatch")

    return json.loads(raw_bytes.decode("utf-8"))
```

## सैंडबॉक्स में टेस्ट डिस्पैच

सैंडबॉक्स गेटवे एक परीक्षण डिस्पैच एंडपॉइंट प्रदान करता है; यह वास्तविक पेलोड पर हस्ताक्षर करता है एवं हेडर वापस करता है। प्राप्तकर्ता को इस एंडपॉइंट की ओर निर्देशित करें ताकि बैकग्राउंड इवेंट की प्रतीक्षा किए बिना ही हस्ताक्षर प्रबंधन का परीक्षण किया जा सके।

संदर्भ कंसोल, उसी कॉल को **Webhooks** के अंतर्गत सूचीबद्ध करता है। **Browser demo** सर्वर का चयन करें एवं उस पर डेटा भेजें। डेमो, अनुरोध के समय प्रकाशित सीक्रेट के साथ हस्ताक्षर करता है; इसलिए कंसोल से कॉपी किया गया हेडर, `whsec_sandbox_bludhaven_test_secret_9981` के साथ मिलाने पर सही प्रमाणित होता है। संग्रहीत फिक्स्चर में पुराना टाइमस्टैम्प एवं डाइजेस्ट होता है।

```bash
curl -X POST https://sandbox.bludhaven-pets.workers.dev/webhooks/test-dispatch \
  -H "Content-Type: application/json" \
  -o webhook-dispatch.json
```

कोई बॉडी (body) न भेजें; गेटवे (gateway) अपना पूरा पेलोड (payload) ही भेजता है। `{"event": "veterinary.clearance.filed"}` को भेजने पर वही पेलोड प्राप्त होता है।

```json title="webhook-dispatch.json"
{
  "dispatched": true,
  "event": "adoption.hold.expired",
  "secret_used": "whsec_sandbox_bludhaven_test_secret_9981",
  "headers": {
    "Content-Type": "application/json",
    "X-Bludhaven-Signature": "t=1795123456,v1=5d41402abc4b...",
    "X-Bludhaven-Timestamp": "1795123456"
  },
  "payload": {
    "id": "evt_wh_901ab2cd",
    "event": "adoption.hold.expired",
    "created_at": "2026-11-19T13:30:00Z",
    "data": {
      "hold_id": "hld_a8f90b",
      "animal_id": "pet_krypto_210",
      "reason": "30_MINUTE_WINDOW_LAPSED"
    }
  },
  "verification_guide": {
    "scheme": "HMAC-SHA256",
    "signed_template": "t={timestamp},v1={raw_body}",
    "header_format": "t={timestamp},v1={hex_signature}"
  }
}
```

प्रतिक्रिया (response) में हस्ताक्षरण सीक्रेट (signing secret), गणना किया गया हस्ताक्षर (computed signature) एवं पेलोड (payload) शामिल होता है। इसे सैंडबॉक्स वर्कर रिपॉजिटरी (sandbox worker repository) में मौजूद सत्यापक (verifier) के साथ जाँचें।

```bash
node scripts/verify-webhook.mjs webhook-dispatch.json
```

```text title="आउटपुट"
event             adoption.hold.expired
secret            whsec_sandbox_bludhaven_test_secret_9981
signature header  t=1795123456,v1=5d41402a...
computed header   t=1795123456,v1=5d41402a...
signature match   YES
delivery age      2s (tolerance 300s): fresh

PASS: HMAC-SHA256 signature verified.
```

सत्यापक, प्रतिक्रिया को फ़ाइल से पढ़कर डाइजेस्ट (digest) की पुनः गणना करता है। पेलोड को कभी भी शेल वेरिएबल (shell variable) या इनलाइन `node -e` स्ट्रिंग (inline `node -e` string) के माध्यम से पास न करें।

पेलोड में कोई एक अक्षर बदलने पर सत्यापक, `1` के साथ `FAIL: signature does not match` प्रदान करता है।

सत्यापक, 300 सेकंड से पुराने डेटा को भी अस्वीकार कर देता है; ऐसे में पुनरावृत्ति (replay) की सुविधा उपलब्ध नहीं होती। आर्काइव किए गए डेटा को पुनः प्रस्तुत करते समय `--ignore-age` को ही भेजें।

## संबंधित गाइड

- [डोमेन मॉडल](https://pvega62.github.io/software/hi/docs/platform-api/domain-model.md) – अपनान संबंधी प्रक्रियाएँ एवं जीवनचक्र ट्रिगर।
- [प्रमाणीकरण एवं दायरे](https://pvega62.github.io/software/hi/docs/platform-api/authentication.md) – API कुंजी (API key) एवं OAuth प्रमाणपत्रों का प्रबंधन।
