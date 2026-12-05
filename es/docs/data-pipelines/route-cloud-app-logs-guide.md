# Enruta registros de aplicaciones en la nube a una canalización

> Guía paso a paso: envía un registro JSON desde una aplicación en la nube a la API de ingesta de registros y verifica la ingesta.

Esta guía envía un registro JSON desde una aplicación en la nube a la API de ingesta de registros de Datadog. Después, sigues el evento en Log Explorer y lo enrutas a un destino.

## Verifica la ingesta antes de enrutar

Verifica primero la ruta de ingesta. Crea reglas de análisis o enruta datos a herramientas SIEM caras después de confirmar que llegan los eventos.
Este flujo de trabajo confirma tres cosas:
1. Tu clave de API de Datadog se autentica.
2. La API de ingesta de registros acepta tu matriz JSON.
3. El evento aparece en Log Explorer.

## Antes de comenzar

Asegúrese de tener lo siguiente:
- **Una clave de API de Datadog** con permisos de ingesta de registros. La encontrarás en **Configuración de la organización** → **Claves de API**.
- **La dirección de tu sitio** de Datadog, por ejemplo `datadoghq.com` o `ap2.datadoghq.com`.
- **Acceso a un terminal** para ejecutar `curl`, o **Postman**.

## Descripción general del proceso de ingesta

**Diagrama**

```mermaid
flowchart LR
    A["Aplicación en la nube"] -->|JSON Registro| B["API de ingestión de registros"]
    B --> C{"Tubería de registros"}
    C -->|estado:ERROR| D["Explorador de registros"]
    C -->|Sin coincidencias| E["Índice predeterminado"]
```

**ASCII**

```text title="ASCII diagrama"
  [Cloud App]
       |
       | JSON Log
       v
  [Log Ingestion API]
       |
       v
{ Log Pipeline }
       |
       +-----------------------+
       |                       |
       v status:ERROR          v No Match
+-----------------------+    +-----------------------+
|     Log Explorer      |    |    Default Index      |
+-----------------------+    +-----------------------+
```

## 1. Crea o selecciona un índice

1. Ve a **Registros** > **Configuración** > **Índices**.
2. Selecciona **Añadir índice** o elige el índice que almacena los registros de tu aplicación en la nube.
3. Asigna al índice el nombre `app-logs`.
4. Define el periodo de retención que exige tu política de cumplimiento.

## 2. Crea un evento de registro de ejemplo

Simula un registro de aplicación en la nube guardando la siguiente matriz como `app-log.json`.

```json title="app-log.json"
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
Usa el formato 8601 de la Organización Internacional de Normalización (ISO) para el Tiempo Universal Coordinado (UTC) en `timestamp`. Datadog alinea la línea de tiempo de los registros en Log Explorer con este valor. Los registros sin marca de tiempo usan la hora de ingesta.
:::

## 3. Envía el evento de registro

Usa `curl` para enviar el registro tal como lo hace la aplicación.

```bash title="cURL"
export DD_API_KEY="your_datadog_api_key_here"
export DD_SITE="datadoghq.com"

curl -X POST "https://http-intake.logs.$DD_SITE/api/v2/logs" \
  -H "DD-API-KEY: $DD_API_KEY" \
  -H "Content-Type: application/json" \
  -d @app-log.json
```

### Respuesta esperada

```json title="Respuesta"
{}
```

Una respuesta `202 Accepted` con un cuerpo JSON vacío significa que la API de ingesta de registros aceptó la carga útil.

## 4. Verifica tu registro en Log Explorer

1. Abre **Log Explorer**.
2. Filtra por `service:payment-gateway`.
3. Selecciona **Live Tail**.

El evento aparece en unos segundos:

```text title="Salida de cola en tiempo real"
[ERROR] 2025-11-15T08:30:00Z service=payment-gateway msg="Transaction failed..."
```

## 5. Enruta los registros a un destino

Crea una canalización que coincida con los eventos de error:

1. Ve a **Registros** > **Configuración** > **Canalizaciones**.
2. Selecciona **Nueva canalización**.
3. Define la consulta de filtro como `status:ERROR`.
4. Asigna a la canalización el nombre `error-routing`.
5. Selecciona **Guardar**.

Envía la misma solicitud otra vez. La canalización coincide con el evento, así que puedes actuar sobre él.

- Archiva los registros coincidentes abriendo **Registros** > **Configuración** > **Archivos** y creando un archivo `s3-archive` que apunte a tu bucket de S3.
- Configura alertas para los registros coincidentes creando un monitor de registros con la consulta `status:ERROR` y enruta las notificaciones a un canal de Slack.

## 6. Mejora la canalización

Añade procesadores a la canalización cuando el flujo funcione:
- **Remapper** mueve `customer_id` a un atributo que admite facetas y filtros sin problemas.
- **Grok Parser** extrae códigos de error o ID de transacción de las cadenas `message` sin procesar.
- **Lookup Processor** añade una etiqueta `team_owner` a partir del nombre de `service`.
- **Sensitive Data Scanner** enmascara `customer_id` cuando contiene información de identificación personal (PII).

## Solución de problemas

| Problema / Código de estado | Causa posible / Solución |
| :--- | :--- |
| `401 Unauthorized` | Añade el encabezado `DD-API-KEY`. |
| `403 Forbidden` | Verifica que la clave de API tenga permisos de ingesta de registros. |
| `400 Bad Request` | Verifica la sintaxis JSON y envía la carga útil como una matriz JSON. |
| `413 Payload Too Large` | Divide el lote o comprime la carga útil con `Content-Encoding: gzip`. |
| `Log not in Log Explorer` | Comprueba si hay un filtro de canalización que excluya el evento y después revisa el filtro del índice. |
| `Timestamp out of order` | Envía marcas de tiempo ISO 8601 en UTC, por ejemplo `2025-11-15T08:30:00Z`, dentro de las 18 horas posteriores al evento. |

## Pasos siguientes

- [API de ingestión de registros de actividad](https://pvega62.github.io/software/es/docs/data-pipelines/api-ingest-stream.md)
- [Flujos de eventos y pipelines de observabilidad](https://pvega62.github.io/software/es/docs/data-pipelines/concept-observability-pipelines.md)
- [Descripción general de la observabilidad paralela](https://pvega62.github.io/software/es/docs/data-pipelines/before-you-begin.md)
- [Crea un servidor de simulación (mock server) en Postman](https://pvega62.github.io/software/es/docs/data-pipelines/creating-postman-mock-server.md)
- Prueba a enviar distintos tipos de registro, como registros de máquinas virtuales, registros de contenedores y eventos de API.
