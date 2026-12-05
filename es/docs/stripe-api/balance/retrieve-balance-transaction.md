# Recuperar una transacción de saldo

> Inspeccionar importes brutos, desglose de comisiones y liquidaciones netas de un evento contable.

Recupera un registro de transacción de saldo por su identificador. Cada transacción de saldo registra el movimiento contable exacto de un cobro, un reembolso, un pago o una disputa.

GET `https://api.stripe.com/v1/balance_transactions/{id}`

:::note[Inmutabilidad del libro mayor]

Una transacción de saldo nunca cambia una vez que ha sido creada por Stripe. Cuando el estado de un cobro cambia o un reembolso se completa, Stripe crea una nueva transacción de saldo en lugar de editar la antigua.

:::

## Ejemplos

**cURL**

```bash title="cURL"
curl -X GET https://api.stripe.com/v1/balance_transactions/txn_1NirD82eZvKYlo2CIvbtLWuY \
  -u "sk_test_51Mz0...:"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const txn = await stripe.balanceTransactions.retrieve(
  'txn_1NirD82eZvKYlo2CIvbtLWuY'
);
console.log(`Net amount: ${txn.net} ${txn.currency}`);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

txn = stripe.BalanceTransaction.retrieve("txn_1NirD82eZvKYlo2CIvbtLWuY")
print(f"Net amount: {txn.net} {txn.currency}")
```

## Parámetros

### Variables de ruta

| Parámetro | Tipo | Obligatorio | Descripción |
|-----------|------|----------|-------------|
| `id` | cadena de texto | Obligatorio | Identificador de la transacción de saldo, que empieza con `txn_`. |

### Parámetros de consulta

| Parámetro | Tipo | Obligatorio | Descripción |
|-----------|------|----------|-------------|
| `expand[]` | Array de cadenas | Opcional | Expande los objetos relacionados. Acepta `expand[]=source` para obtener el objeto de carga (Charge) o reembolso (Refund). |

## Respuestas

| Código | Estado | Descripción |
|------|--------|-------------|
| `200` | OK | Devuelve el objeto de la transacción. |
| 0 | Solicitud incorrecta | El cliente envió un ID de transacción malformado o un parámetro `expand` inválido. |
| `401` | No autorizado | Clave secreta faltante o caducada. |
| `404` | No encontrado | No existe ningún ID de transacción que coincida en la cuenta. |

### Ejemplo de respuesta

`200: OK`

```json title="Respuesta"
{
  "id": "txn_1NirD82eZvKYlo2CIvbtLWuY",
  "object": "balance_transaction",
  "amount": 2120,
  "available_on": 1693028800,
  "created": 1692942400,
  "currency": "usd",
  "description": "Payment for invoice inv_9921",
  "exchange_rate": null,
  "fee": 91,
  "fee_details": [
    {
      "amount": 91,
      "application": null,
      "currency": "usd",
      "description": "Stripe processing fees",
      "type": "stripe_fee"
    }
  ],
  "net": 2029,
  "reporting_category": "charge",
  "source": "ch_1NirD82eZvKYlo2CIvbtLWuY",
  "status": "available",
  "type": "charge"
}
```

### Atributos de la respuesta

| Atributo | Tipo | Descripción |
|-----------|------|-------------|
| `id` | cadena de texto | Identificador único del registro de transacción, prefijado con `txn_`. |
| `object` | cadena de texto | Identificador constante; siempre devuelve `balance_transaction`. |
| `amount` | entero | Importe bruto del movimiento contable, en la unidad monetaria más pequeña. Números positivos representan fondos recibidos; números negativos representan reembolsos o pagos. |
| `available_on` | marca de tiempo | Marca de tiempo en formato Unix que indica cuándo los fondos están disponibles para el pago. |
| `created` | marca de tiempo | Marca de tiempo en formato Unix que indica cuándo Stripe generó el evento contable. |
| `currency` | cadena de texto | Código de moneda de tres letras en minúsculas, como `usd`. |
| `fee` | entero | Tarifa total de procesamiento deducida por Stripe, en la unidad monetaria más pequeña. |
| `fee_details` | arreglo de objetos | Desglose detallado de los cargos; incluye los porcentajes de procesamiento de Stripe y las tarifas de la aplicación. |
| `net` | entero | Impacto neto en el libro mayor, calculado como `amount` menos `fee`. |
| `reporting_category` | cadena de texto | Categoría contable, incluyendo `charge`, `refund` o `payout`. |
| `source` | cadena de texto | Identificador de la fuente del recurso (`ch_`, `re_`, `po_`); puede expandirse para mostrar el objeto completo. |
| `status` | Cadena de texto | Estado del pago. Los valores pueden ser `available` o `pending`. |

## Respuestas de error

| HTTP Estado | Tipo de error | Código | Solución |
|-------------|------------|------|------------|
| `404` | `invalid_request_error` | `resource_missing` | Verifique si el ID `txn_` existe en su entorno actual. |

`404: Not Found`

```json title="Respuesta"
{
  "error": {
    "type": "invalid_request_error",
    "code": "resource_missing",
    "message": "No such balance transaction: txn_invalid9999",
    "param": "id"
  }
}
```

## Idempotencia y reconciliación

- La idempotencia no se aplica a las operaciones de lectura.
- Para la reconciliación financiera, calcule el total de los pagos netos sumando los valores `net` de todas las transacciones en lugar de seguir los cargos de forma directa.

## Puntos de acceso relacionados

- [Obtener el saldo](https://pvega62.github.io/software/es/docs/stripe-api/balance/obtain-balance.md). Visualizar los importes monetarios ya liquidados y pendientes.
- [Concepto de flujo de dinero](https://pvega62.github.io/software/es/docs/stripe-api/concepts/money-flow.md). Desglose detallado de los cálculos de tarifas y los plazos de liquidación.
