---
id: route-cloud-app-logs-guide
slug: route-cloud-app-logs-guide
title: Route cloud app logs into a pipeline
sidebar_label: Route cloud app logs
sidebar_position: 4
description: Step-by-step guide to sending a JSON log from a cloud app to the Datadog Log Ingestion API and verifying ingestion.
---
import Tabs from '@theme/Tabs'
import TabItem from '@theme/TabItem'

This guide sends one JSON log from a cloud app to the Datadog Log Ingestion API. You then track the event in Log Explorer and route it to a destination.

## Verify ingestion before you route

Verify the ingestion path first. Build parsing rules or route data to expensive security information and event management (SIEM) tools after you confirm that events arrive.
This workflow confirms three things:
1. Your Datadog API key authenticates.
2. The Log Ingestion API accepts your JSON array.
3. The event appears in Log Explorer.

## Before you start

Make sure you have:
- **A Datadog API key** with log ingestion permissions. Find it in **Organization Settings** → **API Keys**.
- **Your Datadog site** address, such as `datadoghq.com` or `ap2.datadoghq.com`.
- **Terminal access** to run `curl`, or **Postman**.

## Pipeline overview

<Tabs>
<TabItem value="diagram" label="Diagram" default>

```mermaid
flowchart LR
    A["Cloud App"] -->|JSON Log| B["Log Ingestion API"]
    B --> C{"Log Pipeline"}
    C -->|status:ERROR| D["Log Explorer"]
    C -->|No Match| E["Default Index"]
```

</TabItem>
<TabItem value="ascii" label="ASCII">

```text title="ASCII diagram"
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

</TabItem>
</Tabs>

## 1. Create or select an index

1. Go to **Logs** > **Configuration** > **Indexes**.
2. Select **Add Index**, or select the index that stores your cloud app logs.
3. Name the index `app-logs`.
4. Set the retention period your compliance policy requires.

## 2. Create a sample log event

Simulate a cloud app log by saving the following array as `app-log.json`.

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
Use International Organization for Standardization (ISO) 8601 Coordinated Universal Time (UTC) format for `timestamp`. Datadog aligns the log timeline in Log Explorer with this value. Logs without a timestamp use the ingest time.
:::

## 3. Send the log event

Use `curl` to send the log the way the app does.

```bash title="cURL"
export DD_API_KEY="your_datadog_api_key_here"
export DD_SITE="datadoghq.com"

curl -X POST "https://http-intake.logs.$DD_SITE/api/v2/logs" \
  -H "DD-API-KEY: $DD_API_KEY" \
  -H "Content-Type: application/json" \
  -d @app-log.json
```

### Expected response

```json title="Response"
{}
```

A `202 Accepted` response with an empty JSON body means the Log Ingestion API accepted the payload.

## 4. Verify your log in Log Explorer

1. Open **Log Explorer**.
2. Filter on `service:payment-gateway`.
3. Select **Live Tail**.

The event appears within a few seconds:

```text title="Live tail output"
[ERROR] 2025-11-15T08:30:00Z service=payment-gateway msg="Transaction failed..."
```

## 5. Route logs to a destination

Create a pipeline that matches the error events:

1. Go to **Logs** > **Configuration** > **Pipelines**.
2. Select **New Pipeline**.
3. Set the filter query to `status:ERROR`.
4. Name the pipeline `error-routing`.
5. Select **Save**.

Send the same request again. The pipeline matches the event, so you can act on it.

- Archive matched logs by opening **Logs** > **Configuration** > **Archives** and creating an `s3-archive` archive that targets your S3 bucket.
- Alert on matched logs by creating a log monitor with the query `status:ERROR`, then route notifications to a Slack channel.

## 6. Improve the pipeline

Add processors to the pipeline once the flow works:
- **Remapper** moves `customer_id` to an attribute that facets and filters cleanly.
- **Grok Parser** pulls error codes or transaction IDs out of raw `message` strings.
- **Lookup Processor** adds a `team_owner` tag from the `service` name.
- **Sensitive Data Scanner** masks `customer_id` when it holds personally identifiable information (PII).

## Troubleshooting

| Issue / Status Code | Potential Cause / Resolution |
| :--- | :--- |
| `401 Unauthorized` | Add the `DD-API-KEY` header. |
| `403 Forbidden` | Verify that the API key has log ingestion permissions. |
| `400 Bad Request` | Verify your JSON syntax, and send the payload as a JSON array. |
| `413 Payload Too Large` | Split the batch, or compress the payload with `Content-Encoding: gzip`. |
| `Log not in Log Explorer` | Check for a pipeline filter that excludes the event, then check the index filter. |
| `Timestamp out of order` | Send ISO 8601 UTC timestamps, such as `2025-11-15T08:30:00Z`, within 18 hours of the event. |

## Next steps

- [Log Ingestion API](./api-ingest-stream.md)
- [Event streams and observability pipelines](./event-streams.md)
- [Parallel observability overview](./before-you-begin.md)
- [Create a Postman mock server](./using-postman-mock-server.md)
- Try sending different log types, such as VM logs, container logs, and API events.
