# 认识 Sweepy

> 支持跨职业和国家搜索职位信息，但对市场覆盖范围有明确限制。

Sweepy 可以自动帮助您在多个招聘平台上搜索工作。只需一个命令，它就能收集所有空缺职位信息，并读取您的简历。随后，Sweepy 会根据您的技能对每个职位进行评估，每天生成一份匹配报告。

Sweepy 支持从其包含 23 个分类的目录中搜索各类职业或行业的职位名称。它会根据您所在的国家从可用的信息源中进行搜索，不过不同信息源的覆盖范围各不相同。Sweepy 无法保证能够全面覆盖整个就业市场。

## 认识亚历克斯

在本指南中，您将跟随亚历克斯（Alex）的步骤进行操作。亚历克斯刚刚获得政治学学位，希望在纽约市找到兼职律师（Paralegal）或法律助理（Legal Assistant）的工作。他从未使用过终端（terminal），也没有编写过代码，甚至从未见过YAML这样的文件。

本指南将指导您和Alex从系统设置开始，逐步完成整个自动化求职流程。Sweepy会根据您的简历筛选出最匹配的职位信息，并生成一个PDF目录，供您日常使用。

:::note
使用 Sweepy 无需任何编程经验。本指南会从零开始详细解释每一步操作。
:::

## 功能

Sweepy为您提供了一切所需的功能，帮助您更快地找到下一份工作。

- **多平台搜索**：该功能会扫描四个内置的搜索引擎。JobSpy 可读取各类招聘网站的信息，而其他系统则覆盖特定的市场范围；雇主使用的 ATS（申请跟踪系统）能够读取指定的招聘网站或精选的招聘列表。无需输入密码即可获取数据（返回值：JSON），有四个聚合工具提供免费的访问权限，另外还有三个可选的搜索引擎可以提供更多信息来源。
- **“Sectors”而非“标题列表”**：从23个SOC（Security Operations Center）主要类别中选择一个。每个类别会提供7到9个搜索职位名称，以及更广泛的32到53个角色名称列表。同时，该列表还会列出需要排除的职位名称以及系统所要求的资质要求。
- **在美国以外的地区进行的搜索**覆盖了42个国家（包含9种语言设置）、21个国家级招聘网站、18个Computrabajo平台以及19个Adzuna平台。Sweepy会根据国家对Indeed的搜索结果进行分类，并使用当地的职位名称进行展示；同时，它会过滤掉那些明确提及其他国家的招聘信息。
- **智能简历评分系统**：该系统会读取您的 PDF 或 Word 格式的简历文件，并提取其中的技能信息。Sweepy 会将每份简历分配到相应的评分类别中，随后根据这些技能对简历进行评分。该系统无需使用 API 密钥或付费服务即可运行。
- **失效链接过滤**：在您查看任何招聘信息之前，系统会先对其进行检查。如果链接无法访问（返回“404”错误页面或连接失败），该招聘信息将被自动屏蔽。不过，由于速率限制、机器人拦截或服务器故障等原因，某些招聘信息仍可能出现在您的报告中，并会被标记为 `unverified`。
- **每日PDF报告**会将您的分析结果整理成一份高密度的PDF文件。每页默认包含六张卡片，这些卡片带有可点击的链接、公开的薪资范围以及颜色编码的标识符。
- **Pipeline Tracker电子表格**会导出一份包含41列的CSV文件，其中包含了所有卡片信息以及每条招聘信息的1000个字符摘录；同时还会附带一个JSON格式的文件，供其他工具使用。该CSV文件的最后八列用于记录招聘流程的相关信息，包括申请日期、状态、面试阶段、薪资金额、录用日期、跟进日期、联系人及备注等信息。Sweepy会保存用户输入的数据，以便后续对同一候选人进行再次筛选。用户可以在Microsoft Excel、Google Sheets或Notion中打开这份CSV文件；PDF版本则提供了可点击的应聘链接，便于查看招聘详情。该电子表格记录了整个招聘流程的所有信息，甚至包括超出CSV文件显示限制的角色信息。

## 工作原理

一次成功的“扫荡”（sweep）通常包括五个阶段：

