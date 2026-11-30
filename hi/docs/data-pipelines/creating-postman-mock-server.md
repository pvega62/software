# पोस्टमैन मॉक सर्वर बनाएँ

> पोस्टमैन मॉक सर्वर सेट करें ताकि डेटाडॉग लॉग इनजेस्शन एपीआई (Datadog Log Ingestion API) का अनुकरण किया जा सके। लाइव डेटा भेजे बिना अनुरोध प्रारूपों एवं पाइपलाइन कार्यप्रणालियों (request formats and pipeline workflows) का परीक्षण किया जा सके।

प्रदान किए गए पोस्टमैन नमूना फ़ाइलों (Postman sample files) का उपयोग करके डेटाडॉग लॉग इनजेस्शन एपीआई का स्थानीय रूप से अनुकरण करें। अनुरोध प्रारूपों एवं त्रुटि प्रतिक्रियाओं (request formats and error responses) की जाँच करें, एवं डेटा को लाइव डेटाडॉग खाते में भेजे बिना हैंड्स-ऑन उदाहरण (hands-on examples) चलाएँ।

## पूर्वापेक्षाएँ

- **[पोस्टमैन](https://www.postman.com/downloads/)** (डेस्कटॉप या वेब संस्करण).
- इस प्रोजेक्ट के साथ शामिल JSON फ़ाइलें। शुरू करने से पहले प्रत्येक को डाउनलोड करें:

| फ़ाइल | उद्देश्य |
  |---|---|
| [`DataPipeline-Environment.json`](pathname:///software/downloads/mock-postman-json/DataPipeline-Environment.json) | पुन: प्रयोज्य चर परिभाषित करता है: `dd_site`, `mock_base_url`, और `dd_api_key`. |
| [`DataPipeline-postman-collection.json`](pathname:///software/downloads/mock-postman-json/DataPipeline-postman-collection.json) | Datadog Log Ingestion API (`/api/v2/logs`) को वास्तविक अनुरोध भेजता है। |
| [`DataPipeline-MockServer-Collection.json`](pathname:///software/downloads/mock-postman-json/DataPipeline-MockServer-Collection.json) | Postman मॉक सर्वर का उपयोग करके उन्हीं एंडपॉइंट्स के लिए मॉक प्रतिक्रियाएँ कॉन्फ़िगर करता है। |
[GitHub पर सॉफ़्टवेयर रिपॉजिटरी](https://github.com/pvega62/software/tree/main/downloads/mock-postman-json) में उन्हीं फ़ाइलों को ब्राउज़ करें।
## 1. फ़ाइलों को पोस्टमैन में आयात करें
1. पोस्टमैन खोलें और **इम्पोर्ट** चुनें।
2. एक साथ डाउनलोड की गई तीन JSON फ़ाइलों का चयन करें।
3. टूलबार में पर्यावरण चयनकर्ता से **डेटा पाइपलाइन पर्यावरण** चुनें।
आयात के बाद, पोस्टमैन तीन आइटम सूचीबद्ध करता है:
- **Data Pipeline Documentation Project** लाइव अनुरोध भेजता है।
- **Data Pipeline Mock Server Collection** सहेजी गई मॉक प्रतिक्रियाएँ परिभाषित करता है।
- **Data Pipeline Environment** वे वेरिएबल प्रदान करता है जो दोनों संग्रह साझा करते हैं।
## 2. मॉक सर्वर बनाएँ
1. Postman साइडबार में, एड मेनू खोलें, फिर **Mock Server** चुनें।
2. **मौजूदा संग्रह** चुनें।
3. **Collection** के अंतर्गत **Data Pipeline Mock Server Collection** चुनें।   **Environment** के अंतर्गत **Data Pipeline Environment** चुनें।
4. **डिप्लॉय** चुनें।
5. वर्कबेंच से मॉक सर्वर का पता कॉपी करें।
पोस्टमैन मॉक सर्वर के लिए एक अद्वितीय पता उत्पन्न करता है, जैसे:
`https://a12b34cd-1234-5678.mock.pstmn.io`
## 3. एनवायरनमेंट वेरिएबल अपडेट करें
1. **Environments** पर जाएँ और **Data Pipeline Environment** खोलें।
2. `mock_base_url` चर को खोजें।
3. प्लेसहोल्डर को आपके द्वारा कॉपी किए गए पते से बदलें:
```text title="mock_base_url"
# Before
https://mock-server-url-from-postman.io

# After
https://a12b34cd-1234-5678.mock.pstmn.io
```

4. बदलाव सहेजने के लिए **Save** चुनें।

1. डेटा पाइपलाइन मॉक सर्वर कलेक्शन में **POST /api/v2/logs** खोलें।

2. पक्का करें कि एनवायरनमेंट सेलेक्टर **डेटा पाइपलाइन एनवायरनमेंट** दिखा रहा है।
3. **भेजें** चुनें।

मॉक सर्वर एक नकली (“सिम्युलेटेड”) `202 Accepted` प्रतिक्रिया (response) वापस करता है, एवं सहेजे गए उदाहरण-डेटा को फिर से प्रदर्शित (replays) करता है।

## 4. अपना पहला मॉक अनुरोध भेजें
```json title="Response: 202 Accepted"
{
  "status": "accepted",
  "message": "Log event received by mock server."
}
```

वास्तविक Datadog लॉग इनगेस्शन API, एक खाली JSON ऑब्जेक्ट के साथ `202 Accepted` लौटाता है (`{}`)। मॉक (नकली) सर्वर, एक पठनीय ऑब्जेक्ट लौटाता है ताकि यह सुनिश्चित किया जा सके कि मॉक सर्वर ने अनुरोध स्वीकार किया है।

Datadog आवश्यक `message` फ़ील्ड को छोड़ने वाले इवेंट को अस्वीकार करता है। उस अस्वीकृति को दोबारा प्राप्त करने के लिए, अनुरोध बॉडी से `message` फ़ील्ड हटाएँ और फिर से **Send** चुनें। Postman बॉडी को प्रत्येक सहेजे गए उदाहरण के खिलाफ स्कोर करता है और `400` उदाहरण लौटाता है:

## 5. त्रुटि प्रतिक्रिया का परीक्षण करें
```json title="Response: 400 Bad Request"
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

शरीर (body) की परवाह किए बिना कोई विशेष उदाहरण लौटाने के लिए, आपको चाहिए `x-mock-response-code` हेडर जोड़ना है, जिसमें आपको चाहिए वह स्टेटस कोड (status code) दर्ज करना है; उदाहरण के लिए `400`.

मॉक सर्वर केवल पहले से सहेजे गए उदाहरण को वापस भेजता है और क्रेडेंशियल्स की पुष्टि नहीं करता, इसलिए इसके पास लौटाने के लिए `401` प्रतिक्रिया नहीं होती। गुम API कुंजी का परीक्षण करने के लिए, `DD-API-KEY` हेडर हटाएँ और **Data Pipeline Documentation Project** से **POST /api/v2/logs** भेजें। [Log Ingestion API](https://pvega62.github.io/software/hi/docs/data-pipelines/api-ingest-stream.md) पेज प्रत्येक त्रुटि कोड के लिए प्रतिक्रिया सूचीबद्ध करता है।

## 6. लाइव (live) एवं मॉक (mock) परीक्षण के बीच स्विच करें।

दोनों संग्रह (collections) एक ही पर्यावरण फ़ाइल (environment file) का उपयोग करते हैं।
वास्तविक एवं मॉक परीक्षण के बीच स्विच करने हेतु, उपयोग किए जाने वाले संग्रह को बदलें।

| लक्ष्य | संग्रह | आधार पता चर |
|---|---|---|
| वास्तविक डेटाडॉग (Datadog) के साथ परीक्षण करें | `DataPipeline-postman-collection.json` | `{{dd_site}}` → `datadoghq.com` |
| स्थानीय रूप से या ऑफलाइन पर परीक्षण करें | `DataPipeline-MockServer-Collection.json` | `{{mock_base_url}}` → आपका मॉक पता |

लाइव अनुरोध भेजने से पहले, पर्यावरण (environment) में `dd_api_key` को सेट करें। यह दृष्टिकोण आपके डेटाडॉग (Datadog) खाते में डेटा भेजने से पहले अनुरोध एवं प्रतिक्रिया के प्रारूपों (request and response formats) की जाँच करता है।

## अनुरोध प्रवाह को दृश्यमान करना

**Diagram**

```mermaid
sequenceDiagram
    participant Dev as Postman (उपयोगकर्ता)
    participant Mock as Postman मॉक सर्वर
    participant Resp as मॉक प्रतिक्रिया

    Dev->>Mock: POST /api/v2/logs
    Note right of Dev: हेडर: DD-API-KEY, Content-Type
    Note right of Dev: बॉडी: JSON लॉग सरणी
    Mock-->>Resp: सहेजे गए उदाहरणों से अनुरोध की तुलना करता है
    Resp-->>Dev: 202 Accepted या 400/401 त्रुटि लौटाता है
```

**ASCII**

```text title="ASCII diagram"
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

- लाइव ट्रैफिक भेजने से पहले **अनुरोध संरचना** और आवश्यक हेडर्स (`DD-API-KEY`, `Content-Type`) की जाँच करें।
- **JSON पेलोड्स की पुष्टि करें** कि वे अपेक्षित स्कीमा से मेल खाते हैं: लॉग ऑब्जेक्ट्स की एक ऐरे, जिनमें से प्रत्येक में एक `message` फ़ील्ड होता है।
- **टेस्ट त्रुटि संभाल** (`400`, `401`, `429`) को बिना API कोटा खपत किए या प्रोडक्शन लॉग इंडेक्स को दूषित किए करें।
- **दस्तावेज़ीकरण के उदाहरण** किसी स्थिर, दोहराने योग्य एंडपॉइंट पर बनाकर सत्यापित करें।

यही पैटर्न **गैलिलियो सॉफ़्टवेयर डेवलपमेंट किट (SDK)** का दस्तावेज़ीकरण करते समय भी लागू होता है। आप इंस्ट्रूमेंट किए गए फ़ंक्शन `dev` लॉग स्ट्रीम में `production` पर प्रोमोट करने से पहले जाँचते हैं, ताकि वास्तविक उपयोगकर्ता ट्रैफ़िक आने से पहले मूल्यांकन मेट्रिक्स सही तरीके से कॉन्फ़िगर हो जाएँ।

## अगले चरण

- [इवेंट स्ट्रीम एवं अवलोकन पाइपलाइनें](https://pvega62.github.io/software/hi/docs/data-pipelines/api-ingest-stream.md)
- [क्लाउड ऐप के लॉग्स को पाइपलाइन में भेजें](https://pvega62.github.io/software/hi/docs/data-pipelines/route-cloud-app-logs-guide.md)
- [समानांतर अवलोकन क्षमता का अवलोकन](https://pvega62.github.io/software/hi/docs/data-pipelines/before-you-begin.md)
- [इवेंट स्ट्रीम्स एवं ऑब्जर्वेबिलिटी पाइपलाइन्स](https://pvega62.github.io/software/hi/docs/data-pipelines/concept-observability-pipelines.md)

एक वास्तविक API एकीकरण का विकास या दस्तावेजीकरण:
**Galileo सॉफ़्टवेयर डेवलपमेंट किट (SDK)** का दस्तावेजीकरण करते समय भी यही पैटर्न लागू होता है। आप इंस्ट्रूमेंट किए गए
