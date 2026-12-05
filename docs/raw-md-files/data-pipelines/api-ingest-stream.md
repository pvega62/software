---
id: api-ingest-stream
slug: api-ingest-stream
title: Ingest events with the Datadog Log Ingestion API
sidebar_position: 3
sidebar_label: Log Ingestion API
description: API reference for sending log and event data into Datadog for processing, pipeline routing, and downstream delivery.
sidebar_custom_props:
  api_type: POST
---
import Tabs from '@theme/Tabs'
import TabItem from '@theme/TabItem'

Send JSON log events straight into Datadog Log Management with the **Log Ingestion API**. You can send logs from cloud apps, microservices, or any system that emits telemetry. Logs appear in **Log Explorer** within seconds. Use **Log Pipelines** to process, route, and archive them.

This endpoint supports high-throughput, real-time ingestion of structured and
semi-structured JSON payloads.

## Actions supported by this API

- Send logs directly from cloud apps without installing the Datadog Agent.
- Apply pipeline processors, such as Grok Parser, Remapper, and Lookup Processor, to incoming data.
- Route logs to indexes, archives, or alert destinations based on content.
- Reduce indexing cost by combining this endpoint with sampling and filtering rules.

:::note
See [Datadog API and application keys](https://docs.datadoghq.com/account_management/api-app-keys/) to manage credentials.
:::

## Before you start

Make sure you have:

- A **Datadog API key** with log ingestion permissions. Find this in **Organization Settings** → **API Keys**.
- Your **Datadog site address**. This address varies by region:

  | Region | Site address |
  |---|---|
  | US East | `datadoghq.com` |
  | US3 West | `us3.datadoghq.com` |
  | US5 Central | `us5.datadoghq.com` |
  | EU | `datadoghq.eu` |
  | AP1 Japan | `ap1.datadoghq.com` |
  | AP2 Australia | `ap2.datadoghq.com` |

- `curl` or Postman installed.
- JSON-formatted log payloads.

## Pipeline overview

<Tabs>
<TabItem value="diagram" label="Diagram" default>

```mermaid
flowchart LR
    A["Cloud App<br/>or Microservice"] -->|POST /api/v2/logs| B["Datadog<br/>Log Ingestion API"]
    B --> C["Log Pipeline<br/>• Grok Parser<br/>• Remapper<br/>• Lookup Processor"]
    C --> D["Routing Engine<br/>• Filters<br/>• Indexes<br/>• Sampling Rules"]
    D --> E{{"Destinations<br/>Log Explorer · S3 · SIEM · Alerts"}}
```

</TabItem>
<TabItem value="ascii" label="ASCII">

```text title="ASCII diagram"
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

</TabItem>
</Tabs>

## Ingest endpoint

<span className="badge badge--info">POST</span> `https://http-intake.logs.{dd_site}/api/v2/logs`

Replace `{dd_site}` with your region's site address, such as `datadoghq.com` or `ap2.datadoghq.com`.

### Request headers

| Header | Value | Required | Description |
|---|---|---|---|
| `DD-API-KEY` | `<your_api_key>` | Yes | Your Datadog API key |
| `Content-Type` | `application/json` | Yes | Payload format |
| `Content-Encoding` | `gzip` | Optional | Compressed payload format. Datadog recommends this for high-volume batches. |

### Request body

The request body is a JSON array of one or more log objects. Each log object supports the following fields:

| Field | Type | Required | Description |
|---|---|---|---|
| `message` | string | Yes | The log message body |
| `ddsource` | string | Recommended | The integration name for the technology the log originates from, such as `python` or `nginx` |
| `ddtags` | string | Optional | Comma-separated tags, such as `env:prod,team:payments` |
| `hostname` | string | Optional | The name of the host that generated the log |
| `service` | string | Recommended | The name of the app or service |
| `status` | string | Recommended | The severity of the log event, such as `info` or `ERROR` |
| `timestamp` | string | Optional | The event time, such as `2025-11-15T08:30:00Z`. See the timestamp format note. |

:::note
Include `message`. Datadog uses `service`, `ddsource`, and `ddtags` to filter, facet, and match pipelines. Other fields are optional.
:::

### Example payload

```json title="Payload: single log"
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
Use International Organization for Standardization (ISO) 8601 Coordinated Universal Time (UTC) format for `timestamp`. Datadog aligns the log timeline in Log Explorer with this value. Logs without a timestamp use the ingest time. Datadog accepts a timestamp up to 18 hours in the past.
:::

### cURL example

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

## Response codes

| Code | Status | Description |
|---|---|---|
| `202` | Accepted | Payload accepted and queued for indexing |
| `400` | Bad request | Formatting or validation error |
| `401` | Unauthorized | The `DD-API-KEY` header is missing |
| `403` | Forbidden | The API key is invalid or lacks log ingestion permissions |
| `408` | Request timeout | The request timed out. Retry after a short delay. |
| `413` | Payload too large | The payload exceeds 5 MB uncompressed |
| `429` | Too many requests | The client exceeded the ingestion rate limit |
| `500` | Internal server error | Datadog encountered an unexpected condition. Retry after a short delay. |
| `503` | Service unavailable | Datadog is at capacity. Retry after a short delay. |

### 202 accepted

A `202 Accepted` response confirms Datadog received the payload. The response body contains an empty JSON object. The log events appear in Log Explorer within a few seconds.

```http title="Response: 202 Accepted"
HTTP/1.1 202 Accepted
Content-Type: application/json
```

```json title="Response body: 202 Accepted"
{}
```

### 400 bad request

Datadog returns this code when the payload fails validation:

- Incorrect JSON syntax or unescaped characters.
- The payload omits the required `message` field.
- The uncompressed payload exceeds the 5 MB limit.

```json title="Response: 400 Bad Request"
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

### 401 unauthorized and 403 forbidden

Datadog returns `401 Unauthorized` when the `DD-API-KEY` header is absent. Datadog returns `403 Forbidden` when the API key fails validation or lacks log ingestion permissions:

```json title="Response: 403 Forbidden"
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

### 413 payload too large

Datadog returns this code when the request payload exceeds 5 MB uncompressed.

```json title="Response: 413 Payload Too Large"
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

### 429 too many requests

You sent too many requests. Send fewer, or batch log objects into one array payload.

### Other retryable errors

Datadog also returns `408 Request Timeout`, `500 Internal Server Error`, and `503 Service Unavailable` for transient failures. Retry the request with exponential backoff. Send smaller batches if `408 Request Timeout` persists.

## Batching log events

Send up to **1,000 log entries** in one request by passing an array. Datadog recommends this for high-volume services.

```json title="Payload: batched logs"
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

**Limits:**

- Payload size: **5 MB** uncompressed
- Individual log size: **1 MB**
- Array entries: **1,000** log objects

## Common use cases

- Ingesting logs from microservices without deploying the Datadog Agent.
- Sending structured JSON events from serverless functions such as Amazon Web Services (AWS) Lambda or Google Cloud Run.
- Streaming telemetry from IoT devices or edge services.
- Routing enriched events to security information and event management (SIEM), S3, or alerting destinations via Log Pipelines.
- Submitting logs from continuous integration and continuous delivery (CI/CD) pipelines or deployment scripts.

## Troubleshooting

| Issue | Probable cause | Solution |
|---|---|---|
| `401 Unauthorized` | Incorrect or missing API key | Verify `DD_API_KEY` in **Org Settings** → **API Keys** |
| `400 Bad Request` | Malformed JSON | Check with `jq . payload.json` before sending |
| Log not in Explorer | Pipeline filter excluding log | Clear filters. Then check index routing rules. |
| Timestamp out of order | Non-UTC or non-ISO 8601 format, or older than 18 hours | Use `"2025-11-15T08:30:00Z"` format. Send logs within 18 hours of the event. |
| `429 Too Many Requests` | Rate limit exceeded | Batch log objects into one array payload |

## Next steps

- [Route cloud app logs into a pipeline](./sop-route-cloud-apps.md)
- [Create a Postman mock server](./using-postman-mock-server.md)
- [Parallel observability overview](./before-you-begin.md)
- [Event streams and observability pipelines](./event-streams.md)
- [Datadog Log Ingestion API Reference](https://docs.datadoghq.com/api/latest/logs/)
- [Log Pipeline Processors](https://docs.datadoghq.com/logs/log_configuration/processors/)
