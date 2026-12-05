# 使用 MCP 通过 AI 助手运行 Sweepy

> 将 Sweepy 内置的 MCP 服务器连接到 Antigravity、Claude Desktop 或 VS Code，从而在对话中直接执行相关操作。

AI 助手可以代您运行 Sweepy——您只需描述所需的功能，助手会为您调用 Sweepy，而无需您手动输入终端命令。

这种连接依赖于 **模型上下文协议（Model Context Protocol, MCP）**。MCP 是一种通用语言，用于将 AI 助手与计算机上安装的工具进行交互。Sweepy 自带 MCP 服务器（位于 `server.py`），并通过 `stdio` 协议进行通信，因此无需打开网络端口。

:::note
MCP是可选的。Sweepy完全可通过终端命令运行，无需任何AI助手。该服务器在同一引擎之上添加了对话层。它还允许您的助手对每项匹配进行判断，并记录候选人为何契合。
:::

## 在您连接之前

- 完成 [安装](https://pvega62.github.io/software/zh/docs/sweepy/installation.md)，确保 Python 及 Sweepy 的依赖项已安装。`mcp` 和 `anyio` 包会随 `requirements.txt` 一起提供。
- 记录 `server.py` 的绝对路径，并将其粘贴到客户端配置中。
- 更改客户端 MCP 配置后，请重启客户端。

## 可用的工具

Sweepy向您的助手公开十七个工具。每个工具返回一个JSON有效载荷。每个工具声明四个提示：只读、破坏性、幂等性和开放世界。

| 工具 | 功能说明 |
| :--- | :--- |
| `engine_catalog` | 报告某个地点的所有引擎、棋盘和种子数量，以及哪些国家棋盘服务于该地点。 |
| `configure_engines` | 将引擎和棋盘选择应用到已保存的配置文件中。 |
| `create_profile` | 从 PDF 或简历文件中生成、验证并保存个人资料信息。 |
| `profile_interview_questions` | 返回向导的问题，以便助手运行相同的面试。 |
| `create_profile_from_interview` | 根据问题ID对齐面试回答，从而构建配置文件。 |
| `set_portfolio` | 将作品集链接、文件或项目列表附加到已保存的个人资料中。 |
| `run_sweep` | 在后台执行五阶段处理流程并存储结果。 |
| `get_sweep_status` | 监控正在进行的任务并报告进度。 |
| `get_jobs` | 按得分排序返回当前会话中的所有结果。 |
| `submit_judgments` | 根据 AI 助手的判断替换某些数据字段。 |
| `import_jobs` | 将其他地方验证过的任务添加到当前会话中。 |
| `render_report` | 将当前会话中的结果导出为 PDF 格式。 |
| `get_results` | 从磁盘读取最新的处理结果。 |
| `export_report` | 从现有数据重新生成 PDF、PNG、CSV 或 JSON 文件。 |
| `clear_history` | 删除某个个人资料的已报告内容。 |
| `convert_document` | 将支持的文档转换为 PDF 格式。 |
| `convert_docx` | 将 DOCX 格式的简历转换为 PDF 格式。 |

请参阅[MCP工具参考](https://pvega62.github.io/software/zh/docs/sweepy/reference/mcp-tool-reference.md)。其中列出了所有参数、默认值、有效载荷和提示。

## 选择求职搜索引擎

助手从`engine_catalog`开始。该工具报告安装状态、凭证就绪情况、国家覆盖范围、配置文件所在国家的种子数量，以及哪些国家棋盘服务于该地点。它不进行选择。助手会对证据进行权衡。

`configure_engines`随后将选择写入已保存的配置文件中。它接受`engines`、`boards`和`locale_sites`，且在文件更改之前，每个适配器都会通过其预检。`dry_run`在不写入的情况下报告计划。

当您省略`sources_config`时，`create_profile`会启用内置的JobSpy和申请人跟踪系统（ATS）引擎，以及安装正常且默认值有效的可选引擎。该工具返回`enabled_engines`和`engines_not_enabled`，因此您可以查看哪些引擎正在运行，哪些仍需设置。

OpenRoles仅搜索您列出的公司棋盘。当您未指定任何棋盘时，`engine_catalog`会报告它将要读取的`seeded_boards`。Sweepy不会自动安装可选包。仅在某个引擎需要设置、凭证或搜索约束时，才显式选择引擎。

当您显式选择引擎时，请传递`sources_config`。Sweepy会保留该选择，而不会添加其他引擎。此JSON选择两个引擎：

```json
{
  "enabled": ["jobspy", "openroles"],
  "openroles": {"companies": ["figma", "stripe"]}
}
```

## 在美国境外执行搜索

助手传递该地点，Sweepy据此解析国家：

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

该地点设置三条规则：

- **必须有一个国家委员会为其服务。** `locale_sites` 对英国接受 `reed`，但对伦敦搜索拒绝 `mcf`，因为该委员会服务于新加坡。
- **`search.country` 覆盖该地点。** 指定 `GB` 的个人资料即使在位置字符串存在歧义时也会保留该路由。
- **标题语言随国家而定。** 西班牙语板块搜索会将西班牙语标题放入 `max_locale_queries` 预算内。

薪资解析器和仅限英语的过滤器会限制其他市场的搜索。[区域注意事项](https://pvega62.github.io/software/zh/docs/sweepy/locale-caveats.md) 列出了所有差异。

## 一次性使用工具与混合工具的工作流程

Sweepy有两种运行模式可供选择。根据您希望助手自主决策的程度来选择合适的模式。

**一次性流程。** 您的助手会完成所有配置和运行工作，系统会根据简历中的关键词重叠情况为每个职位打分。

```text
create_profile -> run_sweep -> get_results -> export_report (optional)
```

**混合式有状态流程。** 在报告生成之前，您的助手会逐一审查每张卡片，并对它们做出自己的判断。

```text
run_sweep -> get_jobs -> submit_judgments -> render_report
```

即使客户端超时，实时扫描（live sweep）仍可以继续运行。当 `run_sweep` 返回 `sweep_status: "running"` 时，使用返回的 `job_id` 调用 `get_sweep_status`，直到该过程报告 `completed` 结果。之后再继续执行 `get_jobs`。

:::tip
编制一份可用的报告并不需要大型语言模型（LLM）。仅凭 `run_sweep` 工具即可根据确定性字段生成完整的卡片 PDF，与终端扫描产生的结果一致。
:::

每张卡片显示两种得分标签中的一种：

- “- `NN% KEYWORD OVERLAP`” 来自于该系统的确定性匹配引擎；该引擎会将您的简历内容与每条招聘信息进行逐一比对。
- “- `NN% MATCH`” 来自您的助手；当您使用某个值（`match_pct`）调用函数 `submit_judgments` 时，它就会出现。

`get_jobs` 返回 `resume_documents`，即每条简历轨迹的解析文本，并将其置于卡片旁边。您的助手按照招聘启事的 ATS 解析方式对该文本进行评分，然后记录解析器在 `concerns` 中会丢失的内容。

## 验证并补充清扫结果

将每次扫描结果都视为初始集合，随后对照招聘启事验证每一条匹配项。完成 `run_sweep` 后，检查 `skipped_sources` 并报告来源失败情况。使用 `get_jobs` 审查职位，然后在助手提交 LLM 判断之前，将每个招聘启事与您的简历及所述偏好进行比较。

当您的助手拥有网页或搜索工具时，要求其验证雇主职业页面或其 ATS 上有潜力的职位。它还可以搜索 Sweepy 错过的相关职位。通过 `import_jobs` 添加已验证且无重复的招聘启事，然后连同 `render_report` 一起纳入报告中。您的助手不得编造招聘启事，也不得用猜测填补缺失的职位详情。

当主机阻止访问、对请求实施速率限制或超时时，Sweepy 的 URL 检查器会将某些 URL 保留在未验证状态。403 或 429 错误并不能证明招聘启事已过期。尽可能在可访问的雇主来源上确认该职位列表，否则将其视为未验证。如果您的助手没有搜索工具，或者来源仍不可访问，则应披露结果可能不完整。发生错误后，避免在设置未更改的情况下重复扫描。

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

将 `/path/to/sweepy` 替换为您 Sweepy 文件夹的绝对路径，然后重启客户端。注册完成后，您可以像这样请求任务：

- *"为Alex创建一个Sweepy个人资料，其正在纽约搜索助理律师和法律助理职位。简历位于`path/to/resume.pdf`。"*
- *"使用助理律师个人资料运行检索，并显示前5个匹配结果。"*
- *"从上一次`alex_rivera_paralegal`检索重新生成PDF，并将副本保存到`results/`文件夹中。"*
- 将 `path/to/notes.md` 转换为 PDF 文件，并将其保存在原始文件旁边。

:::caution[在 Sweepy 文件夹之外写入]
每个写入工具默认都位于您的 Sweepy 文件夹内。在将 `SWEEPY_ALLOW_EXTERNAL_WRITES` 环境变量设置为 `1` 之前，保存到桌面的请求都会失败。
:::

## 连接到 VS Code

VS Code 可以直接连接到 MCP 服务器，无需安装任何额外的扩展程序。

1. 打开命令面板（Command Palette），然后运行 `MCP: Add Server`。
2. 选择 **Command (stdio)**，接着输入 `python` 作为命令，并将 `server.py` 的绝对路径作为参数传递给该命令。
3. 为服务器命名 `sweepy`，然后选择配置目标。
4. 确认Sweepy工具已出现在聊天面板中，然后从该面板调用它们。

对于工作区范围内的文件，将 `.vscode/mcp.json` 添加到您的项目中。VS Code 的格式使用一个顶层的 `servers` 对象：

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

## 该技能还提供了针对不支持 MCP 的命令行工具的备用方案。

Sweepy 为 Copilot CLI、Claude Code、Antigravity 等支持读取技能的命令行工具提供了一项名为 `/sweepy` 的技能。请将该技能文件所在的文件夹复制到您所使用工具的技能目录中。

```bash title="终端"
cp -r skills/sweepy ~/.claude/skills/sweepy   # adjust to your tool's skills path
```

根据上一节的说明注册 MCP 服务器，然后重启您的工具。该工具文档描述了三个核心业务流程：

- 要开始新的数据抓取操作，请先调用 `create_profile`，然后再调用 `run_sweep`。
- 要查看抓取结果，可以调用 `get_results` 查看最匹配的条目和对应的操作方案（playbooks），或者调用 `get_jobs` 查看全部数据卡片（card set）。
- 通过调用 `export_report` 并传入 `formats=["csv"]`，将结果导出为 CSV 文件。

该技能还涵盖了在没有 MCP 支持的情况下如何使用命令行工具的备用方案。

```bash title="终端"
sweepy --setup                         # interactive profile wizard
sweepy --profile profiles/your_profile.yaml
sweepy --docx resume.docx              # convert a DOCX resume to PDF
sweepy --convert notes.md              # convert any supported document to PDF
```

## 通过一个命令即可完成所有设置

将此提示复制并粘贴到任何 AI 命令行会话或集成开发环境（IDE）的聊天框中：

```text
Set up Sweepy on this machine. Complete these steps in order:

1. Clone or download the Sweepy repository.
2. Run `pip install -r requirements.txt` in the repository root.
3. Register `server.py` in the MCP configuration as a stdio server. Use the command `python` and args pointing at `server.py`.
4. Copy the `skills/sweepy` folder into the CLI's skills directory.
```

## 了解更多提示模式（Learn more about prompt patterns）

该仓库的 [AGENTS.md](https://github.com/pvega62/sweepy/blob/main/AGENTS.md) 文件详细说明了工具的排序规则、针对每个工具的使用指南以及提示模式。如果您希望实现比本页面上展示的流程更高级的自动化功能，可以阅读这份文档。
