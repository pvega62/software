# 配置文件参考

> 查看Sweepy配置文件支持的所有设置，包括搜索过滤器、简历跟踪方式、职位来源、报告格式以及导出格式。

本页面列出了Sweepy配置文件支持的所有设置。在编辑个人资料时请保持此页面打开状态；如需详细操作指南，请参阅[设置Sweepy](https://pvega62.github.io/software/zh/docs/sweepy/setup.md)。

## 配置文件的存储位置

Sweepy从您Sweepy目录下的`profiles/`文件夹中读取配置文件。每个配置文件采用YAML格式编写（纯文本，通过缩进和冒号进行组织）。您可以使用记事本、VS Code或任何现有的文本编辑器来打开这些文件。

从`config.sample.yaml`文件或预设模板（如`profiles/paralegal_nyc.yaml`）开始，复制模板并修改其中的数值即可。

```powershell title="Terminal"
copy config.sample.yaml profiles\my_search.yaml
notepad profiles\my_search.yaml
```

然后使用Sweepy工具来应用这些配置文件。

```powershell title="Terminal"
sweepy --profile profiles/my_search.yaml
```

:::note
您可以创建任意数量的配置文件（例如：按城市或职位类型分类）。Sweepy会将配置信息存储在缓存文件、历史记录数据库以及`logs/`和`results/`文件夹中。
:::

:::caution
使用空格进行缩进，切勿使用制表符；YAML文件不支持制表符，一个错误的制表符可能会导致整个配置文件无法正常读取。
:::

## 完整的配置文件示例

下面的示例展示了Alex的完整配置文件。以`#`开头的行属于注释内容，Sweepy会忽略这些注释。

```yaml title="profiles/paralegal_nyc.yaml"
# ─────────────────────────────────────────────────
# Sweepy — Alex's Paralegal Profile (New York City)
# ─────────────────────────────────────────────────

# Your name. It appears in the PDF report header.
name: "Alex Rivera"

# Set true to write rotating debug logs under logs/.
debug: false

# ─── Job search ───────────────────────────────────
search:
  # Every title Sweepy searches at the same time.
  titles:
    - "Paralegal"
    - "Legal Assistant"
    - "Litigation Support Specialist"
    - "Legal Secretary"

  # Your target market.
  location: "New York, NY"

  # true keeps remote roles only. false keeps remote, hybrid, and on-site roles.
  remote_only: false

  # false removes hybrid roles from every report.
  include_hybrid: true

  # Annual salary floor. Use 0 to skip salary filtering.
  min_salary: 65000

  # true reads pay from the posting text when a board omits structured pay.
  salary_from_description: true

# ─── Resume ───────────────────────────────────────
resume:
  # Path to a PDF or DOCX resume. Forward slashes work on Windows.
  path: "Alex_Rivera_Resume.pdf"

  # Terms that carry the most weight when Sweepy scores a posting.
  must_have_skills:
    - "Westlaw"
    - "LexisNexis"
    - "e-discovery"
    - "Contract Review"
    - "Legal Research"

  # 1.0 is standard. Raise it to reward exact skill matches.
  keywords_weight: 1.5

  # Interchangeable terms. Sweepy matches every member of a group either way.
  synonyms:
    - ["e-discovery", "ediscovery", "electronic discovery"]
    - ["legal research", "case law research"]
    - ["docketing", "case calendaring"]
    - ["legal assistant", "legal secretary"]
    - ["contract review", "contract analysis", "agreement review"]

  # Optional: one resume per role family. Sweepy picks the best fit for each posting.
  tracks:
    - name: "Paralegal Resume"
      path: "C:/Users/Alex/Documents/Alex_Rivera_Paralegal.pdf"
      color: "#1D4ED8"
      route_keywords: ["paralegal", "litigation", "e-discovery"]
    - name: "Legal Assistant Resume"
      path: "C:/Users/Alex/Documents/Alex_Rivera_Legal_Assistant.pdf"
      color: "#7E22CE"
      route_keywords: ["legal assistant", "legal secretary", "scheduling"]

# ─── Platforms ────────────────────────────────────
platforms:
  greenhouse: true
  ashby: true
  lever: true
  workable: true
  aggregators: false

  # Extra ATS domains. Sweepy labels matching postings with this name.
  custom:
    - name: "SmartRecruiters"
      domain: "smartrecruiters.com"
      enabled: true
    - name: "Breezy HR"
      domain: "breezy.hr"
      enabled: true

# ─── Sources ──────────────────────────────────────
sources:
  jobspy:
    linkedin: true
    indeed: true
    glassdoor: true
    zip_recruiter: true

  # Leave a list empty to fall back to the seed lists in data/sources/.
  ashby:
    orgs:
      - "crosby"
      - "normlaw"
      - "hargrove-firm"
      - "lawhive"
  workable:
    slugs:
      - "shegerianand-associates-1"
      - "harper-james"
      - "legalvision"
  builtinnyc:
    enabled: true
    categories:
      - "jobs/legal"
      - "jobs/legal/search/paralegal"

# ─── Cache and history ────────────────────────────
cache:
  enabled: true
  ttl_seconds: 3600       # reuse discovery results for an hour

history:
  enabled: true
  retention_days: 4       # hide a reported posting for four days
  match: "url+role"       # "url" matches only an identical posting address
  path: null              # null uses ~/.sweepy/history.db

orchestrator:
  timeout_per_source_seconds: 180
  circuit_breaker:
    failure_threshold: 5
    cooldown_seconds: 30

# ─── Report layout ────────────────────────────────
report:
  style: "cards"          # "cards" (default) or "legacy"
  cards_per_page: 6       # cards on each PDF page
  max_cards: 24           # 0 or less shows every match
  destinations: []        # extra folders for a copy of the PDF
  assessment: "agent"     # "keyword" accepts reports without agent judgments

# ─── Exports ──────────────────────────────────────
export:
  format: "pdf,csv,json"  # add "png" for page images
  output_dir: "results"
  tracking: true          # job-tracking columns in the CSV
  description_chars: 1000 # posting excerpt length in the CSV and JSON
  timezone: "local"       # clock behind the report filename stamp
```

## 各项配置设置

如果您未填写某些设置，Sweepy会使用默认值。不过为了获得准确的匹配结果，您仍需要填写`search.titles`、`search.location`和`resume.path`字段。

| 分类 | 字段名 | 是否必填 | 默认值 | 说明 |
|:--------|:----|:--------:|:-------:|:------------|
| 顶层信息 | `name` | 否 | `"Job Seeker"` | 您的名字。会显示在 PDF 报告的标题栏中。 |
| 顶层设置 | `debug` | 否 | `false` | 将 `true` 设置为在 `logs/` 中生成循环迭代的调试日志。 |
| `search` | `titles` | 是 | `[]` | 您目标的工作职位。Sweepy 会同时搜索所有这些职位名称。 |
| `search` | `location` | 是 | `""` | 您的市场（即`"City, State"`）。 |
| `search` | `remote_only` | 否 | `false` | 将 `true` 设置为仅保留远程角色。 |
| `search` | `include_hybrid` | 否 | `true` | 将 `false` 设置为禁用混合角色（hybrid roles）。 |
| `search` | `min_salary` | 否 | `0` | 年薪最低要求。`0` 会禁用该筛选功能。 |
| `search` | `salary_from_description` | 否 | `true` | 当招聘信息未提供结构化的薪资信息时，从招聘文本中读取薪资范围。将 `false` 设置为仅使用结构化字段。 |
| `resume` | `path` | 是 | `""` | 请提供您的简历PDF或Word文件路径（DOCX）。Sweepy会读取该文件内容以进行评分，随后MCP`get_jobs`工具会将这些信息传递给您的助手。 |
| `resume` | `must_have_skills` | 否 | `[]` | 获得最高评分的术语。 |
| `resume` | `keywords_weight` | 否 | `1.0` | 用于技能匹配的权重系数；数值越高，表示重叠部分的权重越大。|
| `resume` | `synonyms` | 否 | `[]` | 可互换的术语组；详见[简历同义词列表](#求职简历的同义词)。|
| `resume` | `tracks` | 否 | `[]` | 每个职位类别对应一份简历；详见[简历分类体系](#简历跟踪resume-tracking)。|
| `resume.tracks[]` | `name` | 是 | 无 | 该标签会显示在成绩单和对应的职位分类徽章上。|
| `resume.tracks[]` | `path` | 是 | 无 | 该链接指向该职位分类对应的简历PDF文件或DOCX格式的文件。|
| `resume.tracks[]` | `color` | 否 | `#1D4ED8` | 徽章的颜色以十六进制代码或颜色名称（如`navy`）表示。|
| `resume.tracks[]` | `route_keywords` | 否 | `[]` | 用于将求职者分配到特定职位分类的关键词。|
| `platforms` | `greenhouse` | 否 | `true` | 运行Greenhouse搜索功能。|
| `platforms` | `ashby` | 否 | `true` | 运行Ashby搜索功能。|
| `platforms` | `lever` | 否 | `true` | 运行Lever搜索功能。|
| `platforms` | `workable` | 否 | `true` | 运行Workable搜索功能。|
| `platforms` | `aggregators` | 否 | `false` | 使用Remotive、Adzuna等免费招聘信息聚合工具进行搜索。|
| `platforms` | `custom` | 否 | `[]` | 额外的求职者跟踪系统（ATS）相关域名；每个条目需要填写`name`、`domain`和`enabled`信息。|
| `sources` | `jobspy.linkedin` | 否 | `true` | 通过`python-jobspy`查询LinkedIn上的求职者信息。|
| `sources` | `jobspy.indeed` | 否 | `true` | 通过`python-jobspy`查询Indeed上的求职者信息。|
| `sources` | `jobspy.glassdoor` | 否 | `true` | 通过`python-jobspy`查询Glassdoor上的求职者信息。|
| `sources` | `jobspy.zip_recruiter` | 否 | `true` | 通过`python-jobspy`查询ZipRecruiter上的求职者信息。|
| `sources` | `greenhouse.enabled` | 否 | `true` | 控制是否启用Greenhouse数据源。|
| `sources` | `greenhouse.boards` | 否 | `[]` | Greenhouse平台的代币；若为空，则使用`data/sources/greenhouse_boards.txt`作为默认值。 |
| `sources` | `ashby.enabled` | 否 | `true` | 控制 Ashby 源代码的启用/禁用状态。 |
| `sources` | `ashby.orgs` | 否 | `[]` | Ashby 组织的名称（slugs）。如果为空，则使用默认值 `data/sources/ashby_orgs.txt`。 |
| `sources` | `lever.enabled` | 否 | `true` | 用于控制“Lever”组件的开关状态。 |
| `sources` | `lever.companies` | 否 | `[]` | 公司代币。若未提供，则使用默认值 `data/sources/lever_companies.txt`。 |
| `sources` | `workable.enabled` | 否 | `true` | 控制是否启用可用的源代码。 |
| `sources` | `workable.slugs` | 否 | `[]` | 可用的账户名称（account slugs）。如果未指定，则使用默认值 `data/sources/workable_slugs.txt`。 |
| `sources` | `builtinnyc.enabled` | 否 | `true` | 可以控制是否显示 “Built In NYC” 来源的列表。 |
| `sources` | `builtinnyc.categories` | 否 | `[]` | “Built In NYC” 类别的路径（例如 `jobs/legal`）；如果路径为空，则使用默认值 `data/sources/builtin_categories.txt`。 |
| `sources` | `builtinnyc.detail_pages` | 否 | `false` | 可以从每个职位的详细页面中读取完整内容。Sweepy 会在多次请求后停止从这些页面获取数据，因此每次只会获取一个职位信息，并在遇到第一个错误时停止。不过页面上仍会显示公司名称、地点和薪资信息。 |
| `sources` | `enabled` | 否 | `["jobspy", "ats"]` | 需要运行的引擎；安装完相应的引擎后，请添加 `hirehunt`、`openroles`、`jobdrop` 或 `apify`。详情请参见 [来源与平台](https://pvega62.github.io/software/zh/docs/sweepy/reference/sources-and-platforms.md)。 |
| `sources` | `jobspy.sites` | 否 | `["linkedin", "indeed", "glassdoor", "zip_recruiter"]` | JobSpy 的结果会以列表形式显示；这种显示方式优先于 `jobspy.linkedin` 格式的布尔值设置。 |
| `sources` | `jobspy.fetch_descriptions` | 否 | `true` | 为评分目的需要获取完整的职位发布内容；将 `false` 设置为 “较弱”的评分标准可加快扫描速度。 |
| `sources` | `jobspy.proxies` | 否 | `[]` | 代理目标被写为 `user:pass@host:port` 的形式。代理凭据会保存在您的机器上。 |
| `sources` | `jobspy.user_agent` | 否 | `null` | JobSpy 请求时应使用的用户代理；如果省略该参数，系统会使用 Chrome 默认的用户代理。 |
| `cache` | `enabled` | 否 | `true` | 可以在多次扫描之间重复使用之前的搜索结果。 |
| `cache` | `ttl_seconds` | 否 | `3600` | Sweepy 会在几秒内重用已缓存的搜索结果。 |
| `cache` | `path` | 否 | `null` | 缓存数据库的位置；`null` 使用的是 `~/.sweepy/cache.db` 的设置，`SWEEPY_CACHE_PATH` 会覆盖该设置。 |
| `history` | `enabled` | 否 | `true` | 系统会隐藏之前已经扫描过的职位信息。 |
| `history` | `retention_days` | 否 | `4` | Sweepy 会在指定天数后隐藏已报告的职位信息，直到该职位再次出现。 |
| `history` | `match` | 否 | `"url+role"` | `url` 仅匹配完全相同的职位地址；`url+role` 还会匹配标题、公司和地点相同的其他职位信息。 |
| `history` | `path` | 否 | `null` | 历史记录数据库的位置；`null` 使用的是 `~/.sweepy/history.db` 的设置，`SWEEPY_HISTORY_PATH` 会覆盖该设置。 |
| `orchestrator` | `timeout_per_source_seconds` | 否 | `180` | 单个源在被 Sweepy 终止前可运行的时间（以秒为单位）。 |
| `orchestrator` | `circuit_breaker.failure_threshold` | 否 | `5` | 如果连续多次请求失败，Sweepy 会跳过该来源。 |
| `orchestrator` | `circuit_breaker.cooldown_seconds` | 否 | `30` | Sweepy 在尝试重新扫描被跳过的来源前会等待指定的秒数。 |
| `report` | `style` | 否 | `"cards"` | 报告的展示格式：可以选择 `cards` 或 `legacy`。 |
| `report` | `cards_per_page` | 否 | `6` | 每页 PDF 文件中应包含多少张卡片。 |
| `report` | `max_cards` | 否 | `24` | 显示数量最多的卡片（即“最高编号的卡片”）。| 如果数量不超过`0`，则会显示所有匹配项。
| `report` | `destinations` | 否 | `[]` | 这些文件夹会接收 PDF 和 PNG 文件的副本。 |
| `export` | `format` | 否 | `"pdf,csv"` | 可以使用 `pdf`、`csv`、`json` 和 `png` 中的任意组合，各元素之间用逗号分隔。 |
| `export` | `output_dir` | 否 | `"results"` | 用于存放报告文件的文件夹。Sweepy会在该文件夹缺失时自动创建它。 |
| `export` | `tracking` | 否 | `true` | 将这些职位跟踪信息添加到 CSV 文件中（列号：`date_applied`、`status`、`interview_stage`、`offer_amount`、`offer_date`、`follow_up_date`、`contact`、`notes`）。Sweepy 会保留您输入的数据，以便后续对同一个人资料进行再次处理。请将 `false` 设置为仅用于存储原始数据。 |
| `export` | `description_chars` | 否 | `1000` | 发布内容的字符会被保存在 CSV 文件中（列号：JSON）；Sweepy 会在句子边界处进行分割处理；而 `0` 则会保存整个发布内容。 |
| `export` | `timezone` | 否 | `"local"` | 每个报告文件的名称中都包含日期和时间信息，但这些信息实际上是“滞后于”实际时间的。 `local` 该系统会自动跟随机器的运行状态或指令进行操作。 `UTC` 这个设备会显示协调世界时（Coordinated Universal Time，简称UTC）。 IANA 名称之类的（例如：产品名称、文件路径等）应保持英文原样。 `America/New_York` 遵循该区域的规定，并设置相应的偏移量（offset）。 `-05:00` 无需时区数据库即可正常运行。在 Windows 系统上， IANA 每条编号的英文内容都需要被翻译成中文，并保持原有的顺序。 `tzdata` 该软件会自动安装其所需的所有依赖包（即“package”）。 |

| `report` | `assessment` | 不 | `"agent"` | 只要存在任何卡牌的关键词重叠，`agent` 就会阻止提交报告。`keyword` 允许在不经代理判断的情况下提交报告。 |
:::tip
关于来源和平台支持的详细信息，请参见[来源与平台](https://pvega62.github.io/software/zh/docs/sweepy/reference/sources-and-platforms.md)。其中的规则解释了`platforms.*`和`sources.*`是如何协同工作的。可选的`hirehunt`、`openroles`、`jobdrop`、`apify`部分也属于`sources`的范畴；[命令参考](https://pvega62.github.io/software/zh/docs/sweepy/reference/cli-reference.md)列出了用于设置这些功能的参数（即“标志”）。
:::

## 简历跟踪（Resume Tracking）

“轨道”即为命名后的简历。当您针对两个不同的职位/头衔，且希望每个职位发布都能根据相应的简历进行评分时，请使用“轨道”。

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  tracks:
    - name: "Paralegal Resume"
      path: "C:/Users/Alex/Documents/Alex_Rivera_Paralegal.pdf"
      color: "#1D4ED8"
      route_keywords: ["paralegal", "litigation", "e-discovery"]
    - name: "Legal Assistant Resume"
      path: "C:/Users/Alex/Documents/Alex_Rivera_Legal_Assistant.pdf"
      color: "#7E22CE"
      route_keywords: ["legal assistant", "legal secretary", "scheduling"]
```

- **`name`** 用于标记该条目。报告卡上会显示这个标签，请写上一两个描述性的词语来说明它的含义。
- **`path`** 指向该职位的简历 PDF 文件；**DOCX** 指向相应的文件。
- **`color`** 用于设置徽章的颜色。可以使用十六进制代码（如 `#1D4ED8`）或颜色名称（如 `navy`）来指定颜色。
- **`route_keywords`**：决定 Sweepy 应将哪些帖子分配到这个分类中。

Sweepy 根据关键词的匹配程度来分配帖子到相应的曲目中。它会比较帖子的标题和描述与每首曲目的 `route_keywords`（关键词）之间的全词匹配情况，并将帖子分配给匹配次数最多的曲目。如果有多首曲目的匹配次数相同，Sweepy 会优先选择列表中的第一首曲目。

每个条目包含四个字段：
:::tip
使用 `route_keywords` 将求职信息发布到招聘平台上，但招聘平台永远不会更改职位匹配的百分比（即职位匹配的准确性）。请在发布信息时添加每个职位类别实际使用的具体表述。
:::

省略 `tracks`；Sweepy 将 `resume.path` 视为一个隐含的跟踪（track）选项。

## 求职简历的同义词

`resume.synonyms` 用于表示意思相同的词语组。在 Sweepy 中，这些词语中的每一个都被视为等同的；因此匹配操作可以双向进行（即可以从任意一个词语开始进行匹配）。有关更详细的格式要求，请参阅 [添加行业特定术语](https://pvega62.github.io/software/zh/docs/sweepy/guides/resume-tips.md#添加行业专用术语)。

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  synonyms:
    - ["e-discovery", "ediscovery", "electronic discovery"]
    - ["legal research", "case law research"]
    - ["docketing", "case calendaring"]
    - ["legal assistant", "legal secretary"]
    - ["contract review", "contract analysis", "agreement review"]
```

一个组至少需要包含两个术语，否则 Sweepy 会忽略该组。匹配过程不区分大小写，并能处理单数和复数形式。该引擎仍能匹配完整的短语；因此，当您希望同时计算 `legal research` 和 `legal researcher` 时，请将它们作为独立的术语列出。

亚历克斯在简历中写下了“`e-discovery`”这个关键词。现在有一则招聘信息也使用了“`electronic discovery`”这个关键词，因为这两个词属于同一类别（即都属于描述职位或技能的标签）。

:::tip
每遇到重复出现的错误（即某个术语被错误地使用了两次），就创建一个新的分组，并将该错误内容（包括其原始表述）复制到新分组中。
:::

## 常见的格式错误

大多数出现问题的配置文件问题都可以归结为几个常见的错误。

**Windows路径必须使用正斜杠（/）或双反斜杠（\\）。** 反斜杠（\）在Windows系统中被视为转义字符，因此会导致文件路径解析错误。例如，路径 `C:\Users\Alex` 会导致程序无法正确识别文件位置。

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  path: "C:/Users/Alex/Documents/Alex_Rivera_Resume.pdf"     # ✅ works
  # path: "C:\\Users\\Alex\\Documents\\Alex_Rivera_Resume.pdf"  # ✅ also works
  # path: "C:\Users\Alex\Documents\Alex_Rivera_Resume.pdf"      # ❌ breaks YAML
```

:::caution
路径中如果包含一个反斜杠（\），Sweepy 就无法读取您的个人资料。设置向导会自动将路径中的反斜杠替换为正斜杠（/），因此您在手动编辑时也需要保持这种格式。
:::

**注释以 `#` 开头。** Sweepy 会忽略该行中 `#` 之后的所有内容。请使用注释来说明某个值的重要性（例如示例配置文件中所做的那样）。

**缩进决定了代码的结构。** 每一层代码都需要向前缩进两个空格；在文件中的任何位置使用制表符（tab）都会导致YAML标记的失效（即该标记不再被识别）。
