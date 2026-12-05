# getObject

> SuiClient getObject मेथड के लिए विस्तृत API संदर्भ। पैरामीटर स्कीमा, SuiObjectDataOptions फ्लैग, रिस्पॉन्स एनवेलप, त्रुटि प्रबंधन, और ऑब्जेक्ट्स को क्वेरी करने के कोड उदाहरण जानें।

## `getObject`

किसी “Sui” ऑब्जेक्ट के 32-बाइट के हेक्साडेसिमल ऑब्जेक्ट आईडी (Object ID) के आधार पर, उसके ऑन-चेन विवरण एवं मेटाडेटा को प्राप्त किया जाता है।

वर्ग: `getObject`

- **पैकेज:** `SuiClient`
- **पैकेज:** `@mysten/sui/client`

---

## पैरामीटर

```typescript title="हस्ताक्षर"
client.getObject(input: GetObjectParams): Promise<SuiObjectResponse>
```

## पैरामीटर

यह विधि एक ऑब्जेक्ट स्वीकार करती है। इसमें नीचे दिए गए गुण (प्रॉपर्टीज़) शामिल हैं।

| पैरामीटर | प्रकार (Type) | आवश्यक है या नहीं | विवरण (Description) |
| :--- | :--- | :--- | :--- |
| `id` | `string` | **हाँ** | 32-बाइट का हेक्साडेसिमल ऑब्जेक्ट आईडी, जैसे कि `0x123...`। |
| `options` | `SuiObjectDataOptions` | नहीं | प्रतिक्रिया डेटा फील्डों के लिए फ्लैग। प्रत्येक फ्लैग का डिफ़ॉल्ट मान `false` है। |

### `SuiObjectDataOptions`

डिफ़ॉल्ट रूप से, `getObject` एक आईडी (ID), संस्करण (version), और डाइजेस्ट (digest) लौटाता है। अधिक डेटा प्राप्त करने के लिए प्रत्येक फ्लैग (flag) को `true` पर सेट करें।

| विकल्प | विवरण |
| :--- | :--- |
| `showType` | “Move” प्रकार को वापस करता है, जैसे कि `0x2::coin::Coin<0x2::sui::SUI>`। |
| `showContent` | पार्स किए गए “Move” डेटा फील्ड्स को वापस करता है, जो ऑब्जेक्ट की आंतरिक स्थिति (internal state) को दर्शाते हैं। |
| `showOwner` | इस आइटम का पता या स्वामित्व वाला ऑब्जेक्ट लौटाता है। |
| `showDisplay` | यह उपयोगकर्ता इंटरफ़ेस (UI) रेंडरिंग के लिए मानक मेटाडेटा वापस करता है। इस मेटाडेटा में नाम, विवरण एवं छवियों के URL शामिल हैं। |
| `showStorageRebate` | ऑब्जेक्ट से जुड़ी स्टोरेज रिबेट (storage rebate) को वापस करता है। |
| `showBcs` | क्लाइंट-साइड डिकोडिंग के लिए कच्चे बाइनरी कैनोनिकल सीरियलाइजेशन बाइट्स (raw binary canonical serialization bytes) लौटाता है। |
| `showPreviousTransaction` | इस ऑब्जेक्ट को संशोधित करने वाले अंतिम लेन-देन का सारांश (डाइजेस्ट) लौटाता है। |

---

## लौटाया गया मान

एक `Promise` लौटाया जाता है, जो एक `SuiObjectResponse` को निर्दिष्ट करता है; प्रतिक्रिया में सफलता या त्रुटि संबंधी जानकारी होती है:

```text title="SuiObjectResponse एन्वेलप"
┌─────────────────────────────────────────────────────────────┐
│                     SuiObjectResponse                       │
├──────────────────────────────┬──────────────────────────────┤
│   Success: `response.data`   │    Error: `response.error`   │
│   - objectId, version        │    - code: "notExists"       │
│   - type, digest             │    - code: "deleted"         │
│   - content, owner, display  │    - object_id               │
└──────────────────────────────┴──────────────────────────────┘
```

### सफलता प्रतिक्रिया: `data`
जब ऑब्जेक्ट मौजूद होता है, तो उसका `data` प्रॉपर्टी में `SuiObjectData` होता है।

```json title="प्रतिक्रिया: सफलता"
{
  "data": {
    "objectId": "0x...",
    "version": "10",
    "digest": "...",
    "type": "0x2::coin::Coin<0x2::sui::SUI>", 
    "content": {                             
       "dataType": "moveObject",
       "fields": { "balance": "1000000000" }
    },
    "owner": {                                
       "AddressOwner": "0xabc..." 
    }
  }
}
```

