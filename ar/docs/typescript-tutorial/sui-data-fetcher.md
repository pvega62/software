# كيفية الحصول على بيانات الكائنات

> دليل يشرح كيفية الحصول على بيانات الكائنات من Sui `devnet`.

يمكن للمطورين الذين يقومون بإنشاء عمليات قراءة أولى باستخدام Sui اتباع هذا الدليل.
استخدم Node.js لكتابة سكريبت يقوم بالحصول على البيانات الخام للكائنات من Sui `devnet` وفحصها.

---

## نظرة عامة

في هذا الدرس التعليمي، ستستخدم `SuiClient` لتنفيذ **عملية قراءة**. ستقوم بالاستعلام عن كائن **رمز غير قابل للاستبدال** على السلسلة من **شبكة Sui `devnet`**. ثم ستقوم بفحص سماته.

يقوم الدليل بإنشاء سكريبت خفيف الوزن باستخدام Node.js يتصل بالشبكة ويطبع بيانات الكائن المطلوب.

## المتطلبات الأساسية

- **Node.js:** إصدار 18.0.0 أو أحدث.
- **مدير الحزم:** `npm` أو `yarn`.
- القدرة على استخدام سطر الأوامر (Terminal) ومهارات أساسية فيه.

---

## 1. قم بإعداد المشروع

1.  ## 2. تهيئة العميل
    ```bash title="Terminal"
    mkdir sui-data-fetcher && cd sui-data-fetcher
    ```

2.  إنشاء مشروع Node وتهيئته لاستخدام وحدات ES:
    ```bash title="Terminal"
    npm init -y
    npm pkg set type="module"
    ```

3.  ## 3. كتابة منطق الاستعلام
    ```bash title="Terminal"
    npm install @mysten/sui
    ```

## 2. تهيئة العميل

قم بإنشاء ملف باسم `index.js`. ابدأ بإستيراد العميل (client) وتوصيله بـ `devnet`.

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

## 3. كتابة منطق الاستعلام

استعلام عن كائن "رمز غير قابل للتبادل" معروف (`devnet`).
:::note
تقوم أنظمة الشبكات بحذف الكائنات بشكل متكرر على الرابط `devnet`. إذا فشل الرقم المعين، قد تحتاج إلى البحث عن رقم كائن جديد من خلال أداة [Sui Explorer](https://suiscan.xyz/devnet/home).
:::
أضف الكود التالي إلى `index.js`:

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

## 4. قم بتشغيل البرنامج النصي والتحقق من النتائج

قم بتشغيل السكريبت في تطبيق الترمينال الخاص بك:

```bash title="Terminal"
node index.js
```

### فهم الناتج

يجب أن ترى هيكلًا على شكل JSON كما يلي:

```json title="Output"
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

- **`digest`**: رمز هاش (hash) يؤكد إصدار الكائن.
- **`type`**: تعريف نوع لغة Move المحدد، مثل `Package::Module::Type`.
- **`content.fields`**: البيانات المخزنة على السلسلة (chain)، مثل اسم الكائن ووصفه وعنوان الصورة الخاصة به.

---

## الخطوات التالية

ظهرت بيانات الكائن الخام في الناتج؛ يتحكم معلمة `options` في البيانات التي تُرجعها الاستعلام. استمر باستخدام الموارد التالية:

- راجع دليل واجهة برمجة التطبيقات [`getObject`](https://pvega62.github.io/software/ar/docs/typescript-tutorial/api-reference/api-get-object.md) لمعرفة جميع خيارات وفلاتر الاستجابة المتاحة.
- اطلع على [كيفية استرجاع مجموعة من الكائنات](https://pvega62.github.io/software/ar/docs/typescript-tutorial/api-reference/api-get-multi-objects.md) و[كيفية استرجاع الكائنات المملوكة](https://pvega62.github.io/software/ar/docs/typescript-tutorial/api-reference/api-get-owned-objects.md) للاستعلامات الجماعية.
- انتقل إلى الدليل التعليمي التالي، [استخدام عملية الكتابة لإرسال معاملة](https://pvega62.github.io/software/ar/docs/typescript-tutorial/write-transaction-tutorial.md)، لإنشاء وإرسال تغييرات في حالة السلسلة.
