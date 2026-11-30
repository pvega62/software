# Referencia de API interactiva

> Explora y prueba el contrato OpenAPI 3.1 de Blüdhaven Pets en la referencia de tres paneles de Scalar.

La plataforma Blüdhaven Pets publica un contrato OpenAPI 3.1 que abarca el ingreso de animales, la licencia municipal, los permisos veterinarios, las solicitudes de adopción y el inventario de tiendas. Envía solicitudes desde la consola que se encuentra a continuación. Abre la referencia independiente para una visualización en toda la pantalla.

## Elegir un servidor

Se asigna una etiqueta escalar a cada servidor según su dirección. El selector muestra tres URL.

La primera entrada es `https://sandbox.bludhaven-pets.workers.dev`. Encabeza la lista y se refiere a las rutas públicas, que aceptan llamadas anónimas. Las rutas seguras requieren una credencial del servidor de autorización del entorno de pruebas (sandbox).

La segunda entrada termina con `/software/api-mock` y ejecuta la demostración del navegador. Las solicitudes se procesan directamente dentro de la página sin necesidad de credenciales. La página carga la tabla de respuesta de la demostración la primera vez que se visita; se deben considerar los registros publicados, no el estado en tiempo real. Además, la demostración ignora parámetros de consulta como `limit`.

La tercera entrada es `https://api.bludhavenpets.com/v1`. Se refiere a la puerta de enlace de producción (production gateway), que requiere credenciales contratados.

La barra lateral incluye un botón de **“Open API Client”**. Este botón envía el contrato correspondiente a la aplicación cliente de Scalar. Dicha aplicación luego descarga el archivo de especificaciones. El proceso de importación se realiza en el sitio web desplegado; no es posible acceder a ese archivo desde una vista previa en localhost ni desde una dirección de red local.

## ¿A dónde ir a continuación?

- [Pedidos de prueba](https://pvega62.github.io/software/es/docs/platform-api/test-requests.md): Envía solicitudes desde esta consola y luego valida el contrato localmente.
- [Autenticación y ámbitos de acceso](https://pvega62.github.io/software/es/docs/platform-api/authentication.md): El intercambio de datos, las claves de la API y el catálogo de ámbitos de acceso.
- [Solución de problemas](https://pvega62.github.io/software/es/docs/platform-api/troubleshooting.md): Síntomas, estado del problema, causa y solución.
