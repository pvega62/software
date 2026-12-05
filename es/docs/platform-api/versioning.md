# Política de control de versiones y cambios

> La ruta ‘v1’ corresponde a la versión del contrato con fecha; dichas versiones se lanzan sin previo aviso. Se describen también las cuatro reglas que evitan que los clientes se vean afectados por errores.

Dos números proporcionan información sobre esta API; cada uno responde a una pregunta específica.

| Número | Valor | Descripción |
|---|---|---|
| Ruta principal | `/v1` | “¿A qué generación del contrato corresponde la URL?” |
| Versión del contrato | `2026.11.0` | “¿Qué revisión de esa generación está siendo leída por el cliente?” |

La ruta cambia únicamente cuando ocurre un error en una solicitud o respuesta. La versión del contrato se actualiza con cada lanzamiento, y la mayoría de estos lanzamientos son de tipo aditivo (es decir, incorporan nuevas funcionalidades sin modificar las existentes).

## ¿Qué se lanza sin una nueva versión principal?

Estos cambios quedan dentro de la zona indicada por `v1` y llegan a clientes que nunca consultan el registro de cambios.

| Cambio | Impacto en el cliente |
|---|---|
| Nueva interfaz de usuario | Ninguno |
| Nuevo campo de solicitud opcional | Ninguno |
| Nuevo campo de respuesta | Ninguno, si el cliente ignora claves desconocidas |
| Nuevo error `type` URI | Ninguno, si el cliente sigue un camino conocido y recurre a una solución alternativa |
| Nuevo parámetro de consulta con valor predeterminado | Ninguno |

## ¿Qué necesita `/v2`?

| Cambio | ¿Por qué falla el sistema? |
|---|---|
| Eliminar o renombrar un campo | El usuario pierde los datos que ya ha almacenado |
| Hacer que un campo opcional sea obligatorio | Las solicitudes que antes funcionaban comienzan a fallar |
| Reducir el tipo de dato | El analizador rechaza los datos que antes aceptaba |
| Agregar un valor a un enumérito que el cliente utiliza de forma exhaustiva | El cliente intenta acceder a información que nunca ha generado |
| Cambiar el código de estado para el mismo resultado | La lógica de reintentos se activa en un camino incorrecto |
| Modificar la ruta de acceso | Todos los enlaces almacenados quedan inutilizados |

La fila con la enumeración es la que los equipos suelen olvidar. Un cliente que escriba “`switch (status)`” en lugar de los seis valores “`AnimalStatus`” y añada un séptimo valor arruina todo el día; cuando la plataforma introduzca un nuevo estado, deberíamos hacer que la rama “`default`” se comporte de manera normal, en lugar de generar una excepción.

## Cuatro reglas para un cliente fiable y duradero

1. **Gestiona los códigos de estado desconocidos**: Registra el error, muestra un mensaje genérico de fallo y continúa funcionando.
2. Se debe tomar la decisión de bifurcación en `type`, no en `detail`. El URI del error es un identificador estable ([Detalles de errores y problemas](https://pvega62.github.io/software/es/docs/platform-api/errors.md)).
3. **Gestionar un código de estado desconocido.** Registrarlo, mostrar un mensaje de error genérico y continuar ejecutando el proceso.
4. **Incluya la versión del contrato en su conjunto de pruebas.** De esta manera, las diferencias entre las versiones se mostrarán como fallos de prueba en lugar de como informes de los clientes.

La aplicación de la regla cuatro implica el gasto de una línea de código en un proceso de integración continua (CI). Se debe descargar el contrato y comparar el valor indicado en `info.version` con el valor fijado; si hay discrepancias, el proceso de compilación debe fallar. Posteriormente, alguien revisará intencionalmente las diferencias entre los dos valores.

## Descontinuaciones

Un campo programado para su eliminación seguirá funcionando durante el período anunciado. La plataforma publica la fecha de finalización de su uso en el portal para desarrolladores antes de que dicho período comience.

Este contrato no contiene ningún encabezado de respuesta de tipo `Deprecation` o `Sunset` en la actualidad. Planifique el registro de cambios (changelog) en lugar de utilizar tales encabezados, y suscríbase a las notas de lanzamiento en la dirección `https://developers.bludhavenpets.com`.

La eliminación de algún elemento solo se realiza en momentos de cambios significativos en el diseño del sistema. Un campo marcado como “obsoleto” dentro de `v1` seguirá funcionando hasta que se lance la nueva versión (`v2`).

## Comprobar la etapa de generación a la que has llegado

La puerta de enlace del entorno de pruebas (sandbox) informa sobre el contrato al que sirve.

```bash
curl https://sandbox.bludhaven-pets.workers.dev/health
```

```json
{
  "status": "ok",
  "contract": "static/openapi/bludhaven-pets.yaml",
  "operations": 24,
  "secured": 19,
  "live_holds": 0
}
```

Un cuerpo que enumera 24 operaciones describe la generación actual; un número reducido indica que la implementación está desactualizada, lo cual es lo primero que se debe verificar cuando una operación documentada devuelve el valor `404`.

## Guías relacionadas

- [Detalles de errores y problemas](https://pvega62.github.io/software/es/docs/platform-api/errors.md): los URI estables `type` en los que se basan las ramas del cliente.
- [Solicitudes de prueba](https://pvega62.github.io/software/es/docs/platform-api/test-requests.md): los tres destinos y la versión del contrato que cada una de ellas sirve.
- [Referencia interactiva de la API](https://pvega62.github.io/software/es/docs/platform-api/reference.md): lee la información actual `info.version` en la consola.
