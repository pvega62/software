# दर सीमाएँ (Rate Limits) एवं बैकऑफ़

> प्रति प्रमाणपत्र कोटा (Per-Credential Quotas), 429 कोड के साथ ‘Retry-After’ हेडर, एवं एक ऐसा बैकऑफ़ लूप जो व्यस्त अवधि में भी काम करता है।

सीमाएँ प्रमाणपत्र (Credential) पर लागू होती हैं, न कि कनेक्शन पर; एक API कुंजी के पीछे दस अनुरोधकर्ता उस कुंजी की सीमा को साझा करते हैं। एक ही सर्वर पर मौजूद दो कुंजियाँ एक-दूसरे की सीमाओं को प्रभावित नहीं करतीं।

## 429 कोड का परिणाम

```http title="429 Too Many Requests"
HTTP/1.1 429 Too Many Requests
content-type: application/problem+json
retry-after: 12
x-ratelimit-remaining: 0

{
  "type": "https://api.bludhavenpets.com/errors/rate-limited",
  "title": "Rate Limited",
  "status": 429,
  "detail": "The credential exceeded its window. Retry in 12 seconds.",
  "instance": "/animals"
}
```

| हेडर | अर्थ |
|---|---|
| `Retry-After` | अगले प्रयास से पहले प्रतीक्षा करने के लिए सेकंड |
| `X-RateLimit-Remaining` | वर्तमान विंडो में छोड़े गए अनुरोध; जिनका विवरण यहाँ `0` पर दिया गया है। |

`Retry-After` | यह सर्वर का खुद का जवाब है; देरी का अनुमान न लगाएँ, क्योंकि निर्धारित समय की प्रतीक्षा या तो समय की बर्बादी है या अनुरोधों को छूट जाने का कारण बन सकती है।

## प्रकाशित की गई सीमाएँ

| प्रमाणपत्र वर्ग (Credential Class) | खिड़की (Window) | अनुरोध (Requests) |
|---|---|---|
| POS रजिस्टर कुंजी (POS Register Key) | घंटे के हिसाब से (Rolling Minute) | 300 |
| सर्वर जॉब कुंजी | लगातार मिनट | 120 |
| पार्टनर बेयरर टोकन | लगातार मिनट | 120 |
| अडॉप्टर सत्र टोकन | लगातार मिनट | 60 |

“429” सबसे प्रामाणिक संकेत है; तालिका को योजना-मार्गदर्शिका के रूप में एवं शीर्षक को तथ्य के रूप में मानें।

## क्यों कोई रजिस्टर सीमा तक पहुँच जाता है?

हर बिक्री के बाद इन्वेंट्री का सिंक्रोनाइज़ेशन करने वाला रजिस्टर, व्यस्त शनिवार को अपनी अनुमति (अलोकेशन) खत्म कर देता है; तीन आदतें इसे सीमा के भीतर रखती हैं।

- इन्वेंट्री का बैच-आधारित लेखन लेन-देन के अंत में होता है, न कि प्रत्येक स्कैन पर।
- `GET /retail/inventory` का पोलिंग (पूछताछ) टाइमर के आधार पर होता है; प्रत्येक स्क्रीन पर पोलिंग करने वाले रजिस्टर का ट्रैफ़िक बढ़ जाता है।
- पशु-कैटलॉग को कैश में संग्रहीत करें; एक ही दस प्रोफाइल दिखाने वाले फ्लोर के लिए केवल एक ही डेटा-लोड की आवश्यकता होती है।

## कार्यशील “बैकऑफ़” (backoff) तकनीक…

`Retry-After` को पढ़ें, उतना समय प्रतीक्षा करें, एवं एक छोटा यादृच्छिक ऑफसेट (offset) जोड़ें ताकि रजिस्टर एक ही सेकंड में दोबारा प्रयास न करें।

```javascript title="Node.js"
async function callWithRetry(request, { attempts = 4 } = {}) {
  for (let attempt = 1; attempt <= attempts; attempt += 1) {
    const response = await request();
    if (response.status !== 429) return response;

    const retryAfter = Number(response.headers.get('retry-after') ?? attempt * 2);
    const jitter = Math.floor(Math.random() * 500);
    await new Promise((resolve) => setTimeout(resolve, retryAfter * 1000 + jitter));

    if (attempt === attempts) return response;
  }
}
```

```python title="Python"
import random
import time

import requests


def call_with_retry(request, attempts=4):
    for attempt in range(1, attempts + 1):
        response = request()
        if response.status_code != 429:
            return response
        retry_after = int(response.headers.get("Retry-After", attempt * 2))
        time.sleep(retry_after + random.uniform(0, 0.5))
    return response
```

दोनों लूप (loops) अंतिम “429” संकेत को ही वापस करते हैं; अपना बजट खत्म कर चुके कॉलर को असफलता का लॉग रखना होता है।

## पुनः प्रयास

“429” का मतलब है कि प्लेटफॉर्म ने अनुरोध को चलने से पहले ही अस्वीकार कर दिया। `GET`, `PUT`, एवं `DELETE` के लिए पुनः प्रयास करना सुरक्षित है।

`POST` के लिए पहले `Idempotency-Key` की आवश्यकता होती है; अन्यथा पुनः प्रयास मूल अनुरोध की प्रतिकृति हो जाएगा। `POST /refunds` के लिए पहले ही हेडर (header) आवश्यक है। इसी कारण, इसे अन्य अनुरोधों के साथ भी भेजा जाना चाहिए।

## सैंडबॉक्स (Sandbox) का कार्य

सैंडबॉक्स गेटवे (sandbox gateway) कोई क्वोटा (quota) लागू नहीं करता; यह हर अनुरोध का जवाब देता है, ताकि पाठक कंसोल (console) का अवलोकन कर सके। `429` का जवाब पहले से ही “कॉन्ट्रैक्ट” (contract) में उपलब्ध होता है, एवं प्रोडक्शन गेटवे (production gateway) उसी जवाब को वापस करता है।

ऐसा सैंडबॉक्स जो अपने स्वयं के पुनरावलोकन प्रक्रम पर नियंत्रण रखता है, “बैकऑफ” (backoff) संबंधी कोई जानकारी नहीं देता; इसलिए दोनों गेटवे जानबूझकर अलग-अलग कार्य करते हैं।

## संबंधित मार्गदर्शिकाएँ

- [त्रुटियाँ एवं समस्याओं का विवरण](https://pvega62.github.io/software/hi/docs/platform-api/errors.md) – ये पुनरावृत्तियाँ (retries) इन त्रुटियों के कारण होती हैं।
- [पेजिनेशन](https://pvega62.github.io/software/hi/docs/platform-api/pagination.md) – पहली प्रतिक्रिया में “429” कोड प्राप्त होने का सामान्य कारण पेजिनेशन संबंधी समस्याएँ होती हैं।
- [परीक्षण अनुरोध](https://pvega62.github.io/software/hi/docs/platform-api/test-requests.md) – तीन लक्ष्य (targets), एवं प्रत्येक लक्ष्य के अनुसार किए जाने वाले कार्य।
