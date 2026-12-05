# إصلاح مشكلة ترميز/فك ترميز المصفوفات ذات الترتيب F في بروتوكول protobuf

> إصلاح عملية ترميز وفك ترميز المصفوفات باستخدام بروتوكول protobuf عندما تكون مرتبة حسب ترتيب F (F-ordered arrays)

:::note[سياق النموذج]
التصحيحات المقدمة، وأداة إعادة إنتاج المشكلة، وعنوان المشكلة المذكور أدناه مأخوذة من تمرين تم إعطاؤه لي؛ رسالة الإرسال (commit message) ووصف طلب السحب (pull request description) هما من تأليفي.
:::

## بيان المشكلة

> > يفشل ترميز/فك ترميز مصفوفات NumPy عندما تكون مرتبة حسب ترتيب F باستخدام بروتوكول protobuf.

### اختبارات
```python
import numpy

from mcbackend.npproto.utils import ndarray_from_numpy, ndarray_to_numpy

arrC = numpy.array([
    [1,2,3],
    [4,5,6],
], order="C")

arrF = numpy.array([
    [1,2,3],
    [4,5,6],
], order="F")

assert arrC.strides != arrF.strides

numpy.testing.assert_array_equal(
    arrC,
    ndarray_to_numpy(ndarray_from_numpy(arrC)),
)
numpy.testing.assert_array_equal(
    arrF,
    ndarray_to_numpy(ndarray_from_numpy(arrF)),
)
```

### فروق الكود

#### `protobufs/npproto/ndarray.proto`

```diff
diff --git a/protobufs/npproto/ndarray.proto b/protobufs/npproto/ndarray.proto
index fee734c..0a7d399 100644
--- a/protobufs/npproto/ndarray.proto
+++ b/protobufs/npproto/ndarray.proto
@@ -9,4 +9,5 @@ message ndarray {
     string dtype = 2;
     repeated int64 shape = 3;
     repeated int64 strides = 4;
+    string order = 5;
 }
```

#### `mcbackend/npproto/__init__.py`

```diff
diff --git a/mcbackend/npproto/__init__.py b/mcbackend/npproto/__init__.py
index 4554e02..e3d99a6 100644
--- a/mcbackend/npproto/__init__.py
+++ b/mcbackend/npproto/__init__.py
@@ -18,3 +18,4 @@ class Ndarray(betterproto.Message):
     dtype: str = betterproto.string_field(2)
     shape: List[int] = betterproto.int64_field(3)
     strides: List[int] = betterproto.int64_field(4)
+    order: str = betterproto.string_field(5)
```

#### `mcbackend/npproto/utils.py`

```diff
diff --git a/mcbackend/npproto/utils.py b/mcbackend/npproto/utils.py
index 27bc98c..2dd0536 100644
--- a/mcbackend/npproto/utils.py
+++ b/mcbackend/npproto/utils.py
@@ -18,6 +18,7 @@ def ndarray_from_numpy(arr: numpy.ndarray) -> Ndarray:
         dtype=dt,
         data=bytes(arr.data),
         strides=list(arr.strides),
+        order="CF"[arr.flags.f_contiguous],
     )
 
 
@@ -38,4 +39,12 @@ def ndarray_to_numpy(nda: Ndarray) -> numpy.ndarray:
             dtype=numpy.dtype(nda.dtype),
             strides=nda.strides,
         )
+    # The code that reads the bytes(arr.data) always results in C-ordered data.
+    # Passing `to the `np.ndarray(order=...)` call has no effect.
+    # This is where below workaround comes into play:
+    # It reshapes arrays that were originally in Fortran order.
+    # F-ordered arrays that were encoded with mcbackend < 0.2.4 default
+    # to `nda.order == ""` and there is nothing we can do for these.
+    if nda.order == "F":
+        arr = arr.T.reshape(arr.shape)
     return arr
```

#### `mcbackend/test_npproto.py`

```diff
diff --git a/mcbackend/test_npproto.py b/mcbackend/test_npproto.py
index 0ec5053..fc88d29 100644
--- a/mcbackend/test_npproto.py
+++ b/mcbackend/test_npproto.py
@@ -31,3 +31,15 @@ class TestUtils:
         result = utils.ndarray_to_numpy(dec)
         numpy.testing.assert_array_equal(result, arr)
         pass
+
+    @pytest.mark.parametrize("shape", [(5,), (2, 3), (2, 3, 5), (5, 2, 1, 7)])
+    @pytest.mark.parametrize("order", "CF")
+    def test_byteorders(self, shape, order):
+        arr = numpy.arange(numpy.prod(shape)).reshape(shape, order=order)
+
+        nda = utils.ndarray_from_numpy(arr)
+        assert nda.order == "CF"[arr.flags.f_contiguous]
+
+        dec = utils.ndarray_to_numpy(nda)
+        numpy.testing.assert_array_equal(arr, dec)
+        pass
```

#### `mcbackend/__init__.py`

```diff
diff --git a/mcbackend/__init__.py b/mcbackend/__init__.py
index 35ef7b9..c6a43eb 100644
--- a/mcbackend/__init__.py
+++ b/mcbackend/__init__.py
@@ -20,4 +20,4 @@ except ModuleNotFoundError:
     pass
 
 
