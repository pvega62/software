---
id: before-you-begin
slug: before-you-begin
title: "Before you begin with parallel cloud and AI observability"
sidebar_label: Before you begin
sidebar_position: 1
description: Prerequisites, tooling, and context for working with Datadog log pipelines and Galileo large language model (LLM) observability.
---
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Prepare the tools for pipeline and observability work. Set up Datadog log ingestion. Trace large language model calls in Galileo. You can use both tools.

## Covered workflows

This section has two workflows:

1. **Operational log ingestion and routing with Datadog**

   - Collect JSON logs from cloud apps. Use the Datadog Log Ingestion API. Apply pipeline processors. Route data to downstream destinations.

2. **LLM tracing and evaluation with Galileo**

   - Add Galileo to AI services. Capture call traces and spans.

Follow the docs in the recommended order:

1. **[Event streams and observability pipelines](./event-streams.md)**. Explore conceptual architecture and how Datadog and Galileo work together.
2. **[Send events using the Datadog Log Ingestion API](./api-ingest-stream.md)**. Learn endpoint parameters, authentication, and payload schemas.
3. **[Route cloud app logs into a pipeline](./sop-route-cloud-apps.md)**. Follow a hands-on guide to send and verify sample app logs.

## Tools you'll need

### Datadog log ingestion
- **cURL or [Postman](https://www.postman.com/)** sends API requests to the Datadog Log Ingestion API.
- **A terminal or shell** works on macOS, Linux, and Windows PowerShell.
- **`jq`** validates JSON payloads before sending them. This tool is optional but recommended.

### Galileo large language model tracing
- **Python 3.9+** or **Node.js 18+** supports the Galileo SDK.
- **`pip` or `npm`** installs the SDK.

<Tabs>
<TabItem value="python" label="Python" default>

```bash
pip install galileo
```

</TabItem>
<TabItem value="typescript" label="TypeScript">

```bash
npm install galileo
```

</TabItem>
</Tabs>


- **A code editor** supports [VS Code](https://code.visualstudio.com/download), [Cursor](https://www.cursor.com/), and [Antigravity](https://antigravity.google/).

## Credentials you'll need

### Datadog
| Credential | Where to find it |
|---|---|
| **API key** | Datadog → **Organization Settings** → **API Keys** |
| **Datadog site address** | Depends on your region. Use `datadoghq.com` in the United States. Use `datadoghq.eu` in the EU. See [Datadog sites](https://docs.datadoghq.com/getting_started/site/). |

### Galileo
| Credential | Where to find it |
|---|---|
| **API key** | [app.galileo.ai](https://app.galileo.ai) → **Settings** → **API Keys** |
| **Project name** | Set when you create a new project in Galileo. |
| **Log stream name** | Define this per environment, such as `dev`, `staging`, or `production`. |

:::note
For more information, visit [Find project keys](https://v2docs.galileo.ai/references/faqs/find-keys) in the Galileo docs.
:::

## Intended audiences

| Persona | Primary use |
|---|---|
| **Platform engineers** | Build and maintain Datadog log pipelines |
| **Site reliability engineers (SREs) and DevOps** | Normalize logs, reduce noise, and set up routing and alerting |
| **AI and machine learning (ML) engineers** | Instrument LLM services and score model quality with Galileo |
| **Security engineers** | Route audit and authentication logs to security information and event management (SIEM) destinations |
| **Developers** | Send app logs and trace large language model calls without deep infrastructure knowledge |

## What you should already know

These docs assume:

- Basic familiarity with JSON
- Comfort running command-line commands
- A general understanding of logs, events, or metrics
- Awareness of cloud or microservice environments

The hands-on guide explains POST requests step by step.

## Conceptual model

The workflows use two tracks:

<Tabs>
<TabItem value="diagram" label="Diagram" default>

```mermaid
flowchart LR
    A["Cloud App"] -->|HTTP POST| B["Datadog<br/>Log Ingestion API"]
    B --> C["Pipeline<br/> • Parse<br/> • Enrich<br/> • Route"]
    C --> D{{"Destinations<br/> • S3<br/> • SIEM<br/> • Alerts"}}

    A -->|Galileo SDK| E["Galileo<br/>Log Stream"]
    E --> F["Evaluation<br/>Engine"]
    F --> G{{"Metrics and<br/>Evaluation"}}
```

</TabItem>
<TabItem value="ascii" label="ASCII">

```text title="ASCII diagram"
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

</TabItem>
</Tabs>

Datadog collects logs. It records errors. It routes alerts.

Galileo collects AI data. It records model inputs. It records model outputs. It measures speed. It scores output quality.

Together, these tools cover a modern cloud app from end to end.
