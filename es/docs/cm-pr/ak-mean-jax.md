# Hacer que `ak.mean` sea diferenciable en JAX

> Sustituir un núcleo de conteo no diferenciable para que JAX aplique autodiferenciación a `ak.mean`

:::note[Contexto de la muestra]
La descripción del problema, el parche implementado, el ejemplo para reproducir el error y los resultados de las pruebas provienen de un ejercicio que se me asignó. El mensaje del commit y la descripción de la solicitud de pull request son míos.
:::

## Descripción del problema

> > Se ha reportado un problema en la rama `main`.
>
> > Este informe continúa con el trabajo iniciado en el caso #2591, utilizando una configuración más sencilla. La diferenciación a través de `ak.mean` debería funcionar correctamente; sin embargo, se produce un error al trazar el gradiente con JAX.

Reproducer:''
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

Result:''
```text title="Error output"
RuntimeError: Cannot differentiate through count_zero

This error occurred while calling

    ak.mean(
        <Array [[...], [...], ..., [...], [...]] type='140 * var * float32'>
    )
```

Una versión independiente (standalone) del mismo cálculo realizada mediante JAX también da como resultado un éxito.
```python title="standalone_jax.py"
import jax.numpy as jnp

def mean(j):
    return jnp.mean(j)

data = jnp.array([1, 7, 3, 5], dtype=float)

jax.value_and_grad(mean, argnums=0)(data)
```

### Diferencia de código

La diferencia de contenido que se muestra a continuación corresponde a un archivo representativo. La solicitud de pull (pull request) aplica el mismo cambio a cinco archivos más.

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

## Mensaje de commit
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

## Solicitud de pull

### Resumen

Al llamar a `jax.value_and_grad` sobre una función que a su vez llama a `ak.mean`, ya no se genera el error `RuntimeError`. Este cambio resuelve el problema #2595 y continúa con las mejoras propuestas en el caso #2591.

### Problema

Error: Aparece cuando se realiza la llamada correspondiente

La diferenciación a través de `ak.mean` con JAX falla en los siguientes casos:

```text title="Error"
RuntimeError: Cannot differentiate through count_zero
```

Este error aparece cuando ejecutas:
```text title="Traceback snippet"
    ak.mean(
        <Array [[...], [...], ..., [...], [...]] type='140 * var * float32'>
    )
```
Cuando no se proporciona ningún valor de tipo `weight` o `ak.mean`, el reducido `ak.count` suma los pesos correspondientes. La función `ak.count` invoca un kernel compilado que JAX no puede procesar de manera adecuada; por lo tanto, cualquier cálculo relacionado con gradientes a través de `ak.mean` fallará. Las demás operaciones estadísticas que siguen el mismo patrón también fallarán de forma similar.

### Solución

La corrección sustituye la llamada a `ak.count(x, ...)` por la llamada a `ak.sum(x * 0 + 1, ...)`, lo que produce el mismo valor.

- `x * 0 + 1` aplica un peso de `1` a cada elemento de `x`, conservando la estructura de la lista y los valores que faltan,
- `ak.sum` es diferenciable bajo JAX, ya que el gradiente en `x * 0` es cero.
- El resultado numérico coincide con la versión anterior (`ak.count`).

La misma sustitución se aplica a todas las operaciones estadísticas que utilizaron `ak.count` para el cálculo de la suma de pesos no ponderados.

- `src/awkward/operations/ak_mean.py`
- `src/awkward/operations/ak_var.py` (también corrige el error en `ak.std`; esta versión se basa en `ak.var`).
- `src/awkward/operations/ak_covar.py` (también corrige el error en `ak.corr`).
- `src/awkward/operations/ak_moment.py`
- `src/awkward/operations/ak_linear_fit.py`

### Pruebas

Pruebas: El patrón de reproducción ahora devuelve el valor correcto y el gradiente esperado para cada elemento

El patrón «reproducer» ahora devuelve el valor correcto y el gradiente esperado de `1/N` por elemento:

```python title="Verification"
import awkward as ak
import jax

arr = ak.Array([[1.0, 2.0, 3.0], [4.0, 5.0], [6.0]], backend="jax")
jax.value_and_grad(lambda x: ak.mean(x))(arr)
# (Array(3.5, dtype=float32), <Array [[0.1667, 0.1667, 0.1667], ...]>)
```

Las pruebas existentes del backend de NumPy se pasan sin cambios para los casos `ak.mean`, `ak.var`, `ak.std`, `ak.corr`, `ak.covar`, `ak.linear_fit` y `ak.moment`. La cobertura incluye también los casos `axis=None`, `axis=-1`, así como entradas no formateadas («ragged inputs»).

### Notas

- Las llamadas a la API pública mantienen sus firmas existentes.
- Este parche solo depende de las dependencias existentes.
- La sustitución `x * 0 + 1` implica realizar un paso por cada elemento de `x` y elimina el kernel no diferenciable del grafo.

### Cómo probarlo
1. Ejecute el código de reproducción anterior; `jax.value_and_grad(lambda x: ak.mean(x))(arr)` debe devolver un valor y un gradiente sin generar errores en `RuntimeError`.
2. Ejecute el conjunto completo de pruebas (`pytest tests/`) para confirmar que `ak.mean`, `ak.var`, `ak.std`, `ak.covar`, `ak.corr`, `ak.moment` y `ak.linear_fit` se comporten de manera idéntica en el backend de NumPy.
