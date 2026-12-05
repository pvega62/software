---
title: "Fixing protobuf round-trips of F-ordered arrays"
slug: numpy-f-ordered-arrays
sidebar_position: 1
id: numpy-f-ordered-arrays
description: "Fixing the protobuf encode/decode of F-ordered arrays"
---

:::note[Sample context]
The patch, the reproducer, and the quoted issue headline below are reproduced from a take-home exercise I was given. The commit message and pull request description are mine.
:::

## Problem statement

> Protobuf encode/decode of NumPy arrays fails if they were F-ordered

### Testing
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

### Code diff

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

## Commit message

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

## Pull request

### Summary

Protobuf round-tripping corrupts NumPy arrays that use Fortran order. A Fortran-ordered array comes back with its values in the wrong positions. The decoder raises nothing, and the caller accepts a scrambled array.

```python title="Round-trip test"
arrF = numpy.array([[1, 2, 3], [4, 5, 6]], order="F")
numpy.testing.assert_array_equal(
    arrF,
    ndarray_to_numpy(ndarray_from_numpy(arrF)),  # returns [[1, 3, 5], [2, 4, 6]] without the fix
)
```

### Root cause

`ndarray_from_numpy` stores the raw buffer next to the array strides, and those two values describe different memory layouts:

1. **Encode**: `bytes(arr.data)` materializes the buffer in C order, so a Fortran-ordered source array yields C-ordered bytes.
2. **Strides**: `ndarray_from_numpy` copies `strides` unchanged, so they still describe the Fortran layout.
3. **Decode**: `numpy.ndarray(buffer=..., strides=...)` applies Fortran strides to C-ordered bytes. Those offsets address the wrong cells and return the wrong values.

### Fix

Record the memory order during encode. Replay it during decode.

* `protobufs/npproto/ndarray.proto` and the generated `mcbackend/npproto/__init__.py` gain an `order` string field (tag 5) on the `Ndarray` message.
* `mcbackend/npproto/utils.py` writes `order="CF"[arr.flags.f_contiguous]` during encode. A Fortran-ordered array stores `"F"`. During decode, `ndarray_to_numpy` transposes and reshapes when `nda.order == "F"`. That step rebuilds the Fortran layout from the C-ordered bytes.
* `mcbackend/test_npproto.py` adds `test_byteorders`, which parametrizes `shape` and `order` together.

### Tests

`TestUtils.test_byteorders` parametrizes `shape` and `order` together. Each of `(5,)`, `(2, 3)`, `(2, 3, 5)`, and `(5, 2, 1, 7)` runs twice, once per memory order. Every case asserts that `nda.order` matches `arr.flags.f_contiguous`, then round-trips the array through encode and decode.

`TestUtils.test_conversion` still covers the int, float, scalar, string, object, and datetime dtypes.

### Notes

- Bumps the version to `0.2.4`.
- `ndarray_to_numpy` gains the transpose step and keeps the existing buffer and dtype handling.
- Buffers encoded before `0.2.4` have an empty `order` field. Decoding one of those yields a C-ordered array.

### How to test

```bash title="Verify the fix"
pytest mcbackend/test_npproto.py
```

The suite runs the new `test_byteorders` cases in both memory orders and re-runs the existing dtype cases.
