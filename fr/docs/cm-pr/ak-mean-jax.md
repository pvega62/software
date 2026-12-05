# Rendre ak.mean différentiable sous JAX

> Remplacer un noyau de comptage non différentiable afin que JAX puisse effectuer une autodifférentiation à travers ak.mean

:::note[Contexte de l’échantillon]
La description du problème, le correctif proposé, les étapes pour reproduire le problème et les résultats des tests sont extraits d’un exercice à réaliser à domicile qui m’a été confié. Le message de commit ainsi que la description de la demande de pull request sont de ma propre rédaction.
:::

## Énoncé du problème

> La bug a été signalée sur la branche `main`.
>
> > Ce rapport fait suite à la demande #2591 et propose une configuration plus simple. La différenciation devrait fonctionner normalement, mais l’erreur `ak.mean` apparaît lorsque JAX trace le gradient.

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
```text title="Sortie d'erreur"
RuntimeError: Cannot differentiate through count_zero

This error occurred while calling

    ak.mean(
        <Array [[...], [...], ..., [...], [...]] type='140 * var * float32'>
    )
```

Une version JAX autonome de ce même calcul fonctionne correctement :
```python title="standalone_jax.py"
import jax.numpy as jnp

def mean(j):
    return jnp.mean(j)

data = jnp.array([1, 7, 3, 5], dtype=float)

jax.value_and_grad(mean, argnums=0)(data)
```

### Différences de code

La différence de contenu présentée ci-dessous concerne un fichier représentatif. La demande de pull (pull request) applique le même changement à cinq autres fichiers.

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

## Message de commit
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

## Demande de pull

### Résumé

L’appel à `jax.value_and_grad` dans une fonction qui elle-même appelle `ak.mean` ne provoque plus l’erreur `RuntimeError`. Ce changement corrige le problème #2595 et fait suite au travail sur le problème #2591.

### Problème

La différenciation effectuée via `ak.mean` avec JAX échoue pour les cas suivants :

```text title="Erreur"
RuntimeError: Cannot differentiate through count_zero
```

Cet erreur apparaît lorsque vous appelez…
```text title="Extrait du traceback"
    ak.mean(
        <Array [[...], [...], ..., [...], [...]] type='140 * var * float32'>
    )
```
Lorsque aucun `weight` n’est passé en paramètre, `ak.mean` somme les poids avec le réducteur `ak.count`. La fonction `ak.count` appelle un noyau compilé qui ne peut pas être différencié par JAX, ce qui entraîne l’échec de toute tentative de calcul du gradient via `ak.mean`. Les autres opérations statistiques suivant le même schéma échouent également.

### Solution

La correction consiste à remplacer l’appel à `ak.count(x, ...)`, qui n’est pas différentiable, par l’appel à `ak.sum(x * 0 + 1, ...)`, ce qui produit le même résultat :

- `x * 0 + 1` diffuse le poids défini par `1` sur chaque élément de la liste `x`, tout en conservant la structure de celle-ci ainsi que les valeurs manquantes.
- L’appel à `ak.sum` reste différentiable sous JAX, car le gradient résultant de l’appel à `x * 0` est nul.
- Le résultat numérique est identique à celui de la version précédente utilisant `ak.count`.

La même modification s’applique à toutes les opérations statistiques qui utilisaient `ak.count` pour la somme des poids sans pondération.

- `src/awkward/operations/ak_mean.py`
- L’utilisation de `src/awkward/operations/ak_var.py` corrige également le comportement de la fonction `ak.std`, qui était basée sur `ak.var`.
- `src/awkward/operations/ak_covar.py` (Corrige également…) `ak.corr`)
- `src/awkward/operations/ak_moment.py`
- `src/awkward/operations/ak_linear_fit.py`

### Différences de code

Le modèle de reproduction affiche désormais la valeur correcte ainsi que le gradient attendu pour `1/N` par élément.

```python title="Vérification"
import awkward as ak
import jax

arr = ak.Array([[1.0, 2.0, 3.0], [4.0, 5.0], [6.0]], backend="jax")
jax.value_and_grad(lambda x: ak.mean(x))(arr)
# (Array(3.5, dtype=float32), <Array [[0.1667, 0.1667, 0.1667], ...]>)
```

Les tests existants avec le backend NumPy fonctionnent sans modification pour `ak.mean`, `ak.var`, `ak.std`, `ak.corr`, `ak.covar`, `ak.linear_fit` et `ak.moment`. La couverture des tests inclut les cas `axis=None`, `axis=-1` ainsi que les données irrégulières.

### Notes

- Les appels à l’API publique conservent leurs signatures actuelles.
- La mise à jour ne repose que sur des dépendances existantes.
- La substitution `x * 0 + 1` nécessite une itération élémentaire sur `x` et supprime le noyau non différentiable du graphe.

### Comment tester
1. Exécutez l’outil de reproduction précédent. `jax.value_and_grad(lambda x: ak.mean(x))(arr)` doit retourner une valeur ainsi qu’un gradient sans provoquer d’erreur concernant `RuntimeError`.
2. Exécutez l’ensemble du ensemble de tests (`pytest tests/`) pour vérifier que `ak.mean`, `ak.var`, `ak.std`, `ak.covar`, `ak.corr`, `ak.moment` et `ak.linear_fit` se comportent de manière identique sur le backend NumPy.
