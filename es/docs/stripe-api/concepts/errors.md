# Errores y reintentos

> Lea el informe de error de Stripe; distingua los fallos que se pueden reintentar de los permanentes, y realice los reintentos utilizando un mecanismo de pausas (backoff) y una clave de idempotencia.

Stripe informa los fallos con un código de estado HTTP y un conjunto de datos denominado “envoltorio de error” (JSON). El código de estado indica cómo falló la solicitud; el “envoltorio de error” especifica la causa del problema y, en caso de que el error se deba a un parámetro concreto, indica qué debe modificarse.

## El sobre de errores

Una solicitud fallida devuelve un objeto de tipo `error`. Los campos que se incluyen en dicho objeto dependen del tipo de error que ha ocurrido.

```json
{
  "error": {
    "type": "card_error",
    "code": "card_declined",
    "decline_code": "insufficient_funds",
    "message": "Your card has insufficient funds.",
    "charge": "ch_3Rsx4dDtWMrPDtgt1",
    "param": "",
    "doc_url": "https://stripe.com/docs/error-codes/card-declined",
    "request_log_url": "https://dashboard.stripe.com/test/logs/req_UQf6XBwBl9yk66"
  }
}
```

| Campo | Propósito |
|---|---|
| `type` | La familia de errores. Dirige la rama de manejo. |
| `code` | Una razón breve y legible por las máquinas, como `parameter_invalid_integer`. |
| `decline_code` | La razón del emisor para un error en la tarjeta, como `insufficient_funds`. |
| `message` | Texto legible para humanos. Se muestra al personal de soporte, no a los clientes. |
| `param` | El parámetro de solicitud es el causante del problema, cuando el error se debe a un solo campo. |
| `charge` | El ID de la carga correspondiente a un error con la tarjeta, cuando dicha carga existe. |
| `doc_url` | Una página que explica el código específico del error. |
| `request_log_url` | La entrada en el registro de solicitudes del Panel de Control, que muestra la solicitud completa y la respuesta recibida. |

:::note
Registre cada error (`request_log_url`) para poder rastrear el camino más corto desde el ticket de soporte hasta la solicitud que falló.
:::

## Tipos de errores

Cuatro valores de tipo `type` abarcan toda la plataforma.

| `type` | Significado | Reintentar |
|---|---|---|
| `invalid_request_error` | Falta un parámetro o su formato es incorrecto; el objeto solicitado no existe, o el usuario no tiene permisos para acceder a los datos. | Reenvíe la solicitud. |
| `card_error` | El emisor de la tarjeta rechazó la carga, o se necesita autenticación adicional. | Depende del motivo especificado en `decline_code`. |
| `idempotency_error` | El usuario que realizó la solicitud reutilizó el mismo código de acceso con parámetros diferentes. | Utilice un nuevo código de acceso. |
| `api_error` | Stripe no pudo procesar la solicitud de forma correcta. | Sí; intente nuevamente después de un intervalo de tiempo prudencial. |

## Códigos de estado

| Estado | `type` | Causa | Reintentar |
|---|---|---|---|
| `400` | `invalid_request_error` | Parámetro malformado, campo requerido faltante o combinación incompatible. | No |
| `401` | `invalid_request_error` | Clave faltante, revocada o perteneciente a otra cuenta. | No |
| `402` | `card_error` | El emisor rechazó el pago. | Depende de `decline_code` |
| `403` | `invalid_request_error` | La clave no tiene permisos para acceder al recurso. | No |
| `404` | `invalid_request_error` | El objeto no existe en este modo. | No |
| `409` | `idempotency_error` | Una solicitud con esta clave aún está en ejecución. | Sí, después de una pausa |
| `429` | `rate_limit_error` | La clave ha excedido su frecuencia de solicitudes. | Sí, con retraso en los intentos (backoff) |
| `500` | `api_error` | Ocurrió un problema inesperado en Stripe. | Sí, con retraso en los intentos (backoff) |
| `502` | `api_error` | Un servicio upstream falló. | Sí, con retraso en los intentos (backoff) |
| `503` | `api_error` | Stripe no está disponible temporalmente. | Sí, con retraso en los intentos (backoff) |
| `504` | `api_error` | La solicitud expiró dentro de Stripe. | Sí, con retraso en los intentos (backoff) |

## Códigos de rechazo

Cada valor de tipo `card_error` contiene un valor de tipo `decline_code`. El código indica si es posible intentar el proceso nuevamente.

| `decline_code` | Significado | Reintentar | Acción |
|---|---|---|---|
| `insufficient_funds` | La cuenta no dispone de fondos suficientes para el pago. | Sí, más tarde. | Pida al cliente que intente con otra tarjeta o espere. |
| `expired_card` | La tarjeta ha superado su fecha de vencimiento. | No | Solicite una nueva tarjeta. |
| `incorrect_cvc` | El código de verificación de la tarjeta (CVC) no coincide. | Una vez | Pida al cliente que vuelva a proporcionar el código. |
| `processing_error` | La red no pudo procesar el pago. | Sí | Intente de nuevo después de un breve retraso. |
| `card_declined` | El emisor rechazó la transacción sin indicar un motivo específico. | No | Solicite otro método de pago. |
| `authentication_required` | El emisor exige el uso del sistema de seguridad 3D Secure. | Después de autenticación | Realice el procedimiento de verificación y confirme de nuevo. |
| `lost_card`, `stolen_card` | El emisor ha bloqueado la tarjeta. | No | No intente de nuevo; envíe el caso a su equipo de riesgo. |

