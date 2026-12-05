---
id: concept-observability-pipelines
slug: concept-observability-pipelines
title: "Event streams and observability pipelines"
sidebar_label: "Event streams and observability pipelines"
sidebar_position: 2
description: Conceptual overview of event streams, observability pipeline architecture, and how Datadog and Galileo fit into a modern telemetry stack.
---
import Tabs from '@theme/Tabs'
import TabItem from '@theme/TabItem'

Modern systems emit a lot of telemetry. Logs, metrics, traces, security events, and large language model (LLM) interactions all arrive at once. This document explains how **observability pipelines** collect, shape, route, and evaluate that data in real time. It also shows where **Datadog** and **Galileo** fit in.

## Why observability pipelines matter

Raw telemetry costs money, and most of it arrives noisy and unevenly shaped. Observability pipelines sit between your apps and your monitoring tools to fix that:

- **Reducing cost** by filtering or sampling high-volume logs before they reach expensive storage or security information and event management (SIEM) tools.
- **Improving data quality** with parsing, normalization, and metadata enrichment.
- **Protecting privacy** by masking or removing personally identifiable information (PII) early in the pipeline.
- **Measuring quality** by capturing and evaluating LLM interactions alongside operational telemetry.

Engineering, site reliability engineering (SRE), and AI teams all need fast data that points to a specific fix.

## Operational telemetry and model telemetry

A stack that mixes traditional cloud services with LLM-powered features carries two distinct telemetry layers. Each layer needs its own tooling.

### Operational telemetry with Datadog

**Datadog** handles the infrastructure and app layer. It collects logs and metrics, then routes the events through pipelines to alerts and archives. You can send a `payment-gateway` error log and apply a Grok Parser to extract `transaction_id`. From there, route `status:error` events to a Slack alert or an S3 archive.

Datadog provides **Log Management** for ingestion and pipeline processing. **Observability Pipelines** routes telemetry at scale from a worker in your own infrastructure. **Log Explorer** adds real-time search and Live Tail.

### Model telemetry with Galileo

**Galileo** handles the LLM layer. It traces each model call and records the inputs, outputs, and latency of every span. Then it scores each response with evaluation metrics. You can see whether your `payment-query` LLM function returns accurate, grounded, concise answers, and whether a deployment changes that.

Galileo targets AI apps. It combines evaluation with observability, and its Python and TypeScript SDKs plug into major LLM providers.

These layers work together. Datadog reports *that* an issue occurred. Galileo reveals *why* model quality dropped.

## High-level pipeline architecture

<Tabs>
<TabItem value="diagram" label="Diagram" default>

```mermaid
flowchart TD
    A["Event Sources<br/>• Cloud Apps<br/>• Containers<br/>• LLM Services"] --> B["Ingestion Layer"]
    B --> B1["Datadog<br/>Log Ingestion API"]
    B --> B2["Galileo SDK"]
    B1 --> C["Processing Layer<br/>• Parse<br/>• Enrich<br/>• Mask"]
    C --> D["Routing Engine<br/>• Filters<br/>• Sampling<br/>• Rules"]
    D --> E{{"Operational Destinations"}}
    E --> E1["S3 Archive"]
    E --> E2["SIEM"]
    E --> E3["Alerts & Dashboards"]
    B2 --> F["Galileo Log Stream<br/>• Traces<br/>• Spans<br/>• Sessions"]
    F --> G{{"AI Evaluation"}}
    G --> G1["Metrics & Scoring"]
    G --> G2["Experiments"]
```

</TabItem>
<TabItem value="ascii" label="ASCII">

```text title="ASCII diagram"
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

</TabItem>
</Tabs>

## Event stream concepts

An **event stream** delivers telemetry data in time order and without gaps. In a modern app stack, event streams arrive from many sources at once:

- App logs, such as `payment-gateway` error events
- Infrastructure metrics, such as CPU load, memory, and latency
- Distributed tracing spans from app performance monitoring (APM) tools
- Security audit and authentication logs
- LLM call records, covering prompts, completions, latency, and token counts
- Container and Kubernetes events
- IoT device telemetry

The **LLM call record** joined this list most recently. As more apps add AI features, capturing and evaluating those interactions matters as much as capturing traditional app logs.

## Core pipeline components

### 1. Ingestion layer

Raw telemetry enters the system at the ingestion layer.

For operational data, you send JSON payloads to the **Datadog Log Ingestion API**. Point the request at `https://http-intake.logs.{dd_site}/api/v2/logs` and authenticate with a `DD-API-KEY` header. Replace `{dd_site}` with your region host, such as `datadoghq.com` or `datadoghq.eu`.

