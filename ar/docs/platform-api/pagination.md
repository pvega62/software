# التصفح الصفحي باستخدام المؤشرات

> مؤشر التصفح في طلبات نوع GET لصفحة “/animals”، حدود عدد الصفحات، وحلقة تصفح تتوقف عند الصفحة الأخيرة بدلاً من التوقف عند مصفوفة فارغة.

القيمة `GET /animals` تُرجع صفحة واحدة في كل مرة؛ كل استجابة تحتوي على السجلات، مؤشر للصفحة التالية، وعلامة تشير إلى وجود صفحات إضافية أم لا.

```json title="200 OK"
{
  "data": [
    { "id": "pet_krypto_210", "name": "Krypto", "status": "AVAILABLE" },
    { "id": "pet_luna_118", "name": "Luna", "status": "AVAILABLE" }
  ],
  "next_cursor": "eyJvZmZzZXQiOjQwfQ",
  "has_more": true
}
```

## المعاملات

| المعامل | النوع | القيمة الافتراضية | الحدود |
|---|---|---|---|
| `limit` | عدد صحيح | 20 | من 1 إلى 100 |
| `cursor` | نص | لا شيء | قيمة المعامل `next_cursor` من الصفحة السابقة |

يتم تجاهل قيمة `cursor` في المكالمة الأولى؛ كل مكالمة لاحقة تستخدم نفس القيمة المرتدة من الاستجابة السابقة دون تغيير.

## يجب قراءة العلامة المذكورة في الاستجابة، وليس المصفوفة نفسها

قد تحتوي الصفحة على عدد أقل من الصفوف المحدد بـ `limit`، ومع ذلك قد تكون هناك صفحات إضافية؛ ذلك لأن عمليات التصفية تتم بعد عملية اختيار البيانات.

يشير رمز `has_more: false` إلى نهاية العملية، ويقوم رمز `next_cursor` بإرجاع القيمة `null` في نفس الصفحة. سيتوقف الحلقة (loop) التي تعتمد على مصفوفة فارغة (`data`) في وقت مبكر، مما يؤدي إلى هدر الموارد؛ أما الحلقة التي تعتمد على مصفوفة `has_more` فستتوقف مرة واحدة فقط.

## تصفح كل الصفحات

```bash
cursor=""
while :; do
  page=$(curl -s -G https://api.bludhavenpets.com/v1/animals \
    --data-urlencode "status=AVAILABLE" \
    --data-urlencode "limit=100" \
    --data-urlencode "cursor=${cursor}")
  echo "$page" | jq -r '.data[] | [.id, .name] | @tsv'
  has_more=$(echo "$page" | jq -r '.has_more')
  [ "$has_more" = "true" ] || break
  cursor=$(echo "$page" | jq -r '.next_cursor')
done
```

```javascript title="Node.js"
async function listAvailableAnimals(token) {
  const animals = [];
  let cursor = '';

  for (;;) {
    const url = new URL('https://api.bludhavenpets.com/v1/animals');
    url.searchParams.set('status', 'AVAILABLE');
    url.searchParams.set('limit', '100');
    if (cursor) url.searchParams.set('cursor', cursor);

    const response = await fetch(url, {
      headers: { Authorization: `Bearer ${token}` },
    });
    if (!response.ok) throw new Error(`List failed with ${response.status}`);

    const page = await response.json();
    animals.push(...page.data);
    if (!page.has_more) return animals;
    cursor = page.next_cursor;
  }
}
```

```python title="Python"
import requests


def list_available_animals(token):
    animals = []
    cursor = ""
    while True:
        params = {"status": "AVAILABLE", "limit": 100}
        if cursor:
            params["cursor"] = cursor
        response = requests.get(
            "https://api.bludhavenpets.com/v1/animals",
            params=params,
            headers={"Authorization": f"Bearer {token}"},
            timeout=20,
        )
        response.raise_for_status()
        page = response.json()
        animals.extend(page["data"])
        if not page["has_more"]:
            return animals
        cursor = page["next_cursor"]
```

## اعتبر المؤشر (cursor) غير شفاف (أي لا يمكن رؤية محتوياته)

القيمة المرسلة من الخادم تمثل موقعًا معينًا؛ إذا قام العميل بفك تشفير هذه القيمة وإنشاء بيانات جديدة بناءً عليها، فقد يحدث خطأ عند تغيير طريقة التشفير، وهذا لا يُعتبر انتهاكًا للاتفاقيات المبرمة.

يجب إرسال القيمة كما هي دون تقليصها أو إعادة تنسيقها، حيث يمكن وضعها كمعلمة في استعلامات البحث؛ بعض البروكسيات قد تقوم بقطع جزء من القيمة إذا اعتبرته غير مناسب، لكن يجب الحفاظ على القيمة كاملة.

## الحفاظ على استقرار معايير التصفية

يجب أن يظل المؤشر كما هو (`status`، `species`، `branch_id`، `temperament_tag`) دون تغيير في كل صفحة أثناء عملية التصفح.

إذا تم تغيير أحد معايير التصفية أثناء التصفح، فإن النتائج المسترجعة ستتغير؛ لذا يجب البدء من جديد باستخدام قيمة أولية (`cursor`) فارغة، وهو ما يحدث تلقائيًا عند كل ضغطة على لوحة المفاتيح في مربع البحث.

## المجموعات التي تُرجع كل البيانات

يقوم كل من رمزي `GET /retail/inventory` و`GET /animals/{animalId}/health-records` بإرجاع كائن كامل، وليس صفحة بأكملها. يحتوي سجل المخزون (inventory) على خريطة تربط بين أرقام المنتجات (SKU) والكائنات الموجودة، ويخص كل سجل الحالة الصحية لحيوان واحد.

يجب على العميل التعامل مع كلا الحالتين باستخدام نفس المعلمة (`Array.isArray(body.data)`). يجب قراءة البيانات وفقًا لما هو محدد في الاتفاقيات، وليس افتراض أن البيانات عبارة عن قائمة.

## الإرشادات ذات الصلة

- [الأخطاء وتفاصيل المشكلات](https://pvega62.github.io/software/ar/docs/platform-api/errors.md) - ما الذي يُرجع الرمز `400` عند وجود خطأ في `limit`.
- [حدود التردد](https://pvega62.github.io/software/ar/docs/platform-api/rate-limits.md) – الأخطاء من نوع 429 التي قد تنتج عن تكرار طلبات الصفحة بشكل مفرط.
- [مرجع واجهة برمجة التطبيقات التفاعلية](https://pvega62.github.io/software/ar/docs/platform-api/reference.md) – قم بتشغيل المعامل `cursor` ضد بوابة الاختبار (sandbox gateway).