-__version__ = "0.2.3"
+__version__ = "0.2.4"
```

## رسالة الالتزام بالتغيير

```text
Fix encoding/decoding of F-ordered NumPy arrays

`bytes(arr.data)` materializes the buffer contents in C order, so encoding a
Fortran-ordered array pairs C-ordered bytes with Fortran strides. Decoding
then reads those bytes with the wrong strides and returns a scrambled array.

Record the memory order in a new `order` field of the `Ndarray` message, and
let `ndarray_to_numpy` transpose and reshape when that field reports "F".
Buffers encoded before 0.2.4 have an empty `order` field, so decoding them
yields C-ordered arrays.

Closes #63
```

## طلب سحب الملفات

### ملخص

عملية تبادل البيانات باستخدام بروتوكول Protobuf تتسبب في تلف مصفوفات NumPy التي تستخدم ترتيب البيانات بطريقة Fortran؛ حيث تعود المصفوفة بعد التشفير بقيم في مواقع خاطئة. لا يتم إظهار أي خطأ أثناء عملية التشفير، ويقبل المستخدم المصفوفة المشوهة.

```python title="اختبار رحلة ذهاب وإياب"
arrF = numpy.array([[1, 2, 3], [4, 5, 6]], order="F")
numpy.testing.assert_array_equal(
    arrF,
    ndarray_to_numpy(ndarray_from_numpy(arrF)),  # returns [[1, 3, 5], [2, 4, 6]] without the fix
)
```

### السبب الجذري

المتغير `ndarray_from_numpy` يخزن البيانات الخام بجانب معلومات ترتيب الخلايا في المصفوفة، وهاتان المعلومتان تشيران إلى تخطيطات ذاكرة مختلفة:

1. **عملية الترميز**: يقوم المتغير `bytes(arr.data)` بتنظيم البيانات وفقًا لترتيب لغة C، لذا فإن المصفوفة المرسلة بترتيب Fortran تُحول إلى بتات بترتيب C.
2. **معلومات ترتيب الخلايا (Strides)**: يقوم المتغير `ndarray_from_numpy` بنسخ قيم المتغير `strides` دون تغيير، مما يحافظ على ترتيب البيانات وفقًا للغة Fortran.
3. **تفسير**: تُطبق الدالة `numpy.ndarray(buffer=..., strides=...)` خطوات «فورتران» (Fortran strides) على البايتات المرتبة وفقًا لترتيب لغة C. وتؤدي هذه الإزاحات إلى تحديد عناوين خلايا خاطئة وإرجاع قيم خاطئة.

### الحل

تسجيل ترتيب البيانات في الذاكرة أثناء التشفير. وإعادة تشغيله أثناء فك التشفير.

* يحصل كل من الرمز *`protobufs/npproto/ndarray.proto` والرمز المولد `mcbackend/npproto/__init__.py` على حقل نصي من نوع `order` (بترميز ٥) ضمن الرسالة `Ndarray`.
* يكتب الملف `mcbackend/npproto/utils.py` `order="CF"[arr.flags.f_contiguous]` أثناء الترميز. يخزن المصفوفة المرتبة وفقًا لترتيب Fortran `"F"`. أثناء عملية فك الترميز، تقوم `ndarray_to_numpy` بتبديل المصفوفة وإعادة تشكيلها عندما تكون `nda.order == "F"`. تعمل هذه الخطوة على إعادة بناء تخطيط Fortran من البايتات المرتبة وفقًا لترتيب C.
* يقوم الكود المشار إليه بـ `mcbackend/test_npproto.py` أيضًا بإضافة قيمة `test_byteorders`، والتي تُستخدم لتحديد معاملات تنفيذ العمليات على البيانات المخزنة في المصفوفة `shape` و`order`.

### اختبارات

يقوم الكود المشار إليه بـ `TestUtils.test_byteorders` بتحديد معلمات المتغيرات *`shape` و*`order` معًا. كل من الأكواد المشار إليها بـ `(5,)`، *`(2, 3)`، *`(2, 3, 5)`، و*`(5, 2, 1, 7)` تُنفذ مرتين، مرة وفقًا لترتيب الذاكرة. في كل حالة، يتم التأكد من أن القيم الموجودة في المتغير *`nda.order` تطابق القيم الموجودة في المتغير *`arr.flags.f_contiguous`، ثم يتم إعادة المصفوفة عبر عمليات الترميز وفك الترميز.

لا تزال الدالة `TestUtils.test_conversion` تغطي أنواع البيانات التالية: int، و float، و scalar، و string، و object، و datetime.

### ملاحظات

- تم رفع الإصدار إلى القيمة `0.2.4`.
- تتضمن وظيفة `ndarray_to_numpy` خطوة التناظر وتحتفظ بالطريقة الحالية للتعامل مع المخزن المؤقت ونوع البيانات.
- المخازن المؤقتة (Buffers) المشفرة قبل علامة `0.2.4` تحتوي على حقل فارغ (`order`). فك تشفير أي من هذه المخازن ينتج عنه مصفوفة مرتبة بترتيب C.

### كيفية الاختبار

```bash title="تحقق من الإصلاح"
pytest mcbackend/test_npproto.py
```

يقوم البرنامج بتشغيل الحالات الجديدة (`test_byteorders`) بكلا ترتيبي المذاكرة، وكذلك إعادة تشغيل الحالات القائمة من نوع dtype.
