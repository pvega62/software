# 1. 标题：通过MCP从AI助手运行Sweepy”）。

> 每条输入内容对应一行输出，保持原有的顺序和格式（“N. <翻译>”）。

人工智能助手可以帮您运行 Sweepy。您只需描述所需的操作，助手会代表您执行 Sweppy 的相关命令，而无需您自己手动在终端中输入指令。

该连接使用了**模型上下文协议（Model Context Protocol，简称MCP）**。MCP是一种通用语言，用于将AI助手与用户计算机上安装的工具进行交互。Sweepy内置了MCP服务器（位于`server.py`），并通过`stdio`传输协议进行通信，因此它可以在本地与客户端进行交互，而无需打开任何网络端口。

:::note
MCP（Microsoft Configuration Platform）是可选的。Sweepy完全可以仅通过终端命令来使用，无需任何人工智能辅助工具；服务器会在原有引擎的基础上添加对话功能，并允许您的助手评估每位候选人的匹配度并记录其适合的原因。
:::

## 在您连接之前

- 完成[安装](https://pvega62.github.io/software/zh/docs/sweepy/installation.md)过程，确保Python及Sweepy所需的依赖项都已安装完毕。`mcp`和`anyio`这两个包会与`requirements.txt`一同被下载到您的系统中。
- 请注意 `server.py` 的绝对路径。将该路径粘贴到您的客户端配置中。
- 在更改 AI 客户端的 MCP 配置后，请重启该客户端。

## 可用的工具

“Sweepy”向您的助手提供了十八种工具；每种工具都会返回一个值为 JSON 的数据包（payload），并会提供四种功能说明：只读（read-only）、具有破坏性（destructive）、可重复执行（idempotent）以及适用于“开放世界”环境（open-world）。

| 工具 | 功能/用途 |
| :--- | :--- |
| `engine_catalog` | 显示某个地区的所有引擎、控制板（board）及种子的数量，同时列出为其提供服务的国家级控制板。 |
| `configure_engines` | 将选定的引擎和处理程序应用到已保存的配置文件中。 |
| `create_profile` | 从 PDF 或简历文件中读取、验证并保存用户信息（即 YAML）。 |
| `profile_interview_questions` | 该功能用于返回面试官提出的问题，以便助手能够进行相同的面试流程。 |
| `create_profile_from_interview` | 根据问题编号，从面试回答中生成个人资料。 |
| `set_portfolio` | 将作品集链接、文件或项目列表附加到已保存的个人资料中。 |
| `run_sweep` | 在后台运行五阶段的处理流程，并存储相关数据。 |
| `get_sweep_status` | 等待正在进行的扫描操作，并报告其进度。 |
| `get_jobs` | 显示当前会话中持有的卡片，并按分数进行排序。 |
| `submit_judgments` | 用您的助手的判断来替换卡片中的固定字段内容。 |
| `import_jobs` | 用于添加您的助手在其他地方已验证的工作信息。 |
| `site_search` | 在 ATS 主机上运行 `site:` 搜索，并返回找到的职位。 |
| `render_report` | 从当前会话中生成这些卡片的 PDF 文件。 |
| `get_results` | 从磁盘读取最新的扫描结果。 |
| `export_report` | 从现有的数据文件中重新生成 PDF、PNG 或 CSV 格式的文件。 |
| `clear_history` | 会忽略某个用户发布的招聘信息。 |
| `convert_document` | 将支持的文档转换为PDF格式。 |
| `convert_docx` | 将 DOCX 格式的简历转换为 PDF 格式。 |

请参阅[MCP工具参考文档](https://pvega62.github.io/software/zh/docs/sweepy/reference/mcp-tool-reference.md)。该文档列出了所有参数、默认值、数据载荷以及使用提示。

## 选择求职搜索引擎

助手程序以 `engine_catalog` 开始执行。该工具会报告安装状态、凭证是否可用、覆盖的国家范围，以及该地区对应的国家委员会信息（但不会自行选择委员会）。随后，助手会根据收集到的信息进行综合判断。

`configure_engines` 将用户的选择写入已保存的配置文件中。它需要接收 `engines`、`boards` 和 `locale_sites` 这些参数；每个适配器在文件被修改之前都会执行自身的预检查（preflight check）。最后，`dry_run` 会生成一个报告，但不会实际修改文件内容。

当您省略 `sources_config` 时，`create_profile` 会启用 JobSpy 以及 ATS（申请跟踪系统）引擎，但不会同时启用雇主的候选人才列表功能。Sweepy 会自动添加与求职者所在国家/地区相匹配的招聘平台；此外，它还会启用那些已成功安装且配置正确的可选引擎。该工具会返回 `enabled_engines` 和 `engines_not_enabled` 的信息，以便您了解哪些引擎已经运行，哪些还需要进一步设置。

OpenRoles 需要公司的名称（即公司简称）。如果希望加入由系统精选的雇主列表，可以选择选项 `sources.seed_lists.enabled: true`；否则可以直接输入公司的完整名称。选项 `engine_catalog` 可用于选择是否显示某些附加信息（`seeded_boards`），但 Sweepy 仅会在用户明确选择后才显示这些信息。Sweepy 不会自动安装任何可选的插件或工具包。当需要配置某些功能、使用认证信息或设置搜索条件时，必须手动选择相应的工具或插件。

当您明确指定使用某些引擎时，请输入 `sources_config`；Sweepy 会仅使用您选择的引擎，而不会添加其他引擎。而输入 JSON 则会选择两个引擎。

```json
{
  "enabled": ["jobspy", "openroles"],
  "openroles": {"companies": ["figma", "stripe"]}
}
```

## 在美国境外执行搜索

助手提供了该地点的详细信息，随后系统通过这些信息确定了对应的国家。

```json
{
  "name": "Alice Chen",
  "titles": ["Account Executive"],
  "location": "London, United Kingdom",
  "resume_path": "C:/cv/alice.pdf",
  "engines": ["jobspy", "ats", "keyed_api"],
  "locale_sites": ["reed"]
}
```

这个地方制定了三条规则：

- **该地区必须有可用的国家级招聘平台。** `locale_sites` 在英国接受 `reed`，但伦敦搜索会拒绝 `mcf`，因为该平台服务于新加坡。
- **`search.country` 会覆盖默认路由设置。** 即使位置信息不明确，只要配置中使用了 `GB`，系统也会使用该路由路径。
- **标题的语言取决于所对应的国家。** 当在西班牙进行行业搜索时，相关标题会以西班牙语的形式显示在 `max_locale_queries` 中。

该薪资解析工具以及仅支持英文的过滤条件限制了在其他市场的搜索功能。[地区相关注意事项](https://pvega62.github.io/software/zh/docs/sweepy/locale-caveats.md)中列出了所有差异。

## 一次性使用工具与混合工具流程

Sweepy有两种运行模式。您可以根据需要选择适合的模式，来决定助手应具备多少自主决策的能力。

**一次性流程。** 您的助手会完成所有配置和执行工作，系统会根据简历中的关键词与各个职位的匹配程度来为求职者打分。

```text
create_profile -> run_sweep -> get_results -> export_report (optional)
```

**混合状态流（Hybrid Stateful Flow）：** 在报告生成之前，您的助手会逐一审查每张卡片，并根据自身的判断对它们进行处理。

```text
run_sweep -> get_jobs -> submit_judgments -> render_report
```

即使客户端超时，实时扫描（live sweep）仍可以继续运行。当 `run_sweep` 返回 `sweep_status: "running"` 时，应使用返回的 `job_id` 调用 `get_sweep_status`，直到该过程报告 `completed` 结果。之后再继续执行 `get_jobs`。

:::tip
制作一份可用的报告并不需要使用大型语言模型（LLM）。仅使用`run_sweep`工具，就可以根据确定的字段生成完整的PDF卡片，其效果与终端命令的输出完全一致。
:::

每张卡片显示两个分数标签中的一个。

- `NN% KEYWORD OVERLAP` 来自于那个“确定性引擎”（deterministic engine）。该引擎会将您的简历内容与每一条招聘信息进行比对。
- “- `NN% MATCH`” 来自您的助手；当您使用某个值（`match_pct`）调用 `submit_judgments` 时，它就会出现。

`get_jobs` 会返回`resume_documents`，即每份简历中各部分的文本内容（这些内容会被解析并显示在相应的卡片旁边）。您的助手会按照招聘系统（ATS）的规则来对这些文本进行评分；同时，也会记录下那些在解析过程中被忽略的信息（这些信息会被存储在`concerns`中）。

## 验证并补充扫描结果

将每次扫描的结果视为一组初始数据；随后，将每组结果与招聘信息进行核对。在`run_sweep`之后，检查`skipped_sources`并报告出现问题的数据源。使用`get_jobs`来审核职位要求，然后在助手提交基于大语言模型（LLM）的判断之前，将每个招聘信息与您的简历及个人偏好进行对比。

当您的助手具备网络搜索或信息查询功能时，让它去雇主公司的招聘页面或ATS（ applicant tracking system，申请跟踪系统）上核实那些看起来不错的职位信息。它还可以搜索Sweepy未能找到的相关职位。通过`import_jobs`添加经过核实的、不重复的职位信息，然后使用`render_report`将这些信息包含到报告中。您的助手绝对不能伪造职位信息，也不能用猜测来填补缺失的职位细节。

当网站主机阻止访问、设置请求速率限制或请求超时时，Sweepy的URL检查工具会将该URL标记为“未验证”状态。出现403或429错误并不表示该招聘信息已失效；请尽可能通过可访问的官方渠道确认该招聘信息的有效性，否则应将其视为未验证状态。如果您的辅助工具没有搜索功能，或者相关渠道仍然无法访问，请说明搜索结果可能存在不完整的情况。在出现错误后，请避免使用相同的设置重复进行搜索。

## 连接到 Antigravity 或 Claude Desktop

将 “Sweepy” 添加到您的客户的 MCP 配置文件中。该文件的名称应为 `mcp_config.json` 或 `claude_desktop_config.json`，具体取决于客户的需求。

```json title="mcp_config.json"
{
  "mcpServers": {
    "sweepy": {
      "command": "python",
      "args": [
        "/path/to/sweepy/server.py"
      ]
    }
  }
}
```

将 `/path/to/sweepy` 替换为您 Sweepy 文件夹的绝对路径，然后重启客户端。注册完成后，您可以按照以下方式请求任务：

- 为Alex创建一个Sweepy个人资料，用于搜索纽约市的“律师助理”和“法律助理”职位。他的简历文件位于`path/to/resume.pdf`。
- “使用律师助理的搜索条件进行筛选，显示前5个匹配结果。”
- “从上一次扫描（编号为`alex_rivera_paralegal`）中重新生成PDF文件，并将其保存到`results/`文件夹中。”
- 将 `path/to/notes.md` 转换为 PDF 文件，并将其保存在原始文件旁边。

:::caution[在 Sweepy 文件夹之外写入]
默认情况下，所有用于写入文件的工具都会被保存在 “Sweepy” 文件夹中。如果您尝试将这些文件保存到桌面，系统会提示错误；只有当您将环境变量 “`SWEEPY_ALLOW_EXTERNAL_WRITES`” 的值设置为 “`1`” 之后，该操作才能成功完成。
:::

## 连接 VS Code

VS Code 可以直接连接到 MCP 服务器，无需安装任何额外的扩展程序。

1. 打开命令面板（Command Palette），然后运行 `MCP: Add Server`。
2. 选择“Command (stdio)”，然后输入 `python` 作为命令。接着，将 `server.py` 的绝对路径作为该命令的参数添加进去。
3. 将服务器命名为`sweepy`，然后选择配置目标。
4. 确认Sweepy工具已显示在聊天面板中，然后从那里调用它们。

对于工作区范围内的文件，需要在文件开头添加 `.vscode/mcp.json` 标识。VS Code 的格式要求在文件顶部使用一个顶层 `servers` 对象来定义文件的结构。

```json title=".vscode/mcp.json"
{
  "servers": {
    "sweepy": {
      "type": "stdio",
      "command": "python",
      "args": [
        "/path/to/sweepy/server.py"
      ]
    }
  }
}
```

## 安装 /sweepy 技能

Sweepy 为 Copilot CLI、Claude Code、Antigravity 等能够读取技能信息的命令行工具提供了一项名为 `/sweepy` 的功能。请将包含该功能的文件夹复制到您所使用工具的技能目录（skills directory）中。

```bash title="终端"
cp -r skills/sweepy ~/.claude/skills/sweepy   # adjust to your tool's skills path
```

根据上一节的说明注册 MCP 服务器，然后重启您的工具。该工具描述了三个核心操作流程：

- 通过调用 `create_profile` 启动新的数据抓取任务，接着调用 `run_sweep`。
- 通过调用 `get_results` 查看抓取结果（包括最佳匹配项和相应的操作指南），或通过调用 `get_jobs` 查看所有抓取到的数据。
- 通过同时调用 `export_report` 和 `formats=["csv"]` 将结果导出为 CSV 文件。

该工具还提供了针对不支持 MCP 的命令行工具的备用方案：

```bash title="终端"
sweepy --setup                         # interactive profile wizard
sweepy --profile profiles/your_profile.yaml
sweepy --docx resume.docx              # convert a DOCX resume to PDF
sweepy --convert notes.md              # convert any supported document to PDF
```

## 仅需一条提示即可完成所有设置

复制这条提示并粘贴到任何 AI 命令行会话或集成开发环境（IDE）的聊天框中：

```text
Set up Sweepy on this machine. Complete these steps in order:

1. Clone or download the Sweepy repository.
2. Run `pip install -r requirements.txt` in the repository root.
3. Register `server.py` in the MCP configuration as a stdio server. Use the command `python` and args pointing at `server.py`.
4. Copy the `skills/sweepy` folder into the CLI's skills directory.
```

## 学习更多提示语模式

仓库中的 [AGENTS.md](https://github.com/pvega62/sweepy/blob/main/AGENTS.md) 文档详细说明了工具的使用顺序、各工具的操作指南以及提示语模式。如果您需要比本页面提供的流程更高级的自动化功能，请阅读该文档。
