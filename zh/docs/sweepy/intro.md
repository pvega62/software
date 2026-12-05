# 了解 Sweepy

> 了解 Sweepy 如何在 79 个招聘板、21 个国家招聘网站和 42 个国家范围内自动化您的求职工作。

Sweepy 可自动在多个招聘平台上为您进行求职。只需一条指令，即可收集空缺职位并读取您的简历。随后，Sweepy 会根据您的技能对每个职位进行评分，并生成每日匹配报告。

您可通过配置文件让 Sweepy 适应您的职业发展路径。选择职位名称，例如“律师助理”、“分析师”或“协调员”。

## 认识 Alex

在本指南中，您将跟随 **Alex** 的脚步。Alex 刚刚获得政治学学位，希望在 **纽约市** 寻找 **律师助理** 和 **法律助理** 职位。 Alex 从未使用过终端、编写过代码，甚至_连 YAML 文件都没见过_。

本指南将带领您和 Alex 从初始设置到实现完全自动化的职位筛选。Sweepy 会根据真实的简历对最匹配的职位进行评分，并生成一份您可以每天使用的 PDF 目录。

:::note
使用 Sweepy 无需任何编程经验。本指南将从零开始详细讲解每个步骤。
:::

## 功能

Sweepy 为您提供更快找到下一份工作的所有必要工具：

- **多平台搜索**会扫描四个内置引擎。雇主读者可访问 Greenhouse、Ashby、Lever、Workable、SmartRecruiters、Workday、Personio、Recruitee、Rippling 和 Built In NYC 的招聘板。无密钥源返回 JSON，四个聚合器需要一个免费密钥，JobSpy 则读取 LinkedIn、Indeed、Glassdoor、ZipRecruiter、Google Jobs、Bayt、Naukri 和 BDJobs。可通过三个可选引擎扩充列表。
- **按行业而非职位列表筛选**可从 23 个 SOC 主组中选择一个。一个行业提供 7 至 9 个搜索职位名称以及 32 至 53 个更广泛的岗位名称识别列表。它还会列出要排除的职位名称以及某个字段所期望的资质。
- **美国境外的搜索**覆盖九个地区内的 42 个国家、21 个国家招聘板、18 个 Computrabajo 网站以及 19 个 Adzuna 国家。Sweepy 按国家路由 Indeed，并替换为本地职位名称。它会过滤掉标明其他国家的招聘帖子。
- **智能简历评分**会读取您的简历 PDF 或 Word 文件并提取您的技能。Sweepy 将每条招聘帖子路由至一个简历追踪路径，然后依据该路径的简历对其进行评分。该引擎无需 API 密钥或付费服务即可运行。
- **失效链接过滤**会在您查看每条招聘帖子之前对其进行检查。当链接返回已消失状态、软 404 页面或连接错误时，Sweepy 会丢弃该招聘帖子。速率限制、机器人拦截和服务器错误仍会让该招聘帖保留在您的报告中，并标记为 `unverified`。
- **每日 PDF 报告**会将您的结果汇编成一个高密度 PDF 目录。默认情况下，每页包含六张卡片，配有可点击链接、已披露薪资范围和彩色徽章。
- **流程追踪电子表格**会导出包含 41 列的 CSV，涵盖所有卡片字段以及 1,000 字符的招聘帖摘录，同时还附带用于其他工具的 JSON 文件。CSV 以八个求职追踪列结尾。这些列涵盖申请日期、状态、面试阶段、录用金额、录用日期、跟进日期、联系人及备注。Sweepy 会保留您输入的值，以便后续对同一个人资料进行多次扫描。请在 Microsoft Excel、Google Sheets 或 Notion 中打开该 CSV。PDF 提供一次带可点击申请链接的排序阅读流程。该电子表格记录整个流程，包括超出 PDF 卡片限制的岗位。

## 工作原理

一次成功的扫描包含五个阶段：

1. **加载您的个人资料。** Sweepy 会读取您的配置文件，其中包含您的职位名称、工作地点和简历路径。
2. **发现职位。** Sweepy 会查询招聘平台和职位信息源，寻找匹配的招聘信息。
3. **验证链接。** Sweepy 会检查每个链接，并剔除返回“已失效”状态、软 404 页面或连接错误的职位。链接无法验证的职位仍保留在处理流程中，并标记为 `unverified`。
4. **计算匹配度。** Sweepy 会解析您的简历 PDF 或 Word 文件，并为每个职位计算加权匹配百分比。
5. **生成报告。** Sweepy 将结果汇总为格式化的 PDF 文件，并导出为 CSV 或 JSON 格式。

**图表**

```mermaid
flowchart TD
    A["加载个人资料<br/>职位名称、地点、简历路径"] --> B["发现岗位<br/>招聘平台和职位源"]
    B --> C["验证链接"]
    C -->|已消失、软404或错误| D["删除发布"]
    C -->|可访问| E["继续发布"]
    C -->|速率限制、机器人拦截、5xx| F["继续发布，标记为未验证"]
    E --> G["将<br/>简历关键词与发布内容进行匹配评分"]
    F --> G
    G --> H["生成报告<br/>PDF、CSV、JSON"]
```

**ASCII**

```text title="ASCII 图表"
 [Load profile]
   job titles, location, resume path
        |
        v
 [Discover roles]
   hiring platforms and job feeds
        |
        v
 [Validate links]
        |
        +--> gone, soft-404, or error ---- drop posting
        |
        +--> reachable ------------------- keep posting
        |
        +--> rate limit, bot block, 5xx -- keep it, marked unverified
        |
        v
 [Score matches]
   resume keywords against the posting
        |
        v
 [Generate reports]
   PDF, CSV, JSON
```

