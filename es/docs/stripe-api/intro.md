# Introducción a la API de Stripe

> Aprenda sobre la API de Stripe: movimiento de fondos, autenticación de solicitudes, control de versiones y generación de informes de errores.

La API de Stripe permite transferir dinero entre clientes, su plataforma y su cuenta bancaria. Cada punto final (endpoint) de esta referencia opera con un conjunto común de objetos. Lea esta página antes de enviar su primera solicitud.

Todos los puntos finales comparten una misma dirección base: `https://api.stripe.com`.

## El modelo de objeto de pago

Un pago deja un rastro de cinco objetos. Siguiendo estos objetos, podrá rastrear el proceso completo hasta llegar a su cuenta bancaria. Cada objeto registra una etapa del proceso de pago, lo que le permite realizar auditorías posteriores.

| Objeto | Prefijo de ID | Función |
|---|---|---|
| `Customer` | `cus_` | Almacena información del pagador, métodos de pago utilizados y historial de facturación. Opcional para pagos únicos. |
| `PaymentIntent` | `pi_` | Registra cada intento de cobro; contiene el monto, la moneda y el estado actual del pago. |
| `Charge` | `ch_` | Documenta el movimiento de fondos en relación con el método de pago utilizado. Un intento de pago exitoso genera un registro (“Charge”). |
| `BalanceTransaction` | `txn_` | Registra los efectos de un cobro, reembolso o pago en su saldo, incluyendo las comisiones aplicadas. |
| `Payout` | `po_` | Transferencia del saldo liquidado a tu cuenta bancaria según el calendario de pagos. |

```mermaid
flowchart TD
    A["Cliente"] -->|"Método de pago"| B["PaymentIntent"]
    B -->|"Confirma"| C["Cobrar"]
    C -->|"Bruto"| D["Saldo"]
    C -->|"Comisiones"| E["Transacción de saldo"]
    E -.->|"Neto"| D
    D -->|"Pago"| F["Cuenta bancaria"]
```

Un pago comienza como una “intención” (PaymentIntent); esta registra el monto y el estado del pago hasta que el método de pago lo confirma. La confirmación genera un “cargamento” (Charge) y transfiere el dinero. Posteriormente, una transacción (BalanceTransaction) registra el monto bruto, la comisión de Stripe y el monto neto. Los fondos liquidados se reflejan en el saldo y se envían a través de un proceso de pago (Payout).

