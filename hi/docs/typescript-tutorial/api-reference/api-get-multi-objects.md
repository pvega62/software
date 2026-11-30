# multiGetObjects

> Sui TypeScript SDK में SuiClient के multiGetObjects मेथड का विस्तृत API संदर्भ। पैरामीटर स्कीमा, प्रतिक्रिया पैकेज, आंशिक विफलता प्रबंधन, चंकिंग रणनीतियाँ, एवं ऑब्जेक्टों पर बैच क्वेरी करने हेतु कोड उदाहरण सीखें।

## `multiGetObjects`

कई ऑब्जेक्ट क्वेरीज़ को एक नेटवर्क कॉल में संयोजित करने के लिए इस विधि का उपयोग करें। यह दृष्टिकोण व्यक्तिगत रूप से ऑब्जेक्ट्स क्वेरी करने की तुलना में लेटेंसी को कम करता है। `multiGetObjects` सीधे फुलनोड की स्थानीय स्थिति से पढ़ता है। यह बिना किसी ट्रांजैक्शन या गैस के तुरंत चलता है।

- **पैकेज:** `SuiClient`
- **पैकेज:** `@mysten/sui/client`
- **ऑपरेशन का प्रकार:** पठन ऑपरेशन

---

## अवलोकन

लूप में `multiGetObjects` को कॉल करना `getObject` की तुलना में कहीं अधिक कुशल है। यह एक ही रिमोट प्रोसीजर कॉल (RPC) में कई ऑब्जेक्ट क्वेरीज़ को संयोजित करके नेटवर्क विलंब को कम करता है।

32-बाइट हेक्साडेसिमल ऑब्जेक्ट आईडी के आधार पर एक बैच अनुरोध में कई Sui ऑब्जेक्ट्स के ऑन-चेन विवरण और मेटाडेटा प्राप्त करता है।
```text title="Sequential vs batch comparison"
Sequential getObject (N Round Trips):
App ── getObject(A) ──► Fullnode ──► App ── getObject(B) ──► Fullnode

Batch multiGetObjects (1 Round Trip):
App ──────────── multiGetObjects([A, B, C]) ────────────► Fullnode
App ◄─────────── [ResultA, ResultB, ResultC] ─────────── Fullnode
```

## सिग्नेचर

```typescript title="Signature"
client.multiGetObjects(input: MultiGetObjectsParams): Promise<SuiObjectResponse[]>
```

## पैरामीटर

यह विधि एक कॉन्फ़िगरेशन ऑब्जेक्ट (configuration object) स्वीकार करती है, जिसमें निम्नलिखित गुण (properties) होते हैं:

| पैरामीटर | प्रकार | आवश्यक | विवरण |
| :--- | :--- | :--- | :--- |
| `ids` | `string[]` | **हाँ** | 32-बाइट के हेक्साडेसिमल ऑब्जेक्ट आईडी (Object IDs) का एक सरणी। |
| `options` | `SuiObjectDataOptions` | नहीं | कॉन्फ़िगरेशन फ़्लैग्स, विशिष्ट डेटा फील्डों को चालू/बंद करने हेतु। **सभी** अनुरोधित ऑब्जेक्ट्स पर लागू होते हैं। |

:::note
अधिकांश सार्वजनिक RPC नोड्स प्रति अनुरोध के लिए आमतौर पर 50 आईडी (IDs) की सीमा लागू करते हैं। बड़े बैचों के लिए, आपको अपनी सूची (array) को छोटे-छोटे हिस्सों में विभाजित करना होगा।
:::

---

## रिटर्न वैल्यू

यह एक `Promise` लौटाता है, जो `SuiObjectResponse` ऑब्जेक्ट्स का एक **सरणी** (array) है।

सरणी का क्रम बिल्कुल ही उसी क्रम से मेल खाता है जिसमें `ids` अनुरोध (request) में पास किया गया है:

```json title="Response"
[
  {
    "data": { "objectId": "0xA...", "version": "1" }
  },
  {
    "error": { "code": "notExists", "object_id": "0xB..." }
  },
  {
    "data": { "objectId": "0xC...", "version": "5" }
  }
]
```

