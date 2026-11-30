# Corrección de los problemas en el intercambio de datos de arrays ordenados de forma F mediante protobuf

> Se trata de una corrección relacionada con el proceso de codificación y decodificación de arrays ordenados de forma F utilizando el protocolo protobuf.

:::note[Contexto de la muestra]
El parche, el ejemplo de ejecución y el título del problema citado provienen de un ejercicio práctico que se me asignó; el mensaje de commit y la descripción de la solicitud de pull request son míos.
:::

## Enunciado del problema

> ### Pruebas:

### Pruebas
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

### …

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

## Mensaje de commit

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

## Solicitud de pull

### Resumen

El protocolo Protobuf daña los arrays de NumPy que utilizan el orden de almacenamiento propio de Fortran al procesarlos; los valores de los elementos se distribuyen en posiciones incorrectas. El decodificador no genera ningún error, y quien llama al método recibe un array desordenado.

```python title="Round-trip test"
arrF = numpy.array([[1, 2, 3], [4, 5, 6]], order="F")
numpy.testing.assert_array_equal(
    arrF,
    ndarray_to_numpy(ndarray_from_numpy(arrF)),  # returns [[1, 3, 5], [2, 4, 6]] without the fix
)
```

### Causa raíz del problema

`ndarray_from_numpy` almacena el buffer de datos junto con las informaciones sobre el “espaciamiento” (strides) de los elementos en la memoria; estas dos variables describen dos estructuras de almacenamiento diferentes.

1. **Codificación**: `bytes(arr.data)` organiza los datos en el orden propio del lenguaje C, por lo que un array ordenado según Fortran resulta en bytes organizados en el mismo orden.
2. **Espaciamiento**: `ndarray_from_numpy` copia los datos de `strides` sin modificarlos, manteniendo así la estructura de almacenamiento original de Fortran.
3. **Decodificación**: `numpy.ndarray(buffer=..., strides=...)` aplica los valores de “espaciamiento” de Fortran a los bytes en orden C, lo que conduce a la lectura de datos incorrectos.

### Solución

Registrar el orden de almacenamiento de los datos durante la codificación y reproducirlo durante la decodificación.

* *`protobufs/npproto/ndarray.proto` y el resultado generado por `mcbackend/npproto/__init__.py` reciben un campo de cadena llamado `order` en el mensaje `Ndarray`.
* `mcbackend/npproto/utils.py` writes `order="CF"[arr.flags.f_contiguous]` Durante el proceso de codificación (encode), un arreglo ordenado en Fortran almacena… `"F"`Durante el proceso de decodificación… `ndarray_to_numpy` Se transpone y se remodela cuando… `nda.order == "F"`Ese paso reconstruye el formato del código Fortran a partir de los bytes ordenados en formato C.
* *`mcbackend/test_npproto.py` incorpora el valor de *`test_byteorders`* como parámetro para configurar tanto *`shape`* como *`order`*.

### Pruebas

*`TestUtils.test_byteorders` parametriza tanto `shape` como `order`. Cada uno de los componentes `(5,)`, `(2, 3)`, `(2, 3, 5)` y `(5, 2, 1, 7)` se ejecuta dos veces, una vez para cada ordenación posible de los datos en memoria. En cada caso, se verifica que `nda.order` coincida con `arr.flags.f_contiguous`; luego el arreglo es procesado nuevamente mediante codificación y decodificación.

*`TestUtils.test_conversion`* cubre los tipos de datos siguientes: entero, flotante, escalar, cadena de texto, objeto y fecha-hora.

### Notas

- Se eleva la versión a *`0.2.4`*.
- *`ndarray_to_numpy` incorpora el paso de transposición y mantiene el manejo del búfer y el tipo de dato (dtype) existentes.
- Los buffers codificados antes de la implementación de *`0.2.4`* contienen un campo *`order`* vacío; su decodificación genera un arreglo ordenado según el lenguaje C.

### Cómo realizar las pruebas

```bash title="Verify the fix"
pytest mcbackend/test_npproto.py
```

El conjunto de pruebas ejecuta los nuevos casos con la nueva versión de *`test_byteorders`* en ambos tipos de ordenación de memoria, y también repite las pruebas existentes para comprobar el correcto funcionamiento de los tipos de datos.
