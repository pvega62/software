# Lista todos los intentos de pago (Payment Intents).

> Consulta y filtra intentos de pago históricos utilizando paginación basada en cursor.

Ejecute siempre esta llamada desde su servidor: No exponga las claves API secretas en el código del lado del cliente.

GET `https://api.stripe.com/v1/payment_intents`

:::note[Seguridad]

Realiza siempre esta llamada desde tu servidor. No reveles claves secretas de la API en el código del lado del cliente.
:::

## Ejemplos

**cURL**

```bash title="cURL"
curl -X GET "https://api.stripe.com/v1/payment_intents?limit=3&customer=cus_9921" \
  -u "sk_test_51Mz0...:"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const paymentIntents = await stripe.paymentIntents.list({
  limit: 3,
  customer: 'cus_9921',
});

console.log(`Fetched ${paymentIntents.data.length} records`);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

payment_intents = stripe.PaymentIntent.list(
    limit=3,
    customer="cus_9921",
)

print(f"Fetched {len(payment_intents.data)} records")
```

## Parámetros

### Parámetros de consulta

| Parámetro | Tipo | Obligatorio | Descripción |
|-----------|------|----------|-------------|
| `limit` | Entero | Opcional | Número de objetos a devolver, entre 1 y 100. El valor predeterminado es 10. |
| `starting_after` | string | Opcional | Puntero del cursor. Pasa un ID de objeto para obtener el siguiente fragmento de resultados creado antes de este registro. |
| `ending_before` | string | Opcional | Puntero del cursor. Pasa un ID de objeto para obtener el fragmento de resultados anterior. |
| `customer` | string | Opcional | Filtra los resultados para que solo devuelvan PaymentIntents asociados con un ID de cliente específico. |
| `created` | object | Opcional | Filtra por marcaje de tiempo Unix utilizando operadores de comparación como `created[gte]=1690000000`. |
| `expand[]` | array de strings | Opcional | Expande los atributos anidados en cada elemento devuelto, como `expand[]=data.latest_charge`. |

## Respuestas

| Code | Estado | Descripción |
|------|--------|-------------|
| `200` | OK | Devuelve una lista paginada de PaymentIntents. |
| `400` | Bad Request | Error de validación de parámetros, como especificar un límite superior a 100. |
| `401` | Unauthorized | Clave secreta faltante o caducada. |

### Ejemplo de respuesta

`200: OK`

```json title="Response"
{
  "object": "list",
  "data": [
    {
      "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
      "object": "payment_intent",
      "amount": 2120,
      "amount_received": 2120,
      "currency": "usd",
      "customer": "cus_9921",
      "status": "succeeded",
      "created": 1754447247
    }
  ],
  "has_more": false,
  "url": "/v1/payment_intents"
}
```

### Atributos de respuesta

| Atributo | Tipo | Descripción |
|-----------|------|-------------|
| `object` | cadena de texto | Identificador constante. Siempre devuelve `list`. |
| `data` | arreglo de objetos | Un arreglo que contiene objetos PaymentIntent que coinciden con los filtros de la consulta. |
| `has_more` | booleano | Se establece en `true` si existen registros adicionales más allá de la ventana actual. |
| `url` | cadena de texto | Dirección relativa del recurso para la colección. |

## Respuestas de error

| HTTP Estado | Tipo de error | Código | Solución |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `parameter_invalid_integer` | Pasa `limit` como un valor entero entre 1 y 100. |

`400: Bad Request`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "param": "limit",
    "message": "Limit must be a number between 1 and 100"
  }
}
```

## Mecánica de paginación con cursor

Stripe utiliza una paginación basada en el cursor, con `starting_after` y `ending_before` en lugar de números de página o desplazamientos. Para avanzar a la siguiente página:
1. Realiza tu solicitud inicial con `limit=100`.
2. Si `has_more` es igual a `true`, lee el contenido de la posición `id` del arreglo `data`.
3. Llama al punto de terminación (endpoint) nuevamente, pasando como parámetro `starting_after=<last_id>`.

## Puntos de terminación y conceptos relacionados

- [Crear un PaymentIntent](https://pvega62.github.io/software/es/docs/stripe-api/payment-intent/create-payment-intent.md): Inicia transacciones de pago.
- [Concepto de paginación](https://pvega62.github.io/software/es/docs/stripe-api/concepts/pagination.md): Profundiza en la semántica del cursor y las reglas de filtrado.
- [Buscar PaymentIntents](https://pvega62.github.io/software/es/docs/stripe-api/payment-intent/search-payment-intents.md): Ejecuta consultas de búsqueda estructuradas al estilo Lucene en registros históricos.
