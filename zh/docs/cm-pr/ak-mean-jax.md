# 让 `ak.mean` 在 JAX 下可微分

> 替换不可微的计数内核，让 JAX 能够通过 `ak.mean` 执行自动微分。

:::note[示例背景]
问题描述、修复代码、复现步骤及测试结果均来源于我收到的一个课后练习任务；提交信息及 Pull Request 的描述由我撰写。
:::

## 问题描述

> > 该问题出现在 `main` 分支上。
>
> 本报告基于编号为#2591的文档进行补充，采用了更简单的设置方式。通过计算平均值来进行区分应该可行，但`ak.mean`在某些情况下会出现问题；而JAX则通过追踪梯度来解决这些问题。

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

独立的 JAX 版本能够成功完成相同的计算操作。
```python title="standalone_jax.py"
import jax.numpy as jnp

def mean(j):
    return jnp.mean(j)

data = jnp.array([1, 7, 3, 5], dtype=float)

jax.value_and_grad(mean, argnums=0)(data)
```

### 代码差异

下面的代码差异展示了其中一个受影响的文件；Pull Request 将相同修改应用到了所有相关文件中。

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

## 提交信息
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

## 提交请求

### 摘要：

当在调用 `ak.mean` 的函数上再调用 `jax.value_and_grad` 时，不会再引发 `RuntimeError` 异常。这一修改解决了 issue #2595，并延续了 issue #2591 的研究方向。

### 问题

如果未传递 `ak.mean`，`ak.mean` 会使用 `ak.count` 减法器来计算权重之和。由于 `ak.count` 调用的内核无法被 JAX 进行微分，因此通过 `ak.mean` 计算梯度时会失败；其他遵循相同模式的统计操作也会同样失败。

```text title="Error"
RuntimeError: Cannot differentiate through count_zero
```

```text title="Traceback snippet"
    ak.mean(
        <Array [[...], [...], ..., [...], [...]] type='140 * var * float32'>
    )
```
当您不传递任何 `weight` 或 `ak.mean` 时，`ak.count` 减算器会直接对权重进行求和。`ak.count` 会调用一个经过编译的内核函数，而 JAX 无法识别该函数；因此，通过 `ak.mean` 进行的任何梯度计算都会失败。后续的其他统计操作也会以相同的方式失败。

### 解决方案

该修复方案将原本不可微分的 `ak.count(x, ...)` 调用替换为 `ak.sum(x * 0 + 1, ...)`，这样就能得到相同的输出结果了。

- `x * 0 + 1` 将 `1` 的权重广播到 `x` 的每个元素上，同时保留列表结构和缺失值。
- `ak.sum` 在 JAX 框架下仍然是可微分的，因为通过 `x * 0` 的梯度值为零。
- 数字结果与之前的`ak.count`版本一致。

所有使用`ak.count`进行未加权权重求和的统计运算，都应采用相同的替换规则。

- `src/awkward/operations/ak_mean.py`
- `src/awkward/operations/ak_var.py`（同时也修复了基于`ak.var`实现的`ak.std`）
- `src/awkward/operations/ak_covar.py`（同时也修复了`ak.corr`）
- `src/awkward/operations/ak_moment.py`
- `src/awkward/operations/ak_linear_fit.py`

### 测试

现在，该测试工具能够正确返回每个元素的`1/N`值及其预期的梯度。

```python title="Verification"
import awkward as ak
import jax

arr = ak.Array([[1.0, 2.0, 3.0], [4.0, 5.0], [6.0]], backend="jax")
jax.value_and_grad(lambda x: ak.mean(x))(arr)
# (Array(3.5, dtype=float32), <Array [[0.1667, 0.1667, 0.1667], ...]>)
```

现有的NumPy后端测试对于`ak.mean`、`ak.var`、`ak.std`、`ak.corr`、`ak.covar`、`ak.linear_fit`和`ak.moment`均能正常通过；测试范围包括`axis=None`、`axis=-1`以及各种不规则的输入数据。

### 备注

- 公共API调用保持原有的接口格式不变。
- 该补丁仅依赖于现有的依赖项。
- 替换操作 `x * 0 + 1` 需要对 `x` 进行一次逐元素的处理，并从图中移除不可微分的核函数（即无法进行微分运算的函数）。

### 如何测试
1. 运行前面的测试代码；`jax.value_and_grad(lambda x: ak.mean(x))(arr)` 应该能够返回一个值及其梯度，且不会引发 `RuntimeError` 的错误。
2. 运行完整的测试套件（`pytest tests/`），确认 `ak.mean`、`ak.var`、`ak.std`、`ak.covar`、`ak.corr`、`ak.moment` 和 `ak.linear_fit` 在 NumPy 后端上的行为是否一致。
