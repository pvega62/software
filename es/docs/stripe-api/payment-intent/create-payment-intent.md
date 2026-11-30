# Create a PaymentIntent

> Cree un objeto PaymentIntent para iniciar y seguir el ciclo de vida completo del proceso de pago y liquidación del cliente.

Se crea un objeto de tipo `PaymentIntent` para iniciar y seguir el ciclo de pago de un cliente, desde la creación del mismo hasta el proceso de autorización y captura de los datos de pago.

POST `https://api.stripe.com/v1/payment_intents`

:::note[Seguridad]

Nota importante: Ejecute siempre esta función desde su servidor. Transmita el valor devuelto (`client_secret`) a su aplicación cliente para recopilar los detalles de la tarjeta mediante Stripe Elements. ¡Nunca revele las claves API secretas en el código del navegador!

:::

## Ejemplos

**cURL**

```bash title="cURL"
curl -X POST https://api.stripe.com/v1/payment_intents \
  -u "sk_test_51Mz0...:" \
  -H "Idempotency-Key: order_checkout_9921_init" \
  -d "amount=2120" \
  -d "currency=usd" \
  -d "automatic_payment_methods[enabled]=true" \
  -d "metadata[order_id]=ord_9921"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const paymentIntent = await stripe.paymentIntents.create(
  {
    amount: 2120,
    currency: 'usd',
    automatic_payment_methods: { enabled: true },
    metadata: { order_id: 'ord_9921' },
  },
  {
    idempotencyKey: 'order_checkout_9921_init',
  }
);

console.log('Client secret:', paymentIntent.client_secret);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

payment_intent = stripe.PaymentIntent.create(
    amount=2120,
    currency="usd",
    automatic_payment_methods={"enabled": True},
    metadata={"order_id": "ord_9921"},
    idempotency_key="order_checkout_9921_init",
)

print(f"Client secret: {payment_intent.client_secret}")
```

## Parámetros

### Parámetros del cuerpo

| Parámetro | Tipo | Obligatorio | Descripción |
|-----------|------|----------|-------------|
| `amount` | Entero | Obligatorio | Cantidad a cobrar en la menor unidad de la moneda. Introduzca `2120` para cobrar 21,20 dólares. |
| `currency` | string | Obligatorio | Código de moneda de tres letras en minúsculas, como `usd` o `eur`. |
| `automatic_payment_methods` | object | Opcional | Muestra dinámicamente los métodos de pago soportados según la ubicación y el dispositivo del cliente. Pasa el valor `automatic_payment_methods[enabled]=true`. |
| `customer` | string | Opcional | Identificador de un objeto de cliente existente (`cus_123`). Al asociar un cliente, se pueden guardar sus tarjetas para su reutilización. |
| `description` | string | Opcional | Cadena de texto arbitraria que describe la transacción para contabilidad interna. Máximo de 1000 caracteres. |
| `metadata` | object | Opcional | Pares de clave-valor para almacenar referencias estructuradas personalizadas. Máximo de 50 claves; las claves deben tener una longitud de hasta 40 caracteres. |
| `capture_method` | string | Opcional | El valor por defecto es `automatic`. Pasa el valor `manual` para autorizar el pago de inmediato y retener los datos de la transacción durante hasta 7 días. |
| `confirm` | boolean | Opcional | Si se activa `true`, se intenta confirmar el PaymentIntent de inmediato con el método de pago asociado. |
| `payment_method` | string | Opcional | Identificador del método de pago (`pm_123`) que se asociará directamente con este intento. |
| `expand[]` | matriz de cadenas | Opcional | Identifica recursos relacionados que se pueden mostrar de forma integrada, como `expand[]=latest_charge`. |

## Respuestas

| Code | Estado | Descripción |
|------|--------|-------------|
| `200` | OK | Devuelve el PaymentIntent creado junto con el valor `status: "requires_payment_method"`. |
| `400` | Solicitud incorrecta | Fallo en la validación de parámetros debido a la falta de información sobre la moneda o a una cantidad no procesable. |
| `401` | No autorizado | Clave secreta ausente o caducada. |
| `409` | Conflicto | Ya hay una solicitud en curso que utiliza esta clave de idempotencia. |

### Ejemplo de respuesta

`200: OK`

```json title="Response"
{
  "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
  "object": "payment_intent",
  "amount": 2120,
  "amount_capturable": 0,
  "amount_received": 0,
  "automatic_payment_methods": {
    "enabled": true
  },
  "capture_method": "automatic",
  "client_secret": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9_secret_7sqfufxuIYiBhbw52Vi51Z47o",
  "confirmation_method": "automatic",
  "created": 1754447247,
  "currency": "usd",
  "customer": null,
  "livemode": false,
  "metadata": {
    "order_id": "ord_9921"
  },
  "status": "requires_payment_method"
}
```

### Atributos de la respuesta

| Atributo | Tipo | Descripción |
|-----------|------|-------------|
| `id` | string | Identificador único para el PaymentIntent, prefijado con `pi_`. |
| `object` | string | Identificador constante; siempre devuelve `payment_intent`. |
| `amount` | integer | Importe total de la carga en la unidad monetaria más pequeña. |
| `client_secret` | string | Clave secreta temporal utilizada por Stripe Elements en el frontend para confirmar el pago. |
| `status` | string | Estado actual del ciclo de vida; comienza en `requires_payment_method` antes de avanzar a `processing` o `succeeded`. |
| `capture_method` | cadena de texto | O bien `automatic` o `manual`. |
| `metadata` | objeto | Pares clave-valor personalizados almacenados con esta transacción. |
| `livemode` | booleano | El valor es `true` para transacciones en producción en tiempo real y `false` en modo de prueba. |

## Respuestas de error

| HTTP Estado | Tipo de error | Código | Solución |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `parameter_invalid_integer` | Envíe `amount` como un número entero en la unidad monetaria más pequeña, por ejemplo `2120`. |
| `409` | `idempotency_error` | `idempotency_key_in_use` | Se está ejecutando una solicitud concurrente con este token de idempotencia. Espere e intente de nuevo con un retraso (backoff). |

`400: Bad Request`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "param": "amount",
    "message": "Invalid integer: 21.20. You must provide an integer in cents (e.g. 2120)."
  }
}
```

## Idempotencia y reintentos seguros

Siempre incluya el encabezado `Idempotency-Key` al crear PaymentIntents. Si un tiempo de espera de la red interrumpe la solicitud, envíe de nuevo el mismo contenido de la solicitud con el mismo clave. Stripe se asegura de que no se cobre dos veces a los clientes por tokens de idempotencia idénticos dentro de un período de 24 horas.

## Puntos de conexión y conceptos relacionados

- [Guía rápida para aceptar pagos](https://pvega62.github.io/software/es/docs/stripe-api/quickstart/accept-a-payment.md). Tutorial paso a paso para crear una intención de pago y confirmarla en el navegador.
- [Concepto de idempotencia](https://pvega62.github.io/software/es/docs/stripe-api/concepts/idempotency.md): Comprenda el mecanismo de caché de 24 horas y el manejo de conflictos.
- [Lista de PaymentIntents](https://pvega62.github.io/software/es/docs/stripe-api/payment-intent/list-payment-intents.md): Consulte y filtre datos históricos relacionados con las intenciones de pago.
