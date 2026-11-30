# getOwnedObjects

> Referencia detallada de la API para el método getOwnedObjects del SDK Sui TypeScript. Aprenda sobre los esquemas de parámetros, la paginación basada en cursor, los filtros y ejemplos de código para consultar objetos propiedad del usuario.

## `getOwnedObjects`

Clase: …

Utilice este método para llenar los paneles de control del monedero y administrar los inventarios de los usuarios. Una cuenta puede contener miles de objetos. La API de Sui devuelve los objetos propiedad del usuario en páginas separadas, con paginación basada en un cursor. JSON-RPC (Notación de Objetos JavaScript para Llamadas a Procedimientos Remotos, JavaScript Object Notation Remote Procedure Call) envía esta solicitud a un nodo completo de Sui (fullnode). `getOwnedObjects` lee el estado del nodo completo y se ejecuta de inmediato, sin necesidad de realizar ninguna transacción ni pagar costos adicionales (gas). Los que realizan la solicitud no necesitan una firma del monedero.

- **Clase:** `SuiClient`
- **Paquete:** `@mysten/sui/client`
- **Costo en “gas”: No se consume.
- **Firma de la billetera:** No se requiere.
- **Cómo funciona la paginación:** Al llamar a este método, se consulta el índice del nodo completo en busca de objetos asignados a la dirección objetivo.
- **Los nodos completos paginan los resultados para evitar demoras o tiempos de espera en la red; no devuelven todo el inventario de una sola vez.**

---

## Flujo de trabajo de la paginación

¡Ver diagrama aquí!

Al llamar a `getOwnedObjects`, se consulta el índice de FullNode en busca de objetos asignados a la dirección objetivo. El tipo de propiedad es `AddressOwner`.

Fullnodes pagina los resultados para evitar altas latencias y tiempos de espera de la red. No devuelven todo el inventario en una sola respuesta.

### Visualización del bucle de paginación

**Diagram**

```mermaid
flowchart TD
    Start([Iniciar paginación]) --> Init["Inicializar cursor = null<br/>allObjects = []"]
    Init --> Query["Llamar a getOwnedObjects<br/>(cursor, limit: 50)"]
    Query --> Resp["Recibir respuesta:<br/>data[], hasNextPage, nextCursor"]
    Resp --> Append["Añadir elementos a<br/>la matriz allObjects"]
    Append --> Check{"¿hasNextPage == true?"}
    Check -->|Sí| Update["Actualizar cursor = nextCursor"]
    Check -->|No| Done([Devolver todos los objetos acumulados])
    Update -.->|Página siguiente| Query
```

**ASCII**

```text
  Flujo de paginación (bucle de cursor):

  Iniciar paginación
        │
        ▼
  Inicializar cursor = null
  allObjects = []
        │
        ▼
  Llamar a getOwnedObjects(cursor, limit: 50)
        │
        ▼
  Recibir respuesta:
  data[], hasNextPage, nextCursor
        │
        ▼
  Añadir elementos a allObjects
        │
        ▼
  hasNextPage == true?
        │
        ├── Sí ─► Actualizar cursor = nextCursor
        │         └──► Volver a "Llamar a getOwnedObjects"
        │
        └── No ──► Devolver todos los objetos acumulados
  ```

## Firma

```typescript title="Signature"
client.getOwnedObjects(input: GetOwnedObjectsParams): Promise<PaginatedObjectsResponse>
```

## Parámetros

El método acepta un objeto de configuración que contiene las siguientes propiedades:

| Parámetro | Tipo | Obligatorio | Descripción |
| :--- | :--- | :--- | :--- |
| `owner` | `string` | **Sí** | La dirección hexadecimal de 32 bytes de la cartera objetivo. |
| `filter` | `SuiObjectDataFilter` | No | No existen criterios para filtrar los resultados por tipo, paquete o módulo. |
| `options` | `SuiObjectDataOptions` | No | Se utilizan indicadores («flags») para incluir más detalles, como `showType`, `showContent` y `showDisplay`. |
| `cursor` | `string \| null` | No | El token `nextCursor` de una respuesta anterior se utiliza para obtener la siguiente página. |
| `limit` | `number` | No | Cantidad máxima de elementos por página; los nodos públicos que utilizan el protocolo RPC suelen tener un valor predeterminado de 50 y no permiten más de 50 elementos por página. |

### `SuiObjectDataFilter`

El parámetro `filter` permite filtrar las consultas de manera más precisa en FullNode, lo que ahorra ancho de banda y procesamiento en el lado del cliente:

