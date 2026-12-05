# पोस्टमैन मॉक सर्वर बनाएँ

> पोस्टमैन मॉक सर्वर सेट करें ताकि डेटाडॉग लॉग इनजेस्शन एपीआई (Datadog Log Ingestion API) का अनुकरण किया जा सके। लाइव डेटा भेजे बिना अनुरोध प्रारूपों एवं पाइपलाइन कार्यप्रणालियों (request formats and pipeline workflows) का परीक्षण किया जा सके।

प्रदान किए गए पोस्टमैन नमूना फ़ाइलों (Postman sample files) का उपयोग करके डेटाडॉग लॉग इनजेस्शन एपीआई का स्थानीय रूप से अनुकरण करें। अनुरोध प्रारूपों एवं त्रुटि प्रतिक्रियाओं (request formats and error responses) की जाँच करें, एवं डेटा को लाइव डेटाडॉग खाते में भेजे बिना हैंड्स-ऑन उदाहरण (hands-on examples) चलाएँ।

## पूर्व-आवश्यकताएँ

- **[पोस्टमैन](https://www.postman.com/downloads/)** (डेस्कटॉप या वेब संस्करण).
- इस प्रोजेक्ट के साथ शामिल JSON फ़ाइलें। आरंभ करने से पहले प्रत्येक को डाउनलोड करें:

| फ़ाइल | उद्देश्य |
  |---|---|
| [`DataPipeline-Environment.json`](pathname:///software/downloads/mock-postman-json/DataPipeline-Environment.json) | पुनः उपयोग योग्य चरों (variables) को परिभाषित करता है: `dd_site`, `mock_base_url`, एवं `dd_api_key`. |
| [`DataPipeline-postman-collection.json`](pathname:///software/downloads/mock-postman-json/DataPipeline-postman-collection.json) | डेटाडॉग लॉग इनजेस्शन API (`/api/v2/logs`) को वास्तविक अनुरोध भेजता है। |
| [`DataPipeline-MockServer-Collection.json`](pathname:///software/downloads/mock-postman-json/DataPipeline-MockServer-Collection.json) | पोस्टमैन (Postman) मॉक सर्वर का उपयोग करके समान एंडपॉइंट्स (endpoints) के लिए मॉक प्रतिक्रियाएँ (mock responses) कॉन्फ़िगर करता है। |

[गिटहब पर स्थित सॉफ्टवेयर रिपॉजिटरी](https://github.com/pvega62/software/tree/main/downloads/mock-postman-json) में उन्हीं फ़ाइलों को देखें।

## 1. फ़ाइलों को Postman में आयात करें।

1. पोस्टमैन (Postman) खोलें एवं “इम्पोर्ट” (Import) विकल्प चुनें।
2. एक साथ तीन डाउनलोड किए गए JSON फ़ाइलों का चयन करें।
3. टूलबार में दिए गए “एनवायरनमेंट सेलेक्टर” (Environment Selector) से **“डेटा पाइपलाइन एनवायरनमेंट”** (Data Pipeline Environment) का चयन करें.

आयात (import) के बाद, पोस्टमैन (Postman) तीन आइटमों की सूची प्रदर्शित करता है:

- **डेटा पाइपलाइन दस्तावेज़ीकरण परियोजना (Data Pipeline Documentation Project)** लाइव अनुरोधों (live requests) को भेजती है।
- “**Data Pipeline Mock Server Collection**” सहेजे गए मॉक प्रतिक्रियाओं (mock responses) को परिभाषित करता है।
- **डेटा पाइपलाइन वातावरण (Data Pipeline Environment)** उन चरों (variables) को प्रदान करता है जो दोनों संग्रहों (collections) द्वारा साझा किए जाते हैं।

## 2. मॉक सर्वर बनाएँ

1. पोस्टमैन (Postman) साइडबार में, “add” मेनू खोलें, फिर **Mock Server** चुनें।
2. **मौजूदा संग्रह (Existing Collection)** का चयन करें.
3. “Collection” के अंतर्गत, “Data Pipeline Mock Server Collection” का चयन करें। “Environment” के अंतर्गत, “Data Pipeline Environment” का चयन करें।
4. **Deploy** चुनें.
5. वर्कबेंच से मॉक सर्वर का पता कॉपी करें।

पोस्टमैन (Postman) मॉक सर्वर के लिए एक अद्वितीय पता जनरेट करता है।
`https://a12b34cd-1234-5678.mock.pstmn.io`

## 3. पर्यावरण चर (environment variable) को अपडेट करें

1. **Environments** पर जाएँ और **Data Pipeline Environment** खोलें।
2. `mock_base_url` वेरिएबल को ढूँढें।
3. कॉपी किए गए पते के साथ प्लेसहोल्डर (placeholder) बदलें:

```text title="mock_base_url"
# Before
https://mock-server-url-from-postman.io

# After
https://a12b34cd-1234-5678.mock.pstmn.io
```

4. परिवर्तन सहेजने हेतु **Save** चुनें।

## 4. अपना पहला मॉक अनुरोध भेजें

1. **Data Pipeline Mock Server Collection** में **POST /api/v2/logs** खोलें।
2. सुनिश्चित करें कि पर्यावरण चयनक **Data Pipeline Environment** दिखा रहा है।
3. **Send** चुनें।

मॉक सर्वर एक नकली (“सिम्युलेटेड”) `202 Accepted` प्रतिक्रिया (response) वापस करता है, एवं सहेजे गए उदाहरण-डेटा को फिर से प्रदर्शित (replays) करता है।

```json title="प्रतिक्रिया: 202 स्वीकृत"
{
  "status": "accepted",
  "message": "Log event received by mock server."
}
```

वास्तविक Datadog लॉग इनगेस्शन API, एक खाली JSON ऑब्जेक्ट के साथ `202 Accepted` लौटाता है (`{}`)। मॉक (नकली) सर्वर, एक पठनीय ऑब्जेक्ट लौटाता है ताकि यह सुनिश्चित किया जा सके कि मॉक सर्वर ने अनुरोध स्वीकार किया है।

## 5. त्रुटि प्रतिक्रिया का परीक्षण करें

डेटाडॉग (Datadog) उस इवेंट को अस्वीकार कर देता है जिसमें आवश्यक `message` फील्ड नहीं होता। उस अस्वीकृति को पुनः दोहराने के लिए, अनुरोध-शरीर (request body) से `message` फील्ड को हटा दें एवं फिर पुनः “Send” बटन दबाएँ। पोस्टमैन (Postman) उस अनुरोध-शरीर की जाँच हर सहेजे गए उदाहरण (saved example) के साथ करता है एवं `400` उदाहरण (example) वापस करता है।

```json title="प्रतिक्रिया: 400 दोषपूर्ण अनुरोध"
{
  "errors": [
    {
      "detail": "Malformed payload: the 'message' field is required",
      "status": "400",
      "title": "Bad Request"
    }
  ]
}
```

किसी भी बॉडी (body) की परवाह किए बिना कोई विशेष उदाहरण लौटाने के लिए, वांछित स्टेटस कोड (status code) वाला `x-mock-response-code` हेडर जोड़ें, जैसे `400`।

मॉक सर्वर केवल पहले से सहेजे गए उदाहरण को वापस भेजता है और क्रेडेंशियल्स की पुष्टि नहीं करता, इसलिए इसके पास लौटाने के लिए `401` प्रतिक्रिया नहीं होती। गुम API कुंजी का परीक्षण करने के लिए, `DD-API-KEY` हेडर हटाएँ और **Data Pipeline Documentation Project** से **POST /api/v2/logs** भेजें। [लॉग इनगेस्शन API](https://pvega62.github.io/software/hi/docs/data-pipelines/api-ingest-stream.md) पेज प्रत्येक त्रुटि कोड के लिए प्रतिक्रिया सूचीबद्ध करता है।

## 6. लाइव (live) एवं मॉक (mock) परीक्षण के बीच स्विच करें।

दोनों संग्रह (collections) एक ही पर्यावरण फ़ाइल (environment file) का उपयोग करते हैं।
वास्तविक एवं मॉक परीक्षण के बीच स्विच करने हेतु, उपयोग किए जाने वाले संग्रह को बदलें।

| लक्ष्य | संग्रह | आधार पता चर |
|---|---|---|
| वास्तविक डेटाडॉग (Datadog) के साथ परीक्षण करें | `DataPipeline-postman-collection.json` | `{{dd_site}}` → `datadoghq.com` |
| स्थानीय रूप से या ऑफलाइन पर परीक्षण करें | `DataPipeline-MockServer-Collection.json` | `{{mock_base_url}}` → आपका मॉक पता |

लाइव अनुरोध भेजने से पहले, पर्यावरण (environment) में `dd_api_key` को सेट करें। यह दृष्टिकोण आपके डेटाडॉग (Datadog) खाते में डेटा भेजने से पहले अनुरोध एवं प्रतिक्रिया के प्रारूपों (request and response formats) की जाँच करता है।

## अनुरोध प्रवाह को दृश्यमान करना

**आरेख**

```mermaid
sequenceDiagram
    participant Dev as पोस्टमैन (उपयोगकर्ता)
    participant Mock as पोस्टमैन मॉक सर्वर
    participant Resp as मॉक प्रतिक्रिया

    Dev->>Mock: POST /api/v2/logs
    Note right of Dev: हेडर: DD-API-KEY, Content-Type
    Note right of Dev: बॉडी: JSON लॉग ऐरे
    Mock-->>Resp: Evaluate against saved examples
    Resp-->>Dev: Return 202 Accepted or 400/401 error
```

**ASCII**

```text title="ASCII आरेख"
+-----------------------+                       +-----------------------+
|        Postman        |   POST /api/v2/logs   |      Mock Server      |
|       (Client)        | --------------------> |                       |
|                       |                       |  Evaluate request     |
|   - DD-API-KEY header |                       |  against examples     |
|   - JSON log body     | <-------------------- |                       |
|                       |   202 / 400 / 401     |                       |
+-----------------------+                       +-----------------------+
```

## लाइव ट्रैफिक से पहले सत्यापन

यह मॉक सर्वर सेटअप उसी सत्यापन पैटर्न को दिखाता है जिसका उपयोग आप वास्तविक API एकीकरण को विकसित या दस्तावेजीकृत करते समय करते हैं:
वास्तविक API एकीकरण विकसित करना या उसका दस्तावेज़ीकरण करना:

- लाइव ट्रैफिक भेजने से पहले **अनुरोध संरचना** और आवश्यक हेडर्स (`DD-API-KEY`, `Content-Type`) की जाँच करें।
- **JSON पेलोड्स की पुष्टि करें** कि वे अपेक्षित स्कीमा से मेल खाते हैं: लॉग ऑब्जेक्ट्स की एक ऐरे, जिनमें से प्रत्येक में एक `message` फ़ील्ड होता है।
- **टेस्ट त्रुटि संभाल** (`400`, `401`, `429`) को बिना API कोटा खपत किए या प्रोडक्शन लॉग इंडेक्स को दूषित किए करें।
- **दस्तावेज़ीकरण के उदाहरण** किसी स्थिर, दोहराने योग्य एंडपॉइंट पर बनाकर सत्यापित करें।

यही पैटर्न **Galileo सॉफ़्टवेयर डेवलपमेंट किट (SDK)** का दस्तावेज़ीकरण करते समय भी लागू होता है। आप इंस्ट्रूमेंट किए गए
फ़ंक्शनों का `dev` लॉग स्ट्रीम में परीक्षण करते हैं, उन्हें `production` में प्रोमोट करने से पहले; यह सुनिश्चित करते हुए कि मूल्यांकन
मेट्रिक्स (metrics) वास्तविक उपयोगकर्ता ट्रैफ़िक प्रवाहित होने से पहले सही ढंग से कॉन्फ़िगर हों।

## अगले कदम

- [क्लाउड ऐप लॉगों का निर्देशन](https://pvega62.github.io/software/hi/docs/data-pipelines/api-ingest-stream.md)
- [क्लाउड ऐप के लॉग्स को पाइपलाइन में भेजें](https://pvega62.github.io/software/hi/docs/data-pipelines/route-cloud-app-logs-guide.md)
- [समानांतर अवलोकन क्षमता का अवलोकन](https://pvega62.github.io/software/hi/docs/data-pipelines/before-you-begin.md)
- [इवेंट स्ट्रीम्स एवं ऑब्जर्वेबिलिटी पाइपलाइन्स](https://pvega62.github.io/software/hi/docs/data-pipelines/concept-observability-pipelines.md)