[Cómo fluye el dinero a través de Stripe](https://pvega62.github.io/software/es/docs/stripe-api/concepts/money-flow.md) explica cada etapa del proceso, incluyendo rechazos de pagos, devoluciones y disputas.

## Convenciones

Los cuerpos de las solicitudes y respuestas siguen las mismas convenciones en toda la plataforma; los ejemplos de código de esta referencia dependen de ellas.

| Convención | Regla | Ejemplo |
|---|---|---|
| Montos | Números enteros en la unidad monetaria más pequeña. | `2120`: El costo es de 21,20 USD. |
| Horas | Tiempo en formato Unix. | `1754447247` |
| Moneda | Código ISO 4217 en minúsculas. | `usd`, `eur`, `jpy` |
| Nombres de campos | `snake_case`. | `payment_method_types` |
| Tipo de objeto | Cada respuesta repite su tipo en `object`. | `"object": "payment_intent"` |
| Nulabilidad | Un campo no definido o vacío devuelve `null`; el campo en sí se mantiene. | `"customer": null` |

:::note
Una moneda con cero decimales considera el monto como una unidad entera. Por ejemplo, una carga de `1000` corresponde a ¥1,000, no a ¥10.00.
:::

## Autenticación a primera vista

Envía una clave API secreta con cada solicitud, utilizando el nombre de usuario de autenticación básica y una contraseña vacía. Las claves de prueba comienzan por `sk_test_`, mientras que las claves reales comienzan por `sk_live_`. Una clave secreta otorga permisos completos al cuenta; por lo tanto, solo debe ser enviada desde el código del servidor.

```bash
curl https://api.stripe.com/v1/balance \
  -u "$STRIPE_SECRET_KEY:"
```

[Autenticación y gestión de claves](https://pvega62.github.io/software/es/docs/stripe-api/concepts/authentication.md) explica cómo manejar las claves restringidas y su rotación, así como dónde almacenarlas sin exponerlas.

## Modo de prueba y modo real

Cada cuenta dispone de dos entornos independientes: los objetos creados en el modo de prueba nunca involucran dinero real.

| Modo | Prefijo de la clave | Datos | Uso |
|---|---|---|---|
| Prueba | `sk_test_` | Separado de los datos reales | Desarrollo, pruebas automatizadas, demostraciones |
| Real | `sk_live_` | Cargos y pagos reales | Producción |

El modo de prueba asigna números de tarjeta a resultados específicos (rechazo de la transacción, autenticación fallida, etc.). [Modo de prueba y tarjetas de prueba](https://pvega62.github.io/software/es/docs/stripe-api/concepts/test-mode.md) enumera las tarjetas utilizadas en los ejemplos.

## Errores a primera vista

En caso de fallo, se devuelve un sobre con el código JSON que contiene un estado estable (`type`) y un mensaje legible para el usuario (`message`). Los códigos `code` y `param` proporcionan más detalles sobre la causa del fallo.

```json
{
  "error": {
    "code": "parameter_invalid_integer",
    "doc_url": "https://stripe.com/docs/error-codes/parameter-invalid-integer",
    "message": "Invalid integer: 21.20",
    "param": "amount",
    "type": "invalid_request_error"
  }
}
```

| Estado de HTTP | Tipo de error | Causa típica |
|---|---|---|
| `400` | `invalid_request_error` | Falta un parámetro, está mal formado o está fuera del rango permitido. |
| `401` | `invalid_request_error` | La clave falta, ha sido revocada o pertenece a otra cuenta. |
| `402` | `card_error` | El emisor rechazó el pago. |
| `403` | `invalid_request_error` | La clave no cuenta con permisos para acceder a este recurso. |
| `404` | `invalid_request_error` | El objeto no existe en este modo. |
| `429` | `rate_limit_error` | La clave superó su tasa de solicitud. |

[Errores y reintentos](https://pvega62.github.io/software/es/docs/stripe-api/concepts/errors.md) asigna cada tipo de error a un paso de recuperación y explica qué fallos se pueden intentar de nuevo sin riesgo.

## Versiones de la API

Stripe asigna una versión de la API a tu cuenta; las solicitudes que no contienen el encabezado `Stripe-Version` utilizan esa versión fija, por lo que una actualización del servidor no cambiará la estructura de tus respuestas sin previo aviso. Puedes sobrescribir la versión según sea necesario durante las pruebas.

```bash
curl https://api.stripe.com/v1/balance \
  -u "$STRIPE_SECRET_KEY:" \
  -H "Stripe-Version: 2024-06-20"
```

[La versiónación y actualizaciones de APIs](https://pvega62.github.io/software/es/docs/stripe-api/concepts/versioning.md) explica el proceso de actualización. También detalla qué protege el “pin”.

## Garantizar la seguridad de los reintentos mediante idempotencia

Un tiempo de espera en la red puede hacer que no estés seguro de si Stripe ha procesado la solicitud. Envía un encabezado `Idempotency-Key` con cada solicitud `POST` y repite el mismo identificador en los reintentos. De esta manera, Stripe devolverá el resultado original en lugar de cobrar dos veces.

[Solicitudes idémpotentes](https://pvega62.github.io/software/es/docs/stripe-api/concepts/idempotency.md) explica cómo elegir un identificador adecuado y cuánto tiempo conserva Stripe los resultados de las solicitudes. También aborda los errores que pueden surgir al reutilizar un identificador con parámetros nuevos.

## Diseño de la estructura de referencia

- **Conceptos**: Estas páginas explican el comportamiento común de cada punto de conexión (endpoint). Comienza aquí.
- **Guía rápida**: [Aceptar pagos con tarjeta](https://pvega62.github.io/software/es/docs/stripe-api/quickstart/accept-a-payment.md) y [Gestionar eventos de pago](https://pvega62.github.io/software/es/docs/stripe-api/quickstart/handle-webhooks.md) te ayudarán a crear una integración funcional basada en estos conceptos.
- **Referencia de puntos de conexión**: Cada página detalla un punto de conexión, incluyendo sus parámetros, atributos de respuesta y ejemplos de errores.
- **Guías prácticas**: [Usar Postman para conectarte a la API de Stripe](https://pvega62.github.io/software/es/docs/stripe-api/using-postman.md) te permite realizar solicitudes autenticadas sin escribir código.

## Pasos siguientes

- [Cómo se mueve el dinero a través de Stripe](https://pvega62.github.io/software/es/docs/stripe-api/concepts/money-flow.md): información sobre el ciclo de vida de los pagos.
- [Autenticación y gestión de claves](https://pvega62.github.io/software/es/docs/stripe-api/concepts/authentication.md) para la primera clave.
- [Aceptar un pago con tarjeta](https://pvega62.github.io/software/es/docs/stripe-api/quickstart/accept-a-payment.md) para el flujo de trabajo completo.
- [Solicitudes idénticas](https://pvega62.github.io/software/es/docs/stripe-api/concepts/idempotency.md) y [Errores y reintentos](https://pvega62.github.io/software/es/docs/stripe-api/concepts/errors.md): medidas para fortalecer la integração.
