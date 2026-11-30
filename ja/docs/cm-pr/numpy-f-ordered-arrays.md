# 「F-ordered配列のprotobufのやり取りを修正する」

> 「F-ordered配列のprotobufエンコード/デコード処理を修正する」

:::note[サンプルコンテキスト]
このパッチ、再現用コード、および下記の問題の見出しは、私が与えられた宿題からのものです。コミットメッセージとプルリクエストの説明は私が書いたものです。
:::

## 問題の状況

> > NumPy配列がF-orderedである場合、protobufのエンコード/デコード処理に失敗する

### テスト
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

### コードの差分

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

## コミットメッセージ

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

## プルリクエスト

### 概要

Protobufのやり取りにより、Fortran順序で構成されたNumPy配列が破損する。Fortran順序の配列が復元される際に値の位置がずれてしまうが、デコーダーは何もエラーを報告せず、呼び出し側はそのずれた配列をそのまま受け取ってしまう。

```python title="Round-trip test"
arrF = numpy.array([[1, 2, 3], [4, 5, 6]], order="F")
numpy.testing.assert_array_equal(
    arrF,
    ndarray_to_numpy(ndarray_from_numpy(arrF)),  # returns [[1, 3, 5], [2, 4, 6]] without the fix
)
```

### 根本原因

`ndarray_from_numpy`は配列のストライド情報と共に原始バッファを格納しており、これら2つの値は異なるメモリレイアウトを表している：

1. **エンコード時**：`bytes(arr.data)`はC言語の順序でバッファを生成するため、Fortran順序のソース配列からはC言語の順序のバイト列が得られる。
2. **ストライド情報**：`ndarray_from_numpy`は`strides`の値をそのままコピーするため、メモリレイアウトは引き続きFortran順序のままとなる。
3. **デコード時**：`numpy.ndarray(buffer=..., strides=...)`はC言語の順序のバイト列にFortranのストライド情報を適用するため、間違ったセルがアクセスされ、誤った値が返される。

### 修正策

エンコード時にメモリの順序を記録し、デコード時にその順序を再現する。

* `protobufs/npproto/ndarray.proto`および生成された`mcbackend/npproto/__init__.py`には`Ndarray`メッセージ内に`order`という文字列フィールド（タグ5）が追加される。
* *`mcbackend/npproto/utils.py`はエンコード中に`order="CF"[arr.flags.f_contiguous]`を書き出します。Fortran順の配列には`"F"`が格納されています。デコード時には`ndarray_to_numpy`が処理を行い、`nda.order == "F"`によってデータの並びが変更されます。この処理により、C言語順のバイトから再びFortran順の構造が復元されます。
* `mcbackend/test_npproto.py`は`test_byteorders`を追加し、これにより`shape`および`order`が一緒に処理されます。

### テスト項目

`TestUtils.test_byteorders`は`shape`および`order`を一緒にパラメータ化します。`(5,)`、`(2, 3)`、`(2, 3, 5)`、`(5, 2, 1, 7)`はそれぞれ2回ずつ実行され、各メモリ順序についてテストが行われます。すべてのケースで`nda.order`が`arr.flags.f_contiguous`と一致することが確認された後、配列がエンコードおよびデコードの処理を経て再度チェックされます。

`TestUtils.test_conversion`はint型、float型、スカラー型、文字列型、オブジェクト型、datetime型もサポートしています。

### メモ

- バージョン番号を`0.2.4`に更新します。
- `ndarray_to_numpy`には転置処理が追加され、既存のバッファ処理およびデータ型処理は維持されます。
- `0.2.4`以前にエンコードされたバッファには`order`フィールドが空のままです。これらのバッファをデコードするとC順の配列が得られます。

### テスト方法

```bash title="Verify the fix"
pytest mcbackend/test_npproto.py
```

テストスイートでは新しい`test_byteorders`のケースが両方のメモリ順序で実行され、既存のデータ型関連のケースも再実行されます。
