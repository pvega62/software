# Sweepy 开发者参考

> 将每个 Sweepy 流程阶段映射到执行该阶段的模块，然后查看模块列表、依赖项以及支持的 Python 版本。

Sweepy 是一个基于 Python 的小型项目，采用扁平化的架构。此页面将每个流程阶段与其对应的执行模块进行关联，以便您知道在哪里进行修改。

## 目标受众

如果您计划修改 Sweepy 的代码或添加新的任务来源，请阅读此页面。审阅者可以借助该文档来了解如何处理拉取请求（pull request）。该文档仅涵盖内部实现细节，包括模块、依赖关系以及所使用的 Python 版本。

:::tip
如果您想执行数据扫描操作，请跳过此页面。请从[安装指南](https://pvega62.github.io/software/zh/docs/sweepy/installation.md)开始操作。
:::

## 管道阶段与模块

`swee.py` 会按顺序执行五个阶段。终端会依次显示每个阶段的输出，其编号分别为 `[1/5]` 到 `[5/5]`。

| 阶段 | 模块 | 功能/作用 |
|:------|:-------|:-------------|
| 1. 加载个人资料 | `engine/config.py` | 此操作会加载并验证您的个人资料。该模块中的向导会帮助您完成个人资料的填写与保存。 |
| 1. 解析地点 | `engine/countries.py`, `engine/locations.py` | 从 `search.country` 读取国家或地点名称，然后根据您设置的位置、半径和地名录构建区域过滤器。 |
| 1. 规划标题 | `engine/sectors.py`, `engine/locales.py` | 将 `search.sectors` 转换为查询和识别标题，然后添加个人资料所在国家的本地标题。 |
| 2. 发现职位 | `engine/discovery.py` | 运行已启用的引擎并对每个平台进行分类。 |
| 2. 读取雇主板块 | `engine/sources/` | 从其公共端点获取十个雇主读取器，并应用种子文件中的国家标签。 |
| 2. 读取国家板块 | `engine/sources/locale_boards.py` | 读取 21 个国家板块，每个市场一个站点。默认情况下该区块处于关闭状态。 |
| 2. 读取键值服务 | `engine/adapters/keyed_api_adapter.py` | 根据环境变量键查询 Adzuna、Jooble、USAJobs 和 Findwork。 |
| 2. 去重 | `swee.py` | 将结果合并为每个职位链接对应的一张卡片。 |
| 2. 按地点过滤 | `engine/locations.py` | 应用国家门控和区域过滤器。`unknown_location` 决定不可读的行。 |
| 2. 获取缺失正文 | `engine/backfill.py` | 读取未附带正文的顶级职位的发布文本，范围由 `backfill_limit` 限定。 |
| 2. 按班次和资质过滤 | `engine/filters.py` | 仅在个人资料设置了相关条款时才丢弃某条招聘信息，并在过滤器会导致扫描结果为空时取消操作。 |
| 3. 验证 URL | `engine/validator.py` | 使用HTTP`HEAD`请求检查每个链接，并提供`GET`备用方案；同时会删除失效的帖子。 |
| 4. 基于简历评分 | `engine/scorer.py` | 提取招聘信息和简历术语，然后对 `0.6 * job_cover + 0.4 * resume_cover` 进行评分。它会对要求书面回答的招聘信息打上标签。 |
| 5. 路由简历轨迹 | `engine/enrich.py` | 选择术语重叠度最高的轨迹，并分配匹配的徽章颜色。 |
| 5. 丰富卡片内容 | `engine/enrich.py` | 用于生成卡片摘要、薪酬信息以及定制的提示文本。 |
| 5. 默认卡片PDF格式 | `engine/report.py` | 以每页显示六张卡片的方式渲染卡片布局，并返回总页数。 |
| 5. 遗传表格PDF文件（Legacy Table PDF） | `engine/pdf_builder.py` | 当您的个人资料设置启用`report.style: legacy`时，该文件会显示表格的布局。 |
| 5. 数据导出 | `engine/exporter.py` | 按相同顺序写入来自同一排名卡片列表的41个CSV列以及JSON文件。它会在请求时对PNG页面图像进行光栅化。 |
| 5. 工作跟踪 | `engine/tracking.py` | 添加八个跟踪列并读取之前的导出内容，以便您输入的值能够恢复。 |
| 5. 转交链接 | `engine/handoff.py` | 为每个已阻塞渠道生成一个预填搜索链接。 |
| 5. 报告时钟 | `engine/timefmt.py` | 将`export.timezone`应用于报告文件名戳记。 |

`engine/session.py` 用于存储基于 Stateful Model Context Protocol (MCP) 流式的卡片数据。这些卡片被保存在一个线程安全的映射结构中，每个卡片的索引是由相应作业链接的哈希值生成的。

### 在哪里进行修改？

| 您想要更改 | 从这里开始 |
|:-------------------|:---------|
| 一个工作源或其端点 | `engine/sources/`，加上`data/sources/`中的种子列表 |
| 一个新的国家委员会 | `engine/sources/locale_boards.py`和`LOCALE_SITES` |
| 国家路由或地点名称 | `engine/countries.py`和`engine/locations.py` |
| 一个行业、别名或排除项 | `data/sectors/`和`engine/sectors.py` |
| 本地职位标题 | `data/sectors/*.yaml`，然后是`engine/locales.py` |
| 一个班次或凭证术语 | `engine/filters.py` |
| 系统如何对招聘信息进行匹配和评分 | `engine/scorer.py` |
| 卡片所显示的内容 | `engine/enrich.py`，然后是`engine/report.py` |
| 系统如何检查链接的有效性 | `engine/validator.py` |
| 命令行工具使用的参数标志 | `swee.py` |
| 一种名为MCP的工具 | `server.py` |

:::tip
`server.py` 会导入与命令行工具相同的引擎模块。在修改任何引擎后，请务必测试 MCP 路径，因为一次修改可能会同时影响到这两个使用入口。
:::

## 模块参考

### 入口点

| 模块 | 功能说明 |
|:-------|:--------|
| `swee.py` | 作为五阶段处理流程的主要协调者；`argparse`则是该流程的命令行入口点。|
| `server.py` | Model Context Protocol（`stdio`）服务器：将工具接口提供给AI助手使用；`get_jobs`负责解析简历内容，以便助手评估简历的质量（而非仅依赖关键词列表）。|

### 引擎模块

| 模块 | 功能说明 |
|:-------|:--------|
| `engine/config.py` | 优化招聘信息卡片的展示内容，包括摘要、薪资信息、职位分配建议等个性化提示。 |
| `engine/discovery.py` | 针对每个引擎的爬虫编排、申请追踪系统（ATS）检测以及去重。 |
| `engine/validator.py` | 用于生成默认格式的PDF卡片。 |
| `engine/scorer.py` | 恢复术语提取、百分比匹配（`0.6 * job_cover + 0.4 * resume_cover`）、标注以及每条轨迹的评分。 |
| `engine/enrich.py` | 支持CSV和JSON格式的数据输出，以及报告PDF文件的PNG图像化处理。 |
| `engine/session.py` | 包含用于追踪招聘流程的列信息，以及之前输出的数据的延续性处理。 |
| `engine/report.py` | 默认卡片布局PDF，由`report_limit`界定，取`max_postings`与`max_cards`中的较小值。扫描的日志行与MCP评估门控均调用`report_limit`。 |
| `engine/pdf_builder.py` | 适用于 `report.style: legacy` 的旧版表格布局 PDF 文件。 |
| `engine/exporter.py` | CSV和JSON导出，以及报告PDF的PNG光栅化。扫描会对职位进行一次排序，并将该列表传递给每个导出器，即使扫描为空仍会写入每个请求的文件。 |
| `engine/tracking.py` | 跟踪列以及之前导出的数据延续性（即这些数据如何被后续处理或使用）。 |
| `engine/docx.py` | 使用`python-docx`和`reportlab`将DOCX转换为PDF，另提供Microsoft Word备用方案。 |
| `engine/documents.py` | 用于`--convert`和MCP转换器的文档分发功能，支持DOC、文本、Markdown及PDF格式。 |
| `engine/logging.py` | 在`logs/`下启用调试日志记录功能（需用户选择）。 |
| `engine/cache.py` | 基于SQLite的缓存系统，根据查询条件和引擎设置进行数据抓取，缓存有效期为1小时。 |
| `engine/circuit_breaker.py` | 计录连续出现的源错误，并在冷却期间暂停相关操作。 |
| `engine/engine_defaults.py` | 共享默认的站点列表和引擎设置，确保数据导入不会引发循环问题。 |
| `engine/engines.py` | 针对三个可选引擎的适配器注册表与安装程序。 |
| `engine/history.py` | 记录已报告的职位信息；每日更新仅显示新发布的职位。 |
| `engine/normalize.py` | 将原始引擎数据格式化为统一的共享发布格式。 |
| `engine/salary.py` | 当职位信息中未包含薪资结构时，从文本中提取薪资信息。 |
| `engine/sweep_config.py` | 将共享的引擎默认设置应用到用户配置中。 |
| `engine/updater.py` | 基于Git的检查机制，用于确认更新需求并重新安装依赖项。 |
| `engine/countries.py` | 国家注册表，以及按ISO代码命名的Indeed、Adzuna和区域路由。 |
| `engine/locations.py` | 地点解析、地名录、半径扩展以及位置过滤器。 |
| `engine/locales.py` | 42个国家区域映射以及本地标题标签。 |
| `engine/sectors.py` | 行业目录、别名展开、排除项剪枝以及查询规划器。 |
| `engine/filters.py` | 轮班、日程和凭证过滤器，配有在结果为空时退出的防护机制。 |
| `engine/backfill.py` | 为未附带正文而到达的顶部职位获取招聘文本。 |
| `engine/harvest.py` | 收集到的职位池及其国家标签。 |
| `engine/handoff.py` | Sweepy 无法读取的频道的预填搜索链接。 |
| `engine/fonts.py` | PDF 的字体解析，包括拉丁-1 之外的符号。 |
| `engine/timefmt.py` | 报告文件名的时区解析。 |
| `engine/portfolio.py` | 作品集来源、文章提取以及每条轨道的查找。 |
| `engine/resolve.py` | 由阅读器适配器共享的标题与公司匹配辅助工具。 |

### 确定性数据来源

| 模块 | 功能说明 |
|:-------|:--------|
| `engine/sources/__init__.py` | 从`data/sources/`获取数据并加载种子列表。 |
| `engine/sources/_common.py` | 提供通用辅助函数，用于处理HTTP的头部信息、标题预过滤以及HTML格式的文本转换。 |
| `engine/sources/greenhouse.py` | Greenhouse 招聘板获取器。 |
| `engine/sources/ashby.py` | Ashby 招聘板获取器。 |
| `engine/sources/lever.py` | 用于抓取Lever招聘网站的接口。 |
| `engine/sources/workable.py` | 用于获取Workable插件所需数据的接口。 |
| `engine/sources/smartrecruiters.py` | SmartRecruiters 招聘帖获取器。 |
| `engine/sources/workday.py` | Workday CXS 获取器，包含分页、标题搜索和种子加载器。 |
| `engine/sources/personio.py` | Personio XML 源获取器。 |
| `engine/sources/recruitee.py` | Recruitee 职位邀约 API 获取器。 |
| `engine/sources/rippling.py` | Rippling 招聘板 API 获取器。 |
| `engine/sources/builtinnyc.py` | 用于抓取Built In NYC招聘网站数据的工具。 |
| `engine/sources/computrabajo.py` | 用于18个拉丁美洲站点的Computrabajo获取器。 |
| `engine/sources/locale_boards.py` | 21个国家招聘板、国家规则以及各招聘板解析器。 |
| `engine/sources/world_boards.py` | 额外的国家和州级招聘板，每个都有各自的页面结构，共计十四个。 |
| `engine/sources/africa_boards.py` | 分布在三个主机上的MyJobMag、CareerJunction和Tanitjobs。 |

### 引擎适配器

| 模块 | 功能说明 |
|:-------|:--------|
| `engine/adapters/__init__.py` | 将引擎名称与对应的适配器进行映射的注册表。 |
| `engine/adapters/base.py` | 提供`ScraperAdapter`的基础类、通用的`User-Agent`头部信息处理函数以及结果格式化工具。 |
| `engine/adapters/jobspy_adapter.py` | 用于四个招聘板的`python-jobspy`聚合适配器，包括LinkedIn、Indeed、Glassdoor和ZipRecruiter。 |
| `engine/adapters/ats_adapter.py` | 基于`engine/sources/`中十个雇主读取器的适配器。 |
| `engine/adapters/free_api_adapter.py` | 用于六个无密钥源的适配器。 |
| `engine/adapters/keyed_api_adapter.py` | 用于Adzuna、Jooble、USAJobs和Findwork的适配器，带有环境变量预检。 |
| `engine/adapters/hirehunt_adapter.py` | 可选的招聘信息搜索引擎适配器。|
| `engine/adapters/openroles_adapter.py` | 可选的 openroles 数据库适配器。|
| `engine/adapters/jobdrop_adapter.py` | 可选的 jobdrop 数据库适配器。|

### 数据、脚本和测试

| 路径 | 用途 |
|:-----|:--------|
| `data/sources/*.txt` | 招聘板、公司、组织和类别的种子列表，每行末尾可包含职位发布数量和国家标签。 |
| `data/geo/` | `cities.csv`（244个国家中的34,255个城市）、`countries.json`（252个国家，5,429个行政区划）、`us_zips.csv`和`us_cities.csv`，此次检出包含全部四个文件，`tools/fetch_geo_data.py`会刷新它们，`--postal <CC>`会将一个国家邮政表写入`data/geo/postal/<CC>.csv`，该文件位于git之外。 |
| `data/sectors/*.yaml` | 23个行业文件：职位名称、别名、排除项、本地职位名称、凭证和班次。 |
| `tools/make_sector_profile.py` | 根据一个行业构建个人资料，并验证您指定的雇主招聘板。 |
| `tools/probe_workday_seeds.py` | 探测 `workday_candidates.txt` 并写入已响应的板。 |
| `tools/probe_openroles_seeds.py` | 校验 OpenRoles 公司列表。 |
| `tools/resolve_boards.py` | 将公司名称解析为其 ATS 板。 |
| `tools/prune_ats_boards.py` | 移除不再响应的种子行。 |
| `tools/fetch_geo_data.py` | 下载并重建 `data/geo/` 中的四个文件，并使用 `--postal <CC>` 一次构建一个国家邮政表。 |
| `scripts/make_sample.py` | 用于生成存储在 `docs/` 中的示例报告的工具。|
| `tests/` | 56 个 pytest 文件，每个区域一个。它们覆盖适配器、配置、国家、文档、docx、引擎、enrich、过滤器、历史、区域设置以及区域设置板。其他文件覆盖日志、报告、薪资、评分器、行业、服务器、会话、来源、swee、跟踪、更新器和验证器。 |

:::note
当您修改 `discovery.py`、`exporter.py` 或 `pdf_builder.py` 时，请添加相应的测试文件，并将其放入 `tests/` 目录中。
:::

## 依赖项

运行时所需的软件包（runtime packages）来自文件 `requirements.txt`。该文件中列出的版本即为这些软件包的当前版本。

| 包名 | 版本 | 在 Sweepy 中的作用 |
|:--------|:--------|:------------------------|
| `reportlab` | 5.0.1 | 生成带有可点击链接的格式化 PDF 报告。|
| `pymupdf` | 1.28.2 | 从简历 PDF 文件中提取文本并转换为 PNG 格式。|
| `python-docx` | 1.2.0 | 读取 `.docx` 中的简历内容，并将其重新生成为 PDF 格式（无需使用 Word 工具）。|
| `requests` | 2.32.5 | 连接 ATS 端点，检查每个职位链接是否返回实时响应。|
| `beautifulsoup4` | 4.15.0 | 从 Greenhouse、Lever、Workable 和 Built In NYC 来源解析 HTML。 |
| `pyyaml` | 6.0.3 | 读写 YAML 中的候选人信息。|
| `questionary` | 2.1.1 | 驱动交互式向导的运行。|
| `prompt-toolkit` | 3.0.53 | 驱动向导中的交互式文本输入功能。|
| `python-jobspy` | 1.2.0 | 无需 API 凭据即抓取 LinkedIn、Indeed、Glassdoor 和 ZipRecruiter。 |
| `pandas` | 2.2.3 | 对招聘信息进行结构化处理，并生成 CSV 和 JSON 格式的输出文件。|
| `mcp` | 1.30.0 | 运行 Model Context Protocol 服务器。 |
| `anyio` | 4.12.1 | 负责运行异步的 MCP 数据传输任务。 |
| `tzdata` | 2026.5 | 在 Windows 系统上提供 IANA 区域数据库的支持，因此 `export.timezone` 可以使用如 `America/New_York` 这样的名称进行标识。 |

`requirements.txt` 还列出了一个可选的软件包；当需要使用 Word 生成 PDF 时，请取消注释 `docx2pdf`。

- `docx2pdf` (0.5.2，可选)：通过 Windows 上的 Microsoft Word 将 DOCX 文件转换为 PDF 格式；Sweepy 会在系统安装了 Microsoft Word 的情况下自动调用该功能。

:::note
`mcp` 被故意维持在 1.x 版本。2.x SDK 仅适用于 2026-07-28 协议版本。如果客户端尝试连接 `server/discover` 协议但无法连接，会自动回退到 `initialize` 协议；此时会收到 `-32022` 错误提示。VS Code 的 Copilot 功能也会遵循这一回退机制。
:::

:::tip
`pandas` 同样故意保持版本号为 2.x；Pandas 3.x 需要 Python 3.11 或更高版本，而持续集成（CI）流程仍使用 Python 3.10 进行测试。
:::

### 开发工具包（`requirements-dev.txt`）

| 软件包 | 版本 | 功能说明 |
|:--------|:--------|:-------------|
| `pytest` | 9.1.1 | 在 `tests/` 中执行测试套件。 |
| `pytest-cov` | 7.1.0 | 生成 `swee.py`、`server.py` 和 `engine/scorer.py` 的代码覆盖率报告。 |
| `ruff` | 0.17.0 | 对代码进行格式检查并整理导入语句。 |
| `tomli` | 2.2.1 | 为 Python 3.10 测试运行提供的资源（ Supplies `tomllib`）。 |

```bash title="终端"
pip install -r requirements.txt
pip install -r requirements-dev.txt
ruff check .
pytest -q
```

## 系统要求及支持的 Python 版本

| 项目要求 | 详细说明 |
|:-----|:-------|
| Python 最低版本 | Sweepy 要求 Python 3.10 或更高版本，并且所有模块都必须遵循 3.10 的语法规范。 |
| 测试范围 | `.github/workflows/ci.yml` 中的 CI 工作流在 Ubuntu 上运行 Python 3.10、3.11 和 3.12。 |
| 编译检查目标（Lint target）| `pyproject.toml` | 设置了某些规则（ruff `target-version = "py310"`）。仅适用于较新版本的代码；不符合这些规则的代码会导致编译检查失败。
| 行长度 | Ruff 规定每行最多只能包含 100 个字符，并会忽略占位符 `E501`。 |
| 构建（CI）步骤 | 该流程会先安装所有所需的文件，然后执行 `ruff check .`，之后再执行 `pytest`。 |

:::note
`pyproject.toml` 声明了 `requires-python = ">=3.10"`，因此 pip 会在安装时拒绝更低版本的解释器。CI 矩阵和 ruff 目标定义了经过测试的版本范围。Python 3.13 在实践中可以运行，但不在官方测试范围之内。
:::

:::caution[Python 3.13]
如果没有预编译好的二进制文件，可以通过源代码编译 `pymupdf` 软件包；在安装依赖项之前，请先安装 [Microsoft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/)，并选择 **“Desktop development with C++”** 开发模式。
:::

## 仓库结构

```text title="仓库布局"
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

当修改 `server.py` 中的工具配置时，请在同一提交中更新 [MCP 工具参考文档](https://pvega62.github.io/software/zh/docs/sweepy/reference/mcp-tool-reference.md)。
