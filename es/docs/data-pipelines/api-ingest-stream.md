# Ingestión de eventos mediante la API de Ingestión de Registros de Datadog

> Referencia de la API para enviar datos de registros y eventos a Datadog con el fin de su procesamiento, enrutamiento y entrega posterior.

Este punto final admite la ingestión de cargas de datos estructurados y semiestructurados a gran velocidad y en tiempo real.

Acciones soportadas por esta API:
Consulte las claves de la API y de la aplicación de Datadog (JSON) para administrar las credenciales.

## Antes de comenzar

- Envía registros directamente desde aplicaciones en la nube sin necesidad de instalar el Agente de Datadog.
- Aplicar procesadores de canalización (pipeline processors), como Grok Parser, Remapper y Lookup Processor, a los datos que ingresan.
- Dirige los registros de ruta a índices, archivos o destinos de alertas según su contenido.
- Reduzca el costo de indexación combinando este punto final (endpoint) con reglas de muestreo y filtrado.

:::note
Consulte [La API de Datadog y las claves de aplicación](https://docs.datadoghq.com/es/account_management/api-app-keys/) para administrar las credenciales.
:::

## Antes de comenzar

Asegúrese de tener lo siguiente:

- Una **clave de la API de Datadog** con permisos para la ingesta de registros. Puede encontrarla en **Ajustes de la Organización** → **Claves de la API**.
- La **dirección de su sitio web de Datadog**: Esta dirección varía según la región.

| Región | Dirección del sitio |
  |---|---|
| EE. UU. Este | `datadoghq.com` |
| US3 Oeste | `us3.datadoghq.com` |
| US5 Central | `us5.datadoghq.com` |
| UE | `datadoghq.eu` |
| AP1 Japón | `ap1.datadoghq.com` |
| AP2 Australia | `ap2.datadoghq.com` |

- Se debe tener instalado `curl` o Postman.
- Los datos de registro deben estar formateados según los requisitos de JSON.

## Descripción general del proceso de ingesta

**Diagrama**

```mermaid
flowchart LR
    A["Aplicación en la nube<br/>o microservicio"] -->|POST /api/v2/logs| B["API de ingestión de registros Datadog<br/>"]
    B --> C["Tubería de registros<br/>• Analizador Grok<br/>• Remapeador<br/>• Procesador de consultas"]
    C --> D["Motor de enrutamiento<br/>• Filtros<br/>• Índices<br/>• Reglas de muestreo"]
    D --> E{{"Destinos<br/>Explorador de registros · S3 · SIEM · Alertas"}}
```

**ASCII**

```text title="ASCII diagrama"
 [Cloud App]      POST /api/v2/logs     [Datadog Log]
 [or Microservice] -------------------> [Ingestion API]
                                               |
                                               v
                                        [Log Pipeline]
                                       (Grok, Remap,
                                           Lookup)
                                               |
                                               v
                                        [Routing Engine]
                                       (Filters, Indexes,
                                             Rules)
                                               |
                                               v
                                        { Destinations }
                                       (Explorer, S3,
                                        SIEM, Alerts)
```

## Punto final de ingesta

POST `https://http-intake.logs.{dd_site}/api/v2/logs`

Reemplace `{dd_site}` con la dirección del sitio de su región, por ejemplo `datadoghq.com` o `ap2.datadoghq.com`.

### Encabezados de solicitud

| Encabezado | Valor | Obligatorio | Descripción |
|---|---|---|---|
| `DD-API-KEY` | `<your_api_key>` | Sí | Clave de API de Datadog |
| `Content-Type` | `application/json` | Sí | Formato del contenido de la solicitud |
| `Content-Encoding` | `gzip` | Opcional | Formato comprimido del contenido de la solicitud. Datadog lo recomienda para lotes de grandes volúmenes. |

### Cuerpo de la solicitud

El cuerpo de la solicitud es un arreglo de uno o más objetos de registro. Cada objeto de registro incluye los siguientes campos:

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `message` | cadena de texto | Sí | Cuerpo del mensaje de registro |
| `ddsource` | cadena_de_caracteres | Recomendado | El nombre de la integración de la tecnología de la que proviene el registro, como `python` o `nginx` |
| `ddtags` | cadena de texto | Opcional | Etiquetas separadas por comas, como `env:prod,team:payments` |
| `hostname` | cadena de texto | Opcional | Nombre del servidor que generó el registro |
| `service` | cadena de texto | Recomendado | Nombre de la aplicación o servicio |
| `status` | cadena de texto | Recomendado | La gravedad del evento de registro, como `info` o `ERROR` |
| `timestamp` | cadena de texto | Opcional | La hora del evento, como `2025-11-15T08:30:00Z`. Consulte la nota sobre el formato de la marca de tiempo. |

:::note
Es necesario incluir `message`. Datadog utiliza `service`, `ddsource` y `ddtags` para filtrar, organizar y comparar los registros. Los demás campos son optativos.
:::

### Ejemplo de contenido de solicitud

```json title="Carga útil: registro individual"
[
  {
    "message": "Transaction failed: Gateway timeout",
    "ddsource": "java",
    "ddtags": "env:prod,region:us-east-1",
    "hostname": "payments-host-01",
    "service": "payment-gateway",
    "status": "ERROR",
    "timestamp": "2025-11-15T08:30:00Z",
    "transaction_id": "txn_998877",
    "customer_id": "cus_554433"
  }
]
```

:::note
Utilice el formato UTC (Coordinated Universal Time) de la Organización Internacional de Normalización (ISO) para `timestamp`. Datadog alinea la línea temporal de los registros según este valor. Los registros sin marca de tiempo utilizan la hora de ingesta. Datadog acepta marcas de tiempo de hasta 18 horas atrás.
:::

### Ejemplo de solicitud en cURL

```bash title="cURL"
export DD_API_KEY="your_datadog_api_key_here"
export DD_SITE="datadoghq.com"

curl -X POST "https://http-intake.logs.$DD_SITE/api/v2/logs" \
  -H "DD-API-KEY: $DD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '[
    {
      "message": "Transaction failed: Gateway timeout",
      "ddsource": "java",
      "ddtags": "env:prod,region:us-east-1",
      "hostname": "payments-host-01",
      "service": "payment-gateway",
      "status": "ERROR",
      "transaction_id": "txn_998877"
    }
  ]'
```

## Códigos de respuesta

| Código | Estado | Descripción |
|---|---|---|
| `202` | Aceptado | El contenido del payload fue aceptado y puesto en cola para indexación. |
| `400` | Solicitud incorrecta | Error de formato o validación. |
| `401` | No autorizado | Falta el encabezado `DD-API-KEY`. |
| `403` | Prohibido | La clave API es inválida o no cuenta con permisos para la ingesta de registros. |
| `408` | Tiempo de espera de solicitud agotado | La solicitud expiró. Intente de nuevo después de un breve retraso. |
| `413` | Tamaño del payload excesivo | El tamaño del payload supera los 5 MB. |
| `429` | Demasiadas solicitudes | El cliente ha superado el límite de frecuencia de solicitudes. |
| `500` | Error interno del servidor | Datadog ha detectado un problema inesperado. Intente de nuevo después de un breve retraso. |
| `503` | Servicio no disponible | Datadog está al máximo de su capacidad. Intente de nuevo después de un breve retraso. |

### Se han aceptado 202 solicitudes

Una respuesta del tipo `202 Accepted` confirma que Datadog ha recibido el contenido del payload. El cuerpo de la respuesta contiene un objeto JSON vacío; los eventos de registro aparecerán en el Log Explorer en pocos segundos.

```http title="Respuesta: 202 Acceptado"
HTTP/1.1 202 Accepted
Content-Type: application/json
```

```json title="Cuerpo de la respuesta: 202 Acceptado"
{}
```

### 400: Solicitud incorrecta

Datadog devuelve este código cuando el contenido del payload no cumple con los requisitos de validación:

- 401: No autorizado y 403: Prohibido
- El contenido del payload omite el campo requerido `message`.
- 413: Tamaño del payload excesivo

```json title="Respuesta: 400 Solicitud incorrecta"
{
  "errors": [
    {
      "detail": "Invalid JSON",
      "status": "400",
      "title": "Bad Request"
    }
  ]
}
```

### Datadog devuelve este código cuando el tamaño del payload supera los 5 MB

Datadog devuelve `401 Unauthorized` cuando el encabezado `DD-API-KEY` falta. Datadog devuelve `403 Forbidden` cuando la clave de la API no pasa la validación o carece de permisos para la ingesta de registros.

```json title="Respuesta: 403 Prohibido"
{
  "errors": [
    {
      "detail": "Forbidden",
      "status": "403",
      "title": "Forbidden"
    }
  ]
}
```

### Ha enviado demasiadas solicitudes. Envíe menos solicitudes o agrupe los datos de registro en un único payload

Otros errores que se pueden intentar resolver nuevamente.

```json title="Respuesta: 413 Carga útil demasiado grande"
{
  "errors": [
    {
      "detail": "Payload too large",
      "status": "413",
      "title": "Payload Too Large"
    }
  ]
}
```

### Demasiadas solicitudes

Has enviado demasiadas solicitudes. Envía menos, o agrupa los objetos de registro en un único conjunto de datos (array).

### Otros errores que pueden ser intentados de nuevo

Datadog también devuelve los valores `408 Request Timeout`, `500 Internal Server Error` y `503 Service Unavailable` en caso de fallos transitorios. Intente enviar la solicitud nuevamente con un método de reintentos exponencial (exponential backoff). Envíe lotes más pequeños si el problema `408 Request Timeout` persiste.

## Agrupación de eventos de registro

**Límites:**

```json title="Carga útil: registros agrupados"
[
  {
    "message": "User login succeeded",
    "service": "auth-service",
    "ddsource": "python",
    "ddtags": "env:prod",
    "status": "INFO"
  },
  {
    "message": "Transaction failed: Gateway timeout",
    "service": "payment-gateway",
    "ddsource": "python",
    "ddtags": "env:prod",
    "status": "ERROR",
    "transaction_id": "txn_998877"
  }
]
```

Casos de uso comunes:

- Solución de problemas:
- **Siguientes pasos:**
- Entradas del array: **1,000** objetos de registro (log objects).

## Casos de uso comunes

- Ingestión de registros (logs) provenientes de microservicios sin necesidad de implementar el Agente de Datadog.
- Envío de eventos estructurados JSON desde funciones sin servidor (serverless functions), como Amazon Web Services (AWS) Lambda o Google Cloud Run.
- Telemetría en tiempo real proveniente de dispositivos IoT o servicios de edge computing.
- Enrutamiento de eventos hacia sistemas de información de seguridad y gestión de eventos (SIEM), al almacenamiento en la nube (S3), o destinos de notificación a través de pipelines de registro (Log Pipelines).
- Envío de registros desde pipelines de integración continua (CI) y entrega continua (CD), o desde scripts de despliegue.

## Solución de problemas

| Problema | Causa probable | Solución |
|---|---|---|
| `401 Unauthorized` | Clave API incorrecta o faltante | Verifique en `DD_API_KEY` en **Ajustes de la Organización** → **Claves API** |
| `400 Bad Request` | Formato incorrecto JSON | Compruebe con `jq . payload.json` antes de enviar. |
| Desactivar la opción de inicio de sesión en el explorador | Usar un filtro en el pipeline para excluir los registros de actividad. | Limpiar todos los filtros. A continuación, verificar las reglas de enrutamiento del índice. |
| La marca de tiempo está fuera de orden. | El formato no es UTC ni ISO 8601, o es anterior a las 18 horas. | Utilice el formato `"2025-11-15T08:30:00Z"`. Envíe los registros dentro de las 18 horas posteriores al evento. |
| `429 Too Many Requests` | Se ha excedido el límite de velocidad de solicitud (rate limit). | Procesar los objetos de registro en lotes para formar un único payload en formato array. |

## Pasos siguientes

- [Enrutar los registros de la aplicación en la nube hacia un proceso de análisis](https://pvega62.github.io/software/es/docs/data-pipelines/route-cloud-app-logs-guide.md)
- [Crea un servidor de simulación (mock server) en Postman](https://pvega62.github.io/software/es/docs/data-pipelines/creating-postman-mock-server.md)
- [Descripción general de la observabilidad paralela](https://pvega62.github.io/software/es/docs/data-pipelines/before-you-begin.md)
- [Flujos de eventos y pipelines de observabilidad](https://pvega62.github.io/software/es/docs/data-pipelines/concept-observability-pipelines.md)
- [Referencia de la API de Ingestión de Logs de Datadog](https://docs.datadoghq.com/api/latest/logs/)
- [Procesadores de la cadena de procesamiento de registros](https://docs.datadoghq.com/es/logs/log_configuration/processors/)
