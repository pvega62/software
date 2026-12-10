# 理解您的搜索结果

> 学习如何阅读PDF报告卡、匹配百分比、职位发布徽章以及CSV导出数据。

您已经完成了首次搜索并生成了每日报告文件。此页面将向您展示Sweepy为您找到的数据。

[打开Alex的律师助理职位搜索样本报告](https://github.com/pvega62/sweepy/blob/main/docs/sample_report.pdf)。该报告显示了一个简历对应的六个匹配结果，可作为参考使用。

## 阅读PDF报告

在您的`results`文件夹中打开PDF文件。Sweepy会生成一个每页显示6个职位信息的目录，职位信息按匹配百分比从高到低排序。

每个职位卡片代表一个当前有效的招聘信息。以下是Alex的律师助理职位搜索结果示例：

```powershell title="样例工作卡"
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

[![Alex的律师助理扫描报告页眉，随后是匹配度为92%的首个法律助理卡片](./sample_report_header.png)](./sample_report_header.png "打开全分辨率图像")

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
当Sweepy找到薪资数据时，Compensation会输出格式化范围。Greenhouse元数据、Lever薪资范围以及Ashby薪酬层级提供结构化字段。纽约市委员会Built In NYC会在每条招聘信息中列出薪资，Sweepy会读取该薪资。Workable不发送薪资数据，因此Sweepy会从招聘文本中提取首个可信数值。

卡片会保留招聘信息中使用的货币单位：小时制职位显示为`$45 - $55 / hour`，月度职位显示为`$8K - $10K / month`，年度职位显示为`$85K - $110K`。系统会忽略与奖金、股权、融资轮次或津贴相关的数值。您可以在个人资料中设置`search.salary_from_description: false`，以仅显示结构化的薪资信息。

[![第2至第4张卡片显示了匹配分数、小时工资、薪资范围，以及一张Sweepy未找到薪资数据的卡片](./sample_report_cards.png)](./sample_report_cards.png “打开全分辨率图片”)

`search.min_salary`过滤器比较年度薪资。Sweepy会将时薪按2,080小时换算，将月薪按12个月换算。随后它会剔除任何最高年度数值仍低于`search.min_salary`的职位。

以其他货币计价的卡片上也会印有以您本国货币计算的金额，并注明汇率生效日期：

```text title="Converted pay on a card"
Comp & Benefits: CA$95,000 - CA$110,000 / year  ≈ 70K - 81K USD / year @ 2026-12-08  |  Not disclosed
```

`report.currency_conversion` 控制它。目标默认使用您的个人资料所在国家的货币，而一个会写入`target: "USD"` 将其固定。转换后的数值在 CSV 和 JSON 文件中显示为`converted_currency`,`converted_min_amount`,`converted_max_amount`,`fx_rate`,`fx_as_of`，以及`converted_comp`. 汇率数据来源于欧洲中央银行的参考数据源`api.frankfurter.app`，这不需要密钥，而且`data/fx/rates.json` 这是一个已锁定的快照，因此离线扫描仍会正常渲染。没有费率的交易对会保留其原始数值，而非显示一个虚构的数值。

“Benefits”部分始终通过`Not disclosed`显示（即不包含模型生成的内容）；而通过MCP连接的模型则会同时将这两部分内容都写入`submit_judgments`中，并可能提供董事会从未公开过的薪酬数据。

### 应用技巧与操作指南
卡片上的提示信息与报告末尾的策略表格具有不同的用途：每张卡片会单独显示其对应的提示信息，而报告则以一个策略表格作为结尾。

**应用技巧**会显示在每张卡片上。评分系统会选出求职申请内容与求职者简历中共有的前三项关键词，并用一句话进行总结；如果这些关键词没有重叠，则提示信息会变为通用性的指导建议。

```text title="应用提示行"
Highlight your Litigation Support, document management, court filings experience in your application.
Tailor your cover letter to the core responsibilities listed in the role.
```

模型可以将`submit_judgments`中的内容替换为`alignment`中的信息。

**操作指南**会在报告的最后一页、所有卡片之后出现，标题为`APPLICATION STRATEGY // DUAL RESUME ROUTING & WORKFLOW PLAYBOOK`。该表格会将“琥珀色角色”（Amber Roles）与“石板色角色”（Slate Roles）进行分类，并说明每份简历涵盖了哪些职位类别。

[![最终卡片及应用策略指南（列出每份简历所涉及的六个职位）](./sample_report_playbook.png)](./sample_report_playbook.png "点击查看高清图片")

通过MCP，助手可以将该策略表格替换为自己的提示信息；只需将文本以纯文本形式传递给`render_report`，系统就会按照您输入的内容进行显示。其中，&和&lt;&gt;符号会保持原样，换行符会被转换为实际的换行，而`**bold**`会用于强调某些内容。Sweepy会将这些提示信息保存在会话数据中，后续渲染时仍会保留这些信息。

每张卡片都链接到该职位发布本身。原发布者提供了雇主的招聘页面，而聚合平台则提供了来源招聘网站。选择`[Apply on <platform> Job Board]` 会在您的浏览器中打开该页面。Sweepy 原生读取来自十家招聘平台（包括 Greenhouse、Lever、Ashby、Workable、SmartRecruiters 和 Workday）的职位信息。 24个全国性招聘平台和18个Computrabajo站点均提供各自的链接。对于Sweepy无法读取的职位发布，系统会在交接区块中显示该渠道的预填搜索链接。

## 职位发布徽章与简历分类

Sweepy会扫描每份求职申请中的详细信息，并为每张卡片添加相应的徽章；徽章会显示在点击链接前该申请所需的工作量（即申请过程的复杂程度）。

- **“Slate卡”**表示标准申请或快速申请流程；申请时需要上传简历和基本联系信息，通常耗时几分钟。
- **“Amber卡”**表示需要撰写较长篇幅的书面回复；申请时会要求提供作品集样本、求职信或关于公司的定制文章。

:::tip[时间管理策略]
可使用这些标识来合理安排提交时间：在15分钟的休息时间内提交5到10份“Slate卡”申请，将“Amber卡”申请留到有充足时间撰写定制回复的时候再提交。
:::

## 使用 CSV 导出功能

除了 PDF 文件外，该引擎还会生成一个配套的 CSV 文件。CSV（Comma Separated Values）表示“逗号分隔的值”，该文件包含原始的表格数据。

PDF适合阅读和打开链接。CSV支持流水线追踪。每行包含48列。卡片字段、招聘信息摘录以及八列追踪字段构成该集合。`export.description_chars`默认将摘录长度设为1,000字符，并在句子边界处截断。将其设为`0`则获取完整正文。该摘录符合Notion单元格2,000字符的限制，在Excel中也能清晰显示。`badge`、`match_score`、`min_amount`、`max_amount`、`currency`、`key_matches`、`missing_skills`和`playbook`列重复PDF中以徽章、百分比、薪资范围和应用提示形式展示的值。

### 按格式划分的覆盖率

扫描会对职位进行一次排名，并将该列表写入每个文件。职位在PDF、PNG、CSV以及JSON中的排名、得分、标题、雇主和链接均保持不变。文件数量会有所不同，因为包含400张卡片的PDF难以阅读。

向导、命令行以及MCP `run_sweep`工具均调用同一流水线，因此这三者都会写入相同的文件。

- **CSV和JSON会列出所有职位。** 行保持排名顺序，即1到N。
- **PDF和PNG会打印前24个职位。** `report.max_cards`（24）和`report.max_postings`（300）都会限制页数，取较小的正值生效。将二者中的任意一个设为`0`即可取消该限制。
- **带上限的PDF会在第一页注明这一点。** 其内容为“此PDF打印300个职位中的前24个。CSV和JSON文件列出全部300个职位。”覆盖率行会在同一句话中提及`24 of 300 Live Links`。
- **空扫描仍会写入所有请求的文件。** PDF会说明没有职位匹配，CSV保留其表头行，而JSON则保留`[]`。如果您已经看过这些职位，导致扫描未发现新内容时，其行为也相同。

### 在 Microsoft Excel 或 Google Sheets 中进行跟踪记录。
该 CSV 文件以八列跟踪信息结尾：`date_applied`、`status`、`interview_stage`、`offer_amount`、`offer_date`、`follow_up_date`、`contact` 和 `notes`。在处理数据流的过程中，请根据实际情况填写这些列的内容。双击 `.csv` 文件可在 Excel 中打开它，或将其上传到 Google Sheets 中。

Sweepy会读取同一用户资料之前的导出数据，并将您的信息复制到最新的文件中。您在周一标记为“Applied”的职位，在周五仍然会显示为“Applied”。匹配功能是基于发布链接进行的，因此即使链接被替换，匹配结果仍会依据职位名称、公司和地点来显示。您可以通过在资料中添加`export.tracking: false`来关闭这些列的显示，或者通过“Sweep设置”来调整相关选项。

### 读取薪资与日期

- **`currency` 指定 Sweepy 存储的标签，而非看板打印的货币。** 解析器读取 `$`、`€` 和 `£`，以及 USD、EUR、GBP、CAD 和 AUD。任何其他货币均回退至 `USD`，因此迪拉姆或奈拉卡可能显示为 `USD`。
- **用作千位分隔符的句点会留下空白。** `45.000 €` 会被解析为 `45.0`，因此范围会收缩，且 `min_amount` 保持为空白。德语、荷兰语、意大利语和葡萄牙语的薪资记录均以这种方式书写。
- **文件名时钟遵循 `export.timezone`。** `local` 使用机器时间，`UTC` 固定协调世界时，而诸如 `Europe/London` 这样的 IANA 名称或诸如 `+01:00` 这样的偏移量，则会用另一个时区对文件进行标记。

[区域设置注意事项](https://pvega62.github.io/software/zh/docs/sweepy/locale-caveats.md) 涵盖美国境外的完整路由。

### 将内容导入 Notion
Notion应用程序会将CSV文件中的数据行添加到其完整的数据库中。它不会更新现有的数据行；因此，只需导入一个CSV文件，之后便可以在Notion中跟踪后续的更改。

要将 CSV 文件导入 Notion 数据库中：
1. 打开您的 Notion 工作区。
2. 创建一个新页面，在“开始使用”（Get started with）选项下选择“表格”（Table）或“看板”（Board）。
3. 在全屏显示的数据库界面中，点击 `...` 菜单，选择“与 CSV 合并”（Merge with CSV），然后选择您生成的 CSV 文件。
4. 将 CSV 文件中的每一列映射到 Notion 中的相应属性。Notion 会为每个表头创建一个属性；如果表头与已存在的属性匹配，数据就会自动填充到这些属性中。

Notion 无法从 CSV 文件中生成关系、汇总数据或计算公式。

## 您已经安装了 Sweepy 并配置好了搜索设置，还阅读了首份搜索结果报告。

现在您已经具备了自动化求职所需的所有工具。每天早上运行搜索任务，然后申请符合要求的职位吧。

祝您好运！

祝您好运。
