# Flujos de eventos y pipelines de observabilidad

> Visión conceptual de los flujos de eventos, la arquitectura de los pipelines de observabilidad y cómo Datadog y Galileo se integran en un stack de telemetría moderno.

Los sistemas modernos emiten una gran cantidad de datos de telemetría: registros, métricas, trazas, eventos de seguridad e interacciones con modelos de lenguaje grande (LLM). Este documento explica cómo los **pipelines de observabilidad** recogen, procesan, enrutan y evalúan estos datos en tiempo real, así como el papel de Datadog y Galileo en este proceso.

## ¿Por qué son importantes los pipelines de observabilidad?

Telemetría operativa con Datadog: Datadog se encarga de la infraestructura y las aplicaciones; recoge registros y métricas, y enruta los eventos hacia alertas o archivos. Se pueden enviar registros de errores y utilizar herramientas como Grok para su análisis.

- **Telemetría de modelos con Galileo**: Galileo supervisa las interacciones con modelos de lenguaje grande, registrando entradas, salidas y tiempos de respuesta; también evalúa la calidad de las respuestas de los modelos.
- **Arquitectura general de los pipelines**: Los flujos de eventos fluyen desde las fuentes hacia Datadog, donde son procesados y luego enviados a herramientas de monitoreo.
- **Conceptos de flujos de eventos**: Un flujo de eventos proporciona datos de telemetría en orden temporal y sin interrupciones. En un stack moderno, estos datos provienen de múltiples fuentes.
- **Medir la calidad** mediante la captura y evaluación de las interacciones con los modelos de lenguaje artificial (LLM), junto con la telemetría operativa.

Los equipos de ingeniería, ingeniería de confiabilidad del sitio (SRE) y de inteligencia artificial necesitan datos rápidos que indiquen la solución específica para un problema.

## Telemetría operativa y telemetría del modelo

Una plataforma que combina servicios cloud tradicionales con funcionalidades basadas en modelos de lenguaje artificial (LLM) cuenta con dos capas de telemetría distintas; cada capa requiere su propio conjunto de herramientas.

### Telemetría operativa con Datadog

**Datadog** se encarga de la infraestructura y de las aplicaciones. Recopila registros (logs) y métricas, y luego dirige los eventos a sistemas de alertas o archivos de almacenamiento. Puedes enviar un registro de error (`payment-gateway`) y utilizar un analizador como Grok para extraer información relevante (`transaction_id`). A continuación, puedes dirigir esos eventos (`status:error`) a una notificación en Slack o a un archivo en S3.

Datadog ofrece **gestión de registros** (log management) para su ingesta y procesamiento en pipelines. Las **pipelines de observabilidad** (observability pipelines) dirigen la telemetría a gran escala desde los componentes de su propia infraestructura. El **explorador de registros** (log explorer) incluye funciones de búsqueda en tiempo real y visualización dinámica de datos (Live Tail).

### Telemetría del modelo con Galileo

**Galileo** se encarga de la capa del LLM. Realiza el seguimiento de cada llamada al modelo y registra las entradas, salidas y demoras de cada proceso. A continuación, evalúa cada respuesta utilizando métricas específicas. De esta manera, puedes comprobar si tu función LLM (`payment-query`) proporciona respuestas precisas, relevantes y concisas, así como si el entorno de implementación afecta de algún modo este comportamiento.

Galileo está dirigido a aplicaciones de inteligencia artificial. Combina la evaluación del rendimiento de las aplicaciones con herramientas de observabilidad, y sus kits de desarrollo (SDKs) en Python y TypeScript se integran con los principales proveedores de modelos de lenguaje grande (LLMs – Large Language Models).

Estos componentes funcionan en conjunto. Datadog informa que ha ocurrido un problema; Galileo revela por qué ha disminuido la calidad del modelo.

## Arquitectura de pipeline a alto nivel

**Diagrama**

```mermaid
flowchart TD
    A["Fuentes de eventos<br/>• Aplicaciones en la nube<br/>• Contenedores<br/>• Servicios LLM"] --> B["Capa de ingestión"]
    B --> B1["API de ingestión de registros Datadog<br/>"]
    B --> B2["SDK de Galileo"]
    B1 --> C["Capa de procesamiento<br/>• Analizar<br/>• Enriquecer<br/>• Ocultar"]
    C --> D["Motor de enrutamiento<br/>• Filtros<br/>• Muestreo<br/>• Reglas"]
    D --> E{{"Destinos operativos"}}
    E --> E1["Archivo S3"]
    E --> E2["SIEM"]
    E --> E3["Alertas y paneles"]
    B2 --> F["Flujo de registros de Galileo<br/>• Rastros<br/>• Intervalos<br/>• Sesiones"]
    F --> G{{"Evaluación de IA"}}
    G --> G1["Métricas y puntuación"]
    G --> G2["Experimentos"]
```

