# Límites de frecuencia y mecanismos de retraso

> Cotas por credencial, el campo ‘Retry-After’ en los códigos de error 429, y un ciclo de retraso que permite superar períodos de alta actividad.

Los límites se aplican a cada credencial individualmente, no a la conexión en sí; diez usuarios que utilizan la misma clave API comparten el cupo asignado a esa clave. Dos claves en el mismo servidor nunca comparten sus respectivos cupos.

## ¿Qué devuelve un código de error 429?

```http title="429 Demasiadas solicitudes"
HTTP/1.1 429 Too Many Requests
content-type: application/problem+json
retry-after: 12
x-ratelimit-remaining: 0

{
  "type": "https://api.bludhavenpets.com/errors/rate-limited",
  "title": "Rate Limited",
  "status": 429,
  "detail": "The credential exceeded its window. Retry in 12 seconds.",
  "instance": "/animals"
}
```

| Cabeza de respuesta | Significado |
|---|---|
| `Retry-After` | Segundos que se deben esperar antes del siguiente intento |
| `X-RateLimit-Remaining` | Solicitudes pendientes en la ventana actual; se indica el número total de solicitudes con `0`. |

`Retry-After` es la respuesta proporcionada por el propio servidor. Síguela en lugar de intentar adivinar el tiempo de espera, ya que un retraso fijo puede desperdiciar tiempo o hacer que se pierda la oportunidad de recargar recursos.

## Subvenciones publicadas

| Clase de credencial | Ventana | Solicitudes |
|---|---|---|
| Clave del registro de punto de venta | Minuto en curso | 300 |
| Clave de trabajo del servidor | Minuto actual | 120 |
| Token de autenticación del socio | Minuto actual | 120 |
| Token de sesión del adoptante | Minuto actual | 60 |

El código de error “429” es definitivo; trate la tabla como una guía de planificación y los encabezados como información fáctica.

## ¿Por qué un registro alcanza el límite?

Un registro que sincroniza el inventario después de cada venta consume todo su presupuesto en un sábado concurrido. Tres hábitos ayudan a mantenerlo dentro de los límites.

- Los datos del inventario se escriben de forma masiva al final de cada transacción, en lugar de una vez por escaneo.
- Se realiza una consulta a `GET /retail/inventory` mediante un temporizador; si un registro realiza múltiples consultas por pantalla, aumenta su propio tráfico.
- Se almacena en caché el catálogo de animales; mostrar los mismos diez perfiles en la pantalla requiere solo una solicitud.

## ¿Cómo implementar un mecanismo de reintentos eficaz?

Se lee el valor de `Retry-After`, se espera el tiempo indicado y se añade un pequeño desfase aleatorio para evitar que varios registros intenten el mismo proceso al mismo tiempo.

```javascript title="Node.js"
async function callWithRetry(request, { attempts = 4 } = {}) {
  for (let attempt = 1; attempt <= attempts; attempt += 1) {
    const response = await request();
    if (response.status !== 429) return response;

    const retryAfter = Number(response.headers.get('retry-after') ?? attempt * 2);
    const jitter = Math.floor(Math.random() * 500);
    await new Promise((resolve) => setTimeout(resolve, retryAfter * 1000 + jitter));

    if (attempt === attempts) return response;
  }
}
```

```python title="Python"
import random
import time

import requests


def call_with_retry(request, attempts=4):
    for attempt in range(1, attempts + 1):
        response = request()
        if response.status_code != 429:
            return response
        retry_after = int(response.headers.get("Retry-After", attempt * 2))
        time.sleep(retry_after + random.uniform(0, 0.5))
    return response
```

Ambos ciclos devuelven el código de error “429”; aquellos que han agotado su presupuesto necesitan que el sistema registre el fallo.

## Reintentar una operación de escritura

Un código de error 429 indica que la plataforma rechazó la solicitud antes de que pudiera ser procesada. Reintentar es seguro para los casos `GET`, `PUT` y `DELETE`.

Para `POST`, es necesario enviar primero el dato `Idempotency-Key`; de lo contrario, el intento de reenvío duplicaría el contenido ya enviado. En el caso de `POST /refunds`, el encabezado correspondiente debe ser incluido en la solicitud. La misma regla aplica a las demás operaciones de escritura.

## Funciones del entorno de pruebas

El portal del entorno de pruebas (sandbox) no impone ningún límite de uso. Responde a todas las solicitudes, lo que permite al usuario explorar la información sin tener que seguir un contador de intentos. La respuesta correspondiente a `429` se encuentra en el contrato de especificaciones, y el portal de producción la devuelve tal como está definida.

Un entorno de pruebas que limite el número de intentos no proporciona información útil sobre mecanismos de recuperación de errores (backoff); por ello, los dos portales (de pruebas y producción) funcionan de manera diferente.

## Guías relacionadas

- [Errores y detalles del problema](https://pvega62.github.io/software/es/docs/platform-api/errors.md): Esta sección proporciona información sobre los códigos de error y sus causas.
- [Paginación](https://pvega62.github.io/software/es/docs/platform-api/pagination.md): Una iteración excesiva de solicitudes puede provocar un error 429.
- [Solicitudes de prueba](https://pvega62.github.io/software/es/docs/platform-api/test-requests.md): Descripción de los tres tipos de solicitudes de prueba y sus funciones específicas.
