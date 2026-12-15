# Sweepy MCP 工具参考

> 查找所有十七种 Sweepy MCP 工具的信息，包括每个工具的参数、默认值、返回的数据格式（payload），以及该工具的具体行为说明。

如`server.py`所示，MCP服务器提供了十八种工具。关于[MCP集成](https://pvega62.github.io/software/zh/docs/sweepy/reference/mcp-integration.md)的页面介绍了注册流程及常见工作流程。该页面列出了所有可用的功能/工具，因此您可以在助手执行某项操作之前预测其具体功能。

## 响应数据（Response payload）

每个工具都会在文本内容块中返回一个JSON字符串。成功的响应数据以`"status": "ok"`开头；失败的响应数据以`"status": "error"`开头，并包含一个`message`，用于说明失败的原因。失败的扫描操作还会报告`job_id`和`sweep_status: "failed"`信息。

助手通过一个 `tools/call` 请求来调用某个工具；该工具会执行一项耗时较长的操作（并在此期间阻塞系统）。

```json title="请求"
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "run_sweep",
    "arguments": {
      "profile_path": "profiles/alex_rivera_paralegal.yaml",
      "wait_seconds": 300
    }
  }
}
```

```json title="响应（已截断）"
{
  "status": "ok",
  "sweep_status": "completed",
  "job_id": "b41e9c0d7a12",
  "discovered_count": 137,
  "new_count": 41,
  "previously_seen_count": 96,
  "active_count": 137,
  "top_match": {
    "title": "Senior Paralegal",
    "company": "Acme",
    "match_score": 92,
    "url": "https://example.com/jobs/4412"
  },
  "reports": {
    "pdf": "C:\\Users\\Alex\\sweepy\\results\\alex_rivera_paralegal_mcp_2026-10-27-223115.pdf",
    "csv": "C:\\Users\\Alex\\sweepy\\results\\alex_rivera_paralegal_mcp_2026-10-27-223115.csv"
  },
  "card_count": 24,
  "assessment_mode": "agent",
  "assessment_required": true,
  "elapsed_seconds": 214.6,
  "message": null
}
```

完整的数据包中还包含了`top_roles`、`job_ids`、`skipped_sources`和`debug_log`这些信息。

## 搜索 API 工具

###`site_search`

在 ATS 主机上运行配置文件中按招聘板限定的 `site:` 搜索。针对某个 ATS 域名的一次查询，即可找到目录遗漏的雇主发布的职位。

| 参数 | 类型 | 默认 | 描述 |
|:----------|:-----|:--------|:------------|
| `titles` | 字符串 | `""` | 用逗号分隔的标题。若为空，则使用个人资料中的原始标题。 |
| `location` | 字符串 | `""` | 查询中应包含的位置。 |
| `hosts` | 字符串 | `""` | 以逗号分隔的主机：`greenhouse`,`lever`,`ashby`,`recruitee`,`personio`,`workday`,`rippling`. 清空所有查询。 |
| `limit` | 整数 | `50` | 要返回的帖子数量上限。 |

退货`postings`,`queries_spent`,`cache_hits`,`providers`，以及`notes`. 该工具为只读模式：在您将已验证的内容传递给`import_jobs`.

它需要在操作系统的密钥库中有一个搜索密钥，该密钥需通过以下方式配置：`Sweepy's Toolbox → Set up API search`. 如果没有该参数，该工具将返回`configured: false` 并指定备用方案而非报错，因此应报告该情况，而非将其视为错误。Sweepy 会将密钥存储在 Windows 系统的 DPAPI、macOS 系统的 Keychain 以及 Linux 系统的 Secret Service 中，且绝不会将其写入配置文件。`SWEEPY_BRAVE_KEY`,`SWEEPY_TAVILY_KEY`，或`SWEEPY_SEARXNG_URL` 环境中的设置优先于商店中的设置。

该工具将提供商称为“配置文件名称”，并且`providers` 答案中注明了是谁作答的。自托管的 SearXNG 不需要密钥：配置文件会保留其基础 URL，因此`configured` 对于该提供商而言，当密钥库中没有任何内容时，此条件成立。

报告`queries_spent` 在传达结果时请说明：Brave密钥每月提供20美元的信用额度，Tavily密钥无需卡片即可获得1,000个信用点，而自托管的SearXNG则提供免费答案。

## 行为提示

Sweepy 为每个工具都定义了四个 MCP 注解（MCP annotations）。兼容的主机在调用这些工具之前会先读取这些注释。

| 提示 | 含义 |
|:-----|:--------|
| `readOnlyHint` | 此次调用不会持久化任何更改。 |
| `destructiveHint` | 该操作可能会覆盖或删除文件、用户资料以及通话记录。 |
| `idempotentHint` | 重复相同的调用会达到相同的结果状态。 |
| `openWorldHint` | 这个调用超出了本地计算机的范围，需要连接到远程服务器或网络资源。 |

| 工具 | 只读 | 具破坏性操作 | 等幂操作 | 开放式系统 |
|:-----|:----------|:------------|:-----------|:-----------|
| `engine_catalog` | 是 | 否 | 是 | 否 |
| `configure_engines` | 否 | 是 | 是 | 否 |
| `create_profile` | 否 | 是 | 是 | 否 |
| `profile_interview_questions` | 是 | 否 | 是 | 否 |
| `create_profile_from_interview` | 否 | 是 | 是 | 否 |
| `set_portfolio` | 否 | 是 | 是 | 否 |
| `run_sweep` | 否 | 是 | 否 | 是 |
| `get_sweep_status` | 否 | 否 | 是 | 否 |
| `get_jobs` | 否 | 否 | 是 | 否 |
| `submit_judgments` | 否 | 是 | 是 | 否 |
| `import_jobs` | 否 | 是 | 是 | 是 |
| `render_report` | 否 | 是 | 是 | 否 |
| `get_results` | 是 | 否 | 是 | 否 |
| `export_report` | 否 | 是 | 是 | 否 |
| `clear_history` | 否 | 是 | 是 | 否 |
| `convert_document` | 否 | 是 | 是 | 否 |
| `convert_docx` | 否 | 是 | 是 | 否 |

## 引擎与面试工具

### `engine_catalog`

用于报告选择引擎和面试平台的依据；该函数本身不负责做出选择。

| 参数 | 类型 | 默认值 | 描述 |
|:----------|:-----|:--------|:------------|
| `profile_path` | 字符串 | `null` | 保存的配置文件：其中包含决定哪些国家/地区的面试平台可使用的信息。 |
| `location` | 字符串 | `null` | 在配置文件创建之前的判断依据（例如 `"Sydney, Australia"`）；优先于保存的配置文件中的位置信息。 |
| `country` | 字符串 | `null` | ISO代码或国家名称（例如 `"GB"`）；优先于 `search.country` 的设置。 |

返回结果：`engines`（面试平台、功能、安装状态、预检查错误）；`locale_boards`（每个国家/地区的面试平台信息，包含 `serves_country` 和 `serves_place`）；`native_readers`（该国家的可用面试平台数量）；当传递路径时返回 `profile` 的结果；`guidance` 的结果。
每个`locale_boards` row 还包含`currency`,`market`,`search`，以及`regions`，这样你就可以在选择之前了解该论坛涵盖的内容。`regions` 以下是省级委员会对其职权范围的界定：`alberta` 仅回答以下问题：`AB`，以及`jobswa` 仅限`WA`. 该`site_search` 该代码块会报告：该配置文件的提供商是否配置了搜索凭据、具体是哪个提供商，以及该配置文件使用的频率。

在调用 `configure_engines` 或 `create_profile` 之前执行此函数。OpenRoles 会返回可选的 `seeded_boards` 数据；只有当 `sources.seed_lists.enabled` 为真时，配置文件才会读取这些数据。否则，系统会要求用户输入公司名称。

### `configure_engines`

将选定的引擎和面试平台应用到已保存的配置文件中；适配器的预检查会在 Sweepy 写入文件之前执行。

| 参数 | 类型 | 默认值 | 描述 |
|:----------|:-----|:--------|:------------|
| `profile_path` | 字符串 | 必填 | 需要修改的已保存配置文件。 |
| `engines` | 字符串数组 | `null` | 需要启用的引擎ID。该参数会替换`sources.enabled`；如果未指定任何引擎ID，则所有引擎都将保持关闭状态。若保持该参数为空，则会重用当前的引擎列表。 |
| `boards` | 对象 | `null` | 每个引擎对应的面试平台选择（例如 `{"ats": ["greenhouse", "locale_boards"], "jobspy": ["indeed"]}`）；也可以使用 `"engine:board"` 形式的字符串列表。 |
| `locale_sites` | 字符串数组 | `null` | 需要启用的国家/地区对应的面试平台 ID（例如 `["reed"]` 或 `["ethical"]`）；每个 ID 必须对应配置文件所在的国家/地区。 |
| `sources_config` | object | `null` | 首先合并了那些额外的设置（标记为 `sources`），例如 `{"keyed_api": {"providers": ["adzuna"]}}`。 |
| `dry_run` | 布尔值 | `false` | 验证计划内容并生成报告，但不会写入文件。 |

返回 `profile_path`、`enabled_engines`、`boards_in_use`、`locale_boards`、`engines_not_enabled`、`routing`、已写入的 `sources` 块以及 `dry_run`。

### `profile_interview_questions`

按顺序返回向导提出的问题，以便助手可以在聊天中重复进行相同的面试流程。

| 参数 | 类型 | 默认值 | 描述 |
|:----------|:-----|:--------|:------------|
| `profile_path` | 字符串 | `null` | 已保存的个人信息（其答案将作为所有默认值的来源）。 |

系统会返回`questions`、`id`、`label`、`writes_to`、`answer_type`、`hint`、`required`、`default`和`choices`这些数据。Sweepy仅需要`name`、`titles`、`location`和`resume_path`这些数据。可选的`zip`问题用于根据邮政编码进一步细化搜索范围；随后的`radius`问题则会根据该邮政编码或`location`中指定的城市来进行查询。如果使用“metro sweep”功能，则仅基于城市名称进行搜索；如果邮政编码位于美国境外，则需要使用`python tools/fetch_geo_data.py --postal <CC>`预先构建的国家信息表来辅助查询。当该国家信息表缺失时，系统会默认使用城市名称作为搜索范围。

### `create_profile_from_interview`

根据问题 ID 从面试答案中构建个人资料文件，该文件的格式与向导保存的格式相同。

| 参数 | 类型 | 默认值 | 描述 |
|:----------|:-----|:--------|:------------|
| `answers` | 对象 | 必填 | 需要回答的问题 ID（例如 `{"name": "Alice", "titles": ["UX Writer"], "location": "New York, NY", "zip": "10032", "radius": "25 mi", "resume_path": "C:/cv/alice.pdf"}`）。 |
| `profile_path` | 字符串 | `null` | 需要更新的个人信息文件；其答案将填充调用者未填写的所有问题。 |
| `output_filename` | 字符串 | `null` | 自定义路径（YAML）。默认使用已保存的配置文件；如需创建新配置文件，则使用 `profiles/{name}_{title}.yaml`。 |

返回 `profile_path`、`enabled_engines`、`engines_not_enabled` 和 `resume_tracks`，以及简历文件和作品集的状态。

## 个人资料与搜索工具

### `create_profile`

验证所有启用的功能模块，然后写入 YAML 文件中的个人资料信息。

| 参数 | 类型 | 默认值 | 描述 |
|:----------|:-----|:--------|:------------|
| `name` | 字符串 | 必填 | 要写入个人资料中的全名。 |
| `titles` | 字符串数组 | 必填 | 目标职位名称（例如 `["Paralegal", "Legal Assistant"]`）。 |
| `location` | 字符串 | 必填 | 目标工作地点（例如 `"New York, NY"`）。 |
| `resume_path` | 字符串 | 必填 | PDF 或 DOCX 格式的简历文件路径。 |
| `resume_tracks` | 对象数组 | `null` | 每个简历条目对应一个具体的工作领域（track），每个条目包含`name`以及可选的简历文件`path`。Sweepy会根据每个职位发布的内容来评估其匹配度（即该职位发布是否符合该工作领域的要求）。 |
| `portfolios` | 对象数组 | `null` | 作品集条目；每条目可包含可选的 `track`、`url` 或 `path`，以及可选的 `pieces` 列表。 |
| `pieces_per_card` | 整数 | `3` | 每张卡片上列出的投资组合项目（编号为 1 至 10）。 |
| `remote_only` | 布尔值 | `false` | 将搜索结果限制为仅包含完全远程工作的职位。 |
| `include_hybrid` | 布尔值 | `true` | 将混合角色（hybrid roles）包含在结果中。 |
| `min_salary` | 整数 | `0` | 最低年基本工资。值为零表示没有最低工资要求。 |
| `must_have_skills` | 字符串数组 | `null` | 有助于提升匹配效果的技能相关术语。 |
| `synonyms` | 数组数组 | `null` | 可互换的术语组，例如 `[["docs-as-code", "documentation as code"]]`。 |
| `boards` | 对象 | `null` | 每个引擎的选件列表，格式应与向导提供的选择器输出一致（例如 `{"ats": ["greenhouse", "locale_boards"], "jobspy": ["indeed"]}`）；使用 `"engine:board"` 个字符串组成的列表也是可行的。 |
| `engines` | 字符串数组 | `null` | 需要启用的引擎 ID（例如 `["jobspy", "ats", "keyed_api"]`），用于替换 `sources.enabled`。 |
| `locale_sites` | 字符串数组 | `null` | 需要激活的国家/地区代码（例如 `["reed"]`）。每个代码必须对应某个特定国家的用户资料。 |
| `custom_platforms` | 对象数组 | `null` | 额外域名，每个域名包含 `name` 和 `domain`，例如 `[{"name": "Dice", "domain": "dice.com"}]`。 |
| `platforms` | 对象 | `null` | 平台相关信息已合并到个人资料的 `platforms` 部分中。 |
| `sources_config` | 对象 | `null` | 引擎选择内容已被合并到 `sources` 块中。所有引擎在写入数据前都会进行验证。 |
| `cache_config` | 对象 | `null` | 缓存设置：`enabled` 和 `ttl_seconds`。 |
| `orchestrator_config` | 对象 | `null` | 超时设置与断路器配置。 |
| `history_config` | 对象 | `null` | 用于控制扫描程序应跳过哪些职位发布的配置设置。 |
| `job_tracking` | 布尔值 | `true` | 将职位跟踪信息添加到 CSV 文件中，并保留之前的数据。 |
| `export_formats` | 字符串数组 | `["pdf", "csv", "json"]` | 可以包含 `pdf`、`csv` 和 `json` 中的任意元素。 |
| `output_dir` | 字符串 | `null` | 用于存放扫描结果的文件夹。默认值为 `results`。 |
| `timezone` | 字符串 | `null` | 报告文件名后面的时间戳（以 “IANA” 形式的名称或 “`±HH:MM`” 形式的偏移量表示）。默认使用机器所在时区的设置。 |
| `report_config` | 对象 | `null` | `style`、`cards_per_page`、`max_cards` 和 `max_postings`。对于 `max_cards`，`0` 表示“无限”的意思。 |
| `assessment` | 字符串 | `"agent"` | 报告门（Report Gate）。 只要任何一张卡片中包含与目标关键词重叠的文字，`agent`就会阻止该报告的生成。 `keyword` 允许仅使用关键词来生成报告。 |
| `output_filename` | 字符串 | `null` | 自定义路径（Custom Path）。默认值为 `profiles/{name}_{title}.yaml`。Sweepy 会将路径的两部分都转换为小写，并将所有非字母数字字符替换为 `_`。 |

`orchestrator_config` 接受 `timeout_per_source_seconds`、`parallel_engines`、`engine_stagger_seconds`，以及包含 `failure_threshold` 和 `cooldown_seconds` 的 `circuit_breaker` 对象。新的 MCP 配置文件默认启用 `sources.routing.enabled: true`。

`history_config` 会接收`enabled`、`retention_days`、`match`和`path`这三个输入值；`retention_days`的默认值为`4`；`match`可以接受`url`或`url+role`这两个输入值；`path`的默认值为`~/.sweepy/history.db`。

入口参数 `portfolios` 可接受在线 URL、本地 PDF 文件、Markdown 格式的内容、纯文本文件，或是多个文件的列表。为每个项目创建一个唯一的名称（`track`），以便为每个项目分别管理作品集；随后将这些内容作为参数传递给 `submit_judgments`。如果需要修改已存在的作品集，可以使用 `[`set_portfolio`](#set_portfolio)` 功能。

返回 `profile_path`、`enabled_engines`、`engines_not_enabled`，以及新创建的配置文件的 `resume_documents`。每个简历条目会显示其对应的 `path`（配置项）以及使用该配置项的各个模块/功能，但不包含解析后的具体文本内容。

### `set_portfolio` \{#set_portfolio\}

该功能用于添加或替换用户保存的资料中的作品集（portfolio）。用户需要先输入自己的用户名，之后才能使用此功能来操作作品集内容。

| 参数 | 类型 | 默认值 | 描述 |
|:----------|:-----|:--------|:------------|
| `profile_path` | 字符串 | 必填 | 指向现有用户资料的文件路径 YAML。 |
| `portfolios` | 对象数组 | `null` | 需要添加的条目；如果没有 `track`，则表示该条目适用于所有音轨。如果传递一个空列表（并设置 `replace` 为 true），则可以删除所有的作品集（portfolio）信息。 |
| `replace` | 布尔值 | `false` | 在添加新内容之前会删除已保存的作品集。`false` 为新条目保留未命名的旧条目的信息。 |
| `pieces_per_card` | 整数 | `3` | 每张卡片上显示的作品数量（1到10件）。若未设置，则保留默认值。 |

传递 `portfolios`、`pieces_per_card` 或两者。一个条目可以包含一个可选的 `track`、一个可选的 `url` 或 `path`，以及一个可选的 `pieces` 列表（该列表由 `{title, url, tags}` 组成）。

返回 `profile_path`、`resume_tracks`、`portfolio_configured`、`portfolio_sources`、`portfolio_pieces_per_card` 和 `portfolio_guidance`。当用户资料中没有作品集（portfolio）时，`portfolio_guidance` 指定了应向用户询问哪些信息。

### `run_sweep`

启动五阶段的处理流程，并返回关键词重叠的确定性评分结果。该过程不涉及大型语言模型（LLM）的判断或参与。

| 参数 | 类型 | 默认值 | 描述 |
|:----------|:-----|:--------|:------------|
| `profile_path` | 字符串 | `null` | 用于访问个人资料的路径（位于YAML）。如果该路径被省略，Sweepy会首先使用最近保存的个人资料；如果没有最近保存的资料，则会使用`profiles/`中记录的最新个人资料；如果也没有最新的个人资料，系统会依次使用磁盘上的其他传统格式的个人资料（即`profiles/custom_profile.yaml`、`profiles/paralegal_nyc.yaml`或`config.sample.yaml`）。 |
| `deduplicate` | 布尔值 | `true` | 在本次操作中，合并来自不同板块的重复 URL 和匹配的招聘信息。 |
| `include_seen` | 布尔值 | `false` | 用于报告之前进行的扫描结果，并更新相关历史记录。 |
| `include_dead` | 布尔值 | `false` | 重新检查那些在过去一天内被标记为“已失效”的招聘信息。 |
| `wait_seconds` | 整数 | `45` | 调用返回结果之前最长的阻塞等待时间。该值的范围限制在 0 到 600 之间。 |
| `timestamp` | 字符串 | `null` | 报告文件名的用户本地时间，格式为 `YYYY-MM-DD-HHMMSS` 或 ISO 8601 格式。助手会使用自己已知的用户时间来标记每个报告文件的时间戳，而不是服务器的时间。 |

实时扫描（live sweep）的运行时间通常会超过客户端的超时时间。为了解决这个问题，该流程会在后台线程中继续执行。当一个调用返回 `sweep_status: "running"` 时，会附带一个 `job_id`；将这个 ID 传递给 `get_sweep_status`，直到状态变为 `completed`。

当使用相同的配置文件和参数再次发起请求时，系统会将该请求添加到正在运行的任务中，而不是启动一个新的任务。服务器进程必须保持运行状态；所有任务的ID都会被存储在内存中。只有重启服务器后，这些ID才会被清除。

返回以下三种数据之一：

- 运行：包括`sweep_status`、`job_id`、`progress`，以及`step`、`total`、`label`、`elapsed_seconds`、`debug_log`和`message`。
- 已完成的任务：`sweep_status`、`job_id`、`discovered_count`、`new_count`、`previously_seen_count`、`active_count`、`top_match`、`top_roles`、`reports`、`job_ids`、`card_count`、`assessed_count`、`assessment_mode`、`assessment_required`、`skipped_sources`、`refusals`、`routing`、`elapsed_seconds`、`debug_log` 和 `message`。`top_roles` 对应前五个角色。
- 失败：`status: "error"`、`message`、`job_id` 和 `sweep_status: "failed"`。

如果缺少或无法读取求职者的个人资料路径（profile path），招聘流程将无法继续进行。该错误信息中不包含任何占位符（`job_id`）。

当所有发现的帖子都是重复内容时，`previously_seen_count`会显示总数；`active_count`则会显示“零”。此时应调用`run_sweep`，并将`include_seen`设置为`true`以对这些重复帖子进行审核。

当使用 MCP 工具进行数据清理时，系统会生成与命令行中指定的相同的文件名，并在文件名前添加 `mcp` 标记（例如：`results/alex_rivera_paralegal_mcp_2026-10-27-223115.pdf`、`.csv` 和 `.json`）。而通过 CLI 或向导工具生成的文件名则不会包含该标记，这样文件夹就能清晰地显示每个报告是由哪个路径生成的。可以使用 `timestamp` 参数为文件添加用户的日期和时间戳；如果没有该参数，Sweepy 会从用户配置文件中的 `export.timezone` 获取当前时间。

向导（wizard）、命令行界面（CLI）以及 `run_sweep` 都会调用 `run_sweep_pipeline`，因此它们会根据同一个排序列表来生成相同的文件。PDF 文件的内容截止到 `report_limit` 处，并在首页上显示所有角色的完整数量；CSV 文件和 JSON 则会以相同的顺序列出所有角色信息。即使没有匹配结果，系统仍会生成所有请求的格式文件。

### `get_sweep_status`

等待由 `run_sweep` 启动的扫描任务完成，并报告其进度。

| 参数 | 类型 | 默认值 | 描述 |
|:----------|:-----|:--------|:------------|
| `job_id` | 字符串 | `null` | 从 `run_sweep` 中获取扫描ID。默认值为最近一次扫描的ID。 |
| `wait_seconds` | 整数 | `45` | 调用返回结果之前最长的阻塞等待时间。该值的范围限制在 0 到 600 之间。 |

每个响应都会返回与对应的`run_sweep`结果相同的字段。如果某个`job_id`字段缺失或未知，系统会返回一个错误信息，该错误信息会指向`run_sweep`（即相关的配置或资源）。

完成一次数据扫描后，相关卡片也会被加载到实时系统中；因此，当状态显示为 `completed` 时，`get_jobs`、`submit_judgments` 和 `render_report` 这些操作就会执行。

### `get_jobs`

返回当前会话中保存的卡片记录，这些记录按照关键词的重叠程度或提交匹配的得分进行排序。

| 参数 | 类型 | 默认值 | 描述 |
|:----------|:-----|:--------|:------------|
| `profile_stem` | 字符串 | `null` | 用于加载已保存会话的标识符，例如 `alex_rivera_paralegal`。 |
| `results_dir` | 字符串 | `"results"` | 包含文件 `report_session.json` 的文件夹。 |
| `limit` | 整数 | `null` | 需要返回的卡片数量。若省略该参数，则返回所有卡片；Sweepy 规定至少需要返回一张卡片。 |
| `needs_description` | boolean | `null` | `true` 仅返回那些没有发布内容的卡片；`false` 仅返回那些包含发布内容的卡片。 |

系统会返回 `count`、`session_count`、`needs_description_count`、`jobs`，以及当前活跃用户对应的简历文件。在数据扫描（sweep）进行期间，系统还会添加 `sweep_status`、`running_job_id`、`progress` 和 `message`；这些内容用于提示用户某些卡片的数据早于此次扫描的更新时间。
一张以个人资料所用货币以外的货币定价的卡牌，也会带有`converted_currency`,`converted_min_amount`,`converted_max_amount`,`converted_period`,`fx_rate`,`fx_as_of`，以及`converted_comp`.`min_amount`,`max_amount`，以及`currency` 完全按照帖子中显示的样式保留，因此转换后的图形是一个显示图层，绝非滤镜。

#### 简历文件

`resume_documents` 为每个简历文件列出一条记录。每条记录包含以下信息：`path`（表示使用该文件的程序或工具）；`tracks`（表示使用该文件的系统或环境）；以及`text`（表示被解析后的文档内容）。如果多个程序或系统共享同一个文件，它们只会被记录一次，因此 Sweepy 不会重复显示相同的文本。此外，该数据包还会包含其他一些信息（`resume_default_path`、`resume_configured` 和 `resume_guidance`）。

您的助手负责评估该文本。资料中的`must_have_skills`和`synonyms`内容仅用于判断关键词匹配情况；评分依据的是这些内容本身，而非候选人本身的表现。

这个辅助系统会像招聘人员一样阅读文件内容。它会评估文件中列出的可转移技能、工作范围、工作经验、所涉及领域以及各项技能的实际应用效果。随后，它会根据招聘广告中的申请者跟踪系统（ATS）的解析规则对文件进行评分。

- 在标准的`Experience`或`Skills`部分中出现的术语被视为有效证据。
- 在表格、页眉、页脚、图片或双列侧边栏中出现的相同术语，实际上并不会被用户直接看到（即它们不会传达任何信息），因此其重要性较低（或者说它们的“权重”更轻）。
- 当申请链接显示时，助手会说明所使用的ATS（ applicant tracking system，申请跟踪系统）的名称，例如 Workday、Greenhouse、Lever、Ashby、iCIMS、Taleo、Workable 或 SmartRecruiters。
- 任何解析器无法识别的内容都会被放在该卡片上的 `concerns` 标记内。

如果某个文件缺失或无法被读取，系统会返回一个空的 `text`（即没有任何内容），且不会报错。尽管文件的路径仍然会被显示出来，但助手仍可以报告这个问题。

### `submit_judgments`

将助手的评估结果合并到一张卡片中，或一次性合并到整批卡片中；只有非空字段才会被更新。

| 参数 | 类型 | 默认值 | 描述 |
|:----------|:-----|:--------|:------------|
| `job_id` | 字符串 | `null` | 来自 `run_sweep` 或 `get_jobs` 的稳定卡片 ID。除非指定了 `judgments`，否则此字段为必填项。 |
| `match_pct` | 整数 | `null` | 匹配百分比（范围：0–100）。请先读取`resume_documents`，然后按照招聘信息中使用的ATS（自动测试系统）的规则对文件进行评分。评分结果会更新卡片上的标签为`MATCH`。 |
| `resume_track` | 字符串 | `null` | 将要显示在卡片上的简历信息。 |
| `resume_color` | 字符串 | `null` | 该轨道的徽章颜色。 |
| `domain` | 字符串 | `null` | 卡片上显示的角色领域。 |
| `summary` | 字符串 | `null` | 卡片摘要文本。 |
| `requirements` | 字符串 | `null` | 需求说明文本。 |
| `alignment` | 字符串 | `null` | 这个字段用于将简历中的相关证据（如证书、项目经历等）与所申请的职位关联起来。 |
| `concerns` | 字符串 | `null` | 这些因素会对候选人产生不利影响：未满足的职位要求、工作经验空白期、专业领域不匹配、对工作现场的期望与实际情况不符、薪资低于最低标准，以及解析器无法识别的信息。 |
| `has_extended_response` | 布尔值 | `null` | 标记需要书面回答的招聘信息。 |
| `app_format` | 字符串 | `null` | 应用程序的格式，例如门户网站或电子邮件。 |
| `comp` | 字符串 | `null` | 薪酬信息。 |
| `benefits` | 字符串 | `null` | “福利”相关内容。 |
| `page_theme` | 字符串 | `null` | 卡片主题的覆盖设置。 |
| `portfolio_fit` | 整数 | `null` | 项目组合的评分（范围为0到100分）。该卡片会以`PORTFOLIO FIT`的形式显示该评分。 |
| `portfolio_highlight` | 字符串 | `null` | 用于指定随此应用程序一起发送的文件或数据。如果没有填写该字段，系统会使用用户个人资料中保存的文件/数据。 |
| `description` | 字符串 | `null` | 从卡片 URL 中读取的帖子内容；该卡片无法被扫描工具解析。 |
| `judgments` | 数组 | `null` | 判断对象的列表，每个对象包含一个 `job_id` 及其前面的任意字段；请勿将其与 `job_id` 合并。 |

请对文档本身进行评分，而不是对个人资料进行评分。参数 `get_jobs` 会返回解析后的简历文本；参数 `resume_documents` 也会返回解析后的简历文本；而参数 `must_have_skills` 和 `synonyms` 只执行简单的、确定性的解析操作（即不会对简历内容进行任何复杂的处理）。请将解析过程中可能丢失的信息记录在参数 `concerns` 中，例如那些显示在侧边栏图形中的技能信息。

合并后的卡片信息会以 `job` 的形式返回。批量处理时，会返回 `applied`、`jobs` 和 `rejected`；其中 `rejected` 用于标记那些在当前会话中缺失 ID 的条目。

### `import_jobs`

添加了独立研究发现并验证的角色信息。Sweepy 默认不会对这些角色进行确认（即不会自动认可这些角色的有效性）。

| 参数 | 类型 | 默认值 | 描述 |
|:----------|:-----|:--------|:------------|
| `jobs_json` | 字符串 | 必填 | JSON 卡片记录数组。 |
| `validate` | 布尔值 | `false` | 在导入之前，会使用链接检测工具检查每个 URL 的有效性。 |

返回 `imported` 和 `skipped`。如果收到的是速率限制或机器人防护的响应，该响应被视为未经过验证的；因此，这并不能证明某个帖子已经失效（即仍然存在）。

### `render_report`

从当前会话中生成这些卡片的PDF文件。

| 参数 | 类型 | 默认值 | 描述 |
|:----------|:-----|:--------|:------------|
| `profile_stem` | 字符串 | `null` | 用于加载已保存会话的配置标识符。 |
| `results_dir` | 字符串 | `"results"` | 用于存放默认输出结果及已保存会话数据的文件夹。 |
| `output_filename` | 字符串 | `null` | 明确的 PDF 路径。该路径必须位于工作区内；如果路径为空，系统会向 `results_dir` 中写入 `{profile_stem}_mcp_{YYYY-MM-DD-HHMMSS}.pdf`。此路径名称需与命令行中的日期格式相匹配，并添加一个 `mcp` 标记。 |
| `playbook` | 字符串 | `""` | 纯文本策略说明。该工具支持使用特定的转义字符（如 “`&`”）来处理角括号等特殊字符，并能将文本中的某些部分（如 “`**bold**`”）渲染为粗体格式；换行符会被自动转换为新的行。该工具会将输入的文本保存在当前会话中，因此后续调用时可以直接重用这些已保存的文本。如果未保存任何文本，则会生成一个默认的、结构固定的策略文件（即一个“空”的策略文件）。 |
| `timestamp` | 字符串 | `null` | 用户用于指定默认文件名的本地时间格式，可以是 `YYYY-MM-DD-HHMMSS` 格式或 ISO 8601 格式。该参数仅在 `output_filename` 为空时生效。 |

返回 `pdf_report`、`pages`、`card_count`、`pdf_cards`、`pdf_limit` 和 `playbook_saved`。`card_count` 用于统计会话中的卡片数量；`pdf_cards` 用于统计 PDF 中打印的卡片数量；`pdf_limit` 则报告从 `report_limit` 获取的数据。

默认情况下，所有个人资料的显示状态为 `report.assessment: "agent"`（即被隐藏），这会阻止页面的渲染；只有当多个个人资料包含相同的关键词时才会显示这些个人资料。错误信息会列出 `unassessed_job_ids` 和 `unassessed_titles`，以便助手判断如何处理这些情况。您可以将 `report.assessment: "keyword"` 设置为允许混合类型的报告显示，或者将 `SWEEPY_REQUIRE_JUDGMENTS=1` 应用于所有个人资料的显示；另外，您还可以将 `export_report` 设置为对所有个人资料都应用某种筛选规则。

## 结果与历史记录工具

### `get_results`

从磁盘读取最新的数据（文件或信息，具体含义需结合上下文确定）。该过程不会重新执行数据发现或评分（即不会再次进行数据收集或计算分析）。

| 参数 | 类型 | 默认值 | 描述 |
|:----------|:-----|:--------|:------------|
| `profile_stem` | 字符串 | `null` | 用于过滤结果文件的标识符；省略该标识符可读取最新的结果文件。 |
| `results_dir` | 字符串 | `"results"` | 存放结果文件的文件夹。 |
| `limit` | 整数 | `10` | 需要返回的顶级职位数量。该数值的范围限制在 1 到 100 之间。 |

返回`result_file`、`pdf_report`、`csv_report`、`total_roles`和`top_roles`。每个角色（role）包含`title`、`company`、`location`、`match_score`、`match_kind`、`resume_track`、`domain`、`url`和`playbook`。

标有 `KEYWORD OVERLAP` 的分数是经过初步计算得出的确定性结果。在将这些结果作为匹配结果展示之前，请先使用 `get_jobs` 和 `submit_judgments` 进行进一步处理。

### `export_report`

根据现有的数据集JSON，重新生成报告文件。

| 参数 | 类型 | 默认值 | 描述 |
|:----------|:-----|:--------|:------------|
| `json_source` | 字符串 | `null` | 扫描任务的路径（JSON）。该路径的优先级高于`profile_stem`。 |
| `profile_stem` | 字符串 | `null` | 用于查找最新匹配项的配置标识符。 |
| `results_dir` | 字符串 | `"results"` | 存放结果文件的文件夹。 |
| `formats` | 字符串数组 | `["pdf"]` | 输出格式：`pdf`、`png`、`csv` 或 `json`。 |
| `candidate_name` | 字符串 | `"Job Seeker"` | PDF页眉中的名称。 |
| `output_dir` | 字符串 | `null` | 输出文件夹。默认为包含源代码文件（JSON）的文件夹。 |
| `job_tracking` | 布尔值 | `null` | 将职位跟踪信息添加到 CSV 导出文件中。如果未设置该选项，则会遵循个人资料的 `export.tracking` 配置。 |

该工具会返回 `source_file`、`roles_exported`、`pdf_cards`、`pdf_limit`、`generated` 和 `errors` 这些内容。当请求包含这些格式时，`generated` 对象会包含 `pdf`、`pdf_pages`、`png`、`csv`、`csv_rows` 和 `json` 这些数据。`pdf_cards` 用于统计 PDF 文件中打印的卡片数量；`pdf_limit` 用于从 `report_limit` 中获取文件名。PNG 格式的请求会优先生成 PDF 文件。JSON 的输出结果会被写入 `{stem}_export.json`，且不会覆盖作为输入数据的扫描文件。该工具会读取 `profiles/<stem>.yaml` 中的数据。PDF 文件会在首页显示扫描任务的标题、项目列表以及相关说明；CSV 文件则会保留所有数据行。

### `clear_history`

系统会忘记已报告的职位信息，以便下一次扫描时能够再次报告这些职位。

| 参数 | 类型 | 默认值 | 描述 |
|:----------|:-----|:--------|:------------|
| `profile_path` | 字符串 | `null` | 用户资料的路径 YAML。 |
| `profile_stem` | 字符串 | `null` | 用户配置文件标识符（例如 `alex_rivera_paralegal`）。 |

该工具会返回 `scope`、`cleared` 和 `remaining` 这三个值。每个用户的操作历史记录都是单独存储的（即每个用户都有自己的操作记录）。在完成数据扫描后，如果未传递任何参数调用该工具，则会清除与该扫描相关的用户信息。如果需要从运行中的服务器中读取用户状态，请在重启后传递 `profile_path` 或 `profile_stem` 参数。

## 文档转换工具

### `convert_document`

将 `.docx`、`.doc`、`.txt`、`.md` 或 `.pdf` 转换为 PDF 格式；PDF 源文件在转换过程中保持不变。对于旧的 `.doc` 文件，则需要使用 Microsoft Word 进行处理。

| 参数 | 类型 | 默认值 | 描述 |
|:----------|:-----|:--------|:------------|
| `document_path` | 字符串 | 必填 | 需要转换的文件的路径。 |
| `pdf_path` | 字符串 | `null` | 输出路径。默认为源文件夹。 |

返回 `pdf_path` 和 `source_path`。

### `convert_docx`

将包含字符 “DOCX” 的简历文件转换为 PDF 格式；该 PDF 文件中仅包含字符 “`python-docx`” 和 “`reportlab`”。 当 Microsoft Word 可用时，系统会自动切换回 `docx2pdf` 这一选项。

| 参数 | 类型 | 默认值 | 描述 |
|:----------|:-----|:--------|:------------|
| `docx_path` | 字符串 | 必填项 | 文件路径（指向 `.docx` 文件）。 |
| `pdf_path` | 字符串 | `null` | 输出路径。默认为 DOCX 文件夹。 |

返回 `pdf_path`。

## 编写路径

这些工具会将它们的输出文件保存在名为 “Sweepy” 的文件夹内；如果目标文件位于该文件夹之外，程序将无法正常运行（除非您将参数 `SWEEPY_ALLOW_EXTERNAL_WRITES` 的值设置为 `1`）。这些工具可以读取系统能够打开的任何路径下的文件。
