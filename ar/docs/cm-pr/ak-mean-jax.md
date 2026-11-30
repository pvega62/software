# جعل `ak.mean` قابلًا للاشتقاق في JAX

> استبدال نواة عدّ غير قابلة للاشتقاق حتى يستطيع JAX إجراء الاشتقاق التلقائي عبر `ak.mean`

:::note[سياق النموذج]
بيان المشكلة، والتصحيح المقترح، ونتائج الاختبار مأخوذة من تمرين منزلي تم إعطاؤه لي؛ رسالة الإرسال (commit message) ووصف طلب السحب (pull request) من تأليفي.
:::

## بيان المشكلة

> > تم الإبلاغ عن المشكلة في الفرع `main`.
>
> > هذا التقرير يتابع القضية رقم #2591 باستخدام إعداد أبسط؛ يجب أن يعمل عملية التفاضل عبر `ak.mean` بشكل صحيح، لكن يظهر خطأ عند استخدام JAX لتتبع الميل (gradient).

Reproducer:
```python title="reproducer.py"
import awkward as ak
import jax
import uproot

ak.jax.register_and_check()

ttbar_file = "https://github.com/scikit-hep/scikit-hep-testdata/"\
    "raw/main/src/skhep_testdata/data/nanoAOD_2015_CMS_Open_Data_ttbar.root"

def mean_jet_pt(jets):
    return ak.mean(jets.pt)

with uproot.open(ttbar_file) as f:
    arr = f["Events"].arrays(["Jet_pt", "Jet_eta", "Jet_phi", "Jet_mass"])
    evtfilter = ak.num(arr["Jet_pt"]) >= 2
    jets = ak.zip(dict(zip(["pt", "eta", "phi", "mass"], ak.unzip(arr))), with_name="Momentum4D")[evtfilter]
    jets = ak.to_backend(jets, "jax")

jax.value_and_grad(mean_jet_pt, argnums=0)(jets)
```

Result:
```text title="Error output"
RuntimeError: Cannot differentiate through count_zero

This error occurred while calling

    ak.mean(
        <Array [[...], [...], ..., [...], [...]] type='140 * var * float32'>
    )
```

نسخة مستقلة من الكود باستخدام JAX تنجح في إجراء العمليات الحسابية بشكل صحيح.
```python title="standalone_jax.py"
import jax.numpy as jnp

def mean(j):
    return jnp.mean(j)

data = jnp.array([1, 7, 3, 5], dtype=float)

jax.value_and_grad(mean, argnums=0)(data)
```

### فروق الكود

الفروق الموضحة أدناه تخص ملفًا واحدًا فقط؛ طلب السحب (pull request) يطبق نفس التغيير على خمسة ملفات.

#### الفرع `src/awkward/operations/ak_covar.py`
```diff
diff --git a/src/awkward/operations/ak_covar.py b/src/awkward/operations/ak_covar.py
index a070ac68..f0decdeb 100644
--- a/src/awkward/operations/ak_covar.py
+++ b/src/awkward/operations/ak_covar.py
@@ -102,52 +102,52 @@ def _impl(x, y, weight, axis, keepdims, mask_identity, highlevel, behavior, attr
     y = ctx.wrap(y_layout)
     weight = ctx.wrap(weight_layout, allow_other=True)

     with np.errstate(invalid="ignore", divide="ignore"):
         xmean = ak.operations.ak_mean._impl(
             x, weight, axis, False, mask_identity,
             highlevel=True, behavior=None, attrs=None,
         )
         ymean = ak.operations.ak_mean._impl(
             y, weight, axis, False, mask_identity,
             highlevel=True, behavior=None, attrs=None,
         )
         if weight is None:
-            sumw = ak.operations.ak_count._impl(
-                x,
+            sumw = ak.operations.ak_sum._impl(
+                x * 0 + 1,
                 axis, keepdims, mask_identity,
                 highlevel=True, behavior=None, attrs=None,
             )
             sumwxy = ak.operations.ak_sum._impl(
                 (x - xmean) * (y - ymean),
                 axis, keepdims, mask_identity,
                 highlevel=True, behavior=None, attrs=None,
             )
```

## رسالة الالتزام بالتغيير
```text
fix: make ak.mean differentiable with JAX

`jax.value_and_grad` raises `RuntimeError: Cannot differentiate through
count_zero` when tracing through `ak.mean`. The root cause is that
`ak.count`, used internally to compute the sum of weights, has no JAX
differentiation rule.

Replace `ak.count(x, ...)` with `ak.sum(x * 0 + 1, ...)`, which
produces the same result but stays differentiable under JAX. The same
substitution lands in `ak.mean`, `ak.var`, `ak.covar`, `ak.moment`, and
`ak.linear_fit`.

Fixes #2595.
```

