# Lista todos los reembolsos

> Recupera una colección paginada de reembolsos históricos filtrados por tipo de carga o intento de pago (PaymentIntent)

Devuelve una lista de todos los reembolsos emitidos en tu cuenta, paginada por cursor y ordenada por fecha de creación descendente.

GET `https://api.stripe.com/v1/refunds`

:::note[Seguridad]
Ejecute esta llamada desde su servidor. No exponga las claves secretas de la API en el código del cliente.

:::

## Ejemplos

**cURL**

```bash title="cURL"
curl -X GET "https://api.stripe.com/v1/refunds?limit=3&charge=ch_1NirD82eZvKYlo2CIvbtLWuY" \
  -u "sk_test_51Mz0...:"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const refunds = await stripe.refunds.list({
  limit: 3,
  charge: 'ch_1NirD82eZvKYlo2CIvbtLWuY',
});

console.log(`Fetched ${refunds.data.length} refund records`);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

refunds = stripe.Refund.list(
    limit=3,
    charge="ch_1NirD82eZvKYlo2CIvbtLWuY",
)

print(f"Fetched {len(refunds.data)} refund records")
```

## Parámetros

### Parámetros de consulta

| Parámetro | Tipo | Obligatorio | Descripción |
|-----------|------|----------|-------------|
| `limit` | Entero | Opcional | Número de objetos a devolver, entre 1 y 100. El valor predeterminado es 10. |
| `starting_after` | string | Opcional | Puntero del cursor. Pasa un ID de objeto (`re_123`) para obtener el siguiente segmento de registros. |
| `ending_before` | string | Opcional | Puntero del cursor. Pasa un ID de objeto (`re_123`) para obtener el segmento anterior de registros. |
| `charge` | string | Opcional | Filtra los reembolsos emitidos contra un identificador de carga específico (`ch_123`). |
| `payment_intent` | string | Opcional | Filtra los reembolsos emitidos contra un intento de pago específico (`pi_123`). |
| `created` | object | Opcional | Filtra por marcaje de tiempo Unix utilizando operadores de comparación como `created[gte]=1690000000`. |
| `expand[]` | array de strings | Opcional | Expande los atributos anidados en cada elemento devuelto, como `expand[]=data.balance_transaction`. |

## Respuestas

| Código | Estado | Descripción |
|------|--------|-------------|
| `200` | OK | Devuelve una colección paginada de objetos de reembolso. |
| `400` | Bad Request | Falló la validación de parámetros (por ejemplo, se especificó un límite inválido). |
| `401` | No autorizado | Clave secreta faltante o caducada. |

### Ejemplo de respuesta

`200: OK`

```json title="Respuesta"
{
  "object": "list",
  "data": [
    {
      "id": "re_1Nispe2eZvKYlo2Cd31jOCgZ",
      "object": "refund",
      "amount": 2120,
      "balance_transaction": "txn_1Nispe2eZvKYlo2CYezqFhEx",
      "charge": "ch_1NirD82eZvKYlo2CIvbtLWuY",
      "created": 1692942318,
      "currency": "usd",
      "payment_intent": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
      "reason": "requested_by_customer",
      "status": "succeeded"
    }
  ],
  "has_more": false,
  "url": "/v1/refunds"
}
```

### Atributos de la respuesta

| Atributo | Tipo | Descripción |
|-----------|------|-------------|
| `object` | cadena de texto | Identificador constante. Siempre devuelve `list`. |
| `data` | arreglo de objetos | Un arreglo que contiene los objetos “Refund” que coinciden con los filtros de la consulta. |
| `has_more` | booleano | Se establece en `true` si existen registros adicionales más allá del rango actual. |
| `url` | cadena de texto | Dirección relativa del recurso correspondiente. |

## Respuestas de error

| HTTP Estado | Tipo de error | Código | Solución |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `parameter_invalid_integer` | Pasa `limit` como un valor entero entre 1 y 100. |

`400: Bad Request`

```json title="Respuesta"
{
  "error": {
    "type": "invalid_request_error",
    "param": "limit",
    "message": "Limit must be a number between 1 and 100"
  }
}
```

## Puntos de conexión y conceptos relacionados

- [Crear un reembolso](https://pvega62.github.io/software/es/docs/stripe-api/refund/create-refund.md): Realizar nuevos reembolsos completos o parciales para los clientes.
- [Recuperar un reembolso](https://pvega62.github.io/software/es/docs/stripe-api/refund/retrieve-refund.md): Ver detalles de seguimiento y números de referencia de un reembolso específico.
- [Concepto de paginación](https://pvega62.github.io/software/es/docs/stripe-api/concepts/pagination.md): Guía para la iteración del cursor utilizando `starting_after`.
