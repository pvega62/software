# Detalles de errores y problemas

> El formato de detalle de problemas según el RFC 9457; los nueve tipos de errores que presenta la plataforma, y cómo un cliente debe manejarlos.

Cada fallo devuelve el valor `application/problem+json` junto con el contenido correspondiente al RFC 9457. Un único formato abarca casos de validación, autorización, registros faltantes y colisiones; por lo tanto, el cliente debe crear un único parser para procesar estos datos.

```json title="409 Conflict"
{
  "type": "https://api.bludhavenpets.com/errors/adoption-hold-conflict",
  "title": "Adoption Hold Conflict",
  "status": 409,
  "detail": "Animal pet_krypto_210 is currently reserved under active hold hld_77a28f expiring at 2026-11-17T08:15:00Z.",
  "instance": "/adoptions/holds",
  "request_id": "req_6c1f90ab3d4e"
}
```

## Campos

| Campo | Obligatorio | Propósito |
|---|---|---|
| `type` | Sí | URI estable que identifica el fallo; se debe utilizar este valor para hacer el seguimiento del problema. |
| `title` | Sí | Etiqueta breve y comprensible para el tipo de fallo. |
| `status` | Sí | Código de estado (HTTP), que también se repite en el cuerpo del mensaje de error. |
| `detail` | Sí | Una frase que describe el registro, el campo o el límite que causó el fallo. |
| `instance` | No | Ruta de la solicitud que provocó el error. |
| `request_id` | No | Valor del encabezado `X-Request-Id`, utilizado para generar un ticket de soporte. |

Realice un desvío en la ruta `type`. Esa URI se mantiene fija en todas las versiones del software, mientras que `detail` contiene texto destinado a ser leído por personas. Un cliente que busque patrones en el texto fallará cada vez que la información se modifique.

## Catálogo de errores

| `type` | Estado | Aparece cuando |
|---|---|---|
| `/errors/invalid-request` | 400 | Un parámetro o campo del cuerpo no cumple con los requisitos del esquema establecido. |
| `/errors/unauthorized` | 401 | La solicitud no incluye credenciales válidas; las credenciales han expirado, o el clave utilizada no existe en el registro. |
| `/errors/insufficient-scope` | 403 | El token utilizado para autenticación no tiene el alcance (scope) requerido por la ruta. |
| `/errors/record-not-found` | 404 | No se encuentra ningún registro que coincida con ese identificador. |
| `/errors/microchip-already-registered` | 409 | El número del microchip ya pertenece a otro animal. |
| `/errors/adoption-hold-conflict` | 409 | Otro solicitante ya ha registrado ese animal. |
| `/errors/duplicate-refund` | 409 | Ya se ha realizado un reembolso para ese gasto especificado en la solicitud. |
| `/errors/business-rule-rejected` | 422 | La solicitud fue procesada, pero una regla de política la rechazó. |
| `/errors/rate-limited` | 429 | Las credenciales proporcionadas exceden el límite permitido para el período actual. |

El prefijo `https://api.bludhavenpets.com` se omite de la tabla por cuestiones de espacio. Agríguelo al valor correspondiente para formar el URI completo.