Datadog returns `400 Bad Request` for malformed JSON.

For LLM data, you wrap functions with the `@log` decorator or a `GalileoLogger` instance. The **Galileo SDK** then captures traces for you.

The Galileo SDK reads its key from the `GALILEO_API_KEY` environment variable and resolves the target project and log stream from `GALILEO_PROJECT` and `GALILEO_LOG_STREAM`.

### 2. Processing layer

Once data enters Datadog's pipeline, processors transform it before routing:

- **Sensitive Data Scanner**: obfuscates PII before downstream storage. It catches patterns such as email addresses and credit card numbers.
- **Grok Parser**: extracts structured fields from raw log strings.
- **Remapper**: remaps nested attributes, such as `meta.customer_id`, to
  top-level attributes for easier filtering and faceting.
- **Lookup Processor**: enriches logs with external reference data, such as
  mapping `service` names to `team_owner` tags.

In Galileo, you configure **metrics** on each log stream. Luna SLM scorers grade every logged response for correctness, context adherence, and tone.

### 3. Routing layer

The routing layer controls where processed events go. Routing rules follow content, business needs, or compliance requirements. In Datadog, you configure routing through **Log Pipelines** and **Indexes**:

- Route `status:error` logs to an on-call alert and an S3 archive simultaneously.
- Apply a sampling rule to reduce the volume of `status:info` logs hitting your index.
- Forward security-relevant events to a SIEM integration.
- Use the **Log Forwarding** feature to send specific log subsets to external
  HTTP endpoints.

In Galileo, you route telemetry by grouping records into projects and log streams. That structure lets you evaluate and compare `dev`, `staging`, and `production` traces.

### 4. Destination layer

Observability pipelines deliver processed events to downstream destinations that specialize in one job:

| Destination type | Examples |
|---|---|
| Object storage | Amazon S3, Google Cloud Storage (GCS), Azure Blob Storage |
| SIEM | Splunk, Chronicle, QRadar |
| Search & analytics | Elastic, OpenSearch, Snowflake |
| Monitoring & alerting | Datadog Log Explorer, dashboards, monitors |
| AI evaluation | Galileo log streams, experiment results |

Tighter routing lowers cost and query time. Raw logs pushed into a SIEM consume a large share of the observability budget.

## Common use cases

### Operational telemetry with Datadog
- **Error alerting**: route `status:error` logs from `payment-gateway` to PagerDuty or Slack in real time.
- **Cost reduction**: apply a 10% sampling rule to `status:info` logs before indexing.
- **Security analytics**: forward authentication failures and audit logs to a SIEM.
- **Data normalization**: use a Grok Parser to standardize log formats across services written in different languages.

### Quality signals with Galileo
- **LLM tracing**: capture every prompt and completion from your AI features, grouped by session and trace.
- **Response evaluation**: apply Luna scorers to grade model output for correctness and context adherence.
- **Prompt experimentation**: run A/B tests on prompt changes in Galileo Experiments before deploying to your `production` log stream.
- **Cross-environment comparison**: compare model behavior in `staging` vs `production` using the same criteria.

## Principles for pipeline design

- Modern apps produce two telemetry streams. One holds operational logs, the other LLM interaction records.
- Datadog handles operational ingestion, processing, and routing with a
  pipeline-based model built for high-throughput infrastructure data.
- Galileo handles AI telemetry through SDK-instrumented tracing and metric-based evaluation for LLM-powered features.
- Processing cleans and enriches data. Routing sends each record to the destination that needs it.
- A well-designed pipeline cuts cost and keeps data reliable. It reports infrastructure and AI quality signals beside model quality signals in one observability strategy.

## Next steps

- [Log Ingestion API](./api-ingest-stream.md)
- [Route cloud app logs](./sop-route-cloud-apps.md)
- [Galileo instrumentation basics](https://docs.galileo.ai/sdk-api/logging/logging-basics)
- [Datadog Log Management](https://docs.datadoghq.com/logs/)