1. **加载您的个人资料。** Sweepy 会读取您的配置文件，该文件中包含了您的职位名称、工作地点以及简历文件的路径。
2. 2. **发现职位信息。** Sweepy会查询招聘平台和职位信息源，以找到匹配的职位发布内容。
3. 3. **验证链接。** Sweepy 会检查所有链接；如果链接失效（返回“404”错误页面或连接失败），相关帖子将被删除。那些链接无法验证的帖子仍会留在系统中，并标记为 `unverified`。
4. 4. **匹配评分。** Sweepy 会解析您的简历 PDF 或 Word 文件，并为每个职位计算出一个加权匹配百分比。
5. 5. **生成报告。** Sweepy会将处理结果编译成格式化的 PDF 文件，或通过 JSON 导出为 CSV 文件。

**图表**

```mermaid
flowchart TD
    A["加载个人资料（包括职位名称、工作地点以及简历文件路径）。"] --> B["查找招聘平台及职位信息。"]
    B --> C["验证链接的有效性。"]
    C -->|如果链接失效或出现“404”错误，应停止显示该内容。| D["若链接仍可访问，继续发布招聘信息。"]
    C -->|遵守发布频率限制；若被机器人识别为恶意行为，应停止发布。| E["即使链接被标记为“未验证”，仍可继续发布招聘信息。"]
    C -->|根据简历中的关键词与招聘信息进行匹配评估。| F["生成报告（格式：PDF、CSV）。"]
    E --> G["Score matches<br/>resume keywords against the posting"]
    F --> G
    G --> H["Generate reports<br/>PDF, CSV, JSON"]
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

## 限制条件

Sweepy 的设计初衷是仅覆盖就业市场的某个特定领域。通过 [模型上下文协议（Model Context Protocol, MCP）服务器](https://pvega62.github.io/software/zh/docs/sweepy/reference/mcp-integration.md)，该工具可以与特定的语言模型配合使用，由模型来处理所有相关的自动化流程。当 “Solo” 向导和 MCP 功能显示相同的结果时，这种限制会同时影响到 Sweepy 的两个版本。

| 限制 | 单独使用 | 需要MCP服务器 | 变通方案 |
|---|---|---|---|
| 匹配得分 | 比较您的简历与招聘信息中出现的关键词数量。该卡片显示为 `KEYWORD OVERLAP`；| `submit_judgments` 设置自定义的匹配百分比，卡片上会显示 `MATCH`。该模型会根据求职者跟踪系统的解析方式对简历进行评分。| 从 **Sweep Settings** 面板中调整 `resume.keywords_weight` 的值，并手动添加 `resume.synonyms` 分组。向导会保留同义词信息供您参考。 |
| 薪酬与福利 | 会显示公开的薪酬范围（这些信息可以从结构化的董事会数据字段或相关公告文本中获取）；福利部分的描述始终以 “`Not disclosed`” 开头。 | 如果公司提供了某种福利或价值，应填写 “`submit_judgments`”。 | 请在 CSV 导出文件中填写 “`comp`” 和 “`benefits`” 两列的内容。 |
| 徽章（Badges）与应用程序的格式（App Format） | 根据引擎中预先设定的关键词列表，判断用户选择的是“Amber”还是“Slate”。 | `submit_judgments` 会覆盖这两个字段的值。 | 在相信某个信息之前，请先将该徽章与实时的发布内容进行比对（即确认徽章是否确实与相应的发布内容相关联）。 |
| 摘要、要求及申请技巧 | 从招聘信息中提取相关内容，并根据您的简历进行评估。 | `submit_judgments` 用于重新编写这些内容；`render_report` 用于接受自定义的申请流程。 | 在您的 CSV 文件中编辑相关字段，或通过 JSON 进行导出。 |
| 简历文本 | 用于读取 PDF 和 Word 文件中的文本内容。扫描结果不会被用于评分。 | 该模型通过视觉识别技术来读取这些文本，并提取其中的技能信息。 | 请在 `resume.must_have_skills` 中列出您的技能。向导中的“必备技能”步骤会指导您完成这一操作。 |
| Coverage | 该系统通过四个内置的数据采集引擎，可以读取来自 10 家雇主的信息、21 个国家级数据平台、6 个无需输入密码即可获取数据的平台，以及 4 个需要输入密码才能访问的数据聚合平台。此外，还可以通过可选的扩展引擎来进一步读取来自其他 49 个数据平台的信息。 | `import_jobs` 可以从任何地方追加角色（即把角色添加到现有的列表中）。 | 在 `data/sources/` 中添加种子行（即用于繁殖的植物系），或在 `sources.<reader>` 中为这些种子行命名。 |
| 招聘信息推送功能 | 在启用之前处于关闭状态。每个推送会为每个职位返回过去3天内的最多25条招聘信息。 | 使用相同的开关进行控制。 | 可以在`sources.jobspy`下切换不同的网站，例如`glassdoor`。 |
| 用另一种货币进行支付。 | 支持读取的货币代码包括：`$`、`€`、`£`，以及美元（USD）、欧元（EUR）、英镑（GBP）、加元（CAD）和澳元（AUD）。其他货币的代码则默认为`USD`；当使用句点（.）作为千位分隔符时，对应的货币信息会显示为空（即不显示任何具体数值）。 | 使用的是同一个解析器。 | 在决定选择某款地板之前，请先阅读`currency`栏中的信息；如果需要进一步比较不同产品的性能，可以点击`min_salary`并按照评分结果对它们进行排序。 |
| 以其他语言呈现的标题及筛选条件 | 当地的标题会通过特定的板块（sector block）显示，支持八种不同的语言版本。 “Shift”、“Schedule”以及“Credential”相关的过滤器仅适用于英文术语。 | 同样的限制条件。 | 集合 `search.locale`, 并写出本地招聘广告中实际使用的术语。 |
| 链接检查（Link Checks） | 由于出现了连接错误，该帖子被删除了。 | Same. | 保留 JSON 的导出功能，并再次在公司网站上查看您的主要目标（即需要优先关注的对象）。 |
| PDF文件的大小/长度 | 将PDF文件中的角色数量限制为24个，并在第一页上显示完整的角色列表名称。 | 同上。 | 设置参数为`report.max_cards`：该设置会取消对角色数量的限制；如果将参数设置为JSON，CSV文件及导出的列表中将包含所有角色信息。 |
| Scrapper的脆弱性（即Scrapper材料本身的易损坏性） | 当某个平台更改其定价规则或提高费率限制时，该系统就会出现故障（即无法正常运行）。 | Same. | 先运行 `--debug`，再运行 `--logs`，以列出源代码中的错误。源代码中的错误不会阻止整个扫描过程的继续进行。 |

## 指南路线图

本指南分为六个步骤进行讲解：

1. 在您的电脑上安装 **Sweepy**。请参阅 [安装指南](https://pvega62.github.io/software/zh/docs/sweepy/installation.md)。
2. 2. **配置**一个个性化的求职资料，就像亚历克斯在纽约市的律师助理职位申请中所使用的资料一样。请参考[如何使用Sweepy](https://pvega62.github.io/software/zh/docs/sweepy/setup.md)进行设置。
3. 3. 运行您的第一个自动化任务（job sweep），并观察其运行过程。请参考[首次扫描示例](https://pvega62.github.io/software/zh/docs/sweepy/first-sweep.md)。
4. 4. 请仔细阅读您的自定义PDF报告，了解匹配结果、获得的徽章以及申请策略。详情请参阅[理解结果](https://pvega62.github.io/software/zh/docs/sweepy/understanding-results.md)。
5. 从包含23个行业的目录中选择一个行业，忽略标题列表。详情请参见[行业分类](https://pvega62.github.io/software/zh/docs/sweepy/reference/sectors.md)。
6. 6. 使用适用于美国以外市场的设置进行“海外搜索”。请参阅[区域设置相关注意事项](https://pvega62.github.io/software/zh/docs/sweepy/locale-caveats.md)。

:::tip[Sweepy 所在位置]
Sweepy 是一个开源项目。您可以阅读其[源代码](https://github.com/pvega62/sweepy)，在[Issues](https://github.com/pvega62/sweepy/issues)中报告任何问题，或从[Releases](https://github.com/pvega62/sweepy/releases)下载ZIP文件。GitHub允许您无需注册账户即可访问所有这些资源。
:::
