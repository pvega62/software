# 理解您的搜索结果

> 学习如何阅读PDF报告卡、匹配百分比、应用程序徽章以及CSV导出数据。

您已经完成了首次搜索并生成了每日报告文件。此页面将向您展示Sweepy为您找到的数据。

[打开Alex的律师助理职位搜索样本报告](https://github.com/pvega62/sweepy/blob/main/docs/sample_report.pdf)。该报告显示了一个简历对应的六个匹配结果，可作为参考使用。

## 阅读PDF报告

在您的`results`文件夹中打开PDF文件。Sweepy会生成一个每页显示6个职位信息的目录，职位信息按匹配百分比从高到低排序。

每个职位卡片代表一个当前有效的招聘信息。以下是Alex的律师助理职位搜索结果示例：

```powershell title="Sample job card"
┌────────────────────────────────────────────────────────────────────────┐
│  Rank: #1                                                              │
│  Match: 92% MATCH                                                      │
│  [SUBMIT: Alex_Rivera_Resume]                                          │
│  [STANDARD / QUICK APPLY]                                              │
│                                                                        │
│  Role: Entry-Level Legal Assistant - NY 2027                           │
│  Company: Milbank LLP                                                  │
│  Location: New York City Metropolitan Area                             │
│                                                                        │
│  Overview: Milbank hires entry-level legal assistants into a           │
│  single practice area, handling case files, document                   │
│  productions, docket monitoring, filings, and cite-checking.           │
│  Key Requirements: A four-year college degree required by the          │
│  time employment commences, plus Microsoft Office and Adobe            │
│  Acrobat proficiency.                                                  │
│  Application Tip: The only stated bar is a four-year degree by         │
│  the start date, and Alex earns one in May 2026.                       │
│                                                                        │
│  Comp & Benefits: $63K - $65K  |  Not disclosed                        │
│  Application Format: Standard Application                              │
│  Apply: [Apply on Linkedin Job Board]                                  │
└────────────────────────────────────────────────────────────────────────┘
```

[![Alex的律师助理职位搜索报告页眉，以及匹配度为92%的第一个职位卡片](./sample_report_header.png)](./sample_report_header.png "点击查看高清图片")

### 匹配百分比得分
该系统会解析职位描述，并将其与从您的简历PDF或Word文件中提取的文本进行比对。职位要求的匹配程度占得分的60%，关键词的匹配程度占剩余的40%：

- **职位要求匹配度**指的是职位描述中已包含的、且您的简历中也存在的文字内容。
- **关键词重叠率**用于衡量您的简历中出现的词汇与招聘信息中重复的词汇数量。

如果评分达到**75%**，说明您的简历和招聘信息在大部分关键词上高度匹配。其中，被标记为“必需”的关键词权重是普通关键词的两倍，而被标记为“优先考虑”的关键词权重则是一半。

当系统生成卡片时，会在分数旁边显示数字`75% KEYWORD OVERLAP`；该标签显示的是综合评分结果（而非仅占40%的关键词匹配比例）。通过Model Context Protocol（MCP）连接的模型可以自行设置评分百分比，此时标签会显示数字`75% MATCH`。示例卡片展示了系统的评分结果；[评分指南](https://pvega62.github.io/software/zh/docs/sweepy/guides/scoring-and-limits.md)中详细说明了评分公式。

数字`get_jobs`表示`resume_documents`中每条简历内容的解析结果。系统会读取该文件内容而非您的关键词列表，并按照求职者跟踪系统的规则进行评分。表格、标题、图片或侧边栏中的关键词权重低于标准正文中的相同关键词。

:::tip
将分数视为一种排名指标：分数越高，说明求职者使用的词汇量越丰富。请查看卡片上的“应用提示”信息，再自行判断求职者的资历、工作范围及职业发展方向。请在同一份报告中比较不同求职者的分数，因为`keywords_weight`会调整整个评分体系的基准。
:::

### 提交状态标识
标签`[SUBMIT: <resume track>]`显示了Sweepy将简历分配到的具体招聘岗位。如果您的个人资料中指定了相关岗位名称（`resume.tracks`），系统会将简历发送到与该岗位匹配度最高的招聘信息对应的分类中；标签会使用该分类的颜色进行显示。对于只包含一份简历的个人资料，系统会使用简历文件名作为分类名称。

### 薪资与福利信息
当Sweepy获取到薪资数据时，会以格式化的方式展示薪资范围。Greenhouse元数据、Lever提供的薪资区间以及Ashby设定的薪酬等级可作为参考依据。纽约市的招聘信息会明确列出薪资信息，Sweepy会自动读取这些数据；若招聘信息未提供薪资信息，系统会从招聘文本中提取最可靠的薪资数值。

卡片会保留招聘信息中使用的货币单位：小时制职位显示为`$45 - $55 / hour`，月度职位显示为`$8K - $10K / month`，年度职位显示为`$85K - $110K`。系统会忽略与奖金、股权、融资轮次或津贴相关的数值。您可以在个人资料中设置`search.salary_from_description: false`，以仅显示结构化的薪资信息。

[![第2至第4张卡片显示了匹配分数、小时工资、薪资范围，以及一张Sweepy未找到薪资数据的卡片](./sample_report_cards.png)](./sample_report_cards.png “打开全分辨率图片”)

`search.min_salary`过滤器用于比较年度薪资：Sweepy会将时薪（按2,080小时计算）和月薪（按12个月计算）进行转换；随后会剔除那些年度薪资低于`search.min_salary`的职位。

“Benefits”部分始终通过`Not disclosed`显示（即不包含模型生成的内容）；而通过MCP连接的模型则会同时将这两部分内容都写入`submit_judgments`中，并可能提供董事会从未公开过的薪酬数据。

### 应用技巧与操作指南
卡片上的提示信息与报告末尾的策略表格具有不同的用途：每张卡片会单独显示其对应的提示信息，而报告则以一个策略表格作为结尾。

**应用技巧**会显示在每张卡片上。评分系统会选出求职申请内容与求职者简历中共有的前三项关键词，并用一句话进行总结；如果这些关键词没有重叠，则提示信息会变为通用性的指导建议。

```text title="Application Tip lines"
Highlight your Litigation Support, document management, court filings experience in your application.
Tailor your cover letter to the core responsibilities listed in the role.
```

模型可以将`submit_judgments`中的内容替换为`alignment`中的信息。

**操作指南**会在报告的最后一页、所有卡片之后出现，标题为`APPLICATION STRATEGY // DUAL RESUME ROUTING & WORKFLOW PLAYBOOK`。该表格会将“琥珀色角色”（Amber Roles）与“石板色角色”（Slate Roles）进行分类，并说明每份简历涵盖了哪些职位类别。

[![最终卡片及应用策略指南（列出每份简历所涉及的六个职位）](./sample_report_playbook.png)](./sample_report_playbook.png "点击查看高清图片")

通过 MCP，助理可以用自己的策略备注替换该表格。 将文本作为纯文本传递给 `render_report`，渲染结果将与您输入的内容非常接近。& 符号和尖括号保持不变，换行符将转换为行间距，而 `**bold**` 会添加强调效果。Sweepy 会将该笔记与当前会话一起保存。后续渲染时该笔记仍会保留。

### 可点击链接
每张卡片都会链接到相应的求职申请页面；原生阅读器会直接打开雇主的招聘页面，而聚合工具则会提供来源招聘平台的链接。点击`[Apply on <platform> Job Board]`后，相关页面会在浏览器中打开。Sweepy会从Greenhouse、Lever、Ashby、Workable以及Built In NYC等平台直接获取职位信息；可选的`openroles`和`jobdrop`引擎还会添加Workday平台的职位信息。

## 求职申请徽章与简历分类

Sweepy会扫描每份求职申请中的详细信息，并为每张卡片添加相应的徽章；徽章会显示在点击链接前该申请所需的工作量（即申请过程的复杂程度）。

- **“Slate卡”**表示标准申请或快速申请流程；申请时需要上传简历和基本联系信息，通常耗时几分钟。
- **“Amber卡”**表示需要撰写较长篇幅的书面回复；申请时会要求提供作品集样本、求职信或关于公司的定制文章。

:::tip[时间管理策略]
可使用这些标识来合理安排提交时间：在15分钟的休息时间内提交5到10份“Slate卡”申请，将“Amber卡”申请留到有充足时间撰写定制回复的时候再提交。
:::

## 使用 CSV 导出功能

除了 PDF 文件外，该引擎还会生成一个配套的 CSV 文件。CSV（Comma Separated Values）表示“逗号分隔的值”，该文件包含原始的表格数据。

该PDF文件适合阅读，同时支持链接打开。CSV文件则便于数据追踪。每行包含卡片中的所有字段以及职位描述片段。Sweepy将描述片段截断至1,000个字符，并在句子结尾处进行截断处理；这样片段既能符合Notion表格的2,000字符限制，也能在Excel中清晰显示。`badge`、`match_score`、`min_amount`、`max_amount`、`currency`、`key_matches`、`missing_skills`和`playbook`这几列分别显示了PDF文件中的数值（以徽章、百分比、薪资范围或应用提示的形式）。CSV文件还包含了PDF文件未涵盖的职位信息（默认仅显示前24张卡片的数据）。

### 在 Microsoft Excel 或 Google 表格中进行跟踪

该 CSV 文件以八列跟踪信息结尾：`date_applied`、`status`、`interview_stage`、`offer_amount`、`offer_date`、`follow_up_date`、`contact` 和 `notes`。在处理数据流的过程中，请根据实际情况填写这些列的内容。双击 `.csv` 文件可在 Excel 中打开它，或将其上传到 Google Sheets 中。

Sweepy 会读取同一配置文件之前的导出数据，并将您的条目复制到最新文件中。您在周一标记为 **已应用** 的职位，到周五仍显示为 **已应用**。匹配操作基于职位发布链接进行，因此即使链接已被替换，系统仍会通过职位名称、公司和地点进行匹配。 您可以在个人资料中通过 `export.tracking: false` 禁用这些列，或从 **Sweep 设置** 中进行设置。

### 将内容导入 Notion
Notion应用程序会将CSV文件中的数据行添加到其完整的数据库中。它不会更新现有的数据行；因此，只需导入一个CSV文件，之后便可以在Notion中跟踪后续的更改。

要将 CSV 文件导入 Notion 数据库中：
1. 打开您的 Notion 工作区。
2. 创建一个页面，然后在“**入门**”下选择**表格**或**看板**。
3. 在全屏数据库界面中打开 `...` 菜单，选择 **与 CSV 合并**，然后选择您生成的文件。
4. 将 CSV 文件中的每一列映射到 Notion 中的相应属性。Notion 会为每个表头创建一个属性；如果表头与已存在的属性匹配，数据就会自动填充到这些属性中。

Notion 无法从 CSV 文件中生成关系、汇总数据或计算公式。

## 每日求职流程

现在您已经具备了自动化求职所需的所有工具。每天早上运行搜索任务，然后申请符合要求的职位吧。

现在，您已经具备了实现求职自动化所需的一切条件。每天早上运行一次筛选，然后向最匹配的职位投递简历。

祝您好运。
