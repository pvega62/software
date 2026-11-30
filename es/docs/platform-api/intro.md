# Introducción a la API de Blüdhaven Pets

> Descripción general de la API empresarial de Blüdhaven Pets, que abarca el registro de animales, los permisos veterinarios, el bloqueo de reservas de adopción y el inventario de las tiendas.

La API de Blüdhaven Pets (`api.bludhavenpets.com`) gestiona el registro de animales a través de varios canales, los permisos municipales obligatorios, los certificados de salud veterinaria, el bloqueo de reservas de adopción durante 30 minutos y el inventario en los puntos de venta al por menor.

## Arquitectura del sistema

Blüdhaven Pets conecta tres refugios físicos y instalaciones comerciales con un catálogo en línea de adopciones y suministros:
- **Harbor Branch** (`loc_harbor_04`) se encarga del procesamiento de admisiones, la observación en cuarentena, los procedimientos quirúrgicos y la recuperación postoperatoria.
- **Downtown Retail** (`loc_downtown_01`) gestiona las adopciones, el mostrador de suministros para minoristas, el centro de nutrición y las citas de aseo.
- **West End Shelter** (`loc_westend_08`) proporciona cuidado transitorio a largo plazo y recibe animales rescatados de organizaciones colaboradoras.

## Módulos disponibles

### [Referencia de API interactiva](https://pvega62.github.io/software/es/docs/platform-api/reference.md)
Explora los puntos finales (endpoints), inspecciona los esquemas representados por JSON y prueba solicitudes en tiempo real en la referencia de tres paneles de Scalar.

### [Modelo de dominio](https://pvega62.github.io/software/es/docs/platform-api/domain-model.md)
Inspeccionar los modelos de entidades principales, los registros veterinarios y los ciclos de vida de las máquinas de estado.`INTAKE` through `ADOPTED`), y las reglas inmutables.

### [Retenciones y concurrencia](https://pvega62.github.io/software/es/docs/platform-api/holds-and-concurrency.md)

Aprenda cómo la plataforma gestiona los bloqueos de reservas de 30 minutos y resuelve las situaciones de competencia (race conditions) entre los registradores de tiendas y los puntos de pago en línea (HTTP `409 Conflict`).

### [Tarifas y reembolsos](https://pvega62.github.io/software/es/docs/platform-api/fees-and-refunds.md)
Revisar los detalles de los costos en las solicitudes de adopción, el depósito de reserva no reembolsable y los plazos para obtener reembolsos.

### [Cumplimiento y licencias](https://pvega62.github.io/software/es/docs/platform-api/compliance-and-licensing.md)
Consultar los estándares ISO 11784/11785 para el microchipaje obligatorio, los períodos de observación contra la rabia y los planes de tarifas para la licencia de mascotas municipales.

### [Solicitudes de prueba](https://pvega62.github.io/software/es/docs/platform-api/test-requests.md)
Realizar llamadas en tiempo real desde la referencia interactiva de este sitio, utilizando el portal de pruebas o la demostración en navegador.

### [Autenticación y ámbitos de acceso](https://pvega62.github.io/software/es/docs/platform-api/authentication.md)
Aprobar la pantalla de consentimiento o generar un token utilizando `curl`, y luego leer los diez permisos (scopes) que puede tener ese token.

### [Detalles de errores y problemas](https://pvega62.github.io/software/es/docs/platform-api/errors.md)
Lea el documento RFC 9457 y luego analice los nueve tipos de errores que devuelve la plataforma.

### [Pagination](https://pvega62.github.io/software/es/docs/platform-api/pagination.md)
Navega página por página en el documento `GET /animals` y detente en la sección `has_more` en lugar de en un arreglo vacío.

### [Rate limits](https://pvega62.github.io/software/es/docs/platform-api/rate-limits.md)
Lee los datos de `Retry-After` a partir de `429` y retrocede sin causar problemas en el sistema.

### [Versioning](https://pvega62.github.io/software/es/docs/platform-api/versioning.md)
Separe la ruta del archivo (`/v1`) de la versión del contrato fechada, y determine qué cambios se incluyen en cada nueva versión.

### [Troubleshooting](https://pvega62.github.io/software/es/docs/platform-api/troubleshooting.md)
Asocie cada síntoma con su causa y con la solución correspondiente.