:::warning
Intentar de nuevo un pago rechazado puede generar otro rechazo y aumentar el índice de rechazos de la cuenta. Solo intente los códigos que indiquen “Sí”; detenga los intentos cuando se agote el presupuesto asignado para reintentos.
:::

## Configuración de políticas de reintentos

Solo se deben reintentar los fallos que puedan tener éxito en un segundo intento: las familias de respuestas `409`, `429` y `5xx`. Los intentos deben separarse con un intervalo de tiempo que aumente exponencialmente (backoff) y con un pequeño margen de variación (jitter). Se debe limitar el número máximo de reintentos.

```javascript title="Node.js"
// Retry only these status codes.
const RETRYABLE = new Set([409, 429, 500, 502, 503, 504]);

async function requestWithRetry(url, options, attempts = 4) {
  for (let attempt = 0; attempt < attempts; attempt++) {
    const response = await fetch(url, options);
    if (response.ok) return response;

    // Stop on a permanent failure, or when the budget runs out.
    if (!RETRYABLE.has(response.status) || attempt === attempts - 1) {
      return response;
    }

    // Wait 500 ms, then 1 s, then 2 s, plus jitter.
    const base = 2 ** attempt * 500;
    const delay = base + Math.random() * 250;
    await new Promise((resolve) => setTimeout(resolve, delay));
  }
}
```

Cada intento espera entre 0,5, 1 y 2 segundos, más un margen de variación. Este esquema permite recuperarse de interrupciones breves sin sobrecargar el API.

Asocie cada política con un [clave de idempotencia](https://pvega62.github.io/software/es/docs/stripe-api/concepts/idempotency.md) en cada caso (`POST`). De lo contrario, un intento de reenvío después de que expire el tiempo de espera podría cargar la tarjeta dos veces.

## Lee la respuesta antes de reintentar

Una respuesta `429` incluye información sobre cuándo se debe volver a intentar; lee esta información en lugar de adivinarlo.

| Cabeza de respuesta | Significado |
|---|---|
| `Retry-After` | Segundos que deben pasar antes del siguiente intento. |
| `Stripe-Rate-Limited-Reason` | ¿Qué límite se activó, el `global-concurrency` o el `endpoint-concurrency`? |

Un valor de `429` en un extremo de la conexión suele indicar demasiadas solicitudes simultáneas, no un número total excesivo de solicitudes. Enviar menos llamadas en paralelo resuelve el problema más rápidamente que prolongar el intervalo entre ellas (backoff).

## Diagnostica un fallo

1. Lee la respuesta `type` y actúa en consecuencia: una respuesta `card_error` requiere acción por parte del cliente, mientras que una `api_error` necesita un reintento.
2. Para obtener el valor de `400`, lea el contenido de `param`. Corrige el campo especificado en lugar de modificar toda la solicitud.
3. Lee `request_log_url`. Confirma que Stripe ha recibido la solicitud y verifica el contenido del mensaje (payload) enviado.
4. Comprueba el modo de operación. Un `404` en un objeto válido suele indicar que se está leyendo un dato de un objeto de prueba.
5. Verifica el tipo de clave (key) solicitada. Un `403` puede referirse a una clave restringida para la cual no se tiene permiso de acceso.

## Errores comunes

| Error | Consecuencia | Solución |
|---|---|---|
| Reintentando cada solicitud de tipo `4xx` | Las solicitudes duplicadas generan desperdicio de cuota. | Solo se deben reintentar las solicitudes de tipos `409`, `429` y `5xx`. |
| Retraso fijo de 1 segundo | Reintentos sincronizados después de una interrupción | Añadir variación aleatoria (jitter) a cada demora. |
| Reintentando sin una clave | Cargos duplicados | Envía un `Idempotency-Key` para cada `POST`. |
| Mostrar a los clientes el contenido de `message`. | Confundir o revelar detalles internos del producto. | Asignar el contenido de `decline_code` a tu propia versión del producto (es decir, adaptarlo a tus propios estándares o requisitos). |
| Ignorando `request_log_url` | Depuración lenta | Registra el enlace con el error. |

## Pasos siguientes

- [Peticiones idénticas](https://pvega62.github.io/software/es/docs/stripe-api/concepts/idempotency.md) para reintentos seguros al realizar escrituras en los datos.
- Utilice los puntos de acceso para paginación y listas ([Paginación y puntos de acceso](https://pvega62.github.io/software/es/docs/stripe-api/concepts/pagination.md)) para realizar lecturas masivas sin necesidad de recurrir al valor `429`.
- Versionado y actualizaciones de la API ([Versiónamiento y actualizaciones de la API](https://pvega62.github.io/software/es/docs/stripe-api/concepts/versioning.md)) cuando un cambio en el esquema interfiere con las llamadas a los servicios.
