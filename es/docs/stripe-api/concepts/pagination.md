# Paginación y puntos de acceso a listas

> Utiliza un punto de acceso a una lista de Stripe con paginación mediante cursor; filtra los datos en el servidor y evita errores que afecten a los clientes que utilizan sistemas basados en desplazamiento de páginas.

Un punto final de la lista (endpoint) devuelve una página de resultados y un marcador que indica la siguiente página. Tu cliente sigue este marcador hasta que el valor de `has_more` cambie a falso.

## El sobre de la lista

```json
{
  "object": "list",
  "url": "/v1/charges",
  "has_more": true,
  "data": [
    { "id": "ch_3Rsx4dDtWMrPDtgt1", "object": "charge", "amount": 2120 }
  ]
}
```

| Campo | Significado |
|---|---|
| `data` | Los objetos que se muestran en esta página. |
| `has_more` | `true` (si existe otra página). |
| `url` | La ruta del punto de acceso que generó esta página. |

El objeto más reciente aparece primero, y el orden de los elementos no cambia entre páginas, ya que el cursor apunta a un objeto concreto en lugar de a un índice numérico.

## Establece el tamaño de la página

`limit` permite configurar el tamaño de la página; los valores posibles son `1`, `100`, etc. El valor predeterminado es `10`, lo cual es adecuado para paneles de control interactivos, pero puede reducir la eficiencia de las operaciones en lotes.

```bash
curl -s -G https://api.stripe.com/v1/charges \
  -u "$STRIPE_SECRET_KEY:" \
  -d limit=100 | jq '.data | length, .has_more'
```

Una página de mayor tamaño reduce el número de solicitudes y la latencia total; sin embargo, también aumenta el costo de memoria y el impacto de una solicitud fallida. Por lo tanto, 100 elementos son suficientes para la mayoría de las tareas de sincronización.

## Sigue el cursor

Lee el valor de `id` del último elemento de la página y úsalo como `starting_after`. Repite el proceso hasta que `has_more` devuelva un valor falso.

```bash
curl -s -G https://api.stripe.com/v1/charges \
  -u "$STRIPE_SECRET_KEY:" \
  -d limit=100 \
  -d starting_after=ch_3Rsx4dDtWMrPDtgt1
```

```javascript title="Node.js"
async function listAllCharges() {
  const charges = [];
  let startingAfter;

  while (true) {
    const url = new URL("https://api.stripe.com/v1/charges");
    url.searchParams.set("limit", "100");
    if (startingAfter) url.searchParams.set("starting_after", startingAfter);

    const response = await fetch(url, {
      headers: { Authorization: `Bearer ${process.env.STRIPE_SECRET_KEY}` },
    });

    if (!response.ok) throw new Error(`Stripe returned ${response.status}`);

    const page = await response.json();
    charges.push(...page.data);

    if (!page.has_more) break;
    startingAfter = page.data.at(-1).id;
  }

  return charges;
}
```

:::tip
Las bibliotecas oficiales se encargan de la paginación por ti: en Node.js, itera sobre los valores de `stripe.charges.list({ limit: 100 })` y `for await`; en Python, llama a la función `.auto_paging_iter()` sobre la lista devuelta; en Java, llama a la función `autoPagingIterable()` sobre el objeto `StripeCollection`. Comprueba la firma de la función según la versión del SDK que tengas instalada antes de usarla.
:::

## Filtrar en el servidor

Un filtro reduce el conjunto de resultados antes de que Stripe lo presente en forma paginada. Filtrar los datos en el lado del cliente después de la solicitud obliga a leer toda la colección.

| Filtro | Ejemplo | Ámbito de aplicación |
|---|---|---|
| Intervalo de tiempo | `created[gte]=1735689600&created[lt]=1738368000` | Cargos, reembolsos y movimientos de saldo |
| Estado | `status=available` | Transacciones de saldo |
| Cliente | `customer=cus_QyJ8...` | Cargos, intenciones de pago, facturas |
| Pagos | `payout=po_1N...` | Transacciones acumuladas en un único pago |

Combina filtros para que todo el contenido relacionado con un trabajo de conciliación quede dentro de una sola página. Un trabajo diario que lee los cargos de ayer, dentro del rango especificado por `created`, puede mostrarse completamente en una única página.

## Pagination con cursor frente a la pagination con desplazamiento

La paginación desplazada pide la página 2 en la fila 100. La base de datos se desplaza cuando llega un nuevo cargo entre solicitudes, así que la fila 100 pasa a ser la 101 y un registro aparece dos veces. Un cursor señala el último objeto que has visto. Los nuevos cargos aparecen entonces por delante del cursor y nunca interrumpen el recorrido.

Los puntos finales de búsqueda funcionan de manera diferente:

- **Sin números de página**: Un punto final de lista estándar no proporciona valores como `page=2` ni `total_count`. Si necesitas conocer el número total de resultados, cuéntalos tú mismo. Los puntos finales de búsqueda funcionan de forma diferente (ver la siguiente sección).
- **Sin acceso aleatorio**: Para avanzar, utiliza `starting_after`; para retroceder, utiliza `ending_before`. Estas funciones no te permitirán acceder directamente a la página 40 de un total de 200 páginas.

## Los puntos finales de búsqueda se paginan de forma diferente

Los puntos finales de búsqueda (search endpoints) aceptan una cadena de consulta (query string) y devuelven un token `next_page` en lugar de un cursor de objeto.

```bash
curl -s -G https://api.stripe.com/v1/charges/search \
  -u "$STRIPE_SECRET_KEY:" \
  -d query="amount>1000 AND status:'succeeded'" | jq '.next_page'
```

Envía de vuelta el token como `page` para leer la siguiente página. Una respuesta con `next_page: null` marca el final. La búsqueda no utiliza el valor `starting_after`; por lo tanto, mantén separados estos dos modelos de paginación en tu cliente.

| Tipo de punto final (Endpoint) | Parámetro del cursor (Cursor parameter) | Señal de finalización (End signal) |
|---|---|---|
| Lista estándar | `starting_after` | `has_more: false` |
| Buscar | `page` | `next_page: null` |

## Mantén las lecturas masivas dentro de los límites de frecuencia

Un proceso de recuperación de cargos acumulados durante más de un año puede generar miles de solicitudes. Distribuya la carga de trabajo y reduzca la frecuencia de las solicitudes cuando Stripe imponga restricciones.

- Lea una página a la vez; no realice operaciones en paralelo sobre la misma colección para no exceder el límite de concurrencia.
- Respete el encabezado `Retry-After` dentro de cada elemento `429`. Consulte la sección [Errores y reintentos](https://pvega62.github.io/software/es/docs/stripe-api/concepts/errors.md) para más detalles.
- Almacene en caché la posición del cursor en un almacenamiento fiable, de modo que un reinicio del sistema continúe desde el punto donde se detuvo.
- Prefiera un rango de datos más restringido (`created`) en lugar de procesar toda la colección de una sola vez.

## Próximos pasos

- [Expandir objetos anidados](https://pvega62.github.io/software/es/docs/stripe-api/concepts/expansion.md) para enriquecer una página sin realizar solicitudes adicionales.
- [Errores y reintentos](https://pvega62.github.io/software/es/docs/stripe-api/concepts/errors.md) en la política de retroceso (backoff) utilizada durante las lecturas masivas de datos.
- [Obtener una transacción de saldo](https://pvega62.github.io/software/es/docs/stripe-api/balance/retrieve-balance-transaction.md) para la lista de atributos que se encuentra detrás de cada fila.
