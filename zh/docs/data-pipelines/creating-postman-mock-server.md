# 创建一个 Postman 模拟服务器

> 设置一个 Postman 模拟服务器来模拟 Datadog 的日志导入 API。无需发送实际数据，即可测试请求格式和工作流程。

使用提供的 Postman 示例文件在本地模拟 Datadog 的日志导入 API。检查请求格式和错误响应，并运行相关示例，而无需将数据发送到真实的 Datadog 账户。

## 先决条件

- **[Postman](https://www.postman.com/downloads/)**（桌面版或网页版）。
- 本项目附带的 JSON 文件。开始之前请下载所有文件：

  | 文件 | 用途 |
 |---|---|
| [`DataPipeline-Environment.json`](pathname:///software/downloads/mock-postman-json/DataPipeline-Environment.json) | 定义了可重用的变量：`dd_site`、`mock_base_url` 和 `dd_api_key`。 |
| [`DataPipeline-postman-collection.json`](pathname:///software/downloads/mock-postman-json/DataPipeline-postman-collection.json) | 向 Datadog 的日志摄取 API（`/api/v2/logs`）发送真实的请求。 |
| [`DataPipeline-MockServer-Collection.json`](pathname:///software/downloads/mock-postman-json/DataPipeline-MockServer-Collection.json) | 使用 Postman 模拟服务器为相同的端点配置模拟响应。 |

在 [GitHub上的该软件仓库](https://github.com/pvega62/software/tree/main/downloads/mock-postman-json) 中浏览相同的文件。

## 1. 将文件导入到 Postman 中

1. 打开 Postman，然后选择 **导入** (`Import`)。
2. 一次性选择这三个已下载的 JSON 文件。
3. 在工具栏的环境选择器中，选择 **数据管道环境**（Data Pipeline Environment）。

导入完成后，Postman 会列出三个项：

- **数据管道文档项目**（Data Pipeline Documentation Project）会发送实时请求。
- **数据管道模拟服务器集合**（Data Pipeline Mock Server Collection）定义了已保存的模拟响应。
- **数据管道环境**（Data Pipeline Environment）为这两个集合提供共享的变量。

## 2. 创建模拟服务器

1. 在 Postman 侧边栏中，打开添加菜单，然后选择 **模拟服务器**（Mock Server）。
2. 选择 **现有集合**（Existing Collection）。
3. 在 **集合**（`Collection`）下，选择 **数据管道模拟服务器集合**（Data Pipeline Mock Server Collection）；在 **环境**（`Environment`）下，选择 **数据管道环境**（Data Pipeline Environment）。
4. 选择“Deploy”（部署）。
5. 从工作台复制模拟服务器的地址。

Postman 会为模拟服务器生成一个唯一地址，例如：
`https://a12b34cd-1234-5678.mock.pstmn.io`

## 3. 更新环境变量

1. 转到 **Environments** 并打开 **Data Pipeline Environment**。
2. 找到 `mock_base_url` 变量。
3. 将占位符替换为您复制的地址：

```text title="mock_base_url"
# Before
https://mock-server-url-from-postman.io

# After
https://a12b34cd-1234-5678.mock.pstmn.io
```

4. 选择 **保存**（Save）以保留更改。

## 4. 发送第一个模拟请求

1. 在 **数据管道模拟服务器集合** 中打开 **POST /api/v2/logs**。
2. 请确认环境选择器显示为 **数据管道环境**。
3. 选择“**发送**”。

模拟服务器会返回一个模拟的 `202 Accepted` 响应，并重新播放之前保存的示例数据内容。

```json title="响应：202 已接受"
{
  "status": "accepted",
  "message": "Log event received by mock server."
}
```

真实的 Datadog 日志采集 API 会返回 `202 Accepted` 状态码，并附带一个空的 JSON 对象（`{}`）。模拟实现会返回一个可读的对象，以便您确认模拟服务器已收到该请求。

## 5. 测试错误响应

Datadog会拒绝任何缺少必需的`message`字段的事件数据。要重现这种拒绝行为，请从请求体中删除`message`字段，然后再次点击“发送” (`Send`)。Postman会将请求体与所有已保存的示例进行比对，并返回最符合要求的示例（即`400`）。

```json title="响应：400 错误请求"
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

要返回指定的示例而不考虑请求体内容，请添加 `x-mock-response-code` 请求头并填入所需的状态码，例如 `400`。

模拟服务器会重放之前保存的请求数据，且不会验证用户的凭据；因此它不会返回任何响应（即没有 `401` 类型的响应）。要测试缺少 API 密钥的情况，请删除 `DD-API-KEY` 标头，然后从 **Data Pipeline Documentation Project** 中发送请求 **POST /api/v2/logs**。[登录处理 API](https://pvega62.github.io/software/zh/docs/data-pipelines/api-ingest-stream.md) 页面会列出每种错误代码对应的响应内容。

## 6. 在实时测试和模拟测试之间切换

这两个集合都使用同一个环境配置文件。要在真实环境和模拟环境之间切换，只需更改该文件即可。
测试：可以更换所使用的集合 (`collection`)。

| 目标 | 数据集合 | 基本地址变量 |
|---|---|---|
| 使用真实的 Datadog 进行测试 | `DataPipeline-postman-collection.json` | `{{dd_site}}` → `datadoghq.com` |
| 在本地或离线环境中进行测试 | `DataPipeline-MockServer-Collection.json` | `{{mock_base_url}}` → 使用您的模拟地址（your mock address） |

在发送实时请求之前，请将 `dd_api_key` 设置到环境中。这种方法会在您将数据发送到 Datadog 账户之前，验证请求和响应的格式。

## 可视化请求流程

**图**

```mermaid
sequenceDiagram
    participant Dev as Postman（用户）
    participant Mock as Postman Mock Server
    participant Resp as 模拟响应

    Dev->>Mock: POST /api/v2/logs
    Note right of Dev: 请求头：DD-API-KEY、Content-Type
    Note right of Dev: 请求体：JSON 日志数组
    Mock-->>Resp: Evaluate against saved examples
    Resp-->>Dev: Return 202 Accepted or 400/401 error
```

**ASCII**

```text title="ASCII 图"
+-----------------------+                       +-----------------------+
|        Postman        |   POST /api/v2/logs   |      Mock Server      |
|       (Client)        | --------------------> |                       |
|                       |                       |  Evaluate request     |
|   - DD-API-KEY header |                       |  against examples     |
|   - JSON log body     | <-------------------- |                       |
|                       |   202 / 400 / 401     |                       |
+-----------------------+                       +-----------------------+
```

## 在正式上线流量之前进行验证

这个模拟服务器的设置演示了您在开发或记录真实API集成时所使用的相同验证流程：
开发或记录真实的 API 集成：

- 在发送实时流量之前，**验证请求结构**和必需的请求头（`DD-API-KEY`、`Content-Type`）。
- **确认 JSON 有效载荷** 与预期模式一致：一个由日志对象组成的数组，每个对象都包含一个 `message` 字段。
- **测试错误处理机制**（`400`, `401`, `429`），同时确保不消耗 API 配额，也不污染生产环境的日志索引。
- **针对一个稳定且可复现的端点，开发和验证文档示例。**

在记录 **Galileo软件开发工具包（SDK）** 的文档时，同样需要遵循这一模式。您需要对经过性能监控和调试的代码进行测试。
在将函数从`dev`日志流中提取并提升到`production`之前，确保对其进行相应的配置（即进行评估或处理）。
在真实用户流量开始流动之前，必须先正确设置各项指标 (`metrics`)。

## 下一步操作

- [日志摄取 API](https://pvega62.github.io/software/zh/docs/data-pipelines/api-ingest-stream.md)
- [将云应用日志路由到处理流程中](https://pvega62.github.io/software/zh/docs/data-pipelines/route-cloud-app-logs-guide.md)
- [并行可观测性概述](https://pvega62.github.io/software/zh/docs/data-pipelines/before-you-begin.md)
- [事件流与可观测性管道](https://pvega62.github.io/software/zh/docs/data-pipelines/concept-observability-pipelines.md)
