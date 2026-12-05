# Antes de comenzar con la observabilidad en entornos cloud y AI paralelos

> Requisitos previos, herramientas y contexto para trabajar con los flujos de registros de Datadog y el modelo de lenguaje grande (LLM) de Galileo.

Prepare las herramientas necesarias para el trabajo con los flujos de registros y la observabilidad: Configure la ingesta de registros en Datadog y haga el seguimiento de las llamadas a modelos de lenguaje grande en Galileo. Puede utilizar ambos herramientas.

## Flujos de trabajo cubiertos

Siga las instrucciones en el orden recomendado:

1. **Herramientas necesarias:**

   - Credenciales requeridos:

2. **Rastreo y evaluación de modelos LLM con Galileo**

   - Agregar Galileo a los servicios de IA. Capturar rastros de llamadas y intervalos de tiempo („call traces“ y „spans“).

Siga la documentación en el orden recomendado:

1. **[Flujos de eventos y pipelines de observabilidad](https://pvega62.github.io/software/es/docs/data-pipelines/concept-observability-pipelines.md)**. Explora la arquitectura conceptual y cómo funcionan conjuntamente Datadog y Galileo.
2. **[Envía eventos utilizando la API de ingestión de registros de Datadog](https://pvega62.github.io/software/es/docs/data-pipelines/api-ingest-stream.md)**. Conoce los parámetros del punto final de conexión, el proceso de autenticación y los esquemas de datos que se envían.
3. **[Enrutar los registros de la aplicación en la nube hacia un proceso de análisis](https://pvega62.github.io/software/es/docs/data-pipelines/route-cloud-app-logs-guide.md)**. Siga una guía práctica para enviar y verificar ejemplos de registros de la aplicación.

## Herramientas que necesitarás

### Ingestión de registros de Datadog
- **cURL o [Postman](https://www.postman.com/)** envía solicitudes API a la API de ingestión de registros de Datadog.
- Un **terminal o shell** funciona en macOS, Linux y Windows PowerShell.
- **`jq`** valida los datos contenidos en los payloads de **JSON** antes de enviarlos. Esta herramienta es opcional, pero se recomienda.

### Rastreo del modelo de lenguaje grande Galileo
- **Python 3.9+** o **Node.js 18+** son compatibles con el SDK de Galileo.
- Se instala el SDK al seleccionar **`pip`** o **`npm`**.

**Python**

```bash
pip install galileo
```

**TypeScript**

```bash
npm install galileo
```

- Un **editor de código** soporta [VS Code](https://code.visualstudio.com/download), [Cursor](https://www.cursor.com/) y [Antigravity](https://antigravity.google/).

## Credenciales que necesitarás

### Datadog
| Credencial | Dónde encontrarla |
|---|---|
| **Clave de API** | Datadog → **Ajustes de organización** → **Claves de API** |
| **Dirección del sitio web de Datadog** | Depende de tu región. Usa `datadoghq.com` en Estados Unidos. Usa `datadoghq.eu` en la UE. Consulta [los sitios de Datadog](https://docs.datadoghq.com/getting_started/site/). |

### Galileo
| Credencial | Dónde encontrarla |
|---|---|
| **Clave de API** | [app.galileo.ai](https://app.galileo.ai) → **Ajustes** → **Claves de API** |
| **Nombre del proyecto** | Se define al crear un nuevo proyecto en Galileo. |
| **Nombre del flujo de registros** | Defina este según el entorno, por ejemplo `dev`, `staging` o `production`. |

:::note
Para más información, visita [Buscar claves de proyecto](https://v2docs.galileo.ai/references/faqs/find-keys) en la documentación de Galileo.
:::

## Público objetivo

| Persona | Uso principal |
|---|---|
| **Ingenieros de plataforma** | Construir y mantener flujos de registros de Datadog |
| **Ingenieros de confiabilidad del sitio (SRE) y DevOps** | Normalizar los registros, reducir el ruido y configurar la ruta y las notificaciones |
| **Ingenieros de IA y aprendizaje automático (ML)** | Instrumentar servicios de LLM y evaluar la calidad de los modelos con Galileo |
| **Ingenieros de seguridad** | Dirigir los registros de auditoría y autenticación a destinos de gestión de información y eventos de seguridad (SIEM) |
| **Desarrolladores** | Enviar registros de aplicaciones y rastrear llamadas a modelos de lenguaje sin conocimientos profundos de infraestructura |

## Lo que ya deberías saber

Esta documentación supone:

- Un conocimiento básico de JSON
- Habilidad para ejecutar comandos en línea de comando
- Una comprensión general de registros, eventos y métricas
- Conocimiento de entornos cloud o de microservicios

La guía práctica explica las solicitudes de POST paso a paso.

## Modelo conceptual

Los flujos de trabajo utilizan dos vías principales:

**Diagrama**

```mermaid
flowchart LR
    A["Aplicación en la nube"] -->|HTTP POST| B["Datadog<br/>API de ingestión de registros"]
    B --> C["Pipeline<br/> • Analizar<br/> • Enriquecer<br/> • Enrutar"]
    C --> D{{"Destinos<br/> • S3<br/> • ⟦3⟦<br/> • Alertas"}}

    A -->|SDK de Galileo| E["Galileo<br/>Flujo de registros"]
    E --> F["Motor de evaluación<br/>"]
    F --> G{{"Métricas y<br/>Evaluación"}}
```

**ASCII**

```text title="ASCII diagrama"
       [Cloud App]
      /           \
|HTTP POST|   |Galileo SDK|
     v               v
 [Datadog]       [Galileo]
 [Ingest API]    [Log Stream]
     |               |
     v               v
 [Pipeline]     [Evaluation]
 (Parse, Enrich,  [Engine]
     Route)          |
     |               v
     v          [Metrics and]
[Destinations]  [Evaluation]
  (S3, SIEM,
    Alerts)
```

Datadog recopila registros de actividad; también registra errores y dirige las alertas generadas.

Galileo recopila datos de inteligencia artificial, registra las entradas y salidas de los modelos, mide la velocidad de ejecución de estos y evalúa la calidad de los resultados.

Juntos, estos herramientas cubren todo el ciclo de desarrollo de una aplicación en la nube, desde su inicio hasta su finalización.