**ASCII**

```text title="ASCII diagrama"
                [Event Sources]
    (Cloud Apps, Containers, LLM Services)
                       |
                       v
               [Ingestion Layer]
             /                       \
             v                       v
      [Datadog API]            [Galileo SDK]
             |                       |
             v                       v
       [Processing]            [Log Stream]
             |                       |
             v                       v
  (Parse, Enrich, Mask)      (Traces & Spans)
             |                       |
             v                       v
     [Routing Engine]         [AI Evaluation]
             |                       |
             v                       v
     (Filters, Rules)         (Luna scorers)
             |                       |
             v                       v
[Operational Destinations]     [Experiments]
             |                       |
             v                       v
    (S3, SIEM, Alerts)      [Metrics & Scoring]
```

## Conceptos de flujo de eventos

Un **flujo de eventos** (event stream) entrega datos de telemetría en orden temporal y sin interrupciones. En un entorno de aplicaciones moderno, los flujos de eventos llegan desde múltiples fuentes al mismo tiempo:

- Registros de la aplicación, como eventos de error `payment-gateway`
- Métricas de infraestructura, como carga del CPU, memoria y latencia.
- Registros de seguimiento distribuido provenientes de herramientas de monitoreo del rendimiento de aplicaciones (APM).
- Registros de auditoría de seguridad y autenticación.
- Registros de llamadas a modelos de lenguaje artificial (LLM), que incluyen preguntas, respuestas, latencia y cantidad de tokens utilizados.
- Eventos relacionados con contenedores y Kubernetes.
- Telemetría de dispositivos IoT.

Los **registros de llamadas a modelos de lenguaje artificial** se han añadido recientemente a esta lista. A medida que más aplicaciones incorporan funciones de IA, es tan importante capturar y analizar estas interacciones como los registros tradicionales de las aplicaciones.

## Componentes principales del proceso de procesamiento de datos

### 1. Capa de ingesta

La telemetría bruta entra en el sistema en esta capa.

Para los datos operativos, envías cargas de datos con el número JSON a la **API de ingestión de registros de Datadog**. Dirige la solicitud hacia `https://http-intake.logs.{dd_site}/api/v2/logs` y autentícate utilizando un encabezado con el valor `DD-API-KEY`. Reemplaza `{dd_site}` por el nombre del servidor de tu región, por ejemplo `datadoghq.com` o `datadoghq.eu`.

Datadog devolverá un error si el formato de los datos enviados no es correcto (`400 Bad Request`).

Para los datos relacionados con modelos de lenguaje artificial, use el decorador `@log` o una instancia de `GalileoLogger`; el **SDK de Galileo** se encargará de capturar los registros correspondientes.

El SDK de Galileo obtiene la información necesaria de la variable de entorno `GALILEO_API_KEY` y determina el proyecto y el flujo de registros a partir de `GALILEO_PROJECT` y `GALILEO_LOG_STREAM`.

### 2. Capa de procesamiento

Una vez que los datos ingresan al sistema de Datadog, los procesadores los transforman antes de enviarlos a su destino final.

- **Analizador de datos sensibles**: oculta información personal identificable (PII) antes de almacenarla.
- **Analizador Grok**: extrae campos estructurados de las cadenas de registro brutas.
- **Remapador**: reasigna atributos anidados, como `meta.customer_id`, a otros valores.
Procesador de búsqueda: enriquece los registros con datos de referencia externa (por ejemplo, asignando nombres de atributos a etiquetas específicas).
- En Galileo, se configuran las métricas para cada flujo de registros. Los evaluadores Luna SLM analizan la corrección, el cumplimiento de los requisitos contextuales y el tono de las respuestas registradas.
Mapeo de `service` nombres a `team_owner` etiquetas.

Esta capa controla a dónde van los datos procesados, según los criterios de contenido, necesidades empresariales o requisitos de cumplimiento. En Datadog, el enrutamiento se configura a través de **canales de registro** e **índices**.

