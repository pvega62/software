# JAX के तहत ‘ak.mean’ को अवकलनयोग्य (differentiable) बनाना

> ak.mean’ में मौजूद गैर-अवकलनयोग्य (non-differentiable) कार्यक्रम (kernel) को प्रतिस्थापित करना, ताकि JAX इसका स्वचालित रूप से अवकलन (autodiff) कर सके।

:::note[नमूना संदर्भ]
समस्या का वर्णन, पैच (patch), पुनरुत्पादन (reproducer) एवं परीक्षण परिणाम (test output) मुझे दिए गए अभ्यास (take-home exercise) से लिए गए हैं। कमिट संदेश (commit message) एवं पुल रिक्वेस्ट (pull request) का विवरण मेरा है।
:::

## समस्या विवरण

> > यह समस्या `main` ब्रांच (branch) पर दर्ज की गई है।
>
> > यह रिपोर्ट #2591 का अनुसरण करती है; एक सरल सेटअप के साथ। ‘ak.mean’ का अवकलन होना चाहिए, लेकिन JAX जब ग्रेडिएंट (gradient) का पता लेता है तो `ak.mean` में समस्या उत्पन्न हो जाती है।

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

उसी गणना का एक स्वतंत्र JAX संस्करण (standalone JAX version) सफल रूप से कार्य करता है।
```python title="standalone_jax.py"
import jax.numpy as jnp

def mean(j):
    return jnp.mean(j)

data = jnp.array([1, 7, 3, 5], dtype=float)

jax.value_and_grad(mean, argnums=0)(data)
```

### कोड अंतर

नीचे दिया गया कोड परिवर्तन एक प्रतिनिधित्वकारी फ़ाइल (representative file) को दर्शाता है; पुल रिक्वेस्ट (pull request) उसी परिवर्तन को पाँच फ़ाइलों पर लागू करता है।

#### `src/awkward/operations/ak_covar.py`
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

## कमिट संदेश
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

## पुल रिक्वेस्ट

### सारांश

अब `jax.value_and_grad` को उस फ़ंक्शन पर कॉल करने से, जो `ak.mean` को कॉल करता है, `RuntimeError` नहीं उत्पन्न होता। यह परिवर्तन #2595 को ठीक करता है एवं #2591 का अनुसरण करता है।

### समस्या

`ak.mean` का उपयोग करके JAX के माध्यम से अंतर करने में विफलता हो रही है।

```text title="Error"
RuntimeError: Cannot differentiate through count_zero
```

यह त्रुटि तब दिखाई देती है जब आप कॉल करते हैं:
```text title="Traceback snippet"
    ak.mean(
        <Array [[...], [...], ..., [...], [...]] type='140 * var * float32'>
    )
```
जब कोई `weight` पास नहीं किया जाता, तो `ak.mean` `ak.count` के साथ वज़नों का योग करता है। `ak.count` ऐसा कंपाइल्ड कर्नेल कॉल करता है जिसे JAX अंतर नहीं कर पाता; इसलिए `ak.mean` के माध्यम से ग्रेडिएंट निकालने में विफलता होती है। अन्य सांख्यिकीय संचालन भी इसी तरह विफल होते हैं।

### समाधान

समाधान में ऐसे गैर-अंतरणीय (non-differentiable) `ak.count(x, ...)` कॉल को `ak.sum(x * 0 + 1, ...)` के स्थान पर रखा गया है, जिससे वही मान प्राप्त होता है।

- `x * 0 + 1`, `1` का वज़न `x` के प्रत्येक तत्व पर भेजता है, सूची की संरचना एवं लुप्त मान सुरक्षित रहते हैं।
- `ak.sum`, JAX के अंतर्गत अभी भी अंतरणीय (differentiable) रहता है, क्योंकि `x * 0` का ग्रेडिएंट शून्य होता है।
- संख्यात्मक परिणाम पिछले `ak.count` संस्करण के समान है।

वही प्रतिस्थापना हर ऐसे सांख्यिकीय संचालन पर लागू होती है जिसमें `ak.count` का उपयोग “अविश्वसनीय भार-समूह” (unweighted sum-of-weights) के लिए किया गया है।

- `src/awkward/operations/ak_mean.py`
- `src/awkward/operations/ak_var.py` (यह `ak.std` को भी सुधारता है, एवं `ak.var` पर आधारित है)
- `src/awkward/operations/ak_covar.py` (यह `ak.corr` को भी ठीक करता है।)
- `src/awkward/operations/ak_moment.py`
- `src/awkward/operations/ak_linear_fit.py`

### परीक्षण

अब पुनरुत्पादक पैटर्न प्रति तत्व `1/N` का सही मान और अपेक्षित ढलान लौटाता है:

```python title="Verification"
import awkward as ak
import jax

arr = ak.Array([[1.0, 2.0, 3.0], [4.0, 5.0], [6.0]], backend="jax")
jax.value_and_grad(lambda x: ak.mean(x))(arr)
# (Array(3.5, dtype=float32), <Array [[0.1667, 0.1667, 0.1667], ...]>)
```

मौजूदा NumPy-बैकएंड परीक्षण `ak.mean`, `ak.var`, `ak.std`, `ak.corr`, `ak.covar`, `ak.linear_fit`, एवं `ak.moment` के लिए बिना किसी परिवर्तन के पास होते हैं। इन परीक्षणों में `axis=None`, `axis=-1`, एवं अनियमित/असंपूर्ण इनपुट्स (ragged inputs) भी शामिल हैं।

### टिप्पणियाँ

- सार्वजनिक API कॉल अपने मौजूदा हस्ताक्षर (signatures) को बनाए रखते हैं।
- यह पैच केवल मौजूदा निर्भरताओं (dependencies) पर ही आधारित है।
- प्रतिस्थापन `x * 0 + 1` के लिए `x` पर एक तत्व-दर-तत्व (elementwise) पास (pass) की आवश्यकता होती है, एवं इस प्रक्रिया में ग्राफ से “गैर-अवकलनीय” (non-differentiable) कर्नेल (kernel) हट जाता है।

### परीक्षण कैसे करें
1. पूर्वोक्त प्रोग्राम को चलाएँ; `jax.value_and_grad(lambda x: ak.mean(x))(arr)` को कोई मान एवं ग्रेडिएंट (gradient) लौटाना चाहिए, बिना `RuntimeError` को प्रभावित किए।
2. पूरा परीक्षण सेट (`pytest tests/`) चलाएँ ताकि यह सुनिश्चित हो सके कि `ak.mean`, `ak.var`, `ak.std`, `ak.covar`, `ak.corr`, `ak.moment`, एवं `ak.linear_fit` NumPy बैकएंड पर एक जैसा व्यवहार करते हैं।
