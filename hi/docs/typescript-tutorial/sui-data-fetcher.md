# ऑब्जेक्ट डेटा कैसे प्राप्त करें

> Sui `devnet` से ऑब्जेक्ट डेटा प्राप्त करने का एक ट्यूटोरियल।

वे डेवलपर जो अपना पहला Sui ऑपरेशन बना रहे हैं, इस ट्यूटोरियल का पालन कर सकते हैं।
Node.js का उपयोग करके ऐसा स्क्रिप्ट लिखें जो Sui `devnet` से कच्चा ऑब्जेक्ट डेटा प्राप्त करे एवं उसकी जाँच करे।

---

## अवलोकन

इस ट्यूटोरियल में, `SuiClient` का उपयोग करके **पढ़ने का ऑपरेशन** (read operation) किया जाता है; **Sui `devnet`** से **ऑन-चेन नॉन-फंजिबल टोकन** ऑब्जेक्ट की जानकारी प्राप्त की जाती है एवं उसके गुणों की जाँच की जाती है।

यह ट्यूटोरियल एक हल्का Node.js स्क्रिप्ट बनाता है; यह स्क्रिप्ट नेटवर्क से कनेक्ट होती है एवं आपके द्वारा अनुरोधित ऑब्जेक्ट की जानकारी प्रिंट करती है।

## पूर्व-आवश्यकताएँ

- **Node.js:** v18.0.0 या उससे अधिक।
- **पैकेज मैनेजर:** `npm` या `yarn`।
- टर्मिनल तक पहुँच एवं बुनियादी कमांड-लाइन कौशल।

---

## 1. प्रोजेक्ट सेट अप करें

1.  एक नया डायरेक्टरी बनाएं और उसे खोलें:
    ```bash title="टर्मिनल"
    mkdir sui-data-fetcher && cd sui-data-fetcher
    ```

2.  एक Node प्रोजेक्ट प्रारंभ करें और इसे ES मॉड्यूल के लिए कॉन्फ़िगर करें:
    ```bash title="टर्मिनल"
    npm init -y
    npm pkg set type="module"
    ```

3.  Sui TypeScript SDK इंस्टॉल करें:
    ```bash title="टर्मिनल"
    npm install @mysten/sui
    ```

## 2. क्लाइंट को इनिशियलाइज़ करें

एक फ़ाइल बनाएं जिसका नाम `index.js` हो। शुरुआत में क्लाइंट को इम्पोर्ट करें एवं उसे `devnet` से जोड़ दें।

```javascript title="index.js"
import { SuiClient, getFullnodeUrl } from '@mysten/sui/client';

// Configuration
const NETWORK = 'devnet';

// 1. Initialize the client
// getFullnodeUrl automatically resolves the correct RPC endpoint for 'devnet'
const client = new SuiClient({
	url: getFullnodeUrl(NETWORK),
});

console.log(`✅ Connected to Sui ${NETWORK}`);
```

## 3. क्वेरी लॉजिक लिखें

एक ज्ञात “`devnet` गैर-प्रतिस्थापनीय टोकन” (non-fungible token) ऑब्जेक्ट के बारे में पूछताछ करें।
:::note
नेटवर्क, `devnet` पर ऑब्जेक्ट्स को अक्सर हटा देता है। यदि नीचे दिया गया आईडी (ID) असफल हो जाता है, तो आपको [Sui Explorer](https://suiscan.xyz/devnet/home) से एक नया ऑब्जेक्ट आईडी ढूँढने की आवश्यकता होगी।
:::
`index.js` में निम्नलिखित कोड को जोड़ें:

```javascript title="index.js"
// A known Object ID on devnet (Example NFT)
const TARGET_OBJECT_ID = '0x7d6539b7a423b035109b823e20c641c73defd23b8f3107b38d1d368688c2797c';

async function fetchObjectData() {
	try {
		console.log(`🔍 Querying object: ${TARGET_OBJECT_ID}...`);

		// 2. Execute the fetch
		const response = await client.getObject({
			id: TARGET_OBJECT_ID,
			// "options" determines how much data the node returns.
			// We strictly request the content (fields) to keep the payload small.
			options: {
				showContent: true,
				showType: true
			}
		});

		// 3. Handle the response
		if (response.error) {
			throw new Error(`Object not found: ${response.error.code}`);
		}

		console.log('--- Object Data ---');
		console.dir(response.data, { depth: null, colors: true });

	} catch (err) {
		console.error('❌ Query failed:', err.message);
	}
}

fetchObjectData();
```

## 4. चलाएँ एवं सत्यापित करें

अपने टर्मिनल में स्क्रिप्ट चलाएँ:

```bash title="टर्मिनल"
node index.js
```

### आउटपुट को समझना

आपको ऐसी JSON संरचना दिखाई देगी:

```json title="आउटपुट"
{
  "objectId": "0x7d...",
  "version": "120",
  "digest": "AuF...",
  "type": "0x2::devnet_nft::DevNetNFT",
  "content": {
    "dataType": "moveObject",
    "fields": {
      "name": "Sui DevNet NFT",
      "description": "An NFT created by the Sui DevNet",
      "url": "ipfs://..."
    }
  }
}
```

- **`digest`**: ऑब्जेक्ट के संस्करण की पुष्टि करने वाला हैश (hash)।
- **`type`**: “Move” भाषा के विशिष्ट प्रकार की परिभाषा, जैसे **`Package::Module::Type`**.
- **`content.fields`**: चेन (chain) पर संग्रहीत डेटा; जैसे गैर-फंजिबल टोकन (non-fungible token) का नाम, विवरण, एवं इमेज का वेब पता।

---

## अगले कदम

आउटपुट में कच्चा ऑब्जेक्ट डेटा दिखाई दिया। `options` पैरामीटर उस डेटा को नियंत्रित करता है जो क्वेरी द्वारा वापस किया जाता है। इन संसाधनों का उपयोग जारी रखें:

- [`getObject` API संदर्भ](https://pvega62.github.io/software/hi/docs/typescript-tutorial/api-reference/api-get-object.md) को देखें, जिसमें सभी उपलब्ध प्रतिक्रिया विकल्प एवं फिल्टर दिए गए हैं।
- [बैच ऑब्जेक्ट्स प्राप्त करने का तरीका](https://pvega62.github.io/software/hi/docs/typescript-tutorial/api-reference/api-get-multi-objects.md) एवं [स्वामित्व वाले ऑब्जेक्ट्स प्राप्त करने का तरीका](https://pvega62.github.io/software/hi/docs/typescript-tutorial/api-reference/api-get-owned-objects.md) देखें।
- अगला ट्यूटोरियल पढ़ें: [लेखन क्रिया (write operation) का उपयोग करके लेन-देन भेजना](https://pvega62.github.io/software/hi/docs/typescript-tutorial/write-transaction-tutorial.md); ताकि चेन पर स्थिति में परिवर्तन किए जा सकें।