## 限制

Sweepy 设计上仅覆盖了就业市场的一个狭窄领域。通过 [模型上下文协议 (MCP) 服务器](https://pvega62.github.io/software/zh/docs/sweepy/reference/mcp-integration.md) 将其与语言模型配对后，该模型将接管机械性的默认操作。 当“Solo 向导”和 MCP 列显示相同的行为时，该限制将同时影响 Sweepy 的这两个版本。

| 限制 | Solo 向导 | 配合 MCP 服务器 | 解决方法 |
|---|---|---|---|
| 匹配分数 | 统计您的简历与招聘帖之间的共享关键词数量。卡片显示为 `KEYWORD OVERLAP`。| `submit_judgments` 可自行设置百分比，卡片显示为 `MATCH`。模型会按照申请人跟踪系统解析简历的方式对解析后的简历进行评分。| 从 **Sweep 设置**面板中调高 `resume.keywords_weight`，并手动添加 `resume.synonyms` 个分组。向导会将同义词的处理交由您自行决定。|
| 薪资与福利 | 打印从结构化招聘板字段或招聘帖文本中读取的已披露薪资范围。福利始终显示为 `Not disclosed`。| `submit_judgments` 可提供任一数值。| 请在您的 CSV 导出中填写 `comp` 和 `benefits` 列。|
| 徽章与应用格式 | 会根据引擎中的固定关键词列表推断 Amber 或 Slate。| `submit_judgments` 可覆盖这两个字段。| 在采信徽章之前，请对照实时招聘帖进行核实。|
| 摘要、任职要求及申请提示 | 会从招聘帖中提取文本，并依据您的简历对其进行评分。| `submit_judgments` 会重写这些内容，而 `render_report` 支持自定义规则集。| 请在您的 CSV 或 JSON 导出中编辑这些字段。|
| 恢复文本 | 读取 PDF 和 Word 文件的文本层。扫描结果不会返回任何内容以供评分。 | 模型通过视觉读取扫描内容，并传入技能。 | 在 `resume.must_have_skills` 中列出您的技能。向导中的必备技能步骤涵盖此项。 |
| 覆盖范围 | 通过四个内置引擎读取十个雇主阅读源、21 个全国性招聘板、六个无密钥数据源以及四个带密钥的聚合源。可选引擎可再添加 49 个招聘板。 | `import_jobs` 会从任意来源追加职位。 | 向 `data/sources/` 添加种子行，或在 `sources.<reader>` 中命名招聘板。 |
| 职位数据源 | 在启用之前处于关闭状态。每个数据源针对每个职位最多返回过去 3 天内的 25 条招聘信息。 | 同一开关。 | 在 `sources.jobspy` 下切换某个站点，例如 `glassdoor`。 |
| 用其他货币支付 | 读取 `$`、`€` 和 `£`，以及 USD、EUR、GBP、CAD 和 AUD。任何其他货币均回退至 `USD`，且用作千位分隔符的句点会导致该字段留空。 | 同一解析器。 | 在信任最低薪资之前读取 `currency` 列，或删除 `min_salary` 并按得分排序。 |
| 其他语言的职位标题和筛选条件 | 地方职位标题通过面向八个语区的行业区块提供。轮班、日程和资质筛选条件仅与英文术语匹配。 | 同一限制。 | 设置 `search.locale`，并填写地方招聘实际使用的术语。 |
| 链接检查 | 连接错误会剔除该招聘条目。 | 同上。 | 保留 JSON 导出文件，并在公司网站上重新核查您的首要目标。 |
| PDF 长度 | 将 PDF 的卡片数量上限设为 24 张，并在第一页标注完整计数。 | 同上。 | 设置 `report.max_cards`。值为 0 时取消上限，您的 CSV 和 JSON 导出将列出所有职位。 |
| 抓取器脆弱性 | 当招聘板更改其标记或收紧速率限制时，抓取器会失效。 | 同上。 | 使用 `--debug` 运行，然后使用 `--logs`，以列出源错误。源错误永远不会阻止扫描。 |

## 指南路线图

本指南将分四个步骤进行：

1. **在** 您的计算机上安装 Sweepy。参见 [安装](https://pvega62.github.io/software/zh/docs/sweepy/installation.md)。
2. **配置** 个性化求职档案，例如 Alex 的纽约市律师助理档案。参见 [设置 Sweepy](https://pvega62.github.io/software/zh/docs/sweepy/setup.md)。
3. **运行** 您的首次自动化求职扫描，并观察其运行过程。参见 [首次扫描](https://pvega62.github.io/software/zh/docs/sweepy/first-sweep.md)。
4. **阅读** 您的自定义 PDF 报告，并理解匹配得分、徽章和应用策略。参见 [理解结果](https://pvega62.github.io/software/zh/docs/sweepy/understanding-results.md)。
5. 从23行业目录中**选择字段**，跳过标题列表。参见[领域](https://pvega62.github.io/software/zh/docs/sweepy/reference/sectors.md)。
6. 使用美国以外市场所需的设置进行**海外搜索**。参见[区域注意事项](https://pvega62.github.io/software/zh/docs/sweepy/locale-caveats.md)。

:::tip[Sweepy 的托管位置]
Sweepy 是开源软件。 阅读[源代码](https://github.com/pvega62/sweepy)，在[问题](https://github.com/pvega62/sweepy/issues)中报告故障测试板，或从 [发布页面](https://github.com/pvega62/sweepy/releases)下载 ZIP 文件。GitHub 允许您无需账户即可访问以上三项内容。
:::
