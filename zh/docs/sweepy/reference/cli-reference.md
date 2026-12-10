# 命令行参考

> 可以查询所有 Sweepy 命令和参数，了解五阶段的扫描流程、文档转换方式、调试输出结果以及定时执行功能。

Sweepy 可以通过一个命令进行安装（`sweepy`），输入该命令后按 **Enter** 键即可。当需要使用非默认设置时，可添加相应的参数。所有配置文件、扫描操作和报告都从这里开始。

```powershell title="终端"
sweepy
```

Alex 每天早上运行 `--run`，当某次运行看起来有误时则使用 `--logs`。

:::note
所有命令都需要在 `sweepy` 文件夹内执行。如果上次操作后关闭了终端，请重新打开终端后再运行 `cd sweepy`。
:::

### 电路板探索

由于没有任何 ATS 发布租户名录，因此这些标记会根据现有证据来扩充论坛列表：存档的论坛网址、urlscan.io 以及此前扫描中已确认的每个租户。

| 国旗 | 功能介绍 |
|:-----|:-------------|
| `--discover-boards` | 筛选潜在租户，并将符合条件的租户添加到平台已发现的列表中。 |
| `--discover-boards --deep` | 新增了“Wayback CDX 渐进式浏览”功能，该功能会读取数月快照中存档的论坛网址。 |
| `--limit <n>` | 限制单次检索中考虑的雇主名称数量。 |
| `--platforms <names>` | 将运行限制在指定的平台上，例如`--platforms lever,greenhouse`. |
| `--recheck-boards` | 忽略“七天未通电”记录，因此在此扫描过程中，系统会再次检测被记录为“未通电”的电路板。 |

### 搜索 API

| 国旗 | 功能介绍 |
|:-----|:-------------|
| `--forget-search-key` | 从操作系统的密钥库中删除搜索凭据，然后退出。 |

## 命令参考

不加任何参数运行 `sweepy` 可以打开 Sweepy 的控制面板。下表将各种参数按照其对应的功能进行了分类。

:::tip[命令形式]
在 `sweepy` 文件夹中运行 `pip install -e .` 时，系统会显示简化的命令形式；如果您的 Shell 系统找不到 `sweepy`，请重新打开终端或尝试运行 `python swee.py`。
:::

### 扫描与配置文件

| 标志 | 功能说明 |
|:-----|:-------------|
| `--run` | 使用您上次保存的配置文件运行扫描。 |
| `--profile <path>` | 从 YAML 配置文件运行扫描。 |
| `--setup` | 打开搜索启动界面，用于执行搜索或设置个人资料。 |
| `--non-interactive` | 根据用户设置的标志（flags）来构建或更新个人资料，而非通过提示进行操作。请将其与 `--setup` 配合使用。 |

### 单次运行覆盖（One-run overrides）

| 标志 | 功能说明 |
|:-----|:-------------|
| `--no-dedupe` | 将来自不同板块的重复帖子合并到一起进行处理。 |
| `--include-seen` | 该报告还包含了之前一次数据扫描的结果。 |
| `--include-dead` | 重新检查过去一天内已确认失效的帖子。 |
| `--no-backfill` | 对于未附带帖子文本且处于顶位的职位，跳过获取帖子文本的操作。 |
| `--reset-history` | 会忽略该用户资料中已报告的帖子。 |

### 关键服务

| 标志 | 功能说明 |
|:-----|:-------------|
| `--check-keys` | 打印哪些关键服务的环境变量已设置。 |
| `--live` | 使用 `--check-keys` 时，向每个就绪服务索取三条真实数据行。 |

### 文档

| 标志 | 功能说明 |
|:-----|:-------------|
| `--docx <path>` | 将 DOCX 格式的文件转换为 PDF 格式，然后程序结束。 |
| `--convert <path>` | 将支持的文档转换为PDF格式，并将其保存在源文件旁边，之后程序退出。 |

### 求职搜索引擎

