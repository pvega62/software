# getOwnedObjects

> Sui TypeScript SDK में SuiClient getOwnedObjects मेथड का विस्तृत API संदर्भ। पैरामीटर स्कीम, कर्सर-आधारित पेजिनेशन, फिल्टर, एवं स्वामित्व वाली ऑब्जेक्टों को क्वेरी करने हेतु कोड उदाहरण।

## `getOwnedObjects`

इस मेथड का उपयोग वॉलेट डैशबोर्डों को भरने एवं उपयोगकर्ता के इन्वेंटरी का प्रबंधन करने हेतु किया जाता है। एक खाते में हजारों ऑब्जेक्ट हो सकते हैं।

इस विधि का उपयोग वॉलेट डैशबोर्डों को भरने एवं उपयोगकर्ता संपत्तियों (ऑब्जेक्ट्स) का प्रबंधन करने हेतु किया जाता है। एक खाते में हजारों ऑब्जेक्ट हो सकते हैं। Sui API, मालिकाना हुए ऑब्जेक्ट्स को अलग-अलग पृष्ठों पर प्रदर्शित करता है, एवं पृष्ठों को कर्सर-आधारित पेजिनेशन (cursor-based pagination) के माध्यम से नियंत्रित किया जाता है। JSON RPC (JavaScript Object Notation Remote Procedure Call) का उपयोग इस अनुरोध को Sui Fullnode तक भेजने हेतु किया जाता है। `getOwnedObjects`, Fullnode की स्थिति (state) से डेटा पढ़ता है एवं बिना किसी लेन-देन (transaction) या गैस (gas) के तुरंत कार्य करता है। कॉलर्स (callers) को वॉलेट हस्ताक्षर (wallet signature) की आवश्यकता नहीं होती।

- **पैकेज:** `SuiClient`
- **पैकेज:** `@mysten/sui/client`
- **वर्ग:** SuiClient
- **पैकेज:** SuiSDK
- **ऑपरेशन प्रकार:** पढ़ने का ऑपरेशन
- **लेन-देन:** आवश्यक नहीं

---

## गैस: खपत नहीं होती

`getOwnedObjects` को कॉल करने पर टारगेट एड्रेस को सौंपे गए ऑब्जेक्ट्स के लिए fullnode इंडेक्स से क्वेरी होती है। स्वामित्व का प्रकार `AddressOwner` है।

पेजिनेशन कैसे काम करता है?

### पेजिनेशन लूप का विज़ुअलाइज़ेशन

**आरेख**

```mermaid
flowchart TD
    Start([पेजिनेशन शुरू करें]) --> Init["cursor = null<br/>allObjects = [] इनिशियलाइज़ करें"]
    Init --> Query["getOwnedObjects<br/>(cursor, limit: 50) कॉल करें"]
    Query --> Resp["प्रतिक्रिया प्राप्त करें:<br/>data[], hasNextPage, nextCursor"]
    Resp --> Append["आइटम<br/>allObjects सरणी में जोड़ें"]
    Append --> Check{"hasNextPage == true?"}
    Check -->|हाँ| Update["cursor = nextCursor अपडेट करें"]
    Check -->|नहीं| Done([सभी संचित ऑब्जेक्ट्स लौटाएँ])
    Update -.->|अगला पृष्ठ| Query
```

**ASCII**

```text
  Pagination Flow (Cursor Loop):

  Start Pagination
        │
        ▼
  Initialize cursor = null
  allObjects = []
        │
        ▼
  Call getOwnedObjects(cursor, limit: 50)
        │
        ▼
  Receive response:
  data[], hasNextPage, nextCursor
        │
        ▼
  Append items to allObjects
        │
        ▼
  hasNextPage == true?
        │
        ├── Yes ─► Update cursor = nextCursor
        │          └──► go back to "Call getOwnedObjects"
        │
        └── No ──► Return all accumulated objects
  ```

## पैरामीटर

```typescript title="हस्ताक्षर"
client.getOwnedObjects(input: GetOwnedObjectsParams): Promise<PaginatedObjectsResponse>
```

## पैरामीटर

यह विधि एक कॉन्फ़िगरेशन ऑब्जेक्ट (configuration object) स्वीकार करती है, जिसमें निम्नलिखित गुण (properties) होते हैं:

| पैरामीटर | प्रकार (Type) | आवश्यक है या नहीं | विवरण (Description) |
| :--- | :--- | :--- | :--- |
| `owner` | `string` | **हाँ** | लक्षित वॉलेट का 32-बाइट हेक्साडेसिमल पता। |
| `filter` | `SuiObjectDataFilter` | नहीं | परिणामों को प्रकार, पैकेज या मॉड्यूल के आधार पर फ़िल्टर करने के कोई मापदंड नहीं हैं। |
| `options` | `SuiObjectDataOptions` | नहीं | अधिक विवरण शामिल करने हेतु फ्लैग, जैसे `showType`, `showContent`, और `showDisplay`। |
| `cursor` | `string \| null` | नहीं | पिछले जवाब से प्राप्त `nextCursor` टोकन, अगले पृष्ठ को प्राप्त करने हेतु। |
| `limit` | `number` | नहीं | प्रति पृष्ठ की सबसे अधिक आइटमों की संख्या। सार्वजनिक JSON-RPC नोड्स आमतौर पर 50 के लिए सेट होते हैं और उससे अधिक नहीं अनुमत किए जाते। |

### `SuiObjectDataFilter`

`filter` पैरामीटर, fullnode पर क्वेरियों को सीमित करता है, जिससे बैंडविड्थ और क्लाइंट-साइड प्रोसेसिंग में बचत होती है:

| फिल्टर कुंजी | मान प्रकार | विवरण |
| :--- | :--- | :--- |
| `MatchAll` | `SuiObjectDataFilter[]` | प्रत्येक फिल्टर मानदंड की आवश्यकता है। |
| `MatchAny` | `SuiObjectDataFilter[]` | किसी भी फिल्टर मानदंड की आवश्यकता है। |
| `StructType` | `string` | `0x2::coin::Coin<0x2::sui::SUI>` जैसे पूरी तरह से योग्य “Move Struct” प्रकार के लिए सटीक मेल। |
| `Package` | `string` | निर्दिष्ट पैकेज आईडी के भीतर के मॉड्यूलों से बने किसी भी ऑब्जेक्ट के साथ मेल खाता है। |
| `MoveModule` | `{ package: string, module: string }` | किसी पैकेज के विशिष्ट मॉड्यूल में परिभाषित किसी भी ऑब्जेक्ट के साथ मेल खाता है। |

---

## लौटाया गया मान

एक `Promise` को वापस करता है, जो एक `PaginatedObjectsResponse` ऑब्जेक्ट में परिवर्तित होता है:

```json title="प्रतिसाद"
{
  "data": [
    { "data": { "objectId": "0xA...", "version": "1", "type": "0x2::coin::Coin<0x2::sui::SUI>" } },
    { "data": { "objectId": "0xB...", "version": "4", "type": "0x2::coin::Coin<0x2::sui::SUI>" } }
  ],
  "hasNextPage": true,
  "nextCursor": "0x12345...ResultCursor"
}
```

प्रतिक्रिया में निम्नलिखित फील्ड होते हैं:

| फील्ड | प्रकार | विवरण |
| :--- | :--- | :--- |
| `data` | `SuiObjectResponse[]` | वर्तमान पृष्ठ के ऑब्जेक्ट प्रतिक्रिया एनवेलप (object response envelopes) की सूची। |
| `hasNextPage` | `boolean` | क्या अधिक ऑब्जेक्ट पृष्ठ मौजूद हैं, यह दर्शाता है। |
| `nextCursor` | `string \| null` | अगले कॉल में `cursor` के रूप में पास करने हेतु पेजिनेशन टोकन। यदि `hasNextPage` `false` है, तो `nextCursor` `null` होता है। |

---

## उपयोग के उदाहरण

### इन्वेंटरी का पहला पृष्ठ प्राप्त करें।
किसी पते से संबंधित पहले 5 ऑब्जेक्ट प्राप्त करें।

```javascript title="basicInventory.js"
const response = await client.getOwnedObjects({
    owner: '0x0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef',
    limit: 5,
    options: { showType: true }
});

response.data.forEach((item) => {
    if (item.data) {
        console.log(`ID: ${item.data.objectId}, Type: ${item.data.type}`);
    }
});
```

### “Move Struct” प्रकार के आधार पर संपत्तियों को फिल्टर करें।
किसी उपयोगकर्ता के स्वामित्व वाले “SUI” कॉइन ऑब्जेक्टों को प्राप्त करें। “SUI” नेटवर्क का नेटिव कॉइन है; अन्य टोकन और NFTs को छोड़ दें।

```javascript title="filterCoins.js"
const response = await client.getOwnedObjects({
    owner: '0x0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef',
    filter: {
        StructType: '0x2::coin::Coin<0x2::sui::SUI>'
    },
    options: { showContent: true }
});

console.log(`Found ${response.data.length} SUI coin objects`);
```

### सभी स्वामित्व वाले ऑब्जेक्टों को पेज करें।
`while` लूप का उपयोग करके किसी पते से संबंधित सभी ऑब्जेक्टों को प्रोसेस करें।

```javascript title="pagination.js"
let hasNextPage = true;
let nextCursor = null;
const allObjects = [];

while (hasNextPage) {
    const response = await client.getOwnedObjects({
        owner: '0x0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef',
        cursor: nextCursor,
        limit: 50
    });

    allObjects.push(...response.data);
    
    hasNextPage = response.hasNextPage;
    nextCursor = response.nextCursor;
}

console.log(`Total objects fetched: ${allObjects.length}`);
```

---

## सामान्य त्रुटियाँ

| त्रुटि कोड | कारण | समाधान |
| :--- | :--- | :--- |
| `cursor_invalid` | `cursor` स्ट्रिंग समाप्त हो गई है, इसका प्रारूप अमान्य है, या यह किसी अन्य क्वेरी से आई है। | `nextCursor` द्वारा पिछली क्वेरी से लौटाई गई सटीक स्ट्रिंग को पास करें। |
| `limit_exceeded` | अनुरोधित `limit`, Fullnode पृष्ठ की सीमा (आमतौर पर 50 आइटम) से अधिक है। | `limit` को 50 या उससे कम आइटमों पर सेट करें। |

---

## यह भी देखें

- [`getObject`](https://pvega62.github.io/software/hi/docs/typescript-tutorial/api-reference/api-get-object.md) किसी एक ऑब्जेक्ट के विवरण प्राप्त करता है।
- [`multiGetObjects`](https://pvega62.github.io/software/hi/docs/typescript-tutorial/api-reference/api-get-multi-objects.md) एक ही बैच अनुरोध में कई ऑब्जेक्टों के विवरण प्राप्त करता है।
- [ऑब्जेक्ट डेटा कैसे प्राप्त करें](https://pvega62.github.io/software/hi/docs/typescript-tutorial/sui-data-fetcher.md) Node.js में पढ़ने की प्रक्रिया का चरण-दर-चरण ट्यूटोरियल है।
- [SuiClient आर्किटेक्चर](https://pvega62.github.io/software/hi/docs/typescript-tutorial/sui-client-concept.md) `SuiClient` एवं पढ़ने संबंधी प्रक्रियाओं की व्याख्या करता है।