---

## उपयोग के उदाहरण

### बल्क फेच गैर-परिवर्तनीय टोकन का मेटाडेटा एकत्र करें एवं उनके विशेषताओं (attributes) को प्रदर्शित करें।
गैर-प्रतिस्थापनीय टोकन के आईडी (IDs) की सूची को प्राप्त करें। अनुरोध में ऑन-चेन (on-chain) फील्ड एवं छवियों के URL भी शामिल होंगे।

```javascript title="bulkFetch.js"
const objectIds = ['0x123...', '0x456...', '0x789...'];

const results = await client.multiGetObjects({
    ids: objectIds,
    options: {
        showContent: true,
        showDisplay: true
    }
});

// Process the results
results.forEach((result) => {
    if (result.data) {
        console.log("Found Item:", result.data.display?.data?.name);
    } else {
        console.warn("Item failed to load:", result.error);
    }
});
```

### बड़ी आईडी सूचियों को बैचिंग (batching) सीमाओं के कारण छोटे-छोटे भागों में विभाजित करें।
चूँकि अधिकांश सार्वजनिक RPC नोड्स पर प्रति अनुरोध केवल 50 आइटम ही प्राप्त किए जा सकते हैं, इसलिए बड़ी सूचियों के लिए “चंकिंग” (chunking) तकनीक का उपयोग करें।

```javascript title="chunking.js"
import { chunk } from 'lodash'; // or your own helper

const allIds = [/* ... array of 200 IDs ... */];
const CHUNK_SIZE = 50;
const chunks = chunk(allIds, CHUNK_SIZE);

for (const batch of chunks) {
    const batchResults = await client.multiGetObjects({
        ids: batch,
        options: { showType: true }
    });
    // Process batchResults...
}
```

---

## सर्वोत्तम अभ्यास

एक सामान्य डेटाबेस क्वेरी के विपरीत, जो त्रुटि की स्थिति में पूरी बैच को रोक सकती है, `multiGetObjects` प्रत्येक आईडी (ID) के लिए परिणाम वापस करता है। भले ही कोई ऑब्जेक्ट विफल हो जाए (जैसे कि किसी लेन-देन के कारण), बैच में शेष आइटम फिर भी सफलतापूर्वक वापस किए जाते हैं। हमेशा वापस की गई सूची में प्रत्येक आइटम के लिए `data` एवं `error` की जाँच करें।

एसडीके इनपुट ऐरे के इंडेक्स क्रम को संरक्षित करता है:
- `results[0]` का संबंध `ids[0]` से है.
- `results[1]` का संबंध `ids[1]` से है.

आप इस क्रम पर भरोसा कर सकते हैं कि परिणामों को सीधे आपके मूल डेटा स्रोत में मैप किया जा सके।

---

### प्रत्येक आइटम के लिए आंशिक विफलताओं को संभालें
### सूचकांक-क्रम संरक्षण पर भरोसा करें

## यह भी देखें

- **[`getObject`](https://pvega62.github.io/software/hi/docs/typescript-tutorial/api-reference/api-get-object.md)**: एक ऑन-चेन ऑब्जेक्ट के विवरण प्राप्त करें।
- **[`getOwnedObjects`](https://pvega62.github.io/software/hi/docs/typescript-tutorial/api-reference/api-get-owned-objects.md)**: एक विशेष पते के स्वामित्व वाली सभी ऑब्जेक्टों की सूची।
- **[ऑब्जेक्ट डेटा कैसे प्राप्त करें](https://pvega62.github.io/software/hi/docs/typescript-tutorial/sui-data-fetcher.md)**: एक चरण-दर-चरण ट्यूटोरियल, जो Node.js स्क्रिप्ट में “पढ़ने” (read) संबंधी ऑपरेशनों का उपयोग करता है।
- **[The SuiClient Architecture](https://pvega62.github.io/software/hi/docs/typescript-tutorial/sui-client-concept.md)**: `SuiClient` एवं पठन/प्रसंस्करण संचालनों का सैद्धांतिक अवलोकन.