| 标志 | 功能说明 |
|:-----|:-------------|
| `--list-engines` | 列出所有可用的引擎、它们所读取的数据源以及它们的安装状态。 |
| `--install-engines [names]` | 下载所有可选的引擎，或仅下载您指定的引擎。 |
| `--allow-engine-conflicts` | 安装与已安装引擎存在冲突的引擎（忽略该引擎），并配合使用 `--install-engines` 进行后续处理。 |

### 更新与版本管理

| 标志 | 功能说明 |
|:-----|:-------------|
| `--update` | 下载最新的 Sweepy 代码并重新安装相关依赖项。 |
| `--check-update` | 检查是否存在更新的 Sweepy 版本。 |
| `--version` | 显示引擎的版本及其依赖关系。 |

### 日志记录

| 标志 | 功能说明 |
|:-----|:-------------|
| `--debug` | 在启用 `logs/` 后开启调试日志记录功能。 |
| `--log-dir <dir>` | 移动调试日志文件的位置。 |
| `--logs` | 打印最新的调试日志内容。 |
| `-q`,`--quiet` | 仅打印阶段标题和结束代码块。与`log.console: quiet`. |
| `--verbose-sources` | 针对每个源、每个板和每个 URL 各打印一行。与`log.console: verbose`. |

### 无头模式配置

当您添加 `--setup --non-interactive` 时，这些标志会填充一个配置文件。新配置文件需要 `--name`、`--titles` 或 `--sector`、`--location` 和 `--resume`。现有的 `--profile` 可提供其中任意一项。

| 标志 | 功能说明 |
|:-----|:-------------|
| `--sources <names>` | 启用这些引擎（以逗号分隔）。 |
| `--jobspy-sites <sites>` | 设置 JobSpy 招聘板，以逗号分隔。 |
| `--hirehunt-sources <sources>` | 设置 HireHunt 的数据源（以逗号分隔）。 |
| `--jobdrop-sites <sites>` | 设置 JobDrop 的数据源（以逗号分隔）。 |
| `--openroles-companies <slugs>` | 设置 OpenRoles 的相关域名（以逗号分隔）。 |
| `--timeout <seconds>` | 设置每个数据源的请求超时时间。 |
| `--cache-ttl <seconds>` | 设置日志缓存的有效期。 |
| `--no-cache` | 禁用发现缓存。 |
| `--history-days <days>` | 设置某条帖子再次显示所需等待的天数。 |
| `--no-history` | 每次运行时都会报告所有帖子的状态。 |
| `--job-tracking` / `--no-job-tracking` | 开启或关闭 CSV 文件中的任务跟踪功能。 |
| `--name <name>` | 设置个人资料的名称。 |
| `--titles <titles>` | 以逗号分隔的形式设置目标标题。 |
| `--sector <codes>` | 设置行业代码，以逗号分隔，或对整个目录使用 `all`。 |
| `--location <location>` | 设置目标位置。 |
| `--locations <places>` | 保留多个位置，以逗号分隔。用于过滤时覆盖 `--location`。 |
| `--zip <code>` | 为半径搜索设置邮政编码。结账包含美国表格。在 `tools/fetch_geo_data.py` 上使用 `--postal <CC>` 构建另一个国家。 |
| `--radius <distance>` | 设置围绕 `--zip` 或 `--location` 的半径。美国以英里为单位，其他地区以公里为单位。 |
| `--radius-unit {mi,km}` | 设置 `--radius` 的单位。 |
| `--nationwide` / `--no-nationwide` | 忽略位置过滤器并保留所有帖子。 |
| `--resume <path>` | 设置简历文件的路径。 |
| `--portfolio <value>` | 用于为“sweep”功能添加一个资源库（portfolio），以便从中选取内容。支持输入URL、本地PDF文件、Markdown格式的文本文件或HTML类型的文件。若需添加更多资源来源，可重复使用该选项；若要将某个资源关联到某份简历中，请在资源名称前加上`TRACK=`前缀。 |
| `--portfolio-track <track>` | 为没有 `TRACK=` 前缀的 `--portfolio` 值设置简历跟踪信息。 |

