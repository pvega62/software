# Sweepy 开发者参考手册

> 将每个 Sweepy 流程阶段（pipeline stage）映射到执行该阶段的模块（module），然后查看这些模块的列表、依赖关系以及支持的 Python 版本。

Sweepy 是一个基于 Python 的小型项目，其核心运行引擎非常简单（即结构较为扁平）。本页面将每个处理流程（pipeline stage）与负责执行该流程的模块相对应起来，这样您就能清楚地知道应该在哪里进行修改。

## 目标受众

如果您计划修改 Sweepy 的代码或添加新的招聘信息来源，请阅读此页面。审阅者可以借助该文档来了解如何处理拉取请求（pull request）。该文档仅涵盖内部细节，包括模块、依赖关系以及 Python 版本等信息。

:::tip
如果您想执行扫描操作，请跳过此页面。请从[安装](https://pvega62.github.io/software/zh/docs/sweepy/installation.md)开始操作。
:::

## 管道阶段与模块

`swee.py` 会按顺序执行五个阶段。终端会将每个阶段的输出分别显示为 `[1/5]` 到 `[5/5]`。

| 阶段 | 模块 | 其功能 |
|:------|:-------|:-------------|
| 1. 加载个人资料 | `engine/config.py` | 此操作会加载并验证您的个人资料。该模块中的向导会负责生成相应的个人资料内容。 |
| 1. 地点解析 | `engine/countries.py`, `engine/locations.py` | 从 `search.country` 中读取国家名称或地点名称，然后根据您设置的位置、半径以及地名数据库来构建区域筛选条件。 |
| 1. 1. 规划方案的名称（或标题） | `engine/sectors.py`, `engine/locales.py` | 它将输入内容（形式为 `search.sectors`）转换为查询语句以及相应的识别结果（即这些内容的名称），随后还会添加与该用户所在国家相关的本地化信息（即该国家特有的名称或描述）。 |
| 2. 发现可用角色 | `engine/discovery.py` | 运行已启用的引擎，并对每个平台进行分类。 |
| 2. 阅读雇主信息板块 | `engine/sources/` | 当 `sources.seed_lists.enabled` 为真时，会获取指定的雇主信息板块内容；否则会获取预设的列表。 |
| 2. 阅读国家委员会文件 | `engine/sources/locale_boards.py` | 国家板注册表：国家规则、区域入口、各板的解析器，以及那个`LOCALE_SITES` 每位读者注册时填写的表格。 |
| 2. 搜索论坛主持人 | `engine/site_search.py` | 将个人资料标题转换为`site:` 针对 Brave、Tavily 或您自己的 SearXNG 的查询，将按照您选择的频率进行，并缓存一天。它通过`engine/secrets.py`. |
| 2. 2. 阅读与密钥相关的服务（即那些涉及密钥处理或管理的服务） | `engine/adapters/keyed_api_adapter.py` | 通过环境变量键来查询 Adzuna、Jooble、USAJobs 和 Findwork 这些招聘网站的相关信息。 |
| 2. 去重处理 | `swee.py` | 将处理结果合并为每个职位链接对应的单独卡片。 |
| 2. 按地点过滤 | `engine/locations.py` | 应用国家筛选和地区筛选功能。`unknown_location` 用于确定哪些行是“不可读的”（即需要进一步处理的行）。 |
| 2. 打捞失踪者的遗体 | `engine/backfill.py` | 读取未附带发布文本的热门职位列表中的发布文本，范围限定在`backfill_limit`. 它还会收集每个页面所指向的雇主ATS链接，供租户采集使用。 |
| 2. 宣布主板已损坏 | `engine/board_health.py` | 将返回 404 或 410 的招聘板记录七天，并存储每个招聘板的路由产出率（`routing_yields.json`）。403、429 或超时绝不会淘汰招聘板。 |
| 2. 路由共享招聘板 | `engine/routing.py` | 根据学习到的产出率为每个共享招聘板指定一个负责引擎，并在负责引擎无结果或遇到 429 时规划有界补抓。 |
| 2. 扩充董事会名单 | `engine/board_discovery.py` | 从Wayback CDX索引、urlscan.io、Ashby客户页面以及磁盘上的雇主名称中筛选潜在租户。`swee.py --discover-boards` 负责运行它。 |
| 通过“shift”和“credential”进行过滤 | `engine/filters.py` | 仅当用户资料中设置了相关条款时，才会显示该招聘信息；如果过滤条件会导致招聘列表为空，则该信息会被隐藏。 |
| 3. 3. 验证 URL 的有效性 | `engine/validator.py` | 它会使用 “HTTP `HEAD`” 的请求来检查每个链接，并在请求失败时使用 “`GET`” 作为备用方案。同时，该系统会自动删除那些已经失效（不再有效）的帖子。 |
| 4. 根据简历进行评分 | `engine/scorer.py` | 从招聘信息中提取关键词和简历中的内容，然后对这些内容进行评分（`0.6 * job_cover + 0.4 * resume_cover`）。该系统会标记那些需要求职者提供书面回答的招聘信息。 |
| 5. 路由简历信息 | `engine/enrich.py` | 选择与用户查询内容匹配度最高的简历，并为其分配相应的徽章颜色。 |
| 5. 拓展卡片 | `engine/enrich.py` | 生成卡片摘要、报酬明细和定制的小费说明文本。它还会通过以下方式将外币价格转换为个人资料中的货币：`engine/currency.py`. |
| 5. 默认卡片PDF格式 | `engine/report.py` | 默认每页显示6张卡片，并返回页面总数。|
| 5. 旧版表格PDF格式 | `engine/pdf_builder.py` | 当您的配置设置为`report.style: legacy`时，会生成表格格式的输出。|
| 5. 数据导出功能 | `engine/exporter.py` | 从相同的卡片列表中导出48列数据（CSV格式），并按照指定顺序保存；可根据需求将页面图像转换为PNG格式。|
| 5. 工作进度跟踪功能 | `engine/tracking.py` | 添加了8个用于跟踪进度的字段，并能读取之前的导出数据以确保输入信息的准确性。|
| 5. 链接生成功能 | `engine/handoff.py` | 为每个被屏蔽的渠道生成一个预填充的搜索链接。|
| 5. 报告文件命名规则 | `engine/timefmt.py` | 在报告文件名中应用`export.timezone`的命名规则。|

`engine/session.py` 用于存储基于Model Context Protocol (MCP)流程生成的卡片数据。这些卡片通过每个职位链接的唯一哈希值进行索引，确保数据访问的安全性（线程安全）。

### 需要修改的内容

| 您希望修改的部分 | 从这里开始修改 |
|:-------------------|:---------|
| 职位来源或相关端点信息 | `engine/sources/`；`data/sources/`中的种子列表为可选补充信息 |
| 新的国家/地区筛选设置 | `engine/sources/locale_boards.py` 和 `LOCALE_SITES` |
| 国家/地区的路由规则或地点名称 | `engine/countries.py` 和 `engine/locations.py` |
| 行业类别、别名或排除条件 | `data/sectors/` 和 `engine/sectors.py` |
| 当地的职位名称 | `data/sectors/*.yaml`，随后是`engine/locales.py` |
| 轮班安排或资格认证相关术语 | `engine/filters.py` |
| 匹配结果的评分方式 | `engine/scorer.py` |
| 卡片上显示的内容 | `engine/enrich.py`，随后是`engine/report.py` |
| 链接的验证方式 | `engine/validator.py` |
| 搜索凭证的存储方式 | `engine/secrets.py` （该商店）和`engine/site_search.py` （服务提供商呼叫） |
| 该`site:` 查询内容或论坛管理员 | `engine/site_search.py`, 然后`engine/config.py` 用于向导 |
| 外币价格兑换成多少 | `engine/currency.py`; 快照是`data/fx/rates.json` |
| 哪些版块被视为“在线”版块 | `engine/board_health.py`、`data/sources/<platform>_dead.txt` 和 `data/sources/routing_yields.json` |
| 命令行参数 | `swee.py` |
| MCP工具的相关设置 | `server.py` |

:::tip
`server.py` 该模块导入与命令行工具相同的引擎组件。在修改任何引擎组件后，请务必测试MCP相关的路径，因为更改可能会影响两个入口点的功能。
:::

## 模块参考

### 入口点说明

| 模块（Module） | 功能/用途（Purpose）|
|:-------|:--------|
| `swee.py` | 五阶段管道的主要协调器及 `argparse` 命令行入口点。 |
| `server.py` | 模型上下文协议（Model Context Protocol）：该协议由服务器实现，用于将引擎工具提供给人工智能助手使用。`stdio` 表示提供这些工具的服务器；`get_jobs` 表示该服务器会返回解析后的简历文本，以便助手直接评估简历内容，而非仅依赖简历中的关键词列表。 |

### 引擎模块

| 模块（Module） | 功能/用途（Purpose）|
|:-------|:--------|
| `engine/config.py` | 提供交互式向导；同时进行YAML加载和验证操作。 |
| `engine/discovery.py` | 用于所有引擎的抓取任务协调工具；能够检测申请跟踪系统（ATS）的存在，并实现数据去重功能。 |
| `engine/validator.py` | 将链接的运行状态检查与“软 404 错误”检测功能结合使用；无法验证其有效性的链接仍会继续被测试。 |
| `engine/scorer.py` | 简历信息的提取、百分比匹配（`0.6 * job_cover + 0.4 * resume_cover`）、标签添加以及针对每条记录的评分。 |
| `engine/enrich.py` | 用于卡片内容的丰富处理（如摘要、薪酬信息、路由跟踪等），以及提供个性化的建议。 |
| `engine/session.py` | 一种线程安全的卡片存储系统，为具有状态性的管理控制平台（MCP）流程提供稳定的唯一标识符。 |
| `engine/report.py` | 默认的卡片布局文件为 PDF 格式，其边界范围由 `report_limit` 确定；该边界值同时满足 `max_postings` 和 `max_cards` 中的较小值。数据扫描的日志记录以及 MCP 评估流程均以 `report_limit` 作为关键参考点（或“基准点”）。 |
| `engine/pdf_builder.py` | 用于`report.style: legacy`的旧版表格布局PDF文件。 |
| `engine/exporter.py` | 支持 CSV 和 JSON 格式的文件导出；同时还可以将报告 PDF 文件转换为 PNG 格式的位图图像。系统会先对各个角色的重要性进行排序，然后将该排序结果传递给相应的导出工具；即使某个任务的排序结果为“无重要性”（即该任务不需要被处理），系统仍会生成用户请求的所有文件。 |
| `engine/tracking.py` | 追踪列以及之前导出的数据延续内容。 |
| `engine/docx.py` | 如何将文件格式 “DOCX” 转换为 PDF 格式？转换过程中可以使用参数 “`python-docx`” 和 “`reportlab`”；如果转换失败，还可以使用 Microsoft Word 作为备用方案来进行文件处理。 |
| `engine/documents.py` | 用于`--convert`的处理程序的文档分发功能，支持DOC、文本、Markdown和PDF格式的文件。 |
| `engine/logging.py` | 可选择是否启用调试日志功能（该功能位于 `logs/` 下）。 |
| `engine/cache.py` | 由查询和引擎设置的 SQLite 数据缓存，缓存有效期为 1 小时。 |
| `engine/circuit_breaker.py` | 计算连续出现的源代码错误数量，并在冷却期间暂停相关调用。 |
| `engine/engine_defaults.py` | 共享的默认站点列表和引擎设置，这些设置被设计为无需导入即可使用，以避免出现循环依赖的问题。 |
| `engine/engines.py` | 用于三种可选引擎的适配器注册表及安装程序。 |
| `engine/history.py` | 这是已报告职位信息的持久性记录；每日扫描仅会显示新发布的职位信息。 |
| `engine/normalize.py` | 将原始的引擎数据行转换为统一的格式，以便在共享的发布系统中使用。 |
| `engine/salary.py` | 当某个论坛（board）未提供结构化的薪资信息时，系统会从发布的文本中提取薪资相关数据。 |
| `engine/sweep_config.py` | 将共享引擎的默认设置应用于当前配置文件。 |
| `engine/updater.py` | 基于 Git 的更新检查以及检出过程中依赖项的重新安装。 |
| `engine/countries.py` | 国家注册信息以及根据ISO代码分类的Indeed、Adzuna等招聘平台的路由信息。 |
| `engine/locations.py` | 负责数据解析、地名库管理、半径范围扩展以及位置过滤的功能模块。 |
| `engine/locales.py` | 包含42个国家的本地化设置信息及对应的地区名称标签的地图。 |
| `engine/sectors.py` | 行业目录管理、别名处理、数据筛选机制以及查询计划器。 |
| `engine/filters.py` | 用于调整搜索结果顺序、安排执行时间以及处理认证信息的过滤器；同时具备防止返回空结果的机制。 |
| `engine/backfill.py` | 用于获取那些未附带职位详细信息的顶级职位信息的模块。 |
| `engine/harvest.py` | 收集到的职位列表及其对应的国家标签信息。 |
| `engine/handoff.py` | 为Sweepy无法读取的招聘渠道预先生成的搜索链接。 |
| `engine/fonts.py` | PDF文件的字体显示设置（包括非Latin-1字符的显示方式）。 |
| `engine/timefmt.py` | 报告文件名的时区处理规则。 |
| `engine/portfolio.py` | 用于获取个人作品集信息的来源以及针对不同项目的信息检索功能。 |
| `engine/resolve.py` | 用于匹配职位标题和公司名称的辅助工具，这些工具被多个阅读器组件共享使用。 |
| `engine/routing.py` | 跨 `jobspy` 和 `jobdrop` 的招聘板归属、学习到的产出率覆盖以及有界补抓规划。 |

### 确定性数据源（Deterministic Sources）

| 模块（Module） | 功能/用途（Purpose）|
|:-------|:--------|
| `engine/sources/__init__.py` | 从 `data/sources/` 导出数据并加载种子列表。 |
| `engine/sources/_common.py` | 为HTTP头部信息、标题预过滤以及HTML到文本的转换提供共享辅助功能。 |
| `engine/sources/greenhouse.py` | Greenhouse 招聘信息获取工具。 |
| `engine/sources/ashby.py` | Ashby 招聘信息获取工具。 |
| `engine/sources/lever.py` | 用于获取职位信息的工具（Lever Posting Fetcher）。 |
| `engine/sources/workable.py` | 可用的小部件 API 获取器。 |
| `engine/sources/smartrecruiters.py` | SmartRecruiters 招聘信息获取工具。 |
| `engine/sources/workday.py` | Workday CXS 数据获取工具（支持分页、标题搜索功能，以及数据加载机制）。 |
| `engine/sources/personio.py` | Personio XML 数据源获取工具。 |
| `engine/sources/recruitee.py` | 用于获取求职者信息的 API。 |
| `engine/sources/rippling.py` | Rippling Board API 数据获取工具。 |
| `engine/sources/builtinnyc.py` | 用于抓取“Built In NYC”类别信息的工具。|
| `engine/sources/computrabajo.py` | 用于从18个拉丁美洲网站获取职位信息的工具（Computrabajo）。|
| `engine/sources/locale_boards.py` | 包含21个国家级招聘平台的信息、各平台的规则以及对应的解析器。|
| `engine/sources/world_boards.py` | 额外的国家及州级论坛，每个论坛都有各自的页面结构。共计十七个，包括Eluta、Alberta和Bandana。 |
| `engine/sources/africa_boards.py` | MyJobMag的三个托管服务：CareerJunction和Tanitjobs。|

### 引擎适配器（Engine Adapters）

| 模块（Module） | 功能/用途（Purpose）|
|:-------|:--------|
| `engine/adapters/__init__.py` | 用于将引擎名称映射到相应适配器的注册表。|
| `engine/adapters/base.py` | `ScraperAdapter` 表示基类；`User-Agent` 表示共享的头文件（即所有程序都会使用的头文件）；还有一些用于生成结果数据结构的辅助工具。 |
| `engine/adapters/jobspy_adapter.py` | `python-jobspy` 聚合适配器，支持四个招聘平台，包括 LinkedIn、Indeed、Glassdoor 和 ZipRecruiter。 |
| `engine/adapters/ats_adapter.py` | 用于连接`engine/sources/`中十个雇主读取设备的适配器。 |
| `engine/adapters/free_api_adapter.py` | 用于处理那些不需要用户名或密码即可访问的招聘平台的数据的适配器。|
| `engine/adapters/keyed_api_adapter.py` | 用于Adzuna、Jooble、USAJobs和Findwork等招聘平台的适配器；该适配器支持通过环境变量进行预处理。|
| `engine/adapters/hirehunt_adapter.py` | 可选的Hirehunt招聘平台适配器。|
| `engine/adapters/openroles_adapter.py` | 可选的OpenRoles招聘平台适配器。|
| `engine/adapters/jobdrop_adapter.py` | 可选的Jobdrop招聘平台适配器。|

### 数据、脚本与测试（Data, Scripts, and Tests）

| 路径（Path） | 功能/用途（Purpose）|
|:-----|:--------|
| `data/sources/*.txt` | 用于存储招聘平台、公司、组织及分类信息的种子数据列表；每条记录可能包含职位数量和国家标签。|
| `data/geo/` | `cities.csv`（涵盖244个国家的34,255个城市），`countries.json`（252个国家，5,429个行政区划），`us_zips.csv`和`us_cities.csv`。结账时会包含所有这四个文件。`tools/fetch_geo_data.py`会更新这些数据。`--postal <CC>`会将一个国家的邮政信息表写入`data/geo/postal/<CC>.csv`，该文件位于git之外。 |
| `data/sectors/*.yaml` | 包含23个行业相关的数据文件：行业名称、别名、排除条件、本地职位名称、所需资质等信息。|
| `tools/make_sector_profile.py` | 根据行业信息生成公司档案，并验证用户指定的招聘平台是否包含相关职位。|
| `tools/probe_workday_seeds.py` | 探针`workday_candidates.txt`会读取并记录那些给出正确答案的设备的状态（即“板子”的状态）。 |
| `tools/probe_openroles_seeds.py` | 验证OpenRoles平台上的公司列表。|
| `tools/resolve_boards.py` | 将公司名称映射到对应的ATS（Application Tracking System）招聘平台。|
| `tools/prune_ats_boards.py` | 删除那些不再有效的代码行。 |
| `tools/fetch_geo_data.py` | 下载`data/geo/`中的四个文件，并使用`--postal <CC>`逐个国家地构建邮政信息表。 |
| `scripts/make_sample.py` | 用于生成`docs/`中存储的示例报告的工具。 |
| `tests/` | 共有56个pytest测试文件，每个文件对应一个功能模块：适配器、配置设置、国家信息、文档处理、PDF格式转换、数据引擎、数据过滤、历史记录、语言设置等。其他文件涉及日志记录、报告生成、薪资计算、数据评分、行业分类、服务器交互、会话管理、数据源处理等功能。 |

:::note
每当修改`discovery.py`、`exporter.py`或`pdf_builder.py`时，需添加相应的测试文件，并将其放入`tests/`中。
:::

## 依赖项

运行时所需的包来自`requirements.txt`；版本号应与该文件中的版本一致。

| 包名 | 版本号 | 在Sweepy中的作用 |
|:--------|:--------|:------------------------|
| `reportlab` | 5.0.1 | 生成带有可点击链接的PDF报告。 |
| `pymupdf` | 1.28.2 | 从简历PDF中提取文本并转换为PNG格式。 |
| `python-docx` | 1.2.0 | 读取`.docx`中的简历内容，并将其转换为PDF格式（无需使用Word软件）。 |
| `requests` | 2.32.5 | 连接ATS（应用跟踪系统）的接口，检查每个职位链接是否有效。 |
| `beautifulsoup4` | 4.15.0 | 从Greenhouse、Lever、Workable和Built In NYC等数据源中解析数据。 |
| `pyyaml` | 6.0.3 | 读写YAML中的用户信息。 |
| `questionary` | 2.1.1 | 驱动交互式向导的运行。 |
| `prompt-toolkit` | 3.0.53 | 处理向导中的交互式文本输入。 |
| `python-jobspy` | 1.2.0 | 无需API凭证即可抓取LinkedIn、Indeed和ZipRecruiter上的职位信息。 |
| `pandas` | 2.2.3 | 对职位信息进行结构化处理，并生成CSV和JSON格式的输出文件。 |
| `mcp` | 1.30.0 | 运行Model Context Protocol服务器。 |
| `anyio` | 4.12.1 | 执行异步数据传输任务。 |
| `tzdata` | 2026.5 | 在Windows系统中提供IANA区域数据库的支持，因此`export.timezone`可以接受类似`America/New_York`这样的名称作为参数。 |

`requirements.txt` 还列出了一个可选的包；当需要使用Word生成PDF时，请取消注释`docx2pdf`。

- `docx2pdf` (0.5.2，可选) 在Windows系统上通过Microsoft Word将DOCX内容转换为PDF格式。Sweepy会在系统安装了Microsoft Word时自动执行此操作。

:::note
标记为`mcp`的版本被故意保留为1.x版本。2.x版本的SDK仅支持2026年7月28日之后的协议版本。如果客户端尝试使用`server/discover`版本进行通信，然后自动切换到`initialize`版本，将会收到`-32022`错误。VS Code的Copilot功能也会遵循这种回退机制。
:::

:::tip
`pandas` 同样故意保持2.x版本；Pandas 3.x需要Python 3.11或更高版本，而持续集成（CI）环境仍使用Python 3.10进行测试。
:::

### 开发包（`requirements-dev.txt`）

| 包名 | 版本 | 功能/用途 |
|:--------|:--------|:-------------|
| `pytest` | 9.1.1 | 在 `tests/` 中运行测试套件。 |
| `pytest-cov` | 7.1.0 | 支持`swee.py`、`server.py`和`engine/scorer.py`的报告生成功能。 |
| `ruff` | 0.17.0 | 对代码进行语法检查，并对导入的模块进行排序。 |
| `tomli` | 2.2.1 | 为 Python 3.10 测试运行提供 `tomllib`。 |

```bash title="终端（Terminal）"
pip install -r requirements.txt
pip install -r requirements-dev.txt
ruff check .
pytest -q
```

## 要求及支持的 Python 版本

| 项目名称 | 详细信息 |
|:-----|:-------|
| Python 要求 | Sweepy 需要 Python 3.10 或更高版本，并且所有模块都使用 3.10 的语法。 |
| 测试范围 | 在 `.github/workflows/ci.yml` 中，持续集成（CI）工作流程在 Ubuntu 系统上运行 Python 3.10、3.11 和 3.12。 |
| “Lint target” 是一个编程术语，指的是在代码审查或自动化代码质量检查过程中需要被检测的对象（例如特定的代码文件、代码模块或代码片段）。通过使用代码分析工具（如 Lint），可以识别出这些对象中存在的潜在问题（如语法错误、代码风格不规范等问题），从而帮助开发者提高代码的质量。 | `pyproject.toml` 会破坏`target-version = "py310"`的结构；而这个仅存在于较新版本中的设计（构造）同样无法通过质量检查（即“lint”测试）。 |
| 行长度 | Ruff 规定每行最多只能包含 100 个字符，并会忽略所有的 `E501` 占位符。 |
| CI步骤 | 该作业会先安装所有所需的文件，然后执行`ruff check .`，之后再执行`pytest`。 |

:::note
`pyproject.toml` 声明了 `requires-python = ">=3.10"`，因此 pip 在安装时会拒绝较旧的解释器。CI 矩阵和 ruff 目标定义了测试范围。Python 3.13 虽然在实际中可以运行，但超出了该范围。
:::

:::caution[Python 3.13]
当没有预构建的软件包（wheel）时，可以通过源代码编译`pymupdf`包。在安装依赖项之前，请先安装[Microsoft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/)，并选择“Desktop development with C++”工作负载。
:::

## 仓库结构

```text title="仓库布局（Repository layout）"
swee.py              CLI entry point and sweep orchestrator
server.py            MCP server over stdio
engine/              Pipeline modules
engine/sources/      Employer, Computrabajo, national, and world board readers
engine/adapters/     Engine adapters
data/sources/        Seed lists for each reader
data/geo/            Gazetteer, country registry, and postal tables
data/geo/postal/     Per-country postal tables, built by --postal <CC>
data/sectors/        Sector files: titles, aliases, local titles, filters
tools/               Seed probes, geo refresh, and sector profile builder
profiles/            YAML search profiles
results/             Generated PDF, CSV, JSON, and PNG files
logs/                Opt-in debug logs
styles/              Vale style rules for the docs
tests/               pytest suite
```

当您在 `server.py` 中修改某个工具的签名（即该工具使用的标识或名称）时，请在同一提交中更新 [MCP 工具参考文档](https://pvega62.github.io/software/zh/docs/sweepy/reference/mcp-tool-reference.md) 中的相关内容。
