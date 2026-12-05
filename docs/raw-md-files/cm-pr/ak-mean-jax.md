---
title: "Making ak.mean differentiable under JAX"
slug: ak-mean-jax
sidebar_position: 2
id: ak-mean-jax
description: "Replacing a non-differentiable count kernel so JAX can autodiff through ak.mean"
---

:::note[Sample context]
The problem statement, patch, reproducer, and test output below are reproduced from a take-home exercise I was given. The commit message and pull request description are mine.
:::

## Problem statement

> Reported against the `main` branch.
>
> This report follows up on #2591 with a simpler setup. Differentiating through a mean should work, but `ak.mean` raises while JAX traces the gradient.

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

A standalone JAX version of the same calculation succeeds:
```python title="standalone_jax.py"
import jax.numpy as jnp

def mean(j):
    return jnp.mean(j)

data = jnp.array([1, 7, 3, 5], dtype=float)

jax.value_and_grad(mean, argnums=0)(data)
```

### Code diff

The diff below shows one representative file. The pull request applies the same change to five.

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

## Commit message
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

## Pull request

### Summary

Calling `jax.value_and_grad` on a function that calls `ak.mean` no longer raises `RuntimeError`. This change fixes #2595 and follows up on #2591.

### Problem

Differentiating through `ak.mean` with JAX fails with:

```text title="Error"
RuntimeError: Cannot differentiate through count_zero
```

This error appears when you call:
```text title="Traceback snippet"
    ak.mean(
        <Array [[...], [...], ..., [...], [...]] type='140 * var * float32'>
    )
```
When you pass no `weight`, `ak.mean` sums the weights with the `ak.count` reducer. `ak.count` calls a compiled kernel that JAX can't differentiate, so any gradient through `ak.mean` fails. The other statistics operations that follow the same pattern fail the same way.

### Solution

The fix swaps the non-differentiable `ak.count(x, ...)` call for `ak.sum(x * 0 + 1, ...)`, which produces the same value:

- `x * 0 + 1` broadcasts a weight of `1` onto every element of `x`, preserving list structure and missing values,
- `ak.sum` stays differentiable under JAX, because the gradient through `x * 0` is zero,
- The numeric result matches the previous `ak.count` version.

The same substitution applies to every statistics operation that used `ak.count` for the unweighted sum-of-weights:

- `src/awkward/operations/ak_mean.py`
- `src/awkward/operations/ak_var.py` (also fixes `ak.std`, built on `ak.var`)
- `src/awkward/operations/ak_covar.py` (also fixes `ak.corr`)
- `src/awkward/operations/ak_moment.py`
- `src/awkward/operations/ak_linear_fit.py`

### Testing

The reproducer pattern now returns the correct value and the expected gradient of `1/N` per element:

```python title="Verification"
import awkward as ak
import jax

arr = ak.Array([[1.0, 2.0, 3.0], [4.0, 5.0], [6.0]], backend="jax")
jax.value_and_grad(lambda x: ak.mean(x))(arr)
# (Array(3.5, dtype=float32), <Array [[0.1667, 0.1667, 0.1667], ...]>)
```

The existing NumPy-backend tests pass unchanged for `ak.mean`, `ak.var`, `ak.std`, `ak.corr`, `ak.covar`, `ak.linear_fit`, and `ak.moment`. Coverage includes `axis=None`, `axis=-1`, and ragged inputs.

### Notes

- Public API calls keep their existing signatures.
- The patch relies on existing dependencies only.
- The substitution `x * 0 + 1` costs one elementwise pass over `x` and removes the non-differentiable kernel from the graph.

### How to test
1. Run the preceding reproducer. `jax.value_and_grad(lambda x: ak.mean(x))(arr)` should return a value and gradient without raising `RuntimeError`.
2. Run the full test suite (`pytest tests/`) to confirm that `ak.mean`, `ak.var`, `ak.std`, `ak.covar`, `ak.corr`, `ak.moment`, and `ak.linear_fit` behave identically on the NumPy backend.