### त्रुटि प्रतिक्रिया: `error`
जब कोई लेन-देन ऑब्जेक्ट को हटा देता है या उसे किसी अन्य ऑब्जेक्ट में समाहित कर देता है, तो `error` प्रॉपर्टी में विवरण होते हैं; यदि आईडी मौजूद नहीं है, तो भी विवरण होते हैं।

```json title="प्रतिक्रिया: त्रुटि"
{
  "error": {
    "code": "notExists",
    "object_id": "0x..."
  }
}
```

---

## उपयोग के उदाहरण

### यह जाँचें कि कोई ऑब्जेक्ट मौजूद है या नहीं
यह हल्का प्रश्न (क्वेरी) डेटा फील्ड नहीं माँगता; केवल डाइजेस्ट एवं संस्करण नंबर लौटाता है।

```javascript title="checkExists.js"
const response = await client.getObject({
    id: '0x123...'
});

if (response.error) {
    console.log("Object doesn't exist.");
} else if (response.data) {
    console.log("Object exists at version:", response.data.version);
} else {
    console.log("The response didn't include object data.");
}
```

### गैर-परिवर्तनीय टोकन (नॉन-फंगिबल टोकन) संबंधी जानकारी प्राप्त करें एवं फील्ड प्रदर्शित करें
यह अनुरोध `showContent` को “ऑन-चेन फील्ड” (on-chain fields) के रूप में एवं `showDisplay` को “यूआई एसेट्स” (UI assets) के रूप में प्राप्त करने के लिए सेट करता है।

```javascript title="fetchNFT.js"
const nft = await client.getObject({
    id: '0x123...',
    options: {
        showContent: true,
        showDisplay: true
    }
});

if (nft.data) {
    const name = nft.data.content?.fields?.name;
    const imageUrl = nft.data.display?.data?.image_url;
    console.log(`NFT Name: ${name}, Image: ${imageUrl}`);
} else {
    console.warn("Item failed to load:", nft.error);
}
```

### ऑब्जेक्ट के स्वामित्व की पुष्टि करें
इस कोड का उपयोग करके यह जाँचें कि क्या कोई विशेष खाता पता किसी आइटम पर नियंत्रण रखता है।

```javascript title="verifyOwnership.js"
const item = await client.getObject({
    id: '0x123...',
    options: { showOwner: true }
});

const owner = item.data?.owner;

if (owner && owner.AddressOwner === '0xMyAddress...') {
    console.log("You own this item.");
}
```

---

## सामान्य त्रुटियाँ

| त्रुटि कोड | कारण | समाधान |
| :--- | :--- | :--- |
| `notExists` | ऑब्जेक्ट आईडी में वैध हेक्साडेसिमल फॉर्मेट है, लेकिन नेटवर्क ऑब्जेक्ट नहीं ढूँढ पा रहा है। | आईडी की जाँच करें या पुष्टि करें कि पिछला लेन-देन ऑब्जेक्ट को नहीं हटा था। |
| `deleted` | एक लेन-देन ने उस ऑब्जेक्ट को सक्रिय अवस्था से हटा दिया। | आप `getObject` के माध्यम से हटाए गए ऑब्जेक्ट्स के ऐतिहासिक डेटा को पुनः प्राप्त नहीं कर सकते। |
| `invalid_param` | ऑब्जेक्ट आईडी का फॉर्मेट अवैध है। | यह सुनिश्चित करें कि आईडी `0x` से शुरू होती है एवं सही लंबाई की है। |

---

## यह भी देखें

- [`multiGetObjects`](https://pvega62.github.io/software/hi/docs/typescript-tutorial/api-reference/api-get-multi-objects.md) एक ही अनुरोध में चार ऑब्जेक्टों के विवरण प्राप्त करता है।
- [`getOwnedObjects`](https://pvega62.github.io/software/hi/docs/typescript-tutorial/api-reference/api-get-owned-objects.md) किसी विशेष पते से संबंधित सभी ऑब्जेक्टों की सूची प्रदान करता है।
- [ऑब्जेक्ट डेटा प्राप्त करने का तरीका](https://pvega62.github.io/software/hi/docs/typescript-tutorial/sui-data-fetcher.md) एक ट्यूटोरियल है, जिसमें `getObject` का उपयोग Node.js स्क्रिप्ट में किया गया है।
- [SuiClient आर्किटेक्चर](https://pvega62.github.io/software/hi/docs/typescript-tutorial/sui-client-concept.md) `SuiClient` एवं पढ़ने संबंधी प्रक्रियाओं की व्याख्या करता है।
