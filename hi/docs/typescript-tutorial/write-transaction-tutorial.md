# ट्रांजैक्शन भेजने के लिए ‘व्राइट’ (Write) ऑपरेशन का उपयोग

> एक ट्यूटोरियल, जो बताता है कि SuiClient का उपयोग करके एक लेन-देन (ट्रांजैक्शन) कैसे किया जाता है जिसमें Sui टोकन स्थानांतरित होते हैं।

अपने पहले “Sui” डेटा परिवर्तन के लिए इस ट्यूटोरियल का उपयोग करें।

आपको एक वित्तपोषित “Sui `devnet`” वॉलेट एवं बुनियादी Node.js सेटअप की आवश्यकता है।

Sui टोकनों को स्थानांतरित करने के लिए एक स्क्रिप्ट लिखें। साथ ही, यह भी जानें कि “गैस” (gas) एवं “हस्ताक्षर” (signatures) लेन-देन (transaction) का समर्थन कैसे करते हैं।

---

## परिचय

आप `SuiClient` का उपयोग डेटा क्वेरी करने हेतु कर सकते हैं। यह पढ़ने की क्रिया कोई शुल्क नहीं लेती।

अब, Sui टोकनों को स्थानांतरित करने के लिए एक **लेखन (write) ऑपरेशन** करें। चूँकि यह परिवर्तन “ऑन-चेन” (on-chain) स्थिति को अपडेट करता है, आपको दो आवश्यकताओं को पूरा करना होगा:

1. पूर्व-आवश्यकताएँ
2. आवश्यकतानुसार आवश्यक पैकेज इंस्टॉल करें।

## पूर्व-आवश्यकताएँ

