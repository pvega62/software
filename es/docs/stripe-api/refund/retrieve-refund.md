# Recuperar un reembolso

> Inspecciona el estado del pago, los detalles de la tarjeta de destino y los números de referencia del adquirente para un reembolso emitido.

Recupera los detalles de un reembolso existente a través de su identificador único.

GET `https://api.stripe.com/v1/refunds/{id}`

:::note[Seguimiento de la red de tarjetas]

Al reembolsar pagos con tarjeta, verifica el valor de `destination_details.card.reference` para obtener el Número de Referencia del Adquiridor. Los clientes pueden proporcionar este número a su banco para rastrear los créditos en caso de demoras en el procesamiento, que superan los plazos estándar de cinco a diez días.

:::

## Parámetros: …

**cURL**

```bash title="cURL"
curl -X GET https://api.stripe.com/v1/refunds/re_1Nispe2eZvKYlo2Cd31jOCgZ \
  -u "sk_test_51Mz0...:"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const refund = await stripe.refunds.retrieve(
  're_1Nispe2eZvKYlo2Cd31jOCgZ'
);
console.log('Refund status:', refund.status);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

refund = stripe.Refund.retrieve("re_1Nispe2eZvKYlo2Cd31jOCgZ")
print(f"Refund status: {refund.status}")
```

## Parámetros

### Variables de ruta

| Parámetro | Tipo | Obligatorio | Descripción |
|-----------|------|----------|-------------|
| `id` | cadena de texto | Obligatorio | Identificador único para el reembolso, prefijado con `re_`. |

### Parámetros de consulta

| Parámetro | Tipo | Obligatorio | Descripción |
|-----------|------|----------|-------------|
| `expand[]` | Array de cadenas de texto | Opcional | Expande los recursos relacionados en línea. Soporta `expand[]=payment_intent` y `expand[]=balance_transaction`. |

## Respuestas

| Código | Estado | Descripción |
|------|--------|-------------|
| `200` | OK | Devuelve el objeto de reembolso solicitado. |
| `401` | No autorizado | Clave secreta faltante o caducada. |
| `404` | No encontrado | Stripe no encuentra un registro de reembolso correspondiente. |

### Ejemplo de respuesta

`200: OK`

```json title="Response"
{
  "id": "re_1Nispe2eZvKYlo2Cd31jOCgZ",
  "object": "refund",
  "amount": 2120,
  "balance_transaction": "txn_1Nispe2eZvKYlo2CYezqFhEx",
  "charge": "ch_1NirD82eZvKYlo2CIvbtLWuY",
  "created": 1692942318,
  "currency": "usd",
  "destination_details": {
    "card": {
      "reference": "12345678901234567890123",
      "reference_status": "available",
      "reference_type": "acquirer_reference_number",
      "type": "refund"
    },
    "type": "card"
  },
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
| `balance_transaction` | cadena | ID del registro de transacción creado en el libro mayor de su cuenta. |
| `charge` | cadena | ID del cargo que se ha reembolsado. |
| `destination_details` | objeto | Detalles sobre cómo Stripe ha gestionado los fondos; para reembolsos con tarjeta, contiene el estado de referencia, el tipo de red y el ARN. |
| `payment_intent` | cadena | ID de la intención de pago asociada. |
| `status` | cadena | Estado del proceso de liquidación. Posibles valores: `pending`, `requires_action`, `succeeded`, `failed` o `canceled`. |

## Respuestas de error

| HTTP Estado | Tipo de Error | Código | Solución |
|-------------|------------|------|------------|
| `404` | `invalid_request_error` | `resource_missing` | Comprobar si el identificador del reembolso existe en el entorno actual. |

`404: Not Found`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "code": "resource_missing",
    "message": "No such refund: re_missing9921",
    "param": "id"
  }
}
```

## Puntos de conexión y conceptos relacionados

- [Crear un reembolso](https://pvega62.github.io/software/es/docs/stripe-api/refund/create-refund.md): Iniciar reembolsos completos o parciales.
- [Actualizar un reembolso](https://pvega62.github.io/software/es/docs/stripe-api/refund/update-refund.md): Modificar los metadatos de los registros de reembolso existentes.
- [Lista de reembolsos](https://pvega62.github.io/software/es/docs/stripe-api/refund/list-refunds.md): Ver los historiales de reembolsos realizados.