Sweepy 首先处理 `--logs`、`--version`、`--update`、`--check-update`、`--check-keys`、`--list-engines` 和 `--install-engines`，然后转换文档。随后执行 `--setup`，最后运行扫描。每个命令运行一个作业。

## 使用 `--run` 运行最后一个保存的个人资料。

保存一次配置文件，然后用一条简短命令进行扫描。Sweepy 将您最后保存的配置文件存储在 `profiles/.last_profile` 中并复用它。

```powershell title="终端"
sweepy --run
```

Sweepy 会按以下顺序查找个人资料：

1. 使用 `profiles/.last_profile` 创建个人资料：
2. 最新的个人资料信息位于 `profiles/` 中。
3. 先执行 3. `profiles/custom_profile.yaml`，然后执行 `profiles/paralegal_nyc.yaml`，最后执行 `config.sample.yaml`。

如果这些资源（或工具）中任何一个都不存在，Sweepy 会报告一个错误，并提示您参考 `--setup`。

## 使用 `--setup` 创建个人资料

向导会打开搜索启动界面，并为您创建一个名为YAML的配置文件。

```powershell title="终端"
sweepy --setup
```

| 启动板磁贴 | 它的功能是 |
|:---------------|:-------------|
| 开始扫描 | 使用您打开的配置文件进行扫描。状态栏会持续显示警告信息，直到您再次打开另一个配置文件为止。 |
| 加载配置文件 | 允许您选择已保存的配置文件，以便在下一次扫描时使用。 |
| Sweepy的工具箱 | 打开下面列出的工具箱条目。 |
| 创建个人资料 | 以简单的英语形式提问，随后会保存一个新的个人资料。 |
| 扫描设置 | 更改关键词权重、卡片限制、报告样式、历史行为以及 CSV 中的作业跟踪列。 |
| 退出 Sweepy | 保存您的更改并返回到命令行界面。 |

**Sweepy 的工具箱** 包含十个条目：

| 工具箱条目 | 其功能 |
|:--------------|:-------------|
| 编辑现有资料 | 从 `profiles/` 加载个人资料并允许您进行修改，其中包括切换工作跟踪列的功能。 |
| 管理作业引擎 | 可以开启或关闭作业引擎，并编辑它们的配置。 |
| 下载作业引擎 | 在您确认后，可以选择安装所需的引擎。 |
| 添加或编辑聚合器 | 可切换数据源并管理自定义聚合器。 |
| 切换调试日志功能 | 用于切换配置文件中 `debug` 的值。 |
| 显示帮助 | 为向导提供使用指南。 |
| 显示最近日志 | 打印最新的调试日志条目。 |
| 将文档转换为 PDF（奖励） | 转换 DOCX、DOC、TXT、MD 或 PDF 文件，并返回至工具箱。 |
| 更新 Sweepy | 下载最新代码并重新安装依赖项。 |
| 退出 | 用于关闭工具箱中的向导界面。 |