डेमो में रिकवरी फ्रेज मेमोरी में ही संग्रहीत की जाती है; कभी भी इसे गिटहब पर सहेजें नहीं।
- एक वित्तपोषित वॉलेट (funded wallet) का उपयोग करें। आपके वॉलेट को 12-शब्दीय रिकवरी फ्रेज (recovery phrase) एवं Sui `devnet` टोकन की आवश्यकता होती है। मुफ्त टोकन प्राप्त करने हेतु [Sui फॉकेट](https://faucet.sui.io), [Sui डिस्कॉर्ड फॉकेट](https://discord.gg/sui) या किसी संगत वॉलेट का उपयोग करें।
- **Ed25519 कुंजी-जोड़ी पैकेज:** `@mysten/sui` लेन-देन पर हस्ताक्षर करने के लिए।

यदि आवश्यक हो, तो आवश्यक पैकेज इंस्टॉल करें:

```bash title="टर्मिनल"
npm install @mysten/sui
```

:::warning
कुंजियों (keys) को ऐप कोड (app code) में न शामिल करें; पर्यावरण चर (environment variables) जैसे `.env` का उपयोग करें।

डेमो, एक वाक्यांश को मेमोरी में संग्रहीत करता है। कभी भी उस वाक्यांश को GitHub पर सेव करें नहीं।
:::

## 1. निर्भरताओं (dependencies) को आयात करें एवं क्लाइंट (client) को कॉन्फ़िगर करें।

एक फ़ाइल बनाएं जिसका नाम `transfer.js` हो। नेटवर्क संचार के लिए `SuiClient` को इम्पोर्ट करें, एवं लेन-देन पर हस्ताक्षर करने के लिए `Ed25519Keypair` को इम्पोर्ट करें।

```javascript title="transfer.js"
import { SuiClient, getFullnodeUrl } from '@mysten/sui/client';
import { Ed25519Keypair } from '@mysten/sui/keypairs/ed25519';
import { Transaction } from '@mysten/sui/transactions';

// 1. Connect to Devnet
const client = new SuiClient({ url: getFullnodeUrl('devnet') });

// 2. Load your Wallet (The Sender)
// REPLACE THIS with your actual 12-word mnemonic phrase
const MNEMONIC = "word1 word2 word3 ... word12"; 
const keypair = Ed25519Keypair.deriveKeypair(MNEMONIC);
const senderAddress = keypair.getPublicKey().toSuiAddress();

console.log(`📦 Sender Address: ${senderAddress}`);
```

:::tip 
लेन-देन भेजने से पहले, आपके भेजने वाले पते को “गैस” (gas) के भुगतान हेतु टेस्ट टोकन (test tokens) की आवश्यकता होती है। अपने टर्मिनल से प्रिंट किए गए `Sender Address` को कॉपी करें एवं [Sui faucet](https://faucet.sui.io) से डेवनेट टोकन (Devnet tokens) का अनुरोध करें। या [Sui Discord](https://discord.gg/sui) में शामिल होकर `#devnet-faucet` चैनल में टोकन का अनुरोध करें।
:::

## 2. लेन-देन (Transaction) का निर्माण करें।

“Sui” में, आप कच्चे कमांड (raw commands) भेजने के बजाय एक **ट्रांजैक्शन (Transaction)** बनाते हैं। एक ट्रांजैक्शन में वे सभी क्रियाएँ शामिल होती हैं जो नेटवर्क को करनी होती हैं।

`tx.splitCoins` कमांड का उपयोग करके अपनी मुख्य गैस क्रिप्टोकरेंसी से एक निश्चित राशि निकालें:

```javascript title="transfer.js"
// 3. Define the Recipient
const RECIPIENT = '0x9999...'; // Replace with a friend's address or a burn address

// 4. Create the Transaction Container
const tx = new Transaction();

// Split 1000 MIST (The smallest unit of SUI) from the gas coin
const [coinToSend] = tx.splitCoins(tx.gas, [1000]);

// Transfer the split coin to the recipient
tx.transferObjects([coinToSend], RECIPIENT);
```

## 3. लेन-देन पर हस्ताक्षर करें एवं इसे सबमिट करें।

यह चरण, ट्रांजैक्शन को ऑन-चेन निष्पादित करने से पहले गैस (gas) की गणना करता है एवं उसका भुगतान करता है।

**आरेख**

```mermaid
flowchart LR
    Build["1. ट्रांजैक्शन बिल्ड<br/>(splitCoins, transfer)"] --> Sign["2. Keypair<br/> के साथ हस्ताक्षर करें (क्रिप्टोग्राफिक प्रमाण)"]
    Sign --> Submit["3. SuiClient<br/> के माध्यम से जमा करें (Devnet पर ब्रॉडकास्ट)"]
```

**ASCII**

```text
  ┌─────────────────────────┐      ┌───────────────────────┐      ┌──────────────────────────┐
  │  1. Build Transaction   │ ───► │  2. Sign with Keypair │ ───► │  3. Submit via SuiClient │
  │  splitCoins, transfer   │      │  Cryptographic proof  │      │  Broadcast to Devnet     │
  └─────────────────────────┘      └───────────────────────┘      └──────────────────────────┘
  ```

जब आप `signAndExecuteTransaction` को कॉल करते हैं, तो `SuiClient` निम्नलिखित कार्य करता है:
1. इस ट्रांजैक्शन में “गैस” (Gas) का महत्व:
2. यह विधि (method) लेन-देन पर हस्ताक्षर करती है; आपका `keypair` इस लेन-देन की पुष्टि करता है।
3. अगले चरण:

```javascript title="transfer.js"
async function sendTransaction() {
    try {
        console.log("📝 Signing and submitting transaction...");

        const result = await client.signAndExecuteTransaction({
            signer: keypair,
            transaction: tx,
        });

        console.log("✅ Transaction Submitted!");
        console.log(`Digest (Tracking ID): ${result.digest}`);
        
    } catch (error) {
        console.error("❌ Transaction Failed:", error);
    }
}

sendTransaction();
```

## इस लेन-देन में “गैस” (Gas) को समझना

आपको गैस की लागत की गणना मैन्युअल रूप से करने की आवश्यकता नहीं है।

- SDK स्वचालित रूप से गैस की लागत का अनुमान लगाता है। यह लेन-देन के भुगतान हेतु पर्याप्त बजट निर्धारित करता है।
- SDK आपके वॉलेट से एक “Sui” कॉइन चुनता है। गैस (gas) शुल्क को पूरा करने के लिए अपने वॉलेट में कुछ “Sui” कॉइन जरूर रखें।

## अपेक्षित आउटपुट

सफलता के बाद, स्क्रिप्ट एक **ट्रांजैक्शन डाइजेस्ट (Transaction Digest)** प्रिंट करती है। ट्रांजैक्शन को ट्रैक करने के लिए इस डाइजेस्ट का उपयोग करें:

```text title="टर्मिनल आउटपुट"
📦 Sender Address: 0x123...
📝 Signing and submitting transaction...
✅ Transaction Submitted!
Digest (Tracking ID): 5T7x...9B2a
```

डाइजेस्ट (Digest) की कॉपी करें। इसे [Suiscan](https://suiscan.xyz/devnet/home) पर खोजें।

एक्सप्लोरर (Explorer) स्थायी रिकॉर्ड (Permanent Record) को प्रदर्शित करता है। इसमें गैस के उपयोग (Gas Use) एवं पुष्टि की स्थिति (Confirmation Status) की सूची दी जाती है। साथ ही, लेन-देन के प्रभावों (Transaction Effects) की भी सूची दी जाती है।

---

## अगले कदम

अब जब आपने अपना पहला “ऑन-चेन” (on-chain) लेखन लेन-देन पूरा कर लिया है:

- “[ऑब्जेक्ट डेटा कैसे प्राप्त करें](https://pvega62.github.io/software/hi/docs/typescript-tutorial/sui-data-fetcher.md)” पढ़ें ताकि प्राप्तकर्ता द्वारा नए से प्राप्त ऑब्जेक्ट की जाँच की जा सके।
- [The SuiClient आर्किटेक्चर](https://pvega62.github.io/software/hi/docs/typescript-tutorial/sui-client-concept.md) की समीक्षा करें; जो Sui नोड्स (Sui Nodes) एवं क्लर्क्स (Clerks) के संबंधी अवधारणात्मक मॉडल (conceptual model) को प्रस्तुत करता है।
- [`getObject` API संदर्भ](https://pvega62.github.io/software/hi/docs/typescript-tutorial/api-reference/api-get-object.md) को देखें ताकि विस्तृत लेन-देन प्रभावों एवं ऑब्जेक्ट स्कीमाओं के बारे में जानकारी प्राप्त की जा सके।