## طلب سحب الملفات

### ملخص

عند استدعاء `jax.value_and_grad` لدالة تستدعي `ak.mean`، لم يعد يحدث خطأ `RuntimeError`؛ هذا التغيير يصلح الخطأ رقم #2595 ويكمل العمل على الخطأ رقم #2591.

### المشكلة

عملية التمييز باستخدام `ak.mean` مع JAX تفشل في الحالات التالية:

```text title="Error"
RuntimeError: Cannot differentiate through count_zero
```

يظهر هذا الخطأ عند استدعاء...
```text title="Traceback snippet"
    ak.mean(
        <Array [[...], [...], ..., [...], [...]] type='140 * var * float32'>
    )
```
عند عدم تمرير قيمة لـ `weight`، فإن `ak.mean` تجمع القيم مع معامل التقليل `ak.count`؛ دالة `ak.count` تستدعي نواة مجمعة لا يمكن لـ JAX تمييزها، مما يؤدي إلى فشل عمليات حساب المشتقات عبر `ak.mean`، وتفشل أيضًا العمليات الإحصائية الأخرى التي تتبع نفس النمط.

### الحل

الحل يتمثل في استبدال استدعاء `ak.count(x, ...)` غير القابل للتمييز بـ `ak.sum(x * 0 + 1, ...)`، مما ينتج نفس القيمة:

- يقوم `x * 0 + 1` بنشر قيمة وزن `1` على كل عنصر في `x`، مع الحفاظ على هيكل القائمة والقيم المفقودة.
- يظل استدعاء `ak.sum` قابلاً للتمييز باستخدام JAX، لأن مشتقة `x * 0` تساوي صفرًا.
- النتيجة الرقمية تتطابق مع الإصدار السابق المشار إليه بـ `ak.count`.

نفس طريقة الاستبدال تنطبق على كل عملية إحصائية استخدمت القيمة `ak.count` لحساب مجموع الأوزان غير الموزونة.

- `src/awkward/operations/ak_mean.py`
- `src/awkward/operations/ak_var.py` (كما أنها تصحح أيضًا الخطأ في الإصدار `ak.std`، والذي تم بناؤه على الإصدار `ak.var`).
- `src/awkward/operations/ak_covar.py` (كما أنها تصحح أيضًا الخطأ في الإصدار `ak.corr`).
- `src/awkward/operations/ak_moment.py`
- `src/awkward/operations/ak_linear_fit.py`

### اختبارات

نمط إعادة الإنتاج (Reproducer Pattern) يعيد الآن القيمة الصحيحة والمنحدر المتوقع لكل عنصر باستخدام القيمة `1/N`.

```python title="Verification"
import awkward as ak
import jax

arr = ak.Array([[1.0, 2.0, 3.0], [4.0, 5.0], [6.0]], backend="jax")
jax.value_and_grad(lambda x: ak.mean(x))(arr)
# (Array(3.5, dtype=float32), <Array [[0.1667, 0.1667, 0.1667], ...]>)
```

اختبارات الخلفية المبنية على مكتبة NumPy تمر دون تغيير بالنسبة للقيم `ak.mean`، `ak.var`، `ak.std`، `ak.corr`، `ak.covar`، `ak.linear_fit`، و`ak.moment`؛ وتشمل الاختبارات القيم `axis=None`، `axis=-1`، بالإضافة إلى البيانات غير المنتظمة.

### ملاحظات

- مكالمات واجهة برمجة التطبيقات العامة (Public API Calls) تحتفظ بتوقيعاتها الحالية.
- يعتمد هذا التصحيح (الـ “patch”) فقط على المكونات/الاعتمادات (dependencies) الموجودة مسبقًا.
- عملية الاستبدال باستخدام `x * 0 + 1` تتطلب مرورًا واحدًا على كل عنصر في `x`، وتقوم بإزالة الجزء غير قابل للتفاضل من البيانات الموجودة في الرسم البياني.

### كيفية الاختبار
1. قم بتشغيل الأداة المذكورة أعلاه؛ يجب أن يُرجع `jax.value_and_grad(lambda x: ak.mean(x))(arr)` قيمة وميلًا تدريجيًا (gradient) دون أن يؤدي ذلك إلى حدوث أي خطأ في `RuntimeError`.
2. قم بتشغيل مجموعة الاختبارات الكاملة (`pytest tests/`) للتأكد من أن`ak.mean`، `ak.var`، `ak.std`، `ak.covar`، `ak.corr`، `ak.moment`، و`ak.linear_fit` تعمل بشكل متطابق على خادم NumPy.