| Clave de filtro | Tipo de dato | Descripción |
| :--- | :--- | :--- |
| `MatchAll` | `SuiObjectDataFilter[]` | Requiere que se cumplan todos los criterios de filtro. |
| `MatchAny` | `SuiObjectDataFilter[]` | Requiere que se cumpla al menos uno de los criterios de filtro. |
| `StructType` | `string` | Coinciden exactamente con objetos de tipo Move Struct, como `0x2::coin::Coin<0x2::sui::SUI>`. |
| `Package` | `string` | Coinciden con cualquier objeto generado por módulos dentro del ID de paquete especificado. |
| `MoveModule` | `{ package: string, module: string }` | Coinciden con cualquier objeto definido dentro de un módulo concreto de un paquete. |

---

## Valor devuelto

Devuelve un objeto `Promise` que se resuelve en otro objeto `PaginatedObjectsResponse`:

```json title="Response"
{
  "data": [
    { "data": { "objectId": "0xA...", "version": "1", "type": "0x2::coin::Coin<0x2::sui::SUI>" } },
    { "data": { "objectId": "0xB...", "version": "4", "type": "0x2::coin::Coin<0x2::sui::SUI>" } }
  ],
  "hasNextPage": true,
  "nextCursor": "0x12345...ResultCursor"
}
```

El envoltorio de la respuesta incluye los siguientes campos:

| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `data` | `SuiObjectResponse[]` | Array de objetos correspondientes a la página actual. |
| `hasNextPage` | `boolean` | Indica si existen más páginas de objetos. |
| `nextCursor` | `string \| null` | Token de paginación opaco que se pasa como `cursor` en la siguiente llamada. Si `hasNextPage` es `false`, entonces `nextCursor` es `null`. |

---

## Ejemplos de uso

### Obtener la primera página del inventario
Recuperar los primeros 5 objetos pertenecientes a una dirección determinada.

```javascript title="basicInventory.js"
const response = await client.getOwnedObjects({
    owner: '0x0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef',
    limit: 5,
    options: { showType: true }
});

response.data.forEach((item) => {
    if (item.data) {
        console.log(`ID: ${item.data.objectId}, Type: ${item.data.type}`);
    }
});
```

### Filtrar activos según su tipo
Consultar únicamente objetos de la moneda nativa de la red (SUI); excluir otros tokens y NFTs.

```javascript title="filterCoins.js"
const response = await client.getOwnedObjects({
    owner: '0x0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef',
    filter: {
        StructType: '0x2::coin::Coin<0x2::sui::SUI>'
    },
    options: { showContent: true }
});

console.log(`Found ${response.data.length} SUI coin objects`);
```

### Pagarinar todos los objetos pertenecientes a una dirección
Utiliza un bucle (`while`) para procesar todos los objetos que pertenecen a una dirección:

```javascript title="pagination.js"
let hasNextPage = true;
let nextCursor = null;
const allObjects = [];

while (hasNextPage) {
    const response = await client.getOwnedObjects({
        owner: '0x0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef',
        cursor: nextCursor,
        limit: 50
    });

    allObjects.push(...response.data);
    
    hasNextPage = response.hasNextPage;
    nextCursor = response.nextCursor;
}

console.log(`Total objects fetched: ${allObjects.length}`);
```

---

## Errores comunes

| Código de error | Causa | Solución |
| :--- | :--- | :--- |
| `cursor_invalid` | La cadena `cursor` ha expirado, tiene un formato inválido o proviene de otra consulta. | Pase la cadena exacta que devuelve `nextCursor` de la consulta anterior. |
| `limit_exceeded` | El `limit` solicitado excede el límite de tamaño de página de FullNode, que suele ser de 50 elementos. | Establezca `limit` en 50 elementos o menos. |

---

## Véase también

- [`getObject`](https://pvega62.github.io/software/es/docs/typescript-tutorial/api-reference/api-get-object.md) Recupera detalles de un objeto en la cadena.
- [`multiGetObjects`](https://pvega62.github.io/software/es/docs/typescript-tutorial/api-reference/api-get-multi-objects.md) Recupera detalles de varios objetos en una sola solicitud.
- [Cómo obtener datos de objetos](https://pvega62.github.io/software/es/docs/typescript-tutorial/sui-data-fetcher.md) Proporciona un tutorial paso a paso para usar operaciones de lectura en Node.js.
- [Arquitectura de SuiClient](https://pvega62.github.io/software/es/docs/typescript-tutorial/sui-client-concept.md) Explica el diseño conceptual de `SuiClient` y las operaciones de lectura.
