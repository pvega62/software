# JAX 上で `ak.mean` を微分可能にする

> 微分不可能なカウントカーネルを置き換え、JAX が `ak.mean` を自動微分できるようにします。

:::note[サンプルコンテキスト]
以下の問題の記述、パッチ、再現コード、テスト結果は、私に与えられた宿題からのものです。コミットメッセージとプルリクエストの説明は私が作成したものです。
:::

## 問題の記述

> > `main`ブランチで報告されました。
>
> > このレポートは#2591の続きであり、よりシンプルな設定でのテストを行っています。平均値を微分することは可能なはずですが、JAXが勾配を計算する際に`ak.mean`でエラーが発生します。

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

同じ計算処理のJAX版では問題なく実行できます。
```python title="standalone_jax.py"
import jax.numpy as jnp

def mean(j):
    return jnp.mean(j)

data = jnp.array([1, 7, 3, 5], dtype=float)

jax.value_and_grad(mean, argnums=0)(data)
```

### コードの差分

以下の差分は代表的なファイルの一部です。プルリクエストでは5つのファイルすべてに同じ変更が適用されています。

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

## コミットメッセージ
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

## プルリクエスト

### 概要

`jax.value_and_grad` を使って `ak.mean` を呼び出す関数を実行すると、もはや `RuntimeError` が発生しなくなりました。この変更により #2595 の問題が解決し、#2591 の件も対応されます。

### 問題点

JAX を使用して `ak.mean` を通じて微分を行うと以下のようなエラーが発生します：

```text title="Error"
RuntimeError: Cannot differentiate through count_zero
```

以下のように呼び出した場合にこのエラーが表示されます：
```text title="Traceback snippet"
    ak.mean(
        <Array [[...], [...], ..., [...], [...]] type='140 * var * float32'>
    )
```
`weight` を渡さない場合、`ak.mean` は `ak.count` のレデューサーを使って重みを合計します。`ak.count` はコンパイルされたカーネルを呼び出しますが、JAX ではそのカーネルを微分できないため、`ak.mean` を通じた微分処理が失敗します。同様のパターンで行われる他の統計処理も同様に失敗します。

### 解決策

この修正では、微分不可能な `ak.count(x, ...)` の呼び出しを `ak.sum(x * 0 + 1, ...)` に置き換えます。これにより同じ値が得られます：

- `x * 0 + 1` は `1` の重みを `x` の各要素にバロードしますが、リスト構造と欠落値は保持されます。
- `ak.sum` は JAX においても微分可能なままです。なぜなら `x * 0` を通じた微分結果がゼロだからです。
- 数値結果は、以前の`ak.count`バージョンと一致しています。

`ak.count`を未加重の重みの合計として使用したすべての統計処理においても同じ置換が適用されます。

- `src/awkward/operations/ak_mean.py`
- `src/awkward/operations/ak_var.py`（`ak.var`に基づいて構築された`ak.std`も修正されます）
- `src/awkward/operations/ak_covar.py`（`ak.corr`も修正されます）
- `src/awkward/operations/ak_moment.py`
- `src/awkward/operations/ak_linear_fit.py`

### テスト

再現パターンは、各要素に対する`1/N`の正しい値および期待される勾配を返すようになりました。

```python title="Verification"
import awkward as ak
import jax

arr = ak.Array([[1.0, 2.0, 3.0], [4.0, 5.0], [6.0]], backend="jax")
jax.value_and_grad(lambda x: ak.mean(x))(arr)
# (Array(3.5, dtype=float32), <Array [[0.1667, 0.1667, 0.1667], ...]>)
```

既存のNumPyバックエンドテストは`ak.mean`、`ak.var`、`ak.std`、`ak.corr`、`ak.covar`、`ak.linear_fit`、`ak.moment`について変更なく正常に実行されます。カバレッジには`axis=None`、`axis=-1`、および不規則な入力データも含まれます。

### ノート

- 公開APIの呼び出しは、既存のシグネチャを維持します。
- このパッチは既存の依存関係のみを利用しています。
- 替換処理`x * 0 + 1`は`x`に対して要素ごとに1回の処理を要し、グラフから微分不可能な要素を除去する。

### テスト方法
1. 上記の再現コードを実行する。`jax.value_and_grad(lambda x: ak.mean(x))(arr)`は値と勾配を返すべきであり、`RuntimeError`をエラーで終了させてはならない。
2. 完全なテストスイート（`pytest tests/`）を実行し、`ak.mean`、`ak.var`、`ak.std`、`ak.covar`、`ak.corr`、`ak.moment`、`ak.linear_fit`がNumPyバックエンド上で同じ動作をすることを確認する。
