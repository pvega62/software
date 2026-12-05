# Buscar intenciones de pago

> Busque intenciones de pago históricas utilizando el lenguaje de consulta de búsqueda de Stripe.

Realiza consultas a registros históricos de PaymentIntents que coincidan con las cláusulas de búsqueda estructuradas. Permite la comparación de campos como monto, moneda, cliente, estado y metadatos.

GET `https://api.stripe.com/v1/payment_intents/search`

:::warning[Latencia de consistencia]

No utilice la API de Búsqueda para el procesamiento en tiempo real de pedidos ni para flujos de confirmación después de la escritura de datos. El indexado de búsquedas se realiza de forma asíncrona; los registros recién creados aparecen en un minuto en condiciones normales. Durante incidentes en la plataforma, el retraso en el indexado puede llegar a una hora. Utilice el punto final [Lista todos los intentos de pago](https://pvega62.github.io/software/es/docs/stripe-api/payment-intent/list-payment-intents.md) o eventos de webhook cuando sea necesaria consistencia inmediata.

:::

## Ejemplos

**cURL**

```bash title="cURL"
curl -G -X GET https://api.stripe.com/v1/payment_intents/search \
  -u "sk_test_51Mz0...:" \
  --data-urlencode "query=status:'succeeded' AND metadata['order_id']:'ord_9921'" \
  -d "limit=5"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const results = await stripe.paymentIntents.search({
  query: "status:'succeeded' AND metadata['order_id']:'ord_9921'",
  limit: 5,
});

console.log(`Matched ${results.data.length} payment intents`);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

results = stripe.PaymentIntent.search(
    query="status:'succeeded' AND metadata['order_id']:'ord_9921'",
    limit=5,
)

print(f"Matched {len(results.data)} payment intents")
```

## Parámetros

### Parámetros de consulta

| Parámetro | Tipo | Obligatorio | Descripción |
|-----------|------|----------|-------------|
| `query` | cadena_de_caracteres | Obligatorio | Cadena de consulta de búsqueda utilizando la sintaxis de búsqueda de Stripe, como `status:'succeeded' AND amount>2000`. |
| `limit` | Entero | Opcional | Número de registros a devolver por página; el valor predeterminado es 10. |
| `page` | Cadena de texto | Opcional | Cursor de paginación; se debe proporcionar el token `next_page` devuelto en una respuesta anterior para obtener la siguiente porción de datos. |
| `expand[]` | Array de cadenas de texto | Opcional | Expande los atributos anidados en los objetos que coincidan, como `expand[]=data.customer`. |

## Respuestas

| Código | Estado | Descripción |
|------|--------|-------------|
| `200` | OK | Devuelve los registros que coinciden con los criterios de búsqueda, junto con los tokens de paginación. |
| `400` | Bad Request | La consulta de búsqueda contiene un error de sintaxis o utiliza un filtro de campo no soportado. |
| `401` | No autorizado | Clave secreta faltante o caducada. |

### Ejemplo de respuesta

`200: OK`

```json title="Respuesta"
{
  "object": "search_result",
  "data": [
    {
      "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
      "object": "payment_intent",
      "amount": 2120,
      "amount_received": 2120,
      "currency": "usd",
      "customer": "cus_9921",
      "metadata": {
        "order_id": "ord_9921"
      },
      "status": "succeeded",
      "created": 1754447247
    }
  ],
  "has_more": false,
  "next_page": null,
  "total_count": 1,
  "url": "/v1/payment_intents/search"
}
```

### Atributos de la respuesta

| Atributo | Tipo | Descripción |
|-----------|------|-------------|
| `object` | cadena de texto | Identificador constante. Siempre devuelve `search_result`. |
| `data` | arreglo de objetos | Objetos de tipo PaymentIntent que cumplen con la consulta de búsqueda. |
| `has_more` | valor booleano | Se establece en `true` si existen registros adicionales que coinciden. |
| `next_page` | cadena de texto | Token de cursor que se pasa a `page` en llamadas posteriores; devuelve `null` cuando no quedan páginas adicionales. |
| `total_count` | entero | Cuenta total aproximada de registros que coinciden. |
| `url` | Cadena de texto | Dirección relativa del recurso. |

## Respuestas de error

| HTTP Estado | Tipo de error | Código | Solución |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `search_query_syntax_error` | Comprueba la correspondencia de las citas, los operadores lógicos (`AND`, `OR`, `NOT`) y los nombres de los campos con respecto a la referencia de búsqueda. |

`400: Bad Request`

```json title="Respuesta"
{
  "error": {
    "type": "invalid_request_error",
    "code": "search_query_syntax_error",
    "message": "Malformed search query: unclosed quote at position 18",
    "param": "query"
  }
}
```

## Reglas de paginación de búsqueda

La paginación de búsqueda difiere de los puntos finales estándar de Stripe:
- Nunca utilice `starting_after` o `ending_before` con los puntos finales de búsqueda (search endpoints).
- Lea el campo `next_page` de la respuesta; si no es nulo, úselo directamente como `page=<next_page>`.
- Los tokens del cursor de búsqueda caducan después de 30 minutos.

## Puntos de conexión y conceptos relacionados

- [Lista de PaymentIntents](https://pvega62.github.io/software/es/docs/stripe-api/payment-intent/list-payment-intents.md) – Punto final estándar para listar intenciones de pago (PaymentIntents) con consistencia de datos inmediata.
- [Concepto de paginación](https://pvega62.github.io/software/es/docs/stripe-api/concepts/pagination.md) – Compara el desplazamiento del cursor con el sistema de paginación basado en tokens de búsqueda.
