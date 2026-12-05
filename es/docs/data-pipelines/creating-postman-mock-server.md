# Crear un servidor de simulación de Postman

> Configura un servidor de simulación de Postman para simular la API de ingesta de registros de Datadog. Prueba formatos de solicitud y flujos de trabajo de canalizaciones sin enviar datos reales.

Usa los archivos de ejemplo de Postman incluidos para simular localmente la API de ingesta de registros de Datadog. Comprueba formatos de solicitud y respuestas de error, y ejecuta los ejemplos prácticos sin enviar datos a una cuenta de Datadog activa.

## Requisitos previos

- **[Postman](https://www.postman.com/downloads/)** (versión de escritorio o web).
- Los archivos JSON incluidos en este proyecto. Descarga cada uno antes de empezar:

  | Archivo | Finalidad |
  |---|---|
  | [`DataPipeline-Environment.json`](pathname:///software/downloads/mock-postman-json/DataPipeline-Environment.json) | Define variables reutilizables: `dd_site`, `mock_base_url` y `dd_api_key`. |
  | [`DataPipeline-postman-collection.json`](pathname:///software/downloads/mock-postman-json/DataPipeline-postman-collection.json) | Envía solicitudes reales a la API de ingesta de registros de Datadog (`/api/v2/logs`). |
  | [`DataPipeline-MockServer-Collection.json`](pathname:///software/downloads/mock-postman-json/DataPipeline-MockServer-Collection.json) | Configura respuestas simuladas para los mismos puntos finales mediante un servidor de simulación de Postman. |

Consulta los mismos archivos en el [repositorio de software en GitHub](https://github.com/pvega62/software/tree/main/downloads/mock-postman-json).

## 1. Importa los archivos en Postman

1. Abre Postman y selecciona **Importar**.
2. Selecciona los tres archivos JSON descargados a la vez.
3. En el selector de entorno de la barra de herramientas, selecciona **Data Pipeline Environment**.

Después de la importación, Postman muestra tres elementos:

- **Data Pipeline Documentation Project** envía las solicitudes reales.
- **Data Pipeline Mock Server Collection** define las respuestas simuladas guardadas.
- **Data Pipeline Environment** proporciona las variables que ambas colecciones comparten.

## 2. Crea el servidor de simulación

1. En la barra lateral de Postman, abre el menú de añadir y elige **Mock Server**.
2. Selecciona **Existing collection**.
3. En **Collection**, selecciona **Data Pipeline Mock Server Collection**. En **Environment**, selecciona **Data Pipeline Environment**.
4. Selecciona **Deploy**.
5. Copia la dirección del servidor de simulación desde el banco de trabajo.

Postman genera una dirección única para el servidor de simulación, por ejemplo:
`https://a12b34cd-1234-5678.mock.pstmn.io` punto final

## 3. Actualiza la variable de entorno

1. Ve a **Environments** y abre **Data Pipeline Environment**.
2. Localiza la variable `mock_base_url`.
3. Sustituye el marcador de posición por la dirección que copiaste:

```text title="mock_base_url"
# Before
https://mock-server-url-from-postman.io

# After
https://a12b34cd-1234-5678.mock.pstmn.io
```

4. Selecciona **Guardar** para conservar el cambio.

## 4. Envía tu primera solicitud simulada

1. Abre **POST /api/v2/logs** en **Data Pipeline Mock Server Collection**.
2. Confirma que el selector de entorno muestra **Data Pipeline Environment**.
3. Selecciona **Enviar**.

El servidor de simulación devuelve una respuesta `202 Accepted` simulada y reproduce el cuerpo de ejemplo guardado:

```json title="Respuesta: 202 Aceptada"
{
  "status": "accepted",
  "message": "Log event received by mock server."
}
```

La API real de ingesta de registros de Datadog devuelve `202 Accepted` con un objeto JSON vacío (`{}`). La colección de simulación devuelve un objeto legible para que confirmes que el servidor de simulación recibió la solicitud.

## 5. Prueba una respuesta de error

Datadog rechaza un evento que omite el campo obligatorio `message`. Para reproducir ese rechazo, elimina el campo `message` del cuerpo de la solicitud y selecciona **Enviar** otra vez. Postman puntúa el cuerpo frente a todos los ejemplos guardados y devuelve el ejemplo `400`:

```json title="Respuesta: 400 Solicitud incorrecta"
{
  "errors": [
    {
      "detail": "Malformed payload: the 'message' field is required",
      "status": "400",
      "title": "Bad Request"
    }
  ]
}
```

Para devolver un ejemplo concreto independientemente del cuerpo, añade un encabezado `x-mock-response-code` con el código de estado que quieras, por ejemplo `400`.

El servidor de simulación reproduce un ejemplo guardado y nunca valida credenciales, así que no tiene ninguna respuesta `401` que devolver. Para probar una clave de API ausente, elimina el encabezado `DD-API-KEY` y envía **POST /api/v2/logs** desde **Data Pipeline Documentation Project**. La página de la [API de ingesta de registros](https://pvega62.github.io/software/es/docs/data-pipelines/api-ingest-stream.md) enumera la respuesta de cada código de error.

## 6. Alterna entre pruebas reales y simuladas

Ambas colecciones usan el mismo archivo de entorno. Para alternar entre pruebas
reales y simuladas, cambia la colección que usas:

| Objetivo | Colección | Variable de dirección base |
|---|---|---|
| Probar con el Datadog real | `DataPipeline-postman-collection.json` | `{{dd_site}}` → `datadoghq.com` |
| Probar en local o sin conexión | `DataPipeline-MockServer-Collection.json` | `{{mock_base_url}}` → tu dirección de simulación |

Define `dd_api_key` en el entorno antes de enviar una solicitud real. Este enfoque verifica los formatos de solicitud y de respuesta antes de que envíes datos a tu cuenta de Datadog.

## Visualizar el flujo de la solicitud

**Diagrama**

```mermaid
sequenceDiagram
    participant Dev as Postman (Usuario)
    participant Mock as Servidor de prueba de Postman
    participant Resp as Respuesta de prueba

    Dev->>Mock: POST /api/v2/logs
    Note right of Dev: Encabezados: DD-API-KEY, Content-Type
    Note right of Dev: Cuerpo: JSON matriz de registros
    Mock-->>Resp: Evaluate against saved examples
    Resp-->>Dev: Return 202 Accepted or 400/401 error
```

**ASCII**

```text title="ASCII diagrama"
+-----------------------+                       +-----------------------+
|        Postman        |   POST /api/v2/logs   |      Mock Server      |
|       (Client)        | --------------------> |                       |
|                       |                       |  Evaluate request     |
|   - DD-API-KEY header |                       |  against examples     |
|   - JSON log body     | <-------------------- |                       |
|                       |   202 / 400 / 401     |                       |
+-----------------------+                       +-----------------------+
```

## Verificación antes del tráfico real

Esta configuración del servidor de simulación muestra el mismo patrón de verificación que
usas al desarrollar o documentar una integración de API real:

- **Verifica la estructura de la solicitud** y los encabezados obligatorios (`DD-API-KEY`, `Content-Type`) antes de enviar tráfico real.
- **Confirma que las cargas útiles JSON** coinciden con el esquema esperado: una matriz de objetos de registro, cada uno con un campo `message`.
- **Prueba el tratamiento de errores** (`400`, `401`, `429`) sin consumir cuota de API ni ensuciar un índice de registros de producción.
- **Desarrolla y verifica ejemplos de documentación** contra un punto final estable y reproducible.

El mismo patrón se aplica cuando documentas el **kit de desarrollo de software (SDK) de Galileo**. Pruebas las
funciones instrumentadas en un flujo de registros `dev` antes de promoverlas a `production`, y así confirmas que configuras
bien las métricas de evaluación antes de que fluya el tráfico real de usuarios.

## Pasos siguientes

- [API de ingestión de registros de actividad](https://pvega62.github.io/software/es/docs/data-pipelines/api-ingest-stream.md)
- [Enrutar los registros de la aplicación en la nube hacia un proceso de análisis](https://pvega62.github.io/software/es/docs/data-pipelines/route-cloud-app-logs-guide.md)
- [Descripción general de la observabilidad paralela](https://pvega62.github.io/software/es/docs/data-pipelines/before-you-begin.md)
- [Flujos de eventos y pipelines de observabilidad](https://pvega62.github.io/software/es/docs/data-pipelines/concept-observability-pipelines.md)