您可以随时重新运行向导来创建新的配置文件或编辑现有的配置文件。系统不会删除您之前的配置文件。[设置 Sweepy](https://pvega62.github.io/software/zh/docs/sweepy/setup.md) 页面会逐步引导您完成所有设置步骤。

### 将文档转换为PDF（附加功能）：即使没有配置文件，也可以使用此功能。选择“将文档转换为PDF”，然后提供文档路径。

**直接打开配置文件进行编辑**：无需通过向导，可以直接通过指定路径打开配置文件进行编辑。

| 输入 | Sweepy 的功能是什么 |
|:------|:-----------------|
| `.docx` | 使用python-docx和reportlab重新生成文本文件，必要时也会使用Microsoft Word。 |
| `.doc` | 通过Microsoft Word渲染文档内容（需要`docx2pdf`文件作为输入）。 |
| `.txt`、`.md` | 生成包含标题和项目符号的文档。 |
| `.pdf` | 将文件传递给指定的输出路径，或将其复制到该路径。 |

当输入的路径无效时，Sweepy会显示一条警告信息，并重新打开命令提示符；如果输入有拼写错误，系统会将用户返回到初始的向导界面。

### 直接跳转到个人资料页面

添加 `--profile` 以在不使用启动平台（launchpad）的情况下打开一个配置文件进行编辑。

```powershell title="终端"
sweepy --setup --profile profiles/paralegal_nyc.yaml
```

向审核界面加载该文件的当前设置值。

### 无需提示即可创建个人资料。

当需要在所有机器上使用相同的配置时，可以通过脚本自动生成个人资料；此时需要添加 `--setup --non-interactive` 并将每个配置项作为参数传递。

```powershell title="终端"
sweepy --setup --non-interactive `
  --name "Alex Rivera" `
  --titles "Paralegal,Legal Assistant" `
  --location "New York, NY" `
  --resume C:\Users\Alex\sweepy\Alex_Rivera_Resume.pdf `
  --sources jobspy,openroles `
  --openroles-companies figma,stripe,notion `
  --timeout 120 --no-cache
```

Sweepy 在写入文件之前会检查每一个已启用的引擎。若缺少值，例如 OpenRoles 公司短链接，将打印 `Error:` 并以代码 `1` 退出。

若没有 `--profile`，Sweepy 会根据您的姓名和第一个头衔构建文件名，因此 Alex 的配置文件会保存到 `profiles/alex_rivera_paralegal.yaml`。要更新现有文件，则添加 `--profile <path>`。

### 为另一个国家构建配置文件

对于美国境外的搜索，行业、国家、半径和时区就足够了：

```powershell title="终端"
sweepy --setup --non-interactive `
  --name "London Sales" `
  --sector 41 `
  --location "London, UK" `
  --radius 40 --radius-unit km `
  --sources jobspy,ats,keyed_api `
  --profile profiles/london.yaml
```

`--sector`填充标题列表，国家网关从该地点读取`GB`，而`--radius-unit km`设置公里数。[区域注意事项](https://pvega62.github.io/software/zh/docs/sweepy/locale-caveats.md)页面列出了外国配置文件仍需要的设置，[行业](https://pvega62.github.io/software/zh/docs/sweepy/reference/sectors.md)解释了每个代码所涵盖的内容。

## 使用`--check-keys`检查您的密钥

Adzuna、Jooble、USAJobs和Findwork均从环境变量中读取其密钥。打印每个密钥的状态：

```powershell title="终端"
sweepy --check-keys
```

添加`--live`以向每个已就绪的服务请求三条真实数据行：

```powershell title="终端"
sweepy --check-keys --live
```

`--live`可验证密钥在实时API上是否有效。它针对每个已就绪的服务消耗一次请求，缺少对应密钥的提供商会被标记为跳过，而非导致命令失败。[来源与平台](https://pvega62.github.io/software/zh/docs/sweepy/reference/sources-and-platforms.md#keyed-aggregators)列出了这些变量。

## Sweepy 的更新流程：

在 Sweepy 的工具箱 中执行 “更新 Sweepy” 命令即可完成相同更新操作。

```powershell title="终端"
sweepy --update
```

Sweepy获取`origin`远程资源，转发当前分支，并运行`python -m pip install -r requirements.txt`。当受追踪文件包含未提交的更改时，它会拒绝运行，因此绝不会丢弃本地编辑。建议优先使用只读检查来确认是否存在更新：

```powershell title="终端"
sweepy --check-update
```

在**Sweepy的工具箱**中**更新Sweepy**会执行相同的更新。

## 列出并安装引擎

覆盖特定命令的执行结果：

```powershell title="终端"
sweepy --list-engines
```

下载可选引擎：

```powershell title="终端"
sweepy --install-engines all
```

当JobSpy持有与其冲突的固定版本时，`all`集合会跳过JobDrop。使用`--allow-engine-conflicts`单独安装JobDrop：

```powershell title="终端"
sweepy --install-engines jobdrop --allow-engine-conflicts
```

安装某个引擎后，该引擎会处于关闭状态。您可以在配置文件中的 `sources.enabled` 处将其启用，或者在无头（headless）设置过程中通过 `--sources` 参数来激活它。如果安装失败，命令会以代码 `1` 退出。[可选的引擎列表](https://pvega62.github.io/software/zh/docs/sweepy/reference/sources-and-platforms.md#optional-engines) 中列出了所有可用的引擎。

## 使用 `--profile` 运行一次扫描操作。

为每个城市或角色类型创建一个独立的个人资料（profile），然后用 `--profile` 指向您想要查看的个人资料。其余的工作由 Sweepy 完成。

```powershell title="终端"
sweepy --profile profiles/paralegal_nyc.yaml
```

请替换为您自己的文件名。当您希望 Sweepy 重用上次保存的配置文件时，请使用 `--run`。

:::tip
为每个城市或角色类型存储一个配置文件（profile）。通过更改文件名来切换不同的搜索条件。
:::

## 覆盖某次运行结果

`--run`和`--profile`接受五个覆盖项。每个覆盖项仅适用于该命令，且不会修改配置文件。

```powershell title="终端"
sweepy --run --no-dedupe
sweepy --run --include-seen
sweepy --run --include-dead
sweepy --run --no-backfill
sweepy --run --reset-history
```

- **`--no-dedupe`**在两个板块发布相同职位时保留每个板块的列表。
- **`--include-seen`**报告已被较早扫描覆盖的帖子。扫描仅报告新帖子，且`history.retention_days`默认将该时间窗口设为四天。
- **`--include-dead`**重新检查上一天内已确认失效的帖子。
- **`--no-backfill`**跳过对未附带正文即到达的顶部职位的帖子文本获取操作。
- **`--reset-history`**清除已存储的历史记录，然后执行扫描。单独运行该命令可清除历史记录并退出，而不执行扫描。

## 扫描过程中会发生什么

每次运行均按相同顺序遵循相同的五个阶段。

| 阶段 | 发生的事情 |
|:------|:-------------|
| 1. 配置文件加载 | 读取您的YAML文件并检查设置。它还会解析国家和区域设置，随后规划板块标题。 |
| 2. 发现 | 运行已启用的引擎并收集帖子。国家门控和区域筛选会应用于每个结果。 |
| 3. 验证 | 删除无效链接并检测“软404”重定向。无法被验证的文件会继续留在处理流程中。 |
| 4. 分析 | 解析您的简历PDF或DOCX文件，检查其中是否存在重复的术语，然后为每个职位生成相应的应用提示。 |
| 5. 生成 | 构建带日期戳的PDF、CSV和JSON文件，以及交接链接。将`png`添加到导出格式中以获取页面图像。 |

在执行过程中，终端会依次显示每个处理阶段的进度（从`[1/5]`到`[5/5]`）。[首次运行](https://pvega62.github.io/software/zh/docs/sweepy/first-sweep.md)时会显示全部输出结果。

### 第2阶段所决定的内容

发现阶段在开始评分前会执行四次检查：

1. **国家网关**会下发一条提及另一国家的帖子，因此纽约个人资料将不再接收`Toronto, Canada (Remote)`。
2. **区域过滤器**保留您设置的位置、半径和州。邮政编码从其国家表扩展而来；`radius_km`通过地名词典扩展，该词典列出了没有邮政表的国家的地点。
3. **区域规划器**会在`max_locale_queries`预算范围内，为个人资料所在国家替换为本地标题。
4. **偏移量和凭证过滤器**仅在个人资料设置了相关条款时才丢弃帖子，若过滤器会导致扫描结果为空则会将其撤出。

日志会为每个决策打印一行，因此在新市场首次运行时，阅读日志需要一分钟。

## 将DOCX文件转换为PDF格式（使用`--docx`）

将`--docx`文件导入Sweepy程序，程序会将其转换为PDF格式并保存后退出。

```powershell title="终端"
sweepy --docx path/to/resume.docx
```

接着Sweepy会询问您希望将PDF文件保存到哪里。

```text title="终端输出"
Where should the PDF go? (leave blank to save next to the DOCX):
```

如果您输入空内容并按回车键，PDF文件会与DOCX文件同名保存在同一文件夹中；如果您输入完整路径，则可以将其保存到其他位置。无论哪种方式，Sweepy都会显示`PDF saved:`文件的保存位置。

:::note
如果您的电脑安装了Microsoft Word，Sweepy会优先使用`docx2pdf`文件来生成PDF；否则会使用DOCX文件。
:::

## 使用`--convert`转换任何文档 \{#convert-any-document-with---convert\}

`--convert`会自动运行并生成新的PDF文件（该文件会保存在原始文件旁边）。只需指定`.docx`、`.doc`、`.txt`、`.md`或`.pdf`文件作为输入即可。

```powershell title="终端"
sweepy --convert path/to/resume.docx
```

```text title="终端输出"
PDF saved: C:\Users\Alex\sweepy\resume.pdf
```

输出文件会保留原始文件名，但扩展名会被替换；`notes.md`文件会被保存在与`notes.pdf`相同的文件夹中。如果`.pdf`文件已经存在，Sweepy会生成`This file is already a PDF:`文件并保持原文件不变。

| 输入 | Sweepy 的功能是什么 |
|:------|:-----------------|
| `.docx` | 使用python-docx和reportlab重新生成文本文件，必要时也会使用Microsoft Word。 |
| `.doc` | 通过Microsoft Word渲染文档内容（需要`docx2pdf`文件作为输入）。 |
| `.txt`、`.md` | 生成包含标题和项目符号的文档。 |
| `.pdf` | 生成后的文件不会被修改，程序会仅输出其保存路径。 |

如果某个文件缺失或不被支持，程序会输出 “`Error:`” 并以代码 “`1`” 退出。这样一来，该命令就可以安全地用于脚本和定时任务中。

生成PDF文件后，只需在个人资料中指定`resume.path`文件的路径，然后运行[首次使用Sweepy](https://pvega62.github.io/software/zh/docs/sweepy/first-sweep.md)命令即可。

## 使用`--version`检查版本信息

使用此命令确认引擎及其库已安装。

```powershell title="终端"
sweepy --version
```

```text title="终端输出"
Sweepy v4.0.0
Python 3.13.5 | pymupdf 1.28.2 | reportlab 5.0.1
Ready to sweep.
```

如果`pymupdf`或`reportlab`文件无法正常读取`MISSING`文件，请重新安装相关依赖库。[安装指南](https://pvega62.github.io/software/zh/docs/sweepy/installation.md)中有详细步骤。

## 启用调试日志

调试日志会记录引擎的运行过程（逐步显示）。可以通过标志、配置设置或环境变量来启用调试日志。

| 方法 | 设置位置 | 日志保留时间 |
|:-------|:-----------------|:------------------|
| `--debug`标志 | 将其添加到您的终端命令中。 | 仅对该次运行有效。 |
| `debug: true` | 将其添加到您的YAML个人资料中。 | 在您移除它之前的每次运行均有效。 |
| `SWEEPY_DEBUG=1` | 将其设置为环境变量。 | 在您关闭终端之前的每次运行均有效。 |

可以将此标志添加到任何扫描任务中；

```powershell title="终端"
sweepy --debug --profile profiles/paralegal_nyc.yaml
```

或者在您的个人资料中永久启用日志记录功能：

```yaml title="profiles/paralegal_nyc.yaml"
# Write a rotating debug log under logs/ on every run.
debug: true
```

或者，您也可以通过设置环境变量来实现相同的功能。

```powershell title="终端"
$env:SWEEPY_DEBUG = "1"
sweepy --profile profiles/paralegal_nyc.yaml
```

在 macOS 或 Linux 系统中，将第一行替换为 `export SWEEPY_DEBUG=1`。

Sweepy会将日志写入应用文件夹内的`logs/`。使用`--log-dir`可将日志发送至其他位置：

```powershell title="终端"
sweepy --debug --log-dir C:\Users\Alex\sweepy-logs --profile profiles/paralegal_nyc.yaml
```

要在不打开文件的情况下阅读最新的条目，请运行：

```powershell title="终端"
sweepy --logs
```

:::note
`--logs` 命令会持续输出 `No debug logs found. Run Sweepy with --debug to enable logging.`，直到生成调试日志为止。
:::

## 安排每日运行任务 \{#schedule-daily-runs\}

招聘团队整周都在发布新的职位信息。每天早上运行相同的命令，您就能尽早获取到这些招聘信息。

```powershell title="终端"
sweepy --profile profiles/paralegal_nyc.yaml
```

当某次运行发现新帖子时，Sweepy会写入报告文件。Sweepy会将个人资料、日期和时间放入每个报告文件名中，如`paralegal_nyc_2026-10-08-081500.pdf`和`paralegal_nyc_2026-10-08-081500.csv`所示。通过MCP运行的扫描会在名称后添加`mcp`，如`paralegal_nyc_mcp_2026-10-08-081500.pdf`所示，这样您就可以区分这两条路径。

日期和时间来自`export.timezone`中的时钟，该时钟默认为`local`。将其设置为`UTC`、一个如`America/New_York`所示的IANA名称，或一个如`-05:00`所示的偏移量，以便用另一个时区对文件进行标记。该标记可防止一次运行覆盖另一次运行，因此`results`保存了您搜索的完整历史记录。

Sweeps 仅扫描新发布的帖子，默认情况下 Sweepy 会记住其扫描到的每个帖子四天；若某一天早晨未发现新内容，该运行会输出 `No new postings since your last sweep`，且不会写入报告文件；当所有发现的链接均已过期时，也会出现相同情况。

### 在 Windows 上安排任务（或日程）

1. 从“开始”菜单中打开“任务调度器”。
2. 选择“创建基本任务”（Create Basic Task），并为其命名，例如`Sweepy morning sweep`。
3. 选择“Daily”（每日）模式，然后设置开始时间为例如上午8:00。
4. 对于该操作，请选择“**启动一个程序**”。
5. 将 **Program/script** 设置为您的 Python 可执行文件。在 PowerShell 中运行 `(Get-Command python).Source`，以打印该文件的路径。
6. 将参数 “Add arguments” 添加到路径 “`swee.py`” 的完整路径中，并与配置文件 “`"C:\Users\Alex\sweepy\swee.py" --profile profiles\paralegal_nyc.yaml`” 结合使用。
7. 将 “Start in” 设置为您的 `sweepy` 文件夹。引擎会从该文件夹中查找文件 `profiles` 并生成文件 `results`。

### 在 macOS 和 Linux 上安排任务（或日程）

1. 使用 `crontab -e` 打开您的 crontab 文件。
2. 每天早上8:00（根据您机器所使用的时区），会自动运行一次清理任务。

```bash title="终端"
0 8 * * * cd /path/to/sweepy && python3 swee.py --profile profiles/paralegal_nyc.yaml
```

`cd` 这个部分非常重要：该工具会根据您启动它的文件夹位置来读取 `profiles` 并写入 `results`。请使用安装了 Sweepy 包的 `python3` 环境进行操作。用 `python3 -c "import swee"` 来测试它的功能。

:::caution
定时任务会在没有终端窗口的情况下自动运行，因此之前会话中的 Shell 配置不会被继承。请先手动运行一次命令，确认其正常工作后再设置定时任务。
:::
