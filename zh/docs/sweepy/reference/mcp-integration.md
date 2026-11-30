# 使用 MCP 通过 AI 助手运行 Sweepy

> 将 Sweepy 内置的 MCP 服务器连接到 Antigravity、Claude Desktop 或 VS Code，从而在对话中直接执行相关操作。

AI 助手可以代您运行 Sweepy——您只需描述所需的功能，助手会为您调用 Sweepy，而无需您手动输入终端命令。

这种连接依赖于 **模型上下文协议（Model Context Protocol, MCP）**。MCP 是一种通用语言，用于将 AI 助手与计算机上安装的工具进行交互。Sweepy 自带 MCP 服务器（位于 `server.py`），并通过 `stdio` 协议进行通信，因此无需打开网络端口。

:::note
MCP 是可选的。即使不接入任何 AI 助手，Sweepy 也能完全通过终端命令运行。该服务器在同一引擎之上添加了对话界面，也把模型的判断力加到 Sweepy 已有的确定性评分与过滤之上。
:::

## 在您连接之前

- 完成 [安装](https://pvega62.github.io/software/zh/docs/sweepy/installation.md)，确保 Python 及 Sweepy 的依赖项已安装。`mcp` 和 `anyio` 包会随 `requirements.txt` 一起提供。
- 记录 `server.py` 的绝对路径，并将其粘贴到客户端配置中。
- 更改客户端 MCP 配置后，请重启客户端。

## 可用的工具

Sweepy 向 AI 助手提供了十三种工具，每种工具都有特定的功能：

| 工具 | 功能说明 |
| :--- | :--- |
| `create_profile` | 从 PDF 或简历文件中生成、验证并保存个人资料信息。 |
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

[MCP 工具参考文档](https://pvega62.github.io/software/zh/docs/sweepy/reference/mcp-tool-reference.md) 提供了更多详细信息，包括每个参数的用途、默认值以及相关行为说明。

## 选择求职搜索引擎

当您省略 `sources_config` 时，`create_profile` 会启用内置的 JobSpy 与 ATS 引擎，也会启用已正确安装且默认值有效的可选引擎。该工具返回 `enabled_engines` 和 `engines_not_enabled`，因此您能看到哪些引擎已运行、哪些仍需配置。

OpenRoles 只搜索您列出的公司招聘板。启用前请先添加公司别名。Apify 可能产生费用，如需要请自行启用。

Sweepy 不会自动安装可选软件包。您不必为每次搜索都选择引擎；只有当某个引擎需要额外设置、需要付费服务授权或受搜索条件限制时，才需要明确选择。

当您明确指定使用哪些引擎时，请传递 `sources_config`。Sweepy 会保留这一选择，而不再添加其他引擎。下面这段 JSON 选择两个引擎：

```json
{
  "enabled": ["jobspy", "openroles"],
  "openroles": {"companies": ["figma", "stripe"]}
}
```

## 一次性使用工具与混合工具的工作流程

Sweepy 有两种运行模式可供选择。根据您希望助手自主决策的程度来选择合适的模式。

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
生成一份可用的报告并不需要大语言模型（LLM）。仅凭 `run_sweep` 工具就能从确定性字段生成完整的卡片 PDF，效果与在终端中执行扫描完全一致。
:::

每张卡片显示两种得分标签中的一种：

- `NN% KEYWORD OVERLAP` 来自确定性匹配引擎，它会把您的简历内容与每条招聘信息逐一比对。
- `NN% MATCH` 来自您的助手，当您用某个值（`match_pct`）调用 `submit_judgments` 时就会出现。

`get_jobs` 会返回每份简历中各个部分的解析结果（即 `resume_documents`），这些结果会显示在对应的卡片旁边。您的助手会按照招聘系统（ATS）的解析规则对这些文本进行评分，同时也会记录下解析过程中可能遗漏的信息（这些信息会被保存在 `concerns` 中）。

## 验证并补充清扫结果

把每次扫描结果当作起始集合，然后逐个匹配项与招聘信息核对。执行 `run_sweep` 之后，检查 `skipped_sources` 并报告数据源错误。先用 `get_jobs` 查看职位，再结合简历与您陈述的偏好逐条比对招聘信息，之后才让助手提交大模型判断。

如果您的助手具备联网或搜索工具，请让它在雇主招聘页或其 ATS 上核实有希望的职位。它还可以搜索 Sweepy 漏掉的合适职位，通过 `import_jobs` 加入已验证且不重复的发布信息，再用 `render_report` 把这些职位纳入报告。助手不得编造职位，也不得用猜测补齐缺失的职位详情。

当目标主机拒绝访问、限制请求频率或超时时，Sweepy 的 URL 检查器会把部分地址保留为未验证状态。403 或 429 并不能证明职位已过期。条件允许时，请在可访问的雇主来源上确认该职位，否则按未验证处理。如果您的助手没有搜索工具，或者来源始终无法访问，请说明结果可能不完整。出现错误后，不要用未改动的设置重复同一次扫描。

## 连接到 Antigravity 或 Claude Desktop

把 Sweepy 加入客户端的 MCP 配置文件，文件名依客户端而定：`mcp_config.json` 或 `claude_desktop_config.json`：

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

- *“为 Alex 创建一个 Sweepy 个人资料，搜索纽约市的远程技术写作职位。简历位于 `path/to/resume.pdf`。”*
- *“用 writer 个人资料跑一次扫描，显示前 5 个匹配结果。”*
- *“根据上次 pedro_writer 扫描重新生成 PDF，并保存到桌面。”*
- *“把 `path/to/notes.md` 转成 PDF，放在原文件旁边。”*

:::caution[在 Sweepy 文件夹之外写入]
默认情况下，所有写入工具都限制在您的 Sweepy 文件夹内。在您把环境变量 `SWEEPY_ALLOW_EXTERNAL_WRITES` 设为 `1` 之前，保存到桌面的请求会失败。
:::

## 连接到 VS Code

VS Code 可以直接连接到 MCP 服务器，无需安装任何额外的扩展程序。

1. 打开命令面板（Command Palette），然后运行 `MCP: Add Server`。
2. 选择 **Command (stdio)**，接着输入 `python` 作为命令，并将 `server.py` 的绝对路径作为参数传递给该命令。
3. 为服务器命名 `sweepy`，然后选择配置目标。
4. 确认“Sweepy”工具已显示在聊天面板中，然后从那里调用它们。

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

## 安装 /sweepy 技能

Sweepy 为 Copilot CLI、Claude Code、Antigravity 等支持读取技能的命令行工具提供了一项名为 `/sweepy` 的技能。请将该技能文件所在的文件夹复制到您所使用工具的技能目录中。

```bash title="Terminal"
cp -r skills/sweepy ~/.claude/skills/sweepy   # adjust to your tool's skills path
```

按上一节注册 MCP 服务器，然后重启您的工具。该技能文档说明了三个核心流程：

- 通过调用 `create_profile`，然后调用 `run_sweep` 来**开始新的抓取**。
- **查看抓取结果**：调用 `get_results` 可获取最相关的匹配结果和操作手册，调用 `get_jobs` 可获取完整的卡片集。
- 通过调用 `export_report` 并指定 `formats=["csv"]`，**将结果导出为 CSV 文件**。

该技能还涵盖了在没有 MCP 支持的情况下如何使用命令行工具的备用方案。

```bash title="Terminal"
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

## 了解更多提示模式

该仓库的 [AGENTS.md](https://github.com/pvega62/sweepy/blob/main/AGENTS.md) 文件详细说明了工具的排序规则、针对每个工具的使用指南以及提示模式。如果您希望实现比本页面上展示的流程更高级的自动化功能，可以阅读这份文档。