### Capa de enrutamiento

La capa de enrutamiento controla a dónde van los eventos procesados. Las reglas de enrutamiento siguen el contenido, las necesidades del negocio o los requisitos de cumplimiento. En Datadog, se configura el enrutamiento a través de **Cadenas de Registro (Log Pipelines)** y **Índices (Indexes)**.

- Dirige los registros de `status:error` simultáneamente a una notificación de alerta y a un archivo en S3.
- Aplica una regla de muestreo para reducir la cantidad de registros de `status:info` que llegan al índice.
- Reenvía los eventos relacionados con la seguridad a una integración específica de SIEM.
- Utiliza la función **Reenvío de registros** para enviar subconjuntos de registros a puntos finales externos.
HTTP puntos finales.

En Galileo, se enruta la telemetría agrupando los registros en proyectos y flujos de registro (log streams). Esa estructura permite evaluar y comparar las trazas (traces) representadas por `dev`, `staging` y `production`.

### 4. Capa de destino

Casos de uso comunes con Datadog:

| Tipo de destino | Ejemplos |
|---|---|
| Almacenamiento de objetos | Amazon S3, Google Cloud Storage (GCS), Azure Blob Storage |
| SIEM | Splunk, Chronicle, QRadar |
| Búsqueda y análisis | Elastic, OpenSearch, Snowflake |
| Monitoreo y notificación de alertas | Explorador de registros de Datadog, paneles de control, herramientas de monitoreo |
| Evaluación de IA | Flujos de registro de Galileo, resultados de experimentos |

Una redirección más eficiente reduce los costos y el tiempo de ejecución de las consultas. Los registros brutos enviados a SIEM consumen una gran parte del presupuesto destinado a la observabilidad.

## Casos de uso comunes

### Telemetría operativa con Datadog
- **Alertas de error**: redirige los registros generados por `status:error` desde `payment-gateway` a PagerDuty o Slack en tiempo real.
- **Reducción de costos**: Aplicar una regla de muestreo del 10% a los registros de `status:info` antes de indexarlos.
- **Análisis de seguridad**: Reenvía los fallos de autenticación y los registros de auditoría a un SIEM.
- **Normalización de datos**: utilizar un analizador Grok para estandarizar los formatos de los registros de actividad en servicios escritos en diferentes lenguajes.

### Señales de calidad con Galileo
- **Rastreo de LLM**: captura cada solicitud y respuesta de sus funciones de IA, agrupadas por sesión y rastro.
- **Evaluación de la respuesta**: se aplican los criterios de evaluación de Luna para calificar la corrección del resultado del modelo y su adecuación al contexto.
- **Experimentación con prompts**: Realiza pruebas A/B con cambios en los prompts de los experimentos de Galileo antes de implementarlos en tu flujo de registros (log stream) de `production`.
- **Comparación entre entornos**: compara el comportamiento del modelo en `staging` frente a `production` utilizando los mismos criterios.

## Principios para el diseño de pipelines

- Las aplicaciones modernas generan dos flujos de telemetría: uno contiene registros operativos y el otro registros de interacción con los modelos LLM.
- Datadog se encarga de la ingesta, procesamiento y enrutamiento de estos datos, utilizando un sistema basado en pipelines diseñado para infraestructuras de alto rendimiento.
Galileo gestiona la telemetría de IA a través de herramientas de trazabilidad integradas en el SDK y evaluaciones basadas en métricas para funciones impulsadas por modelos LLM.
- El proceso de procesamiento limpia y enriquece los datos; el enrutamiento los dirige hacia el destino adecuado.
- Un pipeline bien diseñado reduce costos y asegura la fiabilidad de los datos, proporcionando información sobre la calidad de la infraestructura y de las tecnologías de IA en una misma estrategia de observabilidad.
- Pasos siguientes:

## Pasos siguientes

- [API de ingestión de registros de actividad](https://pvega62.github.io/software/es/docs/data-pipelines/api-ingest-stream.md)
- [Ruta para acceder a los registros de la aplicación en la nube](https://pvega62.github.io/software/es/docs/data-pipelines/route-cloud-app-logs-guide.md)
- [Conceptos básicos de la instrumentación en Galileo](https://docs.galileo.ai/sdk-api/logging/logging-basics)
- [Gestión de registros de Datadog](https://docs.datadoghq.com/logs/)
