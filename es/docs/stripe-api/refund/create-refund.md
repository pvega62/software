# Crear un reembolso

> Iniciar un reembolso total o parcial para un cargo ya procesado o una solicitud de pago (PaymentIntent).

Emite un reembolso total o parcial de un cobro o PaymentIntent capturado. Devuelve los fondos liquidados al método de pago original del cliente en la moneda de la transacción.

POST `https://api.stripe.com/v1/refunds`

:::note[Límites del saldo]

No puedes reembolsar más que el resto no reembolsado de un cobro capturado. Stripe rechaza el reembolso de un cobro ya reembolsado por completo y rechaza cualquier importe que supere el saldo restante.

:::

## Ejemplos

**cURL**

```bash title="cURL"
curl -X POST https://api.stripe.com/v1/refunds \
  -u "sk_test_51Mz0...:" \
  -H "Idempotency-Key: refund_ord_9921_full" \
  -d "payment_intent=pi_3Rsx4dDtWMrPDtgt0mUrePJ9" \
  -d "amount=2120" \
  -d "reason=requested_by_customer"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const refund = await stripe.refunds.create(
  {
    payment_intent: 'pi_3Rsx4dDtWMrPDtgt0mUrePJ9',
    amount: 2120,
    reason: 'requested_by_customer',
  },
  {
    idempotencyKey: 'refund_ord_9921_full',
  }
);

console.log('Refund status:', refund.status);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

refund = stripe.Refund.create(
    payment_intent="pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
    amount=2120,
    reason="requested_by_customer",
    idempotency_key="refund_ord_9921_full",
)

print(f"Refund status: {refund.status}")
```

## Parámetros

### Parámetros del cuerpo

| Parámetro | Tipo | Obligatorio | Descripción |
|-----------|------|----------|-------------|
| `payment_intent` | cadena_de_caracteres | condicional | Identificador del PaymentIntent para el reembolso. Proporcione `payment_intent` o `charge`. |
| `charge` | cadena_de_caracteres | Condicional | Identificador del cargo a reembolsar (`ch_123`). Proporcione `payment_intent` o `charge`. |
| `amount` | entero | Opcional | Importe del reembolso en la menor unidad monetaria; por ejemplo, 2120 para 21,20 dólares. Omita este parámetro para reembolsar el saldo restante del cargo. |
| `reason` | cadena_de_caracteres | Opcional | Código de razón. Los valores permitidos son `duplicate`, `fraudulent` o `requested_by_customer`. Al seleccionar `fraudulent`, el método de pago se añade a la lista de bloques de Radar. |
| `metadata` | objeto | Opcional | Pares clave-valor para referencias contables internas. Hasta 50 claves, con cada clave limitada a 40 caracteres. |
| `refund_application_fee` | booleano | Opcional | Cuando `true`, se reembolsa proporcionalmente la tarifa de la aplicación de la plataforma en la cuenta conectada. |
| `reverse_transfer` | booleano | Opcional | Cuando `true`, los fondos transferidos se recuperan de la cuenta conectada en proporción al monto del reembolso. |
| `expand[]` | Array de cadenas de texto | Opcional | Expande los atributos anidados del objeto devuelto, como `expand[]=balance_transaction`. |

## Respuestas

| Código | Estado | Descripción |
|------|--------|-------------|
| `200` | OK | Devuelve el objeto de reembolso creado con los datos especificados en `status: "succeeded"` o `"pending"`. |
| `400` | Solicitud incorrecta | Falló la validación de los parámetros; el importe del reembolso excede el saldo restante. |
| `401` | No autorizado | Clave secreta faltante o caducada. |
| `409` | Conflicto | Conflicto de idempotencia debido a un intento de reembolso simultáneo. |

### Ejemplo de respuesta

`200: OK`

```json title="Respuesta"
{
  "id": "re_1Nispe2eZvKYlo2Cd31jOCgZ",
  "object": "refund",
  "amount": 2120,
  "balance_transaction": "txn_1Nispe2eZvKYlo2CYezqFhEx",
  "charge": "ch_1NirD82eZvKYlo2CIvbtLWuY",
  "created": 1692942318,
  "currency": "usd",
  "metadata": {},
  "payment_intent": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
  "reason": "requested_by_customer",
  "status": "succeeded"
}
```

### Atributos de la respuesta

| Atributo | Tipo | Descripción |
|-----------|------|-------------|
| `id` | cadena | Identificador único para el reembolso, prefijado con `re_`. |
| `object` | cadena | Identificador constante; siempre devuelve `refund`. |
| `amount` | entero | Importe total reembolsado en la unidad monetaria más pequeña. |
| `balance_transaction` | cadena | Identificador del registro de la transacción de compensación que muestra el movimiento de fondos. |
| `charge` | cadena | Identificador de la carga que fue reembolsada. |
| `payment_intent` | cadena | Identificador de la intención de pago que fue reembolsada. |
| `reason` | cadena | Código de razón proporcionado al crear el reembolso o `null`. |
| `status` | Cadena de texto | Estado del pago. Los valores pueden ser `pending`, `requires_action`, `succeeded`, `failed` o `canceled`. |

## Respuestas de error

| HTTP Estado | Tipo de error | Código | Solución |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `charge_already_refunded` | Consulte el estado de la carga en su base de datos local; el saldo de la carga ya es cero. |
| `400` | `invalid_request_error` | `amount_too_large` | Indique una cantidad menor o igual al saldo restante de la carga no reembolsada. |

`400: Bad Request`

```json title="Respuesta"
{
  "error": {
    "type": "invalid_request_error",
    "code": "charge_already_refunded",
    "message": "The charge you are attempting to refund has already been refunded."
  }
}
```

## Idempotencia y reconciliación de webhooks

Siempre incluya el encabezado `Idempotency-Key` al iniciar un reembolso. Si se pierde la conectividad de red antes de que el cliente reciba la respuesta 200, envíe de nuevo la misma solicitud. Stripe se asegura de que no se emitan reembolsos duplicados para claves que coincidan dentro de un período de 24 horas. Escuche los webhooks `charge.refunded` para actualizar los estados de los pedidos de forma asincrónica.

## Puntos de conexión y conceptos relacionados

- [Lista de reembolsos](https://pvega62.github.io/software/es/docs/stripe-api/refund/list-refunds.md): Recupere información histórica de reembolsos de forma paginada.
- [Recuperar un reembolso](https://pvega62.github.io/software/es/docs/stripe-api/refund/retrieve-refund.md): Consulte los números de seguimiento y los detalles del pago para un reembolso específico.
- [Concepto de flujo de dinero](https://pvega62.github.io/software/es/docs/stripe-api/concepts/money-flow.md): Revise la retención de tarifas y los ajustes de saldo en eventos de reembolso.
