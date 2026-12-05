# الحجز المؤقت والتزامن

> عزل التزامن، حجوزات مؤقتة لمدة 30 دقيقة، انتهاء تلقائي للحجوزات، وحل النزاعات (409).

تقوم منظمة Blüdhaven Pets بتنسيق عمليات تبني الحيوانات الأليفة من خلال ثلاثة فروع تجارية وبوابة عامة عبر الإنترنت. يمكن للمستشار في المتجر والمتقدم عبر الإنترنت الوصول إلى نفس الحيوان في نفس الوقت. تضمن واجهة برمجة التطبيقات (API) عدم حدوث حجوزات مزدوجة.

## كيفية عمل نظام الحجز المؤقت لمدة 30 دقيقة

عندما يبدأ المتقدم مقابلة أو عملية الدفع عبر الإنترنت، يجب على تطبيق العميل طلب حجز مؤقت:

**رسم تخطيطي**

```mermaid
flowchart LR
    Animal["حيوان متاح"] --> Post["POST /adoptions/holds"]
    Post --> Hold["تم منح فترة انتظار لمدة 30 دقيقة"]
    Post -->|طلب متزامن ثانٍ| Conflict["HTTP تعارض 409"]
```

**ASCII**

```text
[Available Animal] ──► POST /adoptions/holds ──► [30-Minute Hold Granted]
                             │
                             ▼ (Second concurrent request)
                    [HTTP 409 Conflict]
```

1. **التحقق من المعلومات**: تؤكد واجهة برمجة التطبيقات أن الحيوان متوفر (`status: "AVAILABLE"`) وتقرأ حالته (`true`) من قاعدة البيانات (`health_record.spay_neuter_certified`).
2. **إنشاء قفل**: يقوم الواجهة البرمجية (API) بكتابة سجل باستخدام رمز `AdoptionHold` ويضبط حالة الحيوان إلى `RESERVED_HOLD`.
3. **موعد انتهاء الحجز**: يحدد الخادم تاريخ انتهاء الحجز بشكل ثابت بعد 1800 ثانية من إنشاء الحجز.
4. **حل النزاعات**:
   - إذا أكمل المتقدم الإجراءات الورقية ودفع رسوم التبني، يقوم الموظفون بتقديم طلب، وتتحول حالة الحيوان من “معلقة” (hold) إلى “مُقبولة” (`CONVERTED`).
   - إذا مرت ٣٠ دقيقة دون إتمام العملية، يقوم نظام آلي في الخلفية بتحديد حالة الانتظار (`EXPIRED`) وإعادة الحيوان إلى المكان المخصص له (`AVAILABLE`).

## تعليق حجز الحيوان

أرسل طلبًا باستخدام الرمز `POST` إلى النظام `/adoptions/holds` مع معرف الحيوان ومعرف المتقدم.

```bash title="cURL"
curl -X POST https://api.bludhavenpets.com/v1/adoptions/holds \
  -H "Authorization: Bearer <STAFF_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "animal_id": "pet_krypto_210",
    "applicant_id": "usr_9921bc",
    "notes": "In-person consultation at the Downtown adoption floor"
  }'
```

### استجابة ناجحة

`201 Created` نقطة النهاية

```json title="استجابة"
{
  "id": "hld_77a28f",
  "animal_id": "pet_krypto_210",
  "applicant_id": "usr_9921bc",
  "branch_id": "loc_harbor_04",
  "status": "ACTIVE",
  "created_at": "2026-11-17T07:45:00Z",
  "expires_at": "2026-11-17T08:15:00Z",
  "seconds_remaining": 1782
}
```

## التعامل مع حالات التعارض

عندما يطالب عضو آخر من الطاقم أو متقدم عبر الإنترنت بحق استخدام الحيوان أولاً، فإن نقطة النهاية (endpoint) ترجع قيمة HTTP `409 Conflict` وفقًا لمعيار RFC 9457`ProblemDetails`.

```json title="استجابة تعارض 409"
{
  "type": "https://api.bludhavenpets.com/errors/adoption-hold-conflict",
  "title": "Adoption Hold Conflict",
  "status": 409,
  "detail": "Animal pet_krypto_210 is currently reserved under active hold hld_77a28f expiring at 2026-11-17T08:15:00Z.",
  "instance": "/adoptions/holds"
}
```

## إلغاء تعليق الحجز مبكرًا

يقوم المستشار بإلغاء تعليق الحجز فور فشل المقابلة أو مغادرة المتقدم؛ وإلا يظل الحيوان غير متاح للمتقدمين الآخرين خلال النصف ساعة المتبقية.

```bash title="cURL"
curl -X DELETE https://api.bludhavenpets.com/v1/adoptions/holds/hld_77a28f \
  -H "Authorization: Bearer <STAFF_TOKEN>"
```

يؤكد رمز `204 No Content` إتمام عملية الإطلاق، ويعود الحيوان فورًا إلى المكان المحدد برمز `AVAILABLE`. أما الطلب الذي تم تحويله بالفعل إلى طلب رسمي (application)، فيُرجع إلى حالته الأصلية برمز `409`، لأن عملية الإطلاق لا يمكن أن تلغي الطلبات التي تم تقديمها بالفعل.

### تدفق العمليات الموصى به للعملاء

1. قم بتحليل رسالة النظام `detail` أو فحص ملفات معلومات الحيوان المستهدف.
2. تحقق من حالة تعليق الحجز عبر النظام `expires_at`.
3. إذا أراد العميل الانتظار، يُطلب منه الانضمام إلى قائمة انتظار تُرسل له تنبيهات عندما ينتهي وقت الانتظار دون حدوث أي معاملة.
4. يتم عرض حيوانات رفقة بديلة تتطابق مع نفس النوع وملفات الشخصية (الطباع).