Un error de tipo 429 genera estos códigos de error, y no se debe atribuir a un defecto en los datos. La [guía sobre límites de uso](https://pvega62.github.io/software/es/docs/platform-api/rate-limits.md) explica qué representa el código `Retry-After` (el número máximo de solicitudes permitidas por credencial) así como el mecanismo de retraso en las solicitudes (backoff).

## Cómo distinguir entre un error 401 y un error 403

Un código de error 401 indica que el servidor de acceso no pudo identificar al solicitante; un código de error 403 significa que sí lo identificó, pero el token proporcionado tiene permisos insuficientes.

- El código **401** se refiere a un encabezado faltante, una firma falsificada, y un token que ha superado su límite (`exp`). El encabezado `WWW-Authenticate` contiene el valor `error="invalid_token"`.
- El código de error **403** indica que se ha intentado acceder a un token válido, pero sin el alcance (scope) especificado por la ruta correspondiente. La solicitud incluye los parámetros `error="insufficient_scope"` y `scope` que determinan qué información debe solicitarse.

En ambos casos, el error se repite en el campo `type` del mensaje de respuesta. Por lo tanto, el cliente debe actuar según el valor especificado en `/errors/unauthorized` o `/errors/insufficient-scope` en lugar del código numérico.

## Cómo distinguir entre un error 400 y un error 422

Un error 400 suele indicar que algún campo obligatorio falta, que un dato debe ser de tipo numérico pero es textual, o que el valor está fuera de su rango permitido.

- Un error 422 suele indicar que el contenido del payload es correcto, pero que la plataforma rechaza la solicitud por alguna regla empresarial específica (p. ej., el artículo solicitado no está disponible o el solicitante no cumple con los requisitos).
- El código **422** indica que el contenido enviado (payload) está bien formado, pero la plataforma sigue rechazándolo. Las causas más comunes son un animal en cuarentena, un artículo fuera de stock o que el solicitante no cumple con los requisitos para ser aceptado.

Un puntaje de 400 se otorga al cliente que envió la solicitud, y un puntaje de 422 a una regla empresarial que el usuario necesita consultar.

```json title="422 Contenido no procesable"
{
  "type": "https://api.bludhavenpets.com/errors/business-rule-rejected",
  "title": "Business Rule Rejected",
  "status": 422,
  "detail": "Animal pet_krypto_210 is under medical quarantine until 2026-11-24 and cannot accept a hold.",
  "instance": "/adoptions/holds",
  "request_id": "req_9a02ce41b8f7"
}
```

## Política de reintentos según el estado

| Estado | Número de reintentos | Razón del reintentado |
|---|---|---|
| 400 | No | El mismo error se repite. |
| 401 | Una vez, con un nuevo token | El token ha expirado. |
| 403 | Después de solicitar el token con ese alcance | Un permiso más amplio o un nuevo consentimiento puede resolver el problema. |
| 404 | No | El registro no existe con ese identificador. |
| 409 | Una vez expire el período de retención | El bloqueo se desactiva automáticamente en `expires_at`. |
| 422 | Después de que cambien las reglas empresariales | Se levanta la cuarentena, llega el producto o un asesor modifica la situación. |
| 429 | Después de transcurridos `Retry-After` segundos | El período de reintentos se reinicia automáticamente. |

A `POST` A “retry” le hace falta… (A “retry” needs something.) `Idempotency-Key` first. `POST /refunds` Se requiere que se realice un único pago; si se realiza un nuevo pago con la misma clave, se devolverá el reembolso inicial en lugar de un segundo pago.

## Rastreo de errores en producción

El código “`X-Request-Id`” aparece en todas las respuestas, incluso en las exitosas. Regístralo junto con los detalles de la solicitud y cítalo en los mensajes de soporte. El equipo de soporte puede consultar el historial de la plataforma sin que tengas que reproducir la solicitud.

Los clientes informan del síntoma, y un identificador único convierte ese informe en un registro. `Animal is stuck as reserved` se convierte en una fila en el registro, junto con la razón del problema.

## Guías relacionadas

- [Autenticación y ámbitos de acceso](https://pvega62.github.io/software/es/docs/platform-api/authentication.md): las reglas de autenticación que provocan el error 401.
- [Límites de uso](https://pvega62.github.io/software/es/docs/platform-api/rate-limits.md): los códigos de respuesta (headers) asociados al error 429 y los mecanismos de reintentos.
- [Retención de datos y concurrencia](https://pvega62.github.io/software/es/docs/platform-api/holds-and-concurrency.md): el error 409 que puede ser generado por un segundo asesor durante el proceso.
- [Solución de problemas](https://pvega62.github.io/software/es/docs/platform-api/troubleshooting.md): el síntoma específico que debe ser corregido.
