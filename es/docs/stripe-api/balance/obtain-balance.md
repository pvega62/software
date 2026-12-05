# Recuperar el saldo

> Recupera los fondos disponibles para pago y las transacciones pendientes en todas las monedas soportadas.

Recupera el saldo actual de la cuenta, dividido entre fondos disponibles y liquidaciones pendientes en todas las monedas compatibles.

GET `https://api.stripe.com/v1/balance`

:::note[Seguridad]

Llama siempre a este punto final desde tu servidor seguro. Nunca expongas claves secretas en aplicaciones cliente.

:::

## Ejemplos

**cURL**

```bash title="cURL"
curl -X GET https://api.stripe.com/v1/balance \
  -u "sk_test_51Mz0...:"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const balance = await stripe.balance.retrieve();
console.log('Available USD:', balance.available[0].amount);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

balance = stripe.Balance.retrieve()
print(f"Available USD: {balance.available[0].amount}")
```

## Parámetros

### Parámetros de consulta

| Parámetro | Tipo | Obligatorio | Descripción |
|-----------|------|----------|-------------|
| `expand[]` | Array de cadenas de texto | Opcional | Identifica objetos anidados que se pueden expandir en línea. Consulte la referencia de la API para confirmar los caminos compatibles con su tipo de cuenta. |

## Respuestas

| Código | Estado | Descripción |
|------|--------|-------------|
| `200` | OK | Devuelve el objeto de saldo completo. |
| `401` | No autorizado | La solicitud carecía de una clave API válida o se proporcionó una clave secreta caducada. |
| `403` | Prohibido | La clave no tiene permiso de lectura para el recurso “Balance”. |

### Ejemplo de respuesta

`200: OK`

```json title="Respuesta"
{
  "object": "balance",
  "available": [
    {
      "amount": 202900,
      "currency": "usd",
      "source_types": {
        "card": 202900
      }
    }
  ],
  "livemode": false,
  "pending": [
    {
      "amount": 42000,
      "currency": "usd",
      "source_types": {
        "card": 42000
      }
    }
  ],
  "instant_available": [
    {
      "amount": 150000,
      "currency": "usd",
      "source_types": {
        "card": 150000
      }
    }
  ],
  "refund_and_dispute_prefunding": {
    "available": [
      {
        "amount": 0,
        "currency": "usd"
      }
    ],
    "pending": [
      {
        "amount": 0,
        "currency": "usd"
      }
    ]
  }
}
```

### Atributos de la respuesta

| Atributo | Tipo | Descripción |
|-----------|------|-------------|
| `object` | cadena | Identificador constante; siempre devuelve “`balance`”. |
| `available` | array de objetos | Fondos disponibles para transferencia o pago por moneda; cada elemento contiene “`amount`”, “`currency`” y “`source_types`”. |
| `pending` | array de objetos | Fondos aún no liquidados de pagos recientes por moneda; los fondos se vuelven disponibles una vez completada la compensación bancaria. |
| `instant_available` | Array de objetos | Fondos aptos para el pago inmediato con tarjeta de débito al registrarse en “Instant Payouts”. |
| `refund_and_dispute_prefunding` | Objeto | Reservas prepagas mantenidas para cubrir disputas y reembolsos de clientes. |
| `livemode` | booleano | El valor es `true` para transacciones en producción en tiempo real y `false` en modo de prueba. |

## Respuestas de error

| HTTP Estado | Tipo de error | Código | Solución |
|-------------|------------|------|------------|
| `401` | `invalid_request_error` | `api_key_expired` | Rota la clave secreta en el panel de control de Stripe y luego actualiza las variables de entorno de la implementación. |
| `403` | `invalid_request_error` | No existe código estable; el mensaje de error indica el permiso que falta. | Conceda acceso de lectura a la clave API restringida al recurso “Balance”. |

`401: Unauthorized`

```json title="Respuesta"
{
  "error": {
    "type": "invalid_request_error",
    "message": "Invalid API Key provided: sk_test_********************1234"
  }
}
```

## Idempotencia y caché

- **Idempotencia:** `GET /v1/balance` lee datos, por lo que Stripe ignora las claves relacionadas con la idempotencia.
- **Cacheo:** Stripe calcula las cifras del saldo en tiempo real. No consulte este punto final de conexión (endpoint) en bucles muy frecuentes. En su lugar, monitoree los webhooks de `balance.available`.

## Puntos de acceso relacionados

- [Recuperar una transacción de saldo](https://pvega62.github.io/software/es/docs/stripe-api/balance/retrieve-balance-transaction.md). Inspeccionar el libro de transacciones subyacente que corresponde a las cantidades ya liquidadas.
- [Concepto de flujo de dinero](https://pvega62.github.io/software/es/docs/stripe-api/concepts/money-flow.md). Revisar el ciclo de vida de liquidación de cinco etapas.