### [Webhooks y firmas](https://pvega62.github.io/software/es/docs/platform-api/webhooks.md)
Verifique las firmas en los eventos que envía la plataforma y pruebe las entregas utilizando el punto final de envío de pruebas (sandbox).

## Acceso a la API y entornos

| Entorno | URL base | Propósito |
|---|---|---|
| Puerta de enlace del entorno de pruebas (Sandbox) | `https://sandbox.bludhaven-pets.workers.dev` | Responde a cada solicitud con registros representativos y ejecuta el servidor de autorización OAuth 2.0. Las autorizaciones y los pagos son simulados; la suspensión de una solicitud se reinicia cuando el sistema se recicla. |
| Demostración para navegadores (Browser demo) | `/software/api-mock` | Permite explorar las funciones del servicio sin necesidad de cuenta. |
| Puerta de enlace de producción (Production Gateway) | `https://api.bludhavenpets.com/v1` | Sincronización en tiempo real de datos con los puntos de venta (POS) y gestión de solicitudes de adopción. Requiere credenciales contractuales. |

El menú desplegable del servidor muestra estos tres entornos en ese mismo orden; la puerta de enlace del entorno de pruebas aparece primero. La versión de producción exige credenciales contractuales.

### Grupos de puntos de acceso

- `animals`: Gestión de registros de solicitudes, evaluación de elegibilidad para adopción y carga de fotos.
- `adoptions`: Gestión de suspensiones temporales de solicitudes, liberación de dichas suspensiones, envío de solicitudes y reembolsos.
- `applicants`: Administración de cuentas de adoptantes y tokens de sesión.
- `retail`: Control del inventario de productos y pedidos de reabastecimiento.
- `veterinary`: Emisión de certificados de vacunación contra la rabia, certificación de esterilización y liberación de animales en cuarentena.
- La sección `webhooks` explica cómo se entregan los eventos firmados y cómo se envían las pruebas correspondientes. Los dos archivos relacionados con los eventos se encuentran en la sección `webhooks` del contrato, y la ruta de envío está especificada en `paths` para que la consola pueda realizar el envío.

### Autenticación

Cinco rutas no requieren ninguna medida de seguridad adicional.

- La sección `GET /animals` enumera los registros de entrada de datos.
- La sección `GET /animals/{animalId}` devuelve el perfil de un animal.
- La sección `POST /applicants` crea una nueva cuenta.
- La sección `POST /sessions` intercambia credenciales para obtener un token de sesión.
- La sección `POST /webhooks/test-dispatch` proporciona un ejemplo de entrega firmado para que el destinatario lo pueda probar.

El catálogo permanece público ya que los posibles adoptantes pueden navegar por él antes de registrarse. El proceso de registro y inicio de sesión también está abierto por la misma razón, dado que el solicitante aún no tiene cuenta. La ruta de envío se mantiene activa para que el destinatario pueda realizar pruebas antes de que se confirme la autenticación.

Todas las demás solicitudes siguen uno de los dos esquemas siguientes:

- El **token portador de OAuth 2.0** autoriza el acceso a los portales del personal y a las organizaciones asociadas dedicadas al rescate de animales. Haga clic en “Conectar” para aprobar la pantalla de consentimiento, o genere un token utilizando las credenciales del cliente. Este token define los permisos (scopes) que distinguen las operaciones de lectura de las de escritura, y restringe el acceso a las funciones veterinarias únicamente a profesionales autorizados.
- La **Clave API** autentica las comunicaciones entre servidores y los terminales de caja registradora (POS). Se debe enviar en el encabezado `X-API-Key`. Cada clave tiene un alcance específico; por ejemplo, una clave de caja registradora solo puede acceder a información sobre existencias de productos al por menor, y no a datos de otro tipo.

La puerta de enlace del entorno de pruebas (sandbox) verifica ambas credenciales: comprueba la firma, la fecha de vencimiento y el alcance (scope) del token, y también busca la clave correspondiente en su registro. Si una credencial falta o no es reconocida, se devuelve el valor `401`; si una credencial no tiene el alcance requerido por la ruta, se devuelve el valor `403`.

Para obtener credenciales de prueba o registrar una aplicación de socio de integración, póngase en contacto con **budbaker@bludhavenpets.com**.
