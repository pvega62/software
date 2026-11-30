# Paginación con cursores

> El cursor utilizado en las solicitudes de tipo GET a /animals; los límites de la cantidad de registros por página, y un bucle que se detiene en la última página en lugar de en un arreglo vacío.

La función `GET /animals` devuelve una página completa a la vez. Cada respuesta incluye los registros correspondientes a esa página, un indicador del siguiente nivel de la paginación y una señal que indica si existe otra página más.

```json title="200 OK"
{
  "data": [
    { "id": "pet_krypto_210", "name": "Krypto", "status": "AVAILABLE" },
    { "id": "pet_luna_118", "name": "Luna", "status": "AVAILABLE" }
  ],
  "next_cursor": "eyJvZmZzZXQiOjQwfQ",
  "has_more": true
}
```

## Parámetros

| Parámetro | Tipo | Valor por defecto | Rango |
|---|---|---|---|
| `limit` | integer | 20 | 1 a 100 |
| `cursor` | cadena de texto | Ninguno | El valor de `next_cursor` de la página anterior |

Omita `cursor` en la primera llamada; cada llamada posterior envía el valor devuelto en la respuesta anterior, sin modificaciones.

## Lee la bandera, no el arreglo

Una página puede contener menos filas de las que indica `limit` y aún así dejar otras sin mostrar, ya que los filtros se aplican después del proceso de selección de datos. El hecho de que haya veinte filas en la página no dice nada sobre el número total de filas disponibles.

`has_more: false` indica el final de un proceso o secuencia, y `next_cursor` devuelve el resultado `null` en la misma página. Un bucle que se base en un arreglo vacío `data` se detendrá prematuramente, lo que supone un desperdicio de recursos. Por otro lado, un bucle que se base en un arreglo `has_more` se detendrá exactamente una vez.

## Recorrer cada página

```bash
cursor=""
while :; do
  page=$(curl -s -G https://api.bludhavenpets.com/v1/animals \
    --data-urlencode "status=AVAILABLE" \
    --data-urlencode "limit=100" \
    --data-urlencode "cursor=${cursor}")
  echo "$page" | jq -r '.data[] | [.id, .name] | @tsv'
  has_more=$(echo "$page" | jq -r '.has_more')
  [ "$has_more" = "true" ] || break
  cursor=$(echo "$page" | jq -r '.next_cursor')
done
```

```javascript title="Node.js"
async function listAvailableAnimals(token) {
  const animals = [];
  let cursor = '';

  for (;;) {
    const url = new URL('https://api.bludhavenpets.com/v1/animals');
    url.searchParams.set('status', 'AVAILABLE');
    url.searchParams.set('limit', '100');
    if (cursor) url.searchParams.set('cursor', cursor);

    const response = await fetch(url, {
      headers: { Authorization: `Bearer ${token}` },
    });
    if (!response.ok) throw new Error(`List failed with ${response.status}`);

    const page = await response.json();
    animals.push(...page.data);
    if (!page.has_more) return animals;
    cursor = page.next_cursor;
  }
}
```

```python title="Python"
import requests


def list_available_animals(token):
    animals = []
    cursor = ""
    while True:
        params = {"status": "AVAILABLE", "limit": 100}
        if cursor:
            params["cursor"] = cursor
        response = requests.get(
            "https://api.bludhavenpets.com/v1/animals",
            params=params,
            headers={"Authorization": f"Bearer {token}"},
            timeout=20,
        )
        response.raise_for_status()
        page = response.json()
        animals.extend(page["data"])
        if not page["has_more"]:
            return animals
        cursor = page["next_cursor"]
```

## Tratar el cursor como opaco

Tratar el cursor como “opaco” (es decir, no modificarlo durante la interacción con la página)

El valor codificado representa una posición elegida por el servidor; un cliente que lo decodifica y genera su propio resultado puede tener problemas si el formato cambia, siempre y cuando dicho cambio no viole los acuerdos establecidos en el contrato.

Transmitir el valor completo sin cortarlo, decodificarlo ni reformatearlo. Este debe encajar dentro de un parámetro de consulta; algunos servidores proxy pueden truncar partes del valor que consideren excesivamente largas; es importante conservar todo el contenido.

## Mantener los filtros estables

Mantener los filtros inmutables durante todo el proceso de recorrido de las páginas

Cada cursor corresponde al conjunto de filtros que lo generó; enviar los valores `status`, `species`, `branch_id` y `temperament_tag` sin cambios en cada página.

Si se modifica un filtro durante el recorrido, la posición indicada ya no corresponderá al mismo conjunto de resultados; en ese caso, es necesario reiniciar desde el valor inicial `cursor`, algo que ya ocurre automáticamente al escribir en un cuadro de búsqueda.

## Las colecciones que devuelven todos los datos

Los valores `GET /retail/inventory` y `GET /animals/{animalId}/health-records` deben devolver un objeto completo, no simplemente una página de información. Un registro de inventario contiene una relación entre códigos de producto (SKU) y sus respectivos datos; cada registro pertenece a un único animal.

Un cliente que interactúa con el sistema debe manejar ambos casos (devolución de un objeto completo o de una lista de datos) utilizando el mismo método (el valor `Array.isArray(body.data)`).

## Guías relacionadas

- [Detalles de errores y problemas](https://pvega62.github.io/software/es/docs/platform-api/errors.md): qué devuelve un valor `400` en caso de un error en el proceso de solicitud (`limit`).
- [Límites de frecuencia](https://pvega62.github.io/software/es/docs/platform-api/rate-limits.md): los errores tipo 429 que pueden ser provocados por un bucle de carga de una página de gran tamaño.
- [Referencia interactiva de la API](https://pvega62.github.io/software/es/docs/platform-api/reference.md): ejecute el parámetro `cursor` contra el portal de pruebas (sandbox).
