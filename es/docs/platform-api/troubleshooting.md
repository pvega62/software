# Solución de problemas de solicitudes fallidas

> Síntomas que deben corregirse en primer lugar cuando se producen fallos en la integración con Blüdhaven Pets, desde errores tipo 401 hasta situaciones en las que las solicitudes simplemente no se procesan.

Seguir estos tres pasos generalmente resuelve la mayoría de los problemas.

1. **1. **`status`**: Nombre de la clase del error.
2. **2. **`type`**: Nombre de la regla específica que causó el error (ver [catálogo de errores](https://pvega62.github.io/software/es/docs/platform-api/errors.md)).
3. **3. **`request_id`**: Asociación del error con el registro de actividad de la plataforma.

## Búsquedas rápidas

| Síntoma | Estado | Causa habitual | Solución |
|---|---|---|---|
| Toda ruta segura rechaza la solicitud | 401 | Falta de cabecera o caducado del token | Genere un nuevo token y envíelo a `Authorization: Bearer <token>`, o envíe la clave correspondiente. |
| Una ruta rechaza la solicitud, pero otras responden | 403 | La credencial no tiene el alcance requerido por esa ruta | Solicite el alcance especificado en el proceso de autenticación. |
| Una clave que funcionaba en el mercado minorista falla al ser utilizada con animales. | 403 | Las claves tienen un alcance fijo definido por su diseño. | Envíe la clave correspondiente para las operaciones, o genere un token utilizando el valor `write:animals`. |
| Una clave devuelve el código de error 401. | 401 | El valor introducido está mal escrito o la clave ya no está en uso. | Copie la clave desde la sección de autenticación ([autenticación](https://pvega62.github.io/software/es/docs/platform-api/authentication.md)). |
| Un registro del que sabes que existe devuelve un resultado vacío. | 404 | Error de tipografía en el identificador, o un ID obsoleto. | Vuelve a leer el ID a partir de una respuesta nueva. |
| Otro intento de retención falla | 409 | Otro solicitante se niega a entregar el animal | Lea `expires_at` y proporcione una lista de espera. |
| Una operación de retención falla; no hay posibilidad de realizar una retención en vivo. | 422 | El animal se encuentra en cuarentena o no cuenta con la autorización necesaria para su liberación. | Compruebe `status` y `spay_neuter_certified`. |
| La consola envía un mensaje de error y el shell falla | 401 | El shell omite un encabezado que la consola había añadido | Copie el encabezado del fragmento de código de la consola |
| Las solicitudes fallan en ráfagas | 429 | La credencial ha superado su plazo de validez | Sigue las instrucciones de `Retry-After` ([límites de frecuencia](https://pvega62.github.io/software/es/docs/platform-api/rate-limits.md)) |

## Una llamada segura (secured call) también devuelve el error “401”

Los nombres de los encabezados indicados en `WWW-Authenticate` corresponden al esquema (scheme) requerido por la ruta.

```http
WWW-Authenticate: Bearer realm="bludhaven", error="invalid_token"
```

Hay cinco posibles razones para que se produzca esta respuesta:

- El encabezado falta. Un navegador o un proxy puede eliminarlo.
- La palabra “scheme” está incorrecta. `Authorization: Basic` no funciona correctamente con una ruta de tipo “bearer”.
- El token está falsificado o editado. La pasarela verifica una firma HMAC, por lo que solo pasa un token que ella haya acuñado.
- El token pasado fue `exp`. Se debe generar uno nuevo ([autenticación](https://pvega62.github.io/software/es/docs/platform-api/authentication.md)).
- La clave introducida está mal escrita, ya no se utiliza, o se ha enviado a una ruta que solo acepta un token. En ese caso, la respuesta es `ApiKey` y no `Bearer`.

No se produce un error 401 en las rutas abiertas (sin requisitos de autenticación); las rutas `GET /animals`, `GET /animals/{animalId}`, `POST /applicants`, `POST /sessions` y `POST /webhooks/test-dispatch` responden sin necesidad de credenciales.

## Una llamada segura devuelve un error 403

El gateway reconoció el token, pero la ruta requiere un alcance (scope) que el token no posee; la respuesta indica qué alcance falta.

```http
WWW-Authenticate: Bearer realm="bludhaven", error="insufficient_scope", scope="write:animals"
```

La entrada `type` indica que se necesita el alcance `https://api.bludhavenpets.com/errors/insufficient-scope`, mientras que `detail` describe explícitamente dicho alcance.

Hay dos posibles causas de este problema:

- Un token de credenciales de cliente ha solicitado un conjunto demasiado limitado. Vuelve a enviar la solicitud del token con el ámbito que indica el desafío.
- Cuando se trata de un “animal”, se devuelve un error 404.

La solución se aplica en el momento de la autorización. Reintentar con el mismo token devuelve el mismo resultado (`403`).

## Un animal devuelve el código de error 404

`GET /animals/{animalId}` recibe el identificador de entrada, que comienza con `pet_`. Un número de microchip devuelve `404`, al igual que un nombre y su variante en mayúsculas.

Envía primero el elemento `GET /animals?status=AVAILABLE` y copia el elemento `id` de la página. Esa acción confirma tanto la forma del identificador como la rama que alberga al animal.

## Un identificador de retención que funcionaba antes ahora devuelve un error 404

Dos objetivos pierden sus estados de retención por diseño.

| Objeto | ¿Por qué el identificador deja de funcionar? |
|---|---|
| Demostración en navegador | Una nueva carga de la página borra la tabla de retenciones de la pestaña. |
| Puerta de enlace de sandbox | El sistema de aislamiento recicla los datos almacenados en memoria y elimina las retenciones. |

Ninguno de los dos sistemas liberó al animal a través de la API; realiza una nueva solicitud de retención y continúa con el proceso. Considera el elemento `404` como un registro faltante, no como un animal ya liberado.

Un estado de retención en modo de producción sobrevive en ambos casos, ya que se almacena en un medio duradero.

## Una solicitud de retención falla con el código de error 422

La plataforma rechaza a un animal que no cumple los requisitos, incluso cuando no existe ninguna solicitud de retención activa.

- El animal almacena un estado distinto de `AVAILABLE`, como `MEDICAL_QUARANTINE`.
- El valor de `spay_neuter_certified` corresponde al valor de `false`, pero el código municipal bloquea la liberación del animal.
- La documentación sobre la rabia expiró antes del plazo de espera establecido.

Lea el registro del animal y muestre el valor `status` al asesor. Una entrada en la lista de espera es preferible a un intento de reenvío, ya que nada en la solicitud puede cambiar el resultado final.

## La demostración funciona correctamente, pero el entorno de pruebas (sandbox) rechaza la solicitud

El portal del entorno de pruebas aplica los requisitos de seguridad que la demostración realizada en el navegador ignora; esta discrepancia explica casi todas las diferencias entre ambos entornos.

Envíe un token generado por el portal a través de cualquier ruta que no esté entre las cinco disponibles. Puede generar el token utilizando las credenciales del cliente, o haga clic en “Conectar” para obtenerlo. Un string inventado devolverá el valor `401`, mientras que un token real devolverá el valor `403`.

## El portal responde con un código de error 404 para operaciones que están documentadas

Una implementación obsoleta es la causa del problema; confirme qué contrato fue cargado por el portal.

```bash
curl https://sandbox.bludhaven-pets.workers.dev/health
```

Una implementación actual devolverá los valores `operations: 24` y `secured: 19`. Cualquier valor inferior indica que el sistema está utilizando una versión antigua de los datos de respuesta; una nueva implementación resolverá este problema ([versióning](https://pvega62.github.io/software/es/docs/platform-api/versioning.md)).

## En caso de necesidad de escalada, envíe un correo electrónico a budbaker@bludhavenpets.com junto con cuatro valores clave

Escribe a **budbaker@bludhavenpets.com** indicando cuatro valores.

- El valor `X-Request-Id` que se encuentra en la respuesta fallida.
- La operación y el destino: producción o entorno de pruebas (sandbox).
- El estado y la URI `type`.
- Una marca de tiempo con la zona horaria correspondiente.

Soporte para rastros (traces) que identifican las llamadas sin que tengas que reproducirlas; un informe sin estos datos implica un costo adicional.

## Guías relacionadas

- [Errores y detalles del problema](https://pvega62.github.io/software/es/docs/platform-api/errors.md): los nueve tipos de errores y cómo intentar de nuevo en cada caso.
- [Autenticación y ámbitos de acceso](https://pvega62.github.io/software/es/docs/platform-api/authentication.md): cómo obtener un token de autenticación funcional.
- [Retenciones de solicitudes y concurrencia](https://pvega62.github.io/software/es/docs/platform-api/holds-and-concurrency.md): las reglas detrás de los códigos de respuesta 409 y 422 en casos de retención de solicitudes.
- [Solicitudes de prueba](https://pvega62.github.io/software/es/docs/platform-api/test-requests.md): qué requisitos se aplican a cada uno de los tres objetivos de prueba.
