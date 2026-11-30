# 修复 F-排序数组在 Protocol Buffers 中的编码/解码问题

> 解决 F-排序数组在 Protocol Buffers 中的编码/解码错误

:::note[示例背景]
该补丁、复现代码以及下方引用的问题标题均来源于我完成的一个练习任务；提交信息及 Pull Request 的描述内容为我所写。
:::

## 问题描述：

> ### 测试过程

### 代码差异对比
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

### 代码差异（Code Diff）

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

## 提交信息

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

## 提交请求（Pull Request）

### 摘要

当使用 Fortran 排序的 NumPy 数组进行 Protobuf 数据交换时，数据会被破坏：原本按 Fortran 排序的数组在解码后其元素位置会发生变化。解码器不会报错，但调用者会接收到一个顺序混乱的数组。

```python title="Round-trip test"
arrF = numpy.array([[1, 2, 3], [4, 5, 6]], order="F")
numpy.testing.assert_array_equal(
    arrF,
    ndarray_to_numpy(ndarray_from_numpy(arrF)),  # returns [[1, 3, 5], [2, 4, 6]] without the fix
)
```

### 根本原因

`ndarray_from_numpy` 将原始缓冲区存储在数组步长（array strides）旁边；这两个值描述了不同的内存布局：

1. **编码**：`bytes(arr.data)`会按照C语言的数组顺序对数据进行编码；因此，如果源数组是按照Fortran语言的顺序排列的，那么编码后的字节序列也会保持相同的顺序。
2. **“Strides”**：`ndarray_from_numpy`完全复制了`strides`的内容，因此它们仍然描述的是Fortran语言的代码布局。
3. **解码（Decode）**：`numpy.ndarray(buffer=..., strides=...)`操作会将Fortran风格的数组索引方式应用于按C语言顺序排列的字节数据。这种索引方式会导致访问错误的字节位置，从而返回错误的结果。

### 修复

在编码过程中记录内存访问的顺序；在解码过程中按照该顺序重新执行这些操作。

* `protobufs/npproto/ndarray.proto` 以及生成的 `mcbackend/npproto/__init__.py` 在 `Ndarray` 消息中新增了一个名为 `order` 的字符串字段（标签为 5）。
* 在编码过程中，*`mcbackend/npproto/utils.py`会将数据写入*`order="CF"[arr.flags.f_contiguous]`；一个按照Fortran顺序排列的数组用于存储这些数据（*`"F"`*）。在解码过程中，*`ndarray_to_numpy`*会对这些数据进行转置和重新排序（*`nda.order == "F"`*），从而将数据恢复成Fortran格式。
* *`mcbackend/test_npproto.py`*负责添加参数*`test_byteorders`*，该参数用于同时控制*`shape`*和*`order`*的行为。

### 测试

*`TestUtils.test_byteorders`*需要同时设置参数*`shape`*和*`order`*；每个测试用例*`(5,)`*、*`(2, 3)`*、*`(2, 3, 5)`*以及*`(5, 2, 1, 7)`*都会运行两次（分别对应两种内存排序方式）。所有测试用例都需要验证*`nda.order`*与*`arr.flags.f_contiguous`*的结果是否一致，并对数组进行完整的编码和解码操作。

*`TestUtils.test_conversion`*目前仍支持整数（int）、浮点数（float）、标量（scalar）、字符串（string）、对象（object）以及日期时间类型（datetime）的数据处理。

### 备注

- 将版本号更新为*`0.2.4`*。
- `ndarray_to_numpy`功能会执行转置操作，并且会保留原有的缓冲区处理机制以及数据类型（dtype）的处理方式。
- 在*`0.2.4`*之前被编码的数据缓冲区中，*`order`*字段为空；解码这些数据时会得到一个按照C语言顺序排列的数组。

### 测试方法

```bash title="Verify the fix"
pytest mcbackend/test_npproto.py
```

测试套件会先使用新的*`test_byteorders`*功能进行两种内存排序方式的测试，然后再重新运行原有的数据类型相关测试用例。
