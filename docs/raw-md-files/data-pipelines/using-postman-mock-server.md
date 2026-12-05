---
id: creating-postman-mock-server
title: Create a Postman mock server
slug: creating-postman-mock-server
sidebar_label: Create a Postman mock server
sidebar_position: 5
description: Set up a Postman mock server to simulate the Datadog Log Ingestion API. Test request formats and pipeline workflows without sending live data.
---
import Tabs from '@theme/Tabs'
import TabItem from '@theme/TabItem'

Use the provided Postman sample files to simulate the Datadog Log Ingestion API locally. Check request formats and error responses, and run the hands-on examples without sending data to a live Datadog account.

## Prerequisites

- **[Postman](https://www.postman.com/downloads/)** (desktop or web version).
- The JSON files included with this project. Download each one before you start:

  | File | Purpose |
  |---|---|
  | [`DataPipeline-Environment.json`](pathname:///software/downloads/mock-postman-json/DataPipeline-Environment.json) | Defines reusable variables: `dd_site`, `mock_base_url`, and `dd_api_key`. |
  | [`DataPipeline-postman-collection.json`](pathname:///software/downloads/mock-postman-json/DataPipeline-postman-collection.json) | Sends real requests to the Datadog Log Ingestion API (`/api/v2/logs`). |
  | [`DataPipeline-MockServer-Collection.json`](pathname:///software/downloads/mock-postman-json/DataPipeline-MockServer-Collection.json) | Configures mock responses for the same endpoints using a Postman mock server. |

Browse the same files in the [software repository on GitHub](https://github.com/pvega62/software/tree/main/downloads/mock-postman-json).

## 1. Import the files into Postman

1. Open Postman and select **Import**.
2. Select the three downloaded JSON files at once.
3. From the environment selector in the toolbar, select **Data Pipeline Environment**.

After the import, Postman lists three items:

- **Data Pipeline Documentation Project** sends the live requests.
- **Data Pipeline Mock Server Collection** defines the saved mock responses.
- **Data Pipeline Environment** supplies the variables that both collections share.

## 2. Create the mock server

1. In the Postman sidebar, open the add menu, then choose **Mock Server**.
2. Select **Existing collection**.
3. Under **Collection**, select **Data Pipeline Mock Server Collection**. Under **Environment**, select **Data Pipeline Environment**.
4. Select **Deploy**.
5. Copy the mock server address from the workbench.

Postman generates a unique address for the mock server, such as:
`https://a12b34cd-1234-5678.mock.pstmn.io`

## 3. Update the environment variable

1. Go to **Environments** and open **Data Pipeline Environment**.
2. Find the `mock_base_url` variable.
3. Replace the placeholder with the address you copied:

```text title="mock_base_url"
# Before
https://mock-server-url-from-postman.io

# After
https://a12b34cd-1234-5678.mock.pstmn.io
```

4. Select **Save** to keep the change.

## 4. Send your first mock request

1. Open **POST /api/v2/logs** in **Data Pipeline Mock Server Collection**.
2. Confirm the environment selector shows **Data Pipeline Environment**.
3. Select **Send**.

The mock server returns a simulated `202 Accepted` response and replays the saved example body:

```json title="Response: 202 Accepted"
{
  "status": "accepted",
  "message": "Log event received by mock server."
}
```

The real Datadog Log Ingestion API returns `202 Accepted` with an empty JSON object (`{}`). The mock collection returns a readable object so you can confirm the mock server received the request.

## 5. Test an error response

Datadog rejects an event that omits the required `message` field. To reproduce that rejection, delete the `message` field from the request body and select **Send** again. Postman scores the body against every saved example and returns the `400` example:

```json title="Response: 400 Bad Request"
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

To return a specific example regardless of the body, add an `x-mock-response-code` header with the status code you want, such as `400`.

The mock server replays a saved example and never validates credentials, so it has no `401` response to return. To test a missing API key, remove the `DD-API-KEY` header and send **POST /api/v2/logs** from **Data Pipeline Documentation Project**. The [Log Ingestion API](./api-ingest-stream.md) page lists the response for each error code.

## 6. Switch between live and mock testing

Both collections use the same environment file. To switch between real and mock
testing, change which collection you use:

| Goal | Collection | Base address variable |
|---|---|---|
| Test with the real Datadog | `DataPipeline-postman-collection.json` | `{{dd_site}}` → `datadoghq.com` |
| Test locally or offline | `DataPipeline-MockServer-Collection.json` | `{{mock_base_url}}` → your mock address |

Set `dd_api_key` in the environment before you send a live request. This approach verifies request and response formats before you send data to your Datadog account.

## Visualizing the request flow

<Tabs>
<TabItem value="diagram" label="Diagram" default>

```mermaid
sequenceDiagram
    participant Dev as Postman (User)
    participant Mock as Postman Mock Server
    participant Resp as Mock Response

    Dev->>Mock: POST /api/v2/logs
    Note right of Dev: Headers: DD-API-KEY, Content-Type
    Note right of Dev: Body: JSON log array
    Mock-->>Resp: Evaluate against saved examples
    Resp-->>Dev: Return 202 Accepted or 400/401 error
```

</TabItem>
<TabItem value="ascii" label="ASCII">

```text title="ASCII diagram"
+-----------------------+                       +-----------------------+
|        Postman        |   POST /api/v2/logs   |      Mock Server      |
|       (Client)        | --------------------> |                       |
|                       |                       |  Evaluate request     |
|   - DD-API-KEY header |                       |  against examples     |
|   - JSON log body     | <-------------------- |                       |
|                       |   202 / 400 / 401     |                       |
+-----------------------+                       +-----------------------+
```

</TabItem>
</Tabs>

## Verification before live traffic

This mock server setup demonstrates the same verification pattern you use when
developing or documenting a real API integration:

- **Verify request structure** and required headers (`DD-API-KEY`, `Content-Type`) before sending live traffic.
- **Confirm JSON payloads** match the expected schema: an array of log objects, each with a `message` field.
- **Test error handling** (`400`, `401`, `429`) without consuming API quota or polluting a production log index.
- **Develop and verify documentation** examples against a stable, reproducible endpoint.

The same pattern applies when documenting the **Galileo software development kit (SDK)**. You test instrumented
functions in a `dev` log stream before promoting them to `production`, ensuring that you configure evaluation
metrics correctly before real user traffic flows through.

## Next steps

- [Log Ingestion API](./api-ingest-stream.md)
- [Route cloud app logs into a pipeline](./sop-route-cloud-apps.md)
- [Parallel observability overview](./before-you-begin.md)
- [Event streams and observability pipelines](./event-streams.md)

