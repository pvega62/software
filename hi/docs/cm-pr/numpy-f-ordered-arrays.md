# F-ऑर्डर्ड सरणियों के प्रोटोबुफ़ एन्कोड/डिकोड में समस्याओं का समाधान

> F-ऑर्डर्ड सरणियों के प्रोटोबुफ़ एन्कोड/डिकोड प्रक्रियाओं में मौजूद समस्याओं को ठीक करना

:::note[नमूना संदर्भ]
नीचे दिया गया पैच (patch), पुनरुत्पादक (reproducer) एवं समस्या का शीर्षक (issue headline) मुझे दिए गए अभ्यास (take-home exercise) से लिया गया है; कमिट संदेश (commit message) एवं पुल रिक्वेस्ट (pull request description) मेरे द्वारा तैयार किए गए हैं।
:::

## समस्या विवरण

> > यदि नंपाई (NumPy) सरणियाँ F-ऑर्डर्ड हों, तो प्रोटोबुफ़ द्वारा उनका एन्कोड/डिकोड विफल हो जाता है।

### परीक्षण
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

### कोड अंतर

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

## कमिट संदेश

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

## पुल रिक्वेस्ट

### सारांश

प्रोटोबुफ (Protobuf) का उपयोग करने पर, फोरट्रान (Fortran) क्रम में व्यवस्थित न्यूम्पाई (NumPy) सरणियाँ खराब हो जाती हैं; फोरट्रान-क्रम में व्यवस्थित सरणी के मान गलत स्थानों पर आ जाते हैं। डिकोडर (decoder) कोई त्रुटि नहीं दिखाता, और उपयोगकर्ता ऐसी ही गड़बड़ी भरी सरणी को स्वीकार कर लेता है।

```python title="Round-trip test"
arrF = numpy.array([[1, 2, 3], [4, 5, 6]], order="F")
numpy.testing.assert_array_equal(
    arrF,
    ndarray_to_numpy(ndarray_from_numpy(arrF)),  # returns [[1, 3, 5], [2, 4, 6]] without the fix
)
```

### मूल कारण

`ndarray_from_numpy`, सरणी के “स्ट्राइड्स” (strides) के बगल में कच्चा बफर (raw buffer) संग्रहीत करता है; ये दो मान अलग-अलग मेमोरी व्यवस्थाओं को दर्शाते हैं।

1. **एन्कोड (Encode)**: `bytes(arr.data)`, बफर को “C” क्रम में रूपांतरित करता है; इसलिए फोरट्रान-क्रम में व्यवस्थित स्रोत सरणी से “C”-क्रम में बाइट्स प्राप्त होते हैं।
2. **स्ट्राइड्स (Strides)**: `ndarray_from_numpy`, `strides` की मान को बिना बदले कॉपी करता है; इसलिए ये अभी भी फोरट्रान व्यवस्था को दर्शाते हैं।
3. **डिकोड (Decode)**: `numpy.ndarray(buffer=..., strides=...)`, “C”-क्रम में बाइट्स पर फोरट्रान-क्रम के “स्ट्राइड्स” को लागू करता है; इस कारण गलत सेलों तक पहुँचा जाता है एवं गलत मान प्राप्त होते हैं।

### ठीक करें

एनकोड के दौरान मेमोरी ऑर्डर रिकॉर्ड करें। डीकोड के दौरान इसे फिर से चलाएँ।

* `protobufs/npproto/ndarray.proto` एवं उससे उत्पन्न `mcbackend/npproto/__init__.py`, `Ndarray` संदेश पर एक `order` स्ट्रिंग फील्ड (टैग 5) प्राप्त करते हैं।
* `mcbackend/npproto/utils.py` एनकोड के दौरान `order="CF"[arr.flags.f_contiguous]` लिखता है। Fortran क्रम वाली सरणी `"F"` संग्रहीत करती है। डीकोड के दौरान, `ndarray_to_numpy` तब ट्रांसपोज़ एवं रीशेप करता है जब `nda.order == "F"` हो। यह चरण C क्रम वाले बाइट्स से Fortran लेआउट फिर से बनाता है।
* *`mcbackend/test_npproto.py`, `test_byteorders` को जोड़ता है; जो `shape` एवं `order` को एक साथ पैरामीटराइज़ करता है।

### टेस्ट

`TestUtils.test_byteorders`, `shape` एवं `order` को एक साथ पैरामीटराइज़ करता है। `(5,)`, `(2, 3)`, `(2, 3, 5)`, एवं `(5, 2, 1, 7)` में से प्रत्येक को दो बार चलाया जाता है – प्रत्येक मेमोरी क्रम (memory order) के लिए एक बार। प्रत्येक मामले में यह सुनिश्चित किया जाता है कि `nda.order`, `arr.flags.f_contiguous` के साथ मेल खाता है; फिर सरणी को एन्कोड एवं डिकोड के माध्यम से पुनः प्रसंस्कृत किया जाता है।

`TestUtils.test_conversion`, इंट (int), फ्लोट (float), स्केलर (scalar), स्ट्रिंग (string), ऑब्जेक्ट (object), एवं डेटाटाइम (datetime) डेटा प्रकारों को समर्थित करता है।

### टिप्पणियाँ

- संस्करण को `0.2.4` में अपडेट करें।
- `ndarray_to_numpy` में “पुनर्व्यवस्थित करने” (transpose) का कदम जोड़ा गया है, एवं मौजूदा बफर (buffer) एवं डेटा प्रकार प्रबंधन (dtype handling) बरकरार रखा गया है।
- `0.2.4` से पहले एन्कोड किए गए बफरों में `order` फील्ड खाली होता है; उनमें से किसी एक को डिकोड करने पर सी-क्रमित सरणी प्राप्त होती है।

### परीक्षण कैसे करें

```bash title="Verify the fix"
pytest mcbackend/test_npproto.py
```

परीक्षण सेट, नए `test_byteorders` मामलों को दोनों मेमोरी क्रमों में चलाता है, एवं मौजूदा डेटा प्रकार संबंधी मामलों (existing dtype cases) को भी दोबारा चलाता है।
