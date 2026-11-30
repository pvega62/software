# getOwnedObjects

> مرجع مفصّل لواجهة برمجة تطبيقات الطريقة `getOwnedObjects` في `SuiClient` ضمن Sui TypeScript SDK. يشرح مخططات المعاملات، والتصفح القائم على المؤشر، ومرشحات بنى Move، وأمثلة شيفرة لاستعلام الكائنات المملوكة.

## `getOwnedObjects`

رسم توضيحي لعملية التصفية:

استخدم هذه الطريقة لملء لوحات التحكم في المحافظ وإدارة مخزون المستخدمين؛ يمكن للحساب أن يحتوي على آلاف العناصر. تُعيد واجهة برمجة التطبيقات (API) الخاصة بـ Sui العناصر المملوكة للمستخدم في صفحات منفصلة، مع دعم للتصفح عبر المؤشر (cursor-based pagination). تقوم تقنية RPC (JavaScript Object Notation Remote Procedure Call) بإرسال هذا الطلب إلى عقدة كاملة (fullnode) تابعة لنظام Sui. يتم قراءة البيانات من حالة العقدة الكاملة وتنفيذ العملية فورًا دون الحاجة إلى إجراء معاملات أو استخدام وحدات طاقة (gas)، ولا يحتاج المستخدمون إلى توقيع خاص بالمحفظة لتنفيذ الطلب.

- **الفئة:** `SuiClient`
- **الحزمة:** `@mysten/sui/client`
- **نوع العملية:** عملية قراءة
- **المعاملة (Transaction):** غير مطلوبة
- **الوقود:** لم يتم استهلاكه.
- **توقيع المحفظة الرقمية:** غير مطلوب.

---

## كيفية عمل التصفح التدريجي

عند استدعاء الاستعلام `getOwnedObjects`، يتم البحث في فهرس fullnode عن الكائنات المخصصة للعنوان المستهدف. نوع الملكية هو `AddressOwner`.

تقوم خدمة Fullnodes بتقسيم نتائج البحث إلى صفحات لتجنب التأخير الزمني الطويل وانتهاء عمليات الاتصال بالشبكة (network timeouts). فهي لا ترسل جميع بيانات المخزون دفعة واحدة في الاستجابة الواحدة.

### عرض حلقة تصفية الصفحات

**Diagram**

```mermaid
flowchart TD
    Start([بدء الترقيم]) --> Init["تهيئة المؤشر = null<br/>allObjects = []"]
    Init --> Query["استدعاء getOwnedObjects<br/>(cursor, limit: 50)"]
    Query --> Resp["استلام الاستجابة:<br/>data[], hasNextPage, nextCursor"]
    Resp --> Append["إضافة العناصر إلى<br/>مصفوفة allObjects"]
    Append --> Check{"هل hasNextPage == true؟"}
    Check -->|نعم| Update["تحديث المؤشر = nextCursor"]
    Check -->|لا| Done([إرجاع جميع الكائنات المجمّعة])
    Update -.->|الصفحة التالية| Query
```

**ASCII**

```text
  تدفق الترقيم (حلقة المؤشر):

  بدء الترقيم
        │
        ▼
  تهيئة المؤشر = null
  allObjects = []
        │
        ▼
  استدعاء getOwnedObjects(cursor, limit: 50)
        │
        ▼
  استلام الاستجابة:
  data[], hasNextPage, nextCursor
        │
        ▼
  إضافة العناصر إلى allObjects
        │
        ▼
  hasNextPage == true?
        │
        ├── نعم ─► تحديث المؤشر = nextCursor
        │          └──► العودة إلى "استدعاء getOwnedObjects"
        │
        └── لا ──► إرجاع جميع الكائنات المجمّعة
  ```

## التوقيع

```typescript title="Signature"
client.getOwnedObjects(input: GetOwnedObjectsParams): Promise<PaginatedObjectsResponse>
```

## المعاملات

تقبل الطريقة كائن تكوين (configuration object) يحتوي على الخصائص التالية:

| المعلمة | النوع | إلزامي | الوصف |
| :--- | :--- | :--- | :--- |
| `owner` | `string` | **نعم** | العنوان السداسي عشري لمحفظة الهدف، والذي يبلغ طوله 32 بايتًا. |
| `filter` | `SuiObjectDataFilter` | لا | لا توجد معايير لتصفية النتائج حسب النوع أو الحزمة أو الوحدة (module). |
| `options` | `SuiObjectDataOptions` | لا | علامات (flags) لتضمين مزيد من التفاصيل، مثل `showType`، `showContent`، و`showDisplay`. |
| `cursor` | `string \| null` | لا | رمز `nextCursor` المستخدم في الاستجابة السابقة للحصول على الصفحة التالية. |
| `limit` | `number` | لا | أقصى عدد للعناصر في الصفحة؛ عادةً ما يكون القيمة الافتراضية لعقد RPC العامة 50، ولا يُسمح بأكثر من ذلك. |

