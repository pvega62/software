# استخدام عملية الكتابة (Write Operation) لإرسال معاملة

> دليل يشرح كيفية إجراء عملية كتابة باستخدام أداة SuiClient لإرسال رموز Sui.

استخدم هذا الدليل لأول تغيير في بياناتك على منصة Sui.

تحتاج إلى محفظة Sui `devnet` ممولة وإعدادات أساسية لبرنامج Node.js.

اكتب سكريبتًا لنقل رموز Sui، وتعرف أيضًا على كيفية دعم رسوم المعاملة (gas) والتوقيعات فيها.

---

## المقدمة

يمكنك استخدام رموز `SuiClient` للاستعلام عن البيانات، وهذه العملية لا تتطلب رسومًا.

الآن، قم بإجراء عملية كتابة لنقل رموز Sui؛ نظرًا لأن هذا التغيير يُحدث حالة الشبكة، يجب أن تلبي شرطين:

1. **توقيع الطلب:** التوقيع يثبت أنك صاحب الأموال.
2. **دفع رسوم المعاملة (gas):** رسوم بسيطة تُدفع للشبكة مقابل معالجة المعاملة.

## المتطلبات المسبقة

لتنفيذ هذا الدليل، تحتاج إلى:
- محفظة ممولة؛ تحتاج المحفظة إلى عبارة استرجاع مكونة من 12 كلمة ورموز Sui `devnet`. يمكنك الحصول على رموز مجانية من خلال [مصدر رموز Sui](https://faucet.sui.io) أو [منتدى Sui على Discord](https://discord.gg/sui).
- **حزمة مفاتيح Ed25519:** `@mysten/sui` لتوقيع المعاملات.

قم بتثبيت الحزمة اللازمة إذا لزم الأمر.

```bash title="طرفية"
npm install @mysten/sui
```

:::warning
احفظ المفاتيح بعيدًا عن كود التطبيق، واستخدم متغيرات بيئية مثل `.env`.

يقوم الدليل بتخزين عبارة الاسترجاع في الذاكرة فقط؛ لا تحفظها على GitHub.
:::

## 1. استيراد المكتبات المطلوبة وتكوين الأداة

انشئ ملفًا باسم `transfer.js`، واستورد المكتبات `SuiClient` للتواصل مع الشبكة و`Ed25519Keypair` لتوقيع المعاملات.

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
قبل إرسال المعاملة، يحتاج عنوان المرسل إلى رموز اختبار (test tokens) لدفع تكاليف المعالجة. انسخ الرمز المطبوع `Sender Address` من سطر الأوامر في جهازك، ثم اطلب رموز Devnet من [مصدر رموز Sui](https://faucet.sui.io). أو انضم إلى مجموعة [Sui على Discord](https://discord.gg/sui) واطلب الرموز في القناة المخصصة لذلك (`#devnet-faucet`).
:::

## 2. إنشاء المعاملة

في منصة Sui، يتم إنشاء “معاملة” (Transaction) بدلاً من إرسال أوامر برمجية بشكل منفصل؛ تجمع المعاملة جميع العمليات التي يجب أن تقوم بها الشبكة.

استخدم الأمر `tx.splitCoins` لسحب مبلغ معين من عملة الغاز (gas) الخاصة بك.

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

## 3. توقيع وإرسال المعاملة

يقوم هذا الخطوة بحساب تكلفة استهلاك الوقود (gas) ودفعها قبل تنفيذ المعاملة على الشبكة.

**مخطط**

```mermaid
flowchart LR
    Build["1. بناء المعاملة<br/>(splitCoins, transfer)"] --> Sign["2. التوقيع باستخدام زوج المفاتيح<br/>(إثبات تشفيري)"]
    Sign --> Submit["3. إرسال عبر SuiClient<br/>(بث إلى Devnet)"]
```

**ASCII**

```text
  ┌─────────────────────────┐      ┌───────────────────────┐      ┌──────────────────────────┐
  │  1. Build Transaction   │ ───► │  2. Sign with Keypair │ ───► │  3. Submit via SuiClient │
  │  splitCoins, transfer   │      │  Cryptographic proof  │      │  Broadcast to Devnet     │
  └─────────────────────────┘      └───────────────────────┘      └──────────────────────────┘
  ```

عند استدعاء الدالة `signAndExecuteTransaction`، تقوم الدالة `SuiClient` بما يلي:
1. ١. تقوم الدالة بتقدير تكلفة استهلاك الوقود، حيث تحسب التعقيد الحسابي وتحدد الميزانية المطلوبة لاستهلاك الوقود.
2. تقوم الطريقة بتوقيع المعاملة؛ أنت (`keypair`) توافق على تغيير الحالة.
3. ٣. تقوم الدالة بإرسال المعاملة عبر طريقة الاستدعاء الإجرائي عن بُعد (Remote Procedure Call – RPC) إلى الشبكة.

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

## فهم تكلفة استهلاك الوقود في هذه المعاملة

لا حاجة لحساب تكلفة استهلاك الوقود يدويًا؛ حيث يقوم مكتبة التطوير بتقدير التكلفة تلقائيًا وتحديد الميزانية الكافية لدفعها.

- تقوم مكتبة التطوير أيضًا باختيار عملة Sui من محفظة المستخدم لتغطية تكلفة استهلاك الوقود؛ احتفظ ببعض العملات Sui في المحفظة لهذا الغرض.
- النتيجة المتوقعة:

## بعد نجاح عملية التنفيذ، تطبع السكريبت ملخصًا للمعاملة، ويمكن استخدام هذا الملخص لتتبع حالة المعاملة

بعد النجاح، يطبع السكريبت ملخصًا للمعاملة (Transaction Digest). استخدم هذا الملخص لتتبع تفاصيل المعاملة.

```text title="إخراج الطرفية"
📦 Sender Address: 0x123...
📝 Signing and submitting transaction...
✅ Transaction Submitted!
Digest (Tracking ID): 5T7x...9B2a
```

قم بنسخ الملخص، ثم ابحث عنه في موقع [Suiscan](https://suiscan.xyz/devnet/home).

الخطوات التالية:

---

## الخطوات التالية

الآن بعد أن أكملت أول عملية كتابة معاملة على السلسلة الخاصة بك…

- اقرأ دليل [كيفية الحصول على بيانات الكائن](https://pvega62.github.io/software/ar/docs/typescript-tutorial/sui-data-fetcher.md) لفحص الكائن الذي تم استلامه حديثًا من المستلم.
- مراجعة [هندسة SuiClient](https://pvega62.github.io/software/ar/docs/typescript-tutorial/sui-client-concept.md) للنموذج المفاهيمي لعقد Sui والكليركات.
- استكشاف [`getObject` مرجع API](https://pvega62.github.io/software/ar/docs/typescript-tutorial/api-reference/api-get-object.md) للاستعلام عن تأثيرات المعاملات التفصيلية ومخططات الكائنات.
