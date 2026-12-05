# « Correction des problèmes liés à l’encodage/décodage des tableaux organisés selon un ordre spécifique avec Protobuf »

> « Corriger les erreurs de protocole lors de l’encodage et du décodage des tableaux organisés selon un ordre particulier (F-ordered) avec Protobuf. »

:::note[Contexte de l’échantillon]
La patch, le exemple de reproduction ainsi que le titre de l’issue citée ci-dessous proviennent d’un exercice donné à moi. Le message de commit et la description de la demande de pull request sont de ma création.
:::

## Énoncé du problème

> ### Tests :

### Différences de code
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

### Différences de code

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

## Message de commit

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

## Demande de pull

### Résumé

Le protocole Protobuf altère la structure des tableaux NumPy qui utilisent un ordre de données conforme à celui du langage Fortran. Un tableau organisé selon le format Fortran est décodé avec ses valeurs dans les mauvaises positions ; le décodeur ne signale aucun problème, et l’utilisateur accepte ainsi un tableau déformé.

```python title="Test aller-retour"
arrF = numpy.array([[1, 2, 3], [4, 5, 6]], order="F")
numpy.testing.assert_array_equal(
    arrF,
    ndarray_to_numpy(ndarray_from_numpy(arrF)),  # returns [[1, 3, 5], [2, 4, 6]] without the fix
)
```

### Cause principale

La variable `ndarray_from_numpy` stocke le contenu brut du buffer à côté des informations relatives à l’organisation de la mémoire (les “strides” du tableau). Ces deux informations décrivent en fait deux structures de mémoire différentes :

1. **Encodage** : `bytes(arr.data)` convertit les données selon l’ordre du langage C, ce qui produit des octets organisés selon cet ordre.
2. **Strides** : `ndarray_from_numpy` copie `strides` sans modification ; elles décrivent donc toujours le formatage utilisé en Fortran.
3. **Décodage** : `numpy.ndarray(buffer=..., strides=...)` applique les informations de “strides” provenant du format Fortran aux octets organisés selon C, ce qui entraîne l’accès aux mauvaises cellules et donc la restitution de valeurs incorrectes.

### Correction

Enregistrer l’ordre des données dans la mémoire lors de l’encodage, puis le réutiliser lors du décodage.

* `protobufs/npproto/ndarray.proto` Et le contenu généré… `mcbackend/npproto/__init__.py` Acquérir une certaine compétence ou un avantage. `order` Champs de type chaîne de caractères (étiquette 5) sur le… `Ndarray` message.
* `mcbackend/npproto/utils.py` writes `order="CF"[arr.flags.f_contiguous]` Pendant l’encodage, un tableau organisé selon le format Fortran stocke… `"F"`Lors du décodage… `ndarray_to_numpy` Transpose et redessine lorsque… `nda.order == "F"`Cette étape rétablit la structure du code Fortran à partir des octets classés selon l’ordre C.
* `mcbackend/test_npproto.py` ajoute la valeur `test_byteorders`, qui sert à paramétrer les opérations sur `shape` et `order`.*

### Tests

* `TestUtils.test_byteorders` paramètre simultanément les valeurs `shape` et `order`. Chacun des éléments des tableaux `(5,)`, `(2, 3)`, `(2, 3, 5)` et `(5, 2, 1, 7)` est exécuté deux fois, une fois pour chaque ordre de mémoire possible. Chaque cas vérifie que les résultats correspondent correctement (*`nda.order` correspond à *`arr.flags.f_contiguous`*), puis le tableau est soumis à des opérations d’encodage et de décodage.*

* `TestUtils.test_conversion` prend en charge les types de données suivants : entier, flottant, scalaire, chaîne de caractères, objet, et date/heure.*

### Notes

- La version du logiciel est mise à jour à *`0.2.4`.*
- `ndarray_to_numpy` conserve l’opération de transposition ainsi que la gestion des buffers et des types de données existants.
- Les buffers encodés avant l’application de la fonction *`0.2.4` contiennent un champ *`order` vide ; leur décodage produit un tableau organisé selon l’ordre C.*

### Comment tester

```bash title="Vérifier la correction"
pytest mcbackend/test_npproto.py
```

L’ensemble des tests est exécuté avec la nouvelle version de la fonction *`test_byteorders`*, dans les deux ordres de mémoire possibles, puis les tests existants sont réexécutés.*