### `SuiObjectDataFilter`

معلمة `filter` تحدد نطاق الاستعلامات على خادم fullnode، مما يوفر استهلاكًا أقل للنطاق الترددي ويقلل من عبء المعالجة على جانب العميل:

| مفتاح التصفية (Filter Key) | نوع القيمة (Value Type) | وصف (Description) |
| :--- | :--- | :--- |
| `MatchAll` | `SuiObjectDataFilter[]` | يجب تطبيق جميع معايير التصفية. |
| `MatchAny` | `SuiObjectDataFilter[]` | يمكن تطبيق أي معيار تصفية. |
| `StructType` | `string` | مطابقة دقيقة لنوع البيانات Move Struct، مثل `0x2::coin::Coin<0x2::sui::SUI>`. |
| `Package` | `string` | يطابق أي كائن تم إنشاؤه من مكتبات محددة داخل الحزمة. |
| `MoveModule` | `{ package: string, module: string }` | يطابق أي كائن معرف في وحدة معينة داخل الحزمة. |

---

## القيمة المُرجعة

تُرجع قيمة من نوع `Promise` تمثل كائنًا من نوع `PaginatedObjectsResponse`.

```json title="Response"
{
  "data": [
    { "data": { "objectId": "0xA...", "version": "1", "type": "0x2::coin::Coin<0x2::sui::SUI>" } },
    { "data": { "objectId": "0xB...", "version": "4", "type": "0x2::coin::Coin<0x2::sui::SUI>" } }
  ],
  "hasNextPage": true,
  "nextCursor": "0x12345...ResultCursor"
}
```

تحتوي الاستجابة على الحقول التالية:

| الحقل (Field) | النوع (Type) | الوصف (Description) |
| :--- | :--- | :--- |
| `data` | `SuiObjectResponse[]` | مصفوفة من حقول الاستجابات الخاصة بالصفحة الحالية. |
| `hasNextPage` | `boolean` | تشير إلى ما إذا كانت هناك صفحات إضافية من البيانات. |
| `nextCursor` | `string \| null` | رمز تصفية غير شفاف (Opaque pagination token) يتم إرساله كـ `cursor` في الاستدعاء التالي. إذا كان `hasNextPage` هو `false`، فإن `nextCursor` هو `null`. |

---

## أمثلة على الاستخدام

### الحصول على الصفحة الأولى من قائمة العناصر
استرجاع أول 5 عناصر تابعة لعنوان معين.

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

### تصفية العناصر حسب نوعها
الاستعلام عن عناصر عملة SUI التي يمتلكها المستخدم؛ SUI هي العملة الأصلية للشبكة؛ استبعاد الرموز الأخرى والمنتجات غير القابلة للتداول (NFTs).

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

### التنقل بين جميع العناصر التي يمتلكها المستخدم
استخدم حلقة (`while`) لمعالجة جميع الكائنات التي تنتمي إلى عنوان معين.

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

## الأخطاء الشائعة

| رمز الخطأ | السبب | الحل |
| :--- | :--- | :--- |
| `cursor_invalid` | السلسلة النصية `cursor` انتهت صلاحيتها، أو تحتوي على تنسيق غير صحيح، أو جاءت من استعلام آخر. | قم بتمرير السلسلة النصية الدقيقة التي يرجعها `nextCursor` من الاستعلام السابق. |
| `limit_exceeded` | البيانات المطلوبة `limit` تتجاوز حد حجم صفحة FullNode، والذي يكون عادةً 50 عنصرًا. | قم بتعيين قيمة `limit` إلى 50 عنصرًا أو أقل. |

---

## انظر أيضًا

- [`getObject`](https://pvega62.github.io/software/ar/docs/typescript-tutorial/api-reference/api-get-object.md) يسترجع تفاصيل كائن واحد موجود في السلسلة.
- [`multiGetObjects`](https://pvega62.github.io/software/ar/docs/typescript-tutorial/api-reference/api-get-multi-objects.md) يسترجع تفاصيل عدة كائنات دفعة واحدة.
- [كيفية استرجاع بيانات الكائنات](https://pvega62.github.io/software/ar/docs/typescript-tutorial/sui-data-fetcher.md) يقدم دليلاً خطوة بخطوة لاستخدام عمليات القراءة في Node.js.
- [معمارية SuiClient](https://pvega62.github.io/software/ar/docs/typescript-tutorial/sui-client-concept.md): يشرح هذا الرسم التخطيطي التصميم المفاهيمي لطريقة `getOwnedObjects` وعمليات القراءة في نظام Sui.
