# 个人资料配置参考

> 查看Sweepy个人资料支持的所有设置，包括搜索过滤器、简历跟踪方式、求职来源、报告格式以及导出格式。

本页面列出了Sweepy个人资料支持的所有设置。在编辑个人资料时，请保持此页面打开。如需详细操作指南，请参阅[设置Sweepy](https://pvega62.github.io/software/zh/docs/sweepy/setup.md)。

## 个人资料的存储位置

Sweepy从您Sweepy目录下的`profiles/`文件夹中读取个人资料文件。每个个人资料文件采用YAML格式编写，该格式通过缩进和冒号来组织内容。您可以使用记事本、VS Code或任何现有的文本编辑器打开这些文件。

请从`config.sample.yaml`文件开始编辑，或者使用预设的模板（如`profiles/paralegal_nyc.yaml`）。复制模板后重命名并修改其中的配置信息。

```powershell title="终端"
copy config.sample.yaml profiles\my_search.yaml
notepad profiles\my_search.yaml
```

编辑完成后，需要将修改后的文件指定为Sweepy的搜索源文件。

```powershell title="终端"
sweepy --profile profiles/my_search.yaml
```

:::note
一个个人资料文件包含了您的所有配置信息。请为每个城市或职位类别创建单独的个人资料文件。Sweepy会将搜索状态保存在缓存文件、历史数据库以及`logs/`和`results/`文件夹中。
:::

:::caution
使用空格进行缩进，切勿使用制表符；YAML文件不支持制表符，一个错误的制表符可能会导致整个个人资料文件无法正常读取。
:::

## 完整的个人资料示例

下面的示例展示了Alex的个人资料内容。以`#`开头的行属于注释内容，Sweepy会忽略这些注释。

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

  # Optional. A SOC sector adds its own titles and recognition list.
  # sectors: ["23"]

  # Your target market.
  location: "New York, NY"
  country: "US"             # optional, resolved from the place when omitted
  zip: "10029"              # postal code for the radius filter
  radius_miles: 20          # radius_km outside the United States
  # nationwide: false       # true ignores the location filter

  # true keeps remote roles only. false keeps remote, hybrid, and on-site roles.
  remote_only: false
  include_remote: true

  # false removes hybrid roles from every report.
  include_hybrid: true

  # Annual salary floor. Use 0 to skip salary filtering.
  min_salary: 65000

  # true reads pay from the posting text when a board omits structured pay.
  salary_from_description: true

  # Request budgets. Titles beyond the cap still recognize board postings.
  max_queries: 12
  max_query_pairs: 12

  # Optional filters. English terms only, and a filter that would empty the
  # sweep backs out and says so.
  # shifts: [first, second]
  # schedules: [full-time]
  # credentials_required: [paralegal certificate]
  # credentials_excluded: [JD]

  # Titles that look close and are a different job.
  # exclude_titles: ["attorney", "counsel"]

  # Unreadable locations: keep drops nothing, drop removes the posting.
  unknown_location: keep

  # Text backfill for the top roles that arrive without a body.
  backfill: true
  backfill_limit: 40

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
# Legacy switches. Both `platforms.<reader>` and `sources.<reader>.enabled`
# must be true, so either one turns the reader off.
platforms:
  greenhouse: true
  ashby: true
  lever: true
  workable: true
  smartrecruiters: true
  workday: true
  personio: true
  recruitee: true
  rippling: true
  aggregators: false

  # Extra ATS domains. Sweepy labels matching postings with this name.
  custom:
    - name: "Dice"
      domain: "dice.com"
      enabled: true
    - name: "Breezy HR"
      domain: "breezy.hr"
      enabled: true

# ─── Sources ──────────────────────────────────────
sources:
  # Optional. Without this list, Sweepy enables JobSpy and supported national
  # boards for the profile country. Employer ATS readers need named boards or
  # the optional seed lists below.
  enabled: [jobspy, ats, keyed_api]
  seed_lists:
    enabled: false

  jobspy:
    linkedin: true
    indeed: true
    glassdoor: true
    zip_recruiter: true

  # Name employer boards directly. Empty lists stay empty unless seed_lists.enabled is true.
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

  # Keyed aggregators read their keys from the environment, never this file.
  keyed_api:
    enabled: true
    providers: [adzuna, usajobs]
    results_per_title: 25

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
  max_cards: 24           # 0 or less shows every match; the smaller cap wins
  max_postings: 300       # ceiling on the scored list before the PDF cap
  destinations: []        # extra folders for a copy of the PDF
  assessment: "agent"     # "keyword" accepts reports without agent judgments
  handoff: true           # one search link per blocked channel
  currency_conversion:
    enabled: true         # 在帖子旁边显示以您所在货币计价的薪资
    target: ""            # 若为空，则采用该国家/地区的货币单位；或“USD”、“CAD”

# ─── 可选搜索 API ──────────────────────────
site_search:
  enabled: true           # 如果没有存储的密钥，该层将不执行任何操作
  provider: "brave"       # "brave", "tavily", or "searxng"
  base_url: ""            # 仅用于搜索
  cadence: "weekly"       # "every_sweep", "weekly", or "custom"
  rotate_days: 7          # 仅当步频为“自定义”时使用
  queries_per_sweep: 0    # 0 表示所选节奏下进行一次完整循环
  cache_hours: 24

# ─── 控制台输出 ───────────────────────────────
log:
  console: "grouped"      # "grouped", "verbose", or "quiet"

# ─── Exports ──────────────────────────────────────
export:
  format: "pdf,csv,json"  # add "png" for page images
  output_dir: "results"
  tracking: true          # job-tracking columns in the CSV
  description_chars: 1000 # posting excerpt length in the CSV and JSON
  timezone: "local"       # clock behind the report filename stamp
```

## 各项设置的说明

如果用户未指定任何设置，Sweepy会自动使用默认值。一个有效的“数据清理”（sweep）操作需要包含以下要素：标题来源（title source）、执行位置（execution location，用`search.titles`或`search.sectors`表示），以及可选的`search.location`、`search.locations`或`search.nationwide`参数。当`must_have_skills`提供了评分标准（scoring terms）时，`resume.path`参数是可选的。

| 设置项 | 关键字 | 是否必填 | 默认值 | 说明 |
|:--------|:----|:--------:|:-------:|:------------|
| 最顶层 | `name` | 否 | `"Job Seeker"` | 您的名字（会显示在PDF报告标题中） |
| 最高级别 | `debug` | 否 | `false` | 将 `true` 设置为在 `logs/` 中生成轮询式的调试日志。 |
| `search` | `titles` | 是* | `[]` | 您目标的工作职位。Sweepy会同时搜索所有这些职位；除非`sectors`已经列出了所需的工作职位，否则此步骤是必需的。 |
| `search` | `sectors` | 否 | `[]` | 标准职业分类（Standard Occupational Classification, SOC）行业代码。详见[职业领域](https://pvega62.github.io/software/zh/docs/sweepy/reference/sectors.md)。 |
| `search` | `sector` | 否 | `""` | 表示 `sectors` 的简写形式。 |
| `search` | `title_aliases` | 否 | `{}` | 这是一种将标题与与之匹配的词语建立关联的映射关系；别名（aliases）同样也可以作为查询条件使用。 |
| `search` | `exclude_titles` | 否 | `[]` | 名称相似但实际上属于不同职位的招聘信息。只有在没有选定任何行业类别的情况下，才会排除这类职位。 |
| `search` | `location` | 是* | `""` | 您的市场（应写作 `"City, State"` 或 `"City, Country"`）。除非 `locations` 或 `nationwide` 已涵盖相关搜索内容，否则此字段为必填项。 |
| `search` | `locations` | 否 | `[]` | 可以存储在多个位置。用于过滤时，会覆盖 `location` 的设置。 |
| `search` | `primary_location` | 否 | `""` | 查询引擎进行搜索的唯一地方。如果找不到结果，会依次使用 `location`、`locations` 和 `zip` 中的内容作为替代。 |
| `search` | `country` | 否 | `""` | 由两个字母组成的代码或国家名称。用于设置 Indeed 和 Adzuna 的索引、可选的种子数据行、页面标题的语言以及显示的国家信息。 |
| `search` | `zip` | 否 | `""` | 用于半径过滤的邮政编码；结账功能包含美国地区的表格数据。若需要添加其他国家的数据，请使用 `python tools/fetch_geo_data.py --postal <CC>`。如果表格中未包含某个国家的邮政编码，系统会默认使用该国家的城市名称作为替代。 |
| `search` | `radius_miles` | 否 | `0` | 半径（单位：英里）。`0` 表示跳过该部分的扩展内容。 |
| `search` | `radius_km` | 否 | `0` | 半径（单位：公里）。 |
| `search` | `radius_unit` | 否 | country | `mi` 或 `km`。会覆盖该键所表示的默认单位。 |
| `search` | `nationwide` | 否 | 该地点不存在（即该地点未被记录在系统中）。 | `true`：忽略位置过滤条件；只有当用户资料中未填写任何关于该地点的信息时，才会默认选择 `true`。 |
| `search` | `remote_only` | 否 | `false` | 将集合 `true` 设置为仅包含远程角色。 |
| `search` | `include_remote` | 否 | `true` | 将 `false` 设置为“禁用远程工作模式”。 |
| `search` | `include_hybrid` | 否 | `true` | 将 `false` 设置为取消混合角色（hybrid roles）的选项。 |
| `search` | `min_salary` | 否 | `0` | 年薪下限，以个人资料所在国家的货币显示。`0` 禁用该筛选功能。 |
| `search` | `salary_from_description` | 否 | `true` | 当招聘信息未提供结构化的薪资信息时，需从招聘文本中读取薪资范围。 |
| `search` | `shifts` | 否 | `[]` | 请保留这些班次安排。英文术语如 `first`、`second`、`third`、`night`、`rotating` 等应保持原样。 |
| `search` | `schedules` | 否 | `[]` | 请遵守这些时间安排。 | `full-time`、`part-time`、`weekend`、`seasonal`。
| `search` | `credentials_required` | 否 | `[]` | 请保留包含以下术语的帖子：端点（endpoint）、处理程序（handler）、请求（request）。 |
| `search` | `credentials_excluded` | 否 | `[]` | 删除包含以下术语的招聘信息。 |
| `search` | `max_queries` | 否 | `12` | 按地区发送的职位名称；超出限制的职位名称仍会被系统识别并显示在招聘板上。 |
| `search` | `max_query_pairs` | 否 | `12` | 标题的使用次数与位置存在限制。 |
| `search` | `max_locale_queries` | 否 | `4` | 每次扫描会发送本地化后的标题。 | `0` 会发送所有内容。
| `search` | `unknown_location` | No | `"keep"` | `keep` 保留了一篇内容无法被正常阅读的帖子；`drop` 则删除了该帖子。 |
| `search` | `locale` | 否 | 国家 | 标题语言。会覆盖国家设置。 |
| `search` | `backfill` | 否 | `true` | 获取那些没有附带正文（即没有实际内容）的顶级职位的发布信息。 |
| `search` | `backfill_limit` | 否 | `40` | 在数据补全过程中每次扫描所获取的角色数量。 |
| `resume` | `path` | No | `""` | 这是通往您的简历 PDF 或 Word 文件的路径（DOCX）。如果该路径为空，请将评分设置为 `must_have_skills`。 |
| `resume` | `must_have_skills` | 否 | `[]` | 获得最高评分的术语。 |
| `resume` | `keywords_weight` | 否 | `1.0` | 用于衡量技能匹配程度的系数；数值越高，表示重叠程度越大（即技能越相似）。 |
| `resume` | `synonyms` | 否 | `[]` | 这些术语是可以互换使用的。请参阅[简历同义词列表](#resume-synonyms)。 |
| `resume` | `tracks` | 否 | `[]` | 每个职位类别只能提交一份简历。详情请参阅[简历提交规则](#resume-tracks)。 |
| `resume.tracks[]` | `name` | 是 | 无数据 | 该标签会显示在成绩单和跟踪徽章上。 |
| `resume.tracks[]` | `path` | 是 | 无 | 该职位的简历PDF文件路径，或DOCX文件路径。 |
| `resume.tracks[]` | `color` | 否 | `#1D4ED8` | 标签的颜色应使用十六进制代码或颜色名称（例如 `navy`）来表示。 |
| `resume.tracks[]` | `route_keywords` | 否 | `[]` | 用于将职位信息归类到该类别的关键词。 |
| `platforms` | `greenhouse` | 否 | `true` | 运行 Greenhouse 搜索。 |
| `platforms` | `ashby` | 否 | `true` | 运行 Ashby 搜索。 |
| `platforms` | `lever` | 否 | `true` | 运行Lever搜索。 |
| `platforms` | `workable` | 否 | `true` | 运行可用的搜索。 |
| `platforms` | `smartrecruiters` | 否 | `true` | 运行 SmartRecruiters 搜索功能。 |
| `platforms` | `workday` | 否 | `true` | 运行 Workday 搜索。 |
| `platforms` | `personio` | 否 | `true` | 运行 Personio 搜索。 |
| `platforms` | `recruitee` | 否 | `true` | 运行招聘人员搜索功能。 |
| `platforms` | `rippling` | 否 | `true` | 运行 Rippling 搜索。 |
| `platforms` | `aggregators` | 否 | `false` | 运行免费的聚合器服务（如 Remotive 和 Adzuna）。 |
| `platforms` | `custom` | 否 | `[]` | 额外的申请者跟踪系统（ATS）域名。每个条目需要包含`name`、`domain`和`enabled`信息。 |
| `sources` | `enabled` | 否 | `["jobspy", "ats"]` | 需要运行的引擎。在安装或配置每个引擎后，添加 `hirehunt`、`openroles`、`jobdrop`、`free_api` 或 `keyed_api`。详情请参阅 [来源与平台](https://pvega62.github.io/software/zh/docs/sweepy/reference/sources-and-platforms.md)。 |
| `sources` | `jobspy.linkedin` | 否 | `true` | 通过 `python-jobspy` 查询 LinkedIn。 |
| `sources` | `jobspy.indeed` | 否 | `true` | 确实需要通过 `python-jobspy` 来执行查询。 |
| `sources` | `jobspy.glassdoor` | 否 | `true` | 通过 `python-jobspy` 访问 Glassdoor 网站。 |
| `sources` | `jobspy.zip_recruiter` | 否 | `true` | 通过 `python-jobspy` 查询 ZipRecruiter。 |
| `sources` | `jobspy.sites` | 否 | `["linkedin", "indeed", "glassdoor", "zip_recruiter"]` | JobSpy 以列表形式显示数据；其优先级高于使用 `jobspy.linkedin` 格式的布尔值。 |
| `sources` | `jobspy.fetch_descriptions` | 否 | `true` | 在 JobSpy 内抓取完整职位文本。当 `search.backfill` 运行时，Sweepy 会禁用此功能。 |
| `sources` | `routing.enabled` | 否 | `false` | 根据学习到的产出率，将每个共享招聘板路由到一个引擎（`jobspy` 或 `jobdrop`），并对无结果或受 `429` 限流的招聘板进行补抓。 |
| `sources` | `jobspy.proxies` | 否 | `[]` | 代理目标被写为 `user:pass@host:port` 的形式。代理凭据会保存在您的机器上。 |
| `sources` | `jobspy.user_agent` | 否 | `null` | JobSpy 请求的用户代理（User Agent）。如果使用内置的 Chrome 值，可以忽略此字段。 |
| `sources` | `greenhouse.enabled` | 否 | `true` | 控制 Greenhouse 源代码的开启或关闭状态。 |
| `sources` | `seed_lists.enabled` | 否 | `false` | 当读者没有明确的目标时，系统会提供经过筛选的雇主列表以及与纽约市相关的分类信息。 |
| `sources` | `greenhouse.boards` | 否 | `[]` | Greenhouse 的管理令牌（board tokens）。如果未启用种子列表（seed lists），则读取操作将不会显示任何管理信息。 |
| `sources` | `greenhouse.discovery` | 否 | `"standard"` | `broad` | 将这 619 个捆绑在一起的“slugs”（产品/资源）添加到由 `boards` 指定的任何名称对应的对象中。
| `sources` | `greenhouse.concurrency` | 否 | `1` | 所有信息会同时显示在页面上。默认情况下，宽屏模式（Broad mode）会使用 `20` 的设置。 |
| `sources` | `ashby.enabled` | 否 | `true` | 控制 Ashby 源代码的启用/禁用状态。 |
| `sources` | `ashby.orgs` | 否 | `[]` | Ashby 组织的标识符。若未启用种子列表（seed lists），则该标识符对应的页面内容为空。 |
| `sources` | `lever.enabled` | 否 | `true` | 控制“Gate the Lever”功能的开启或关闭状态。 |
| `sources` | `lever.companies` | 否 | `[]` | 需使用公司的代币（tokens）才能访问相关内容。若未启用种子列表（seed lists），则无法读取任何信息。 |
| `sources` | `workable.enabled` | 否 | `true` | 控制是否启用可用的源代码。 |
| `sources` | `workable.slugs` | 否 | `[]` | 可用的账户名称。如果未启用种子列表（seed lists），则读取时不会显示任何内容。 |
| `sources` | `smartrecruiters.enabled` | 否 | `true` | 控制 SmartRecruiters 源代码的启用/禁用状态。 |
| `sources` | `smartrecruiters.slugs` | 否 | `[]` | 公司标识符。若未启用种子列表（seed lists），则该字段为空，表示不读取任何信息。 |
| `sources` | `smartrecruiters.country` | 否 | `""` | 在读取帖子内容之前，系统会先应用“两字母ISO国家代码过滤规则”。 |
| `sources` | `smartrecruiters.max_details` | 否 | `40` | 在标题匹配后，会为每个雇主获取对应的页面内容。 |
| `sources` | `workday.enabled` | 否 | `true` | 控制是否启用/禁用 Workday 的源代码访问功能。 |
| `sources` | `workday.boards` | 否 | `[]` | `{tenant}.{host}/{site}` | 无有效数据条目。除非启用了“种子列表”功能，否则读取操作将不会返回任何结果（即不会显示任何棋盘信息）。
| `sources` | `workday.pages` | 否 | `3` | 每个板块显示20条招聘信息。 |
| `sources` | `workday.search` | 否 | `true` | 请向每个委员会索取一个标题；该标题会出现在列表的较靠后的位置。 |
| `sources` | `workday.max_searches` | 否 | `6` | 每个板块要求的职位名称数量。 |
| `sources` | `workday.max_details` | 否 | `15` | 每次扫描获取的帖子内容。 |
| `sources` | `workday.max_boards` | 否 | `40` | 板块以“种子模式”（seed mode）进行读取，按大小顺序显示最前面的板块。 |
| `sources` | `workday.states` | 否 | `[]` | 状态过滤器。空值会从 `search.location` 中获取该状态。 |
| `sources` | `personio.enabled` | 否 | `true` | 用于控制 Personio 数据源的启用或禁用状态；仅读取与该数据源相关的国家名称信息。 |
| `sources` | `personio.tenants` | 否 | `[]` | `{tenant}.jobs.personio.de` 的子域名。除非启用了种子列表（seed lists），否则这些子域名不会显示任何内容。 |
| `sources` | `recruitee.enabled` | 否 | `true` | 控制招聘人员的来源信息是否被显示（开启/关闭）。 |
| `sources` | `recruitee.tenants` | 否 | `[]` | `{tenant}.recruitee.com` 的子域名。除非启用了种子列表（seed lists），否则这些子域名不会显示任何内容。 |
| `sources` | `rippling.enabled` | 否 | `true` | 控制 Rippling 源代码的启用/禁用状态。 |
| `sources` | `rippling.boards` | 否 | `[]` | 该工具会从`api.rippling.com/platform/api/ats/v1/board/{board}/jobs`中读取信息。除非启用了种子列表（seed lists），否则不会读取任何信息。 |
| `sources` | `builtinnyc.enabled` | 否 | `false` | 启用仅限纽约地区的 Built In 源代码。 |
| `sources` | `builtinnyc.categories` | 否 | `[]` | 类似 `jobs/legal` 的 “Built In NYC” 类别路径。只有在启用了种子列表（seed lists）的情况下，才会使用这些空路径（即不包含实际内容的路径）。 |
| `sources` | `builtinnyc.detail_pages` | 否 | `false` | 从每个职位的详细页面中读取其全部内容。在发送几次请求后，系统会自动检测这些页面是否存在问题（即是否属于“内置功能”相关的问题）。 |
| `sources` | `computrabajo.enabled` | 否 | `false` | 为Computrabajo服务的18个拉丁美洲国家启用相关功能。 |
| `sources` | `computrabajo.queries` | 否 | `[]` | 董事会要求的职位名称；空值表示使用该行业的西班牙语职位名称。 |
| `sources` | `computrabajo.max_searches` | 否 | `6` | 每次扫描请求时询问的标题数量。 |
| `sources` | `computrabajo.max_details` | 否 | `16` | 每次扫描时读取的页面数量。 |
| `sources` | `locale_boards.enabled` | 否 | `false` | 启用为您的国家服务的国家级平台。新的自动求职系统（ATS）配置会自动选择可用的平台。 |
| `sources` | `locale_boards.sites` | 否 | `[]` | 仅显示您指定的板（boards）。如果未指定，则所有板都会用于显示个人资料的国家信息。 |
| `sources` | `locale_boards.queries` | 否 | `[]` | 每个委员会被要求的名称；空值使用该行业的本地名称。 |
| `sources` | `locale_boards.max_searches` | 否 | `6` | 每次扫描时每个董事会被询问的职位名称。 |
| `sources` | `locale_boards.max_details` | 否 | `8` | 每次扫描时读取的页面数量。 |
| `sources` | `free_api.enabled` | 否 | `false` | 启用这六个无钥匙输入设备。 |
| `sources` | `free_api.providers` | 否 | `[]` | 数据源：`remotive`、`remoteok`、`arbeitnow`、`jobicy`、`himalayas`、`working_nomads`。在您指定数据源之前，Sweepy 会忽略所有这些数据源。 |
| `sources` | `free_api.max_age_days` | 否 | `0` | 删除早于此时间的招聘信息。 | `0` 保留所有招聘信息。
| `sources` | `keyed_api.enabled` | 否 | `false` | 打开这四个聚合器。 |
| `sources` | `keyed_api.providers` | 否 | `[]` | 可用于读取数据的聚合器：`adzuna`、`jooble`、`usajobs`、`findwork`。在指定具体的聚合器名称之前，这些工具都不会被启动。 |
| `sources` | `keyed_api.results_per_title` | 否 | `25` | 每个标题对应的行数。 |
| `cache` | `enabled` | 否 | `true` | 可在多次扫描之间重用发现结果。 |
| `cache` | `ttl_seconds` | 否 | `3600` | Sweepy 会重用缓存的结果。 |
| `cache` | `path` | 否 | `null` | 缓存数据库的位置。`null` 使用 `~/.sweepy/cache.db`，而 `SWEEPY_CACHE_PATH` 会覆盖这两者的设置。 |
| `history` | `enabled` | 否 | `true` | 隐藏那些已被先前扫描系统报告过的职位信息。 |
| `history` | `retention_days` | 否 | `4` | Sweepy 会在报告的帖子重新出现之前将其隐藏。 |
| `history` | `match` | No | `"url+role"` | `url` 仅匹配完全相同的发布地址。`url+role` 除了匹配相同的标题和公司信息外，还会匹配该帖子在另一个论坛上的位置信息。 |
| `history` | `path` | 否 | `null` | 历史数据数据库的位置。`null` 使用 `~/.sweepy/history.db`，而 `SWEEPY_HISTORY_PATH` 会覆盖这两者的设置。 |
| `orchestrator` | `timeout_per_source_seconds` | 否 | `180` | Sweepy 在停止之前，允许某个源代码运行最多几秒钟。 |
| `orchestrator` | `parallel_engines` | 否 | `true` | 并发运行原生 ATS 发现和可选引擎。 |
| `orchestrator` | `engine_stagger_seconds` | 否 | `3` | 在原生发现的同时启动可选引擎前的延迟。 |
| `orchestrator` | `circuit_breaker.failure_threshold` | 否 | `5` | 如果连续出现多次失败，Sweepy 将跳过该数据源。 |
| `orchestrator` | `circuit_breaker.cooldown_seconds` | 否 | `30` | Sweepy在重试被跳过的源之前会等待的秒数。 |
| `report` | `style` | 否 | `"cards"` | 报告布局：`cards` 或 `legacy`。 |
| `report` | `cards_per_page` | 否 | `6` | 每个 PDF 页面上放置的卡片。 |
| `report` | `max_cards` | 否 | `24` | 显示的卡片数量最多为`0`张或更少。页面上的卡片数量由`max_cards`和`max_postings`中的较小值决定。 |
| `report` | `max_postings` | 否 | `300` | 这个评分列表的上限值（用于生成PDF文件）；CSV文件和JSON会包含所有数据行。 |
| `report` | `destinations` | 否 | `[]` | 这些文件夹会接收 PDF 和 PNG 文件的副本。 |
| 当任何一张卡片中包含关键词重叠时，`report` | `assessment` | No | `"agent"` | `agent` 会阻止该报告的生成；`keyword` 则允许生成无需人工审核的报告。 |
| `report` | `handoff` | 否 | `true` | 为每个被屏蔽的频道在 PDF 文件中添加一个预先填充好的搜索链接。 |
| `report` | `handoff_titles` | 否 | `2` | 每个交接链接中都包含标题信息。 |
| `export` | `format` | 否 | `"pdf,csv"` | 可以使用`pdf`、`csv`、`json`和`png`中的任意组合，各元素之间用逗号分隔。 |
| `export` | `output_dir` | 否 | `"results"` | 这个文件夹用于存放您的报告文件。如果该文件夹不存在，Sweepy会自动为您创建它。 |
| `export` | `tracking` | 否 | `true` | 将这些用于跟踪工作进度的列添加到 CSV 文件中：`date_applied`、`status`、`interview_stage`、`offer_amount`、`offer_date`、`follow_up_date`、`contact` 和 `notes`。Sweepy 会保存您输入的数据，以便后续对同一用户资料进行再次处理。请将 `false` 设置为仅用于存储原始数据。 |
| `export` | `description_chars` | 否 | `0` | CSV 文件中保存的帖子文本的字符数；`0` 保存整个帖子内容。如果该值为正数，则表示在句子边界处进行截断。 |
| `export` | `timezone` | 否 | `"local"` | 每个报告文件的名称中都包含日期和时间信息；不过这些日期和时间的显示方式与实际时间不一致（即“时钟显示的时间比实际时间晚”）。 `local`表示该地区的时间设置；`UTC`表示该地区使用协调世界时（Coordinated Universal Time, UTC）作为标准时间；随后会跟随一个表示该时区的名称（例如`America/New_York`）；最后是一个用于调整时间的偏移值（`-05:00`），该偏移值可以在不依赖任何时区数据库的情况下直接使用。 在 Windows 系统中，使用 IANA 功能需要相应的 `tzdata` 包；Sweepy 会在安装过程中自动下载并安装该包及其所有依赖项。 |
| `report` | `currency_conversion.enabled` | 不 | `true` | 在职位信息中显示的薪资数额旁边，请用您本国的货币单位标注该薪资数额。 |
| `report` | `currency_conversion.target` | 不 | `""` | 转换后数值的货币代码。若留空，则使用配置文件所对应国家的货币；若表格中未列出该国的货币，则关闭该图层。 |
| `site_search` | `enabled` | 不 | `true` | 将板级作用域的`site:` 继续搜索。如果没有存储的密钥，该层将不执行任何操作。 |
| `site_search` | `provider` | 不 | `"brave"` | `brave`,`tavily`，或`searxng`. |
| `site_search` | `base_url` | 不 | `""` | 您的 SearXNG 地址。仅在以下情况下为必填项：`searxng`，这不需要密钥：URL 本身就是凭证，因此它会保存在个人资料中，而 Brave 或 Tavily 的密钥则会存入密钥库。 |
| `site_search` | `cadence` | 不 | `"weekly"` | 旋转的间隔时间：`every_sweep`,`weekly`，或`custom`. |
| `site_search` | `rotate_days` | 不 | `7` | 各轮次之间的天数。仅在以下情况下使用：`cadence` 是`custom`. |
| `site_search` | `queries_per_sweep` | 不 | `0` | 每次扫描的查询次数上限，`0` 到`200`.`0` 表示按所选节奏进行一次完整循环，而“cap”会报告被跳过的配对。 |
| `site_search` | `cache_hours` | 不 | `24` | 搜索结果被重复使用的时间，`0` 到`168`. |
| `log` | `console` | 不 | `"grouped"` | `grouped` 打印阶段标题，并对每组空源文件各打印一行，`verbose` 针对每个源、每个板和每个 URL 各打印一行，并且`quiet` 仅输出阶段标题和结束代码块。 |

:::tip
关于来源和平台支持的详细信息，请参阅[来源与平台](https://pvega62.github.io/software/zh/docs/sweepy/reference/sources-and-platforms.md)部分。其中的规则解释了`platforms.*`和`sources.*`是如何协同工作的。可选的`hirehunt`、`openroles`和`jobdrop`内容也属于`sources`的范畴；[命令参考](https://pvega62.github.io/software/zh/docs/sweepy/reference/cli-reference.md)列出了用于设置这些功能的参数（即键值对）。
:::

## 国际化设置

这些设置用于指定数据扫描是针对本地市场还是美国市场进行的。[区域相关注意事项](https://pvega62.github.io/software/zh/docs/sweepy/locale-caveats.md)说明了在美国以外地区可能发生的变化，而本表格则详细说明了具体的操作流程。

| 设置 | 它决定了什么 | 备注 |
|:--------|:----------------|:------|
| `country` | 路由、网关设置、种子数据以及页面显示语言 | 可接受值：`GB` 或 `United Kingdom`；若未指定，则从 `location` 中自动获取默认值。 |
| `locations` | 区域过滤器所保留的所有地方…… | 可以使用 `location` 来进行过滤操作。不过查询引擎仍然需要一个结果，这个结果由 `primary_location` 提供。 |
| `radius_km` / `radius_miles` | 城市或邮政编码周围的距离 | 邮政编码需要对应的国家信息表；具有 `radius_km` 的城市则使用内置的城市列表。 |
| `radius_unit` | `mi` or `km` | 会覆盖键名所表示的单位（即该键用于表示的数值单位）。 |
| `nationwide` | 是否执行区域过滤功能 | `true` | 忽略该功能。仅当用户未填写任何地区信息时，才会默认使用 `true`（即不执行过滤）。
| `sectors` | 标题列表与认可列表 | [行业分类](https://pvega62.github.io/software/zh/docs/sweepy/reference/sectors.md)列出了全部23个行业。 |
| `locale` | 标题语言 | 这类代码没有特定的行业/领域分类（例如 `it`），因此应保留其英文原样。 |

所有市场都遵循相同的限制规则。薪资解析器能够识别三种符号和五种代码；其他所有内容都会被视为“`USD`”。时间班次、排班表以及凭证过滤条件仅与英文术语相匹配。这些限制信息详见[区域设置说明](https://pvega62.github.io/software/zh/docs/sweepy/locale-caveats.md)。

## 简历追踪（Resume Tracking） \{#resume-tracks\}

“Track”指的是一种带有名称的简历格式。当您针对两个不同的职位/头衔发布招聘信息时，可以使用这种格式的简历，以便为每个职位分别评估应聘者的材料是否符合要求。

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

每个条目包含四个字段：

- **`name`** 用于标记该条目。报告卡上会显示这个标签，因此请写上一两个描述性的词语来说明它的含义。
- **`path`** 指向该职位的简历 PDF 文件；**DOCX** 指向相应的文件。
- **`color`** 用于设置徽章的颜色。可以使用十六进制代码（如 `#1D4ED8`），也可以使用颜色名称（如 `navy`）。
- **`route_keywords`**：决定 Sweepy 应将哪些招聘信息分配到这个分类中。

Sweepy 根据关键词的匹配程度对每条帖子进行分类。它会比较帖子的标题和描述与每个分类（由 `route_keywords` 标识）中的完整单词是否一致，并将帖子分配给匹配度最高的分类。如果多个分类的匹配度相同，Sweepy 会优先选择列表中的第一个分类。

:::tip
使用 `route_keywords` 将招聘信息发布到简历管理系统中；这些系统永远不会更改职位匹配的百分比。请在招聘信息中添加每个职位类别实际使用的表述方式。
:::

省略 `tracks`；Sweepy 将 `resume.path` 视为一个隐含的跟踪项（track）。

## 求职简历的同义词 \{#resume-synonyms\}

`resume.synonyms` 用于表示意思相同的词语组。在 Sweepy 中，组内的每个词语都被视为等同的；因此匹配操作可以双向进行。有关更详细的格式要求，请参阅 [添加行业特定术语](https://pvega62.github.io/software/zh/docs/sweepy/guides/resume-tips.md#adding-industry-specific-terms)。

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  synonyms:
    - ["e-discovery", "ediscovery", "electronic discovery"]
    - ["legal research", "case law research"]
    - ["docketing", "case calendaring"]
    - ["legal assistant", "legal secretary"]
    - ["contract review", "contract analysis", "agreement review"]
```

一个“组”至少需要包含两个术语；否则，Sweepy 会忽略该组。匹配功能不区分大小写，并能正确处理单数和复数形式的词语。该工具仍然能够识别完整的短语；因此，当您希望同时计算列表 `legal research` 和 `legal researcher` 中的每个术语时，应将其视为独立的术语。

亚历克斯在简历中写下了“`e-discovery`”这个关键词。现在有一则招聘信息也使用了“`electronic discovery`”这个关键词，因为这两个词属于同一类别（即都与简历相关的内容）。

:::tip
每当发现某个错误被重复出现两次时，就创建一个新的讨论组（group），并将该错误的原文复制到新组中，放在您自己的评论旁边。
:::

## 常见的格式错误

大多数出现问题的用户资料问题都可以追溯到几个常见的错误原因。

**Windows路径中必须使用正斜杠（/）或双反斜杠（\\）。** 反斜杠（\）在 Windows 系统中被视为转义字符，因此会导致文件读取错误。例如，路径 `C:\Users\Alex` 会导致文件无法正确解析。

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  path: "C:/Users/Alex/Documents/Alex_Rivera_Resume.pdf"     # ✅ works
  # path: "C:\\Users\\Alex\\Documents\\Alex_Rivera_Resume.pdf"  # ✅ also works
  # path: "C:\Users\Alex\Documents\Alex_Rivera_Resume.pdf"      # ❌ breaks YAML
```

:::caution
路径中如果出现一个反斜杠，Sweepy 将无法读取您的个人资料信息。设置向导会自动将路径中的反斜杠替换为正斜杠，因此在手动编辑时请保持这种格式。
:::

**注释以 `#` 开头。** Sweepy 会忽略该行中 `#` 之后的所有内容。您可以利用注释来说明某个值的含义或用途（如示例个人资料中所做的那样）。

**缩进决定了代码的结构。** 每一层代码都需要向前缩进两个空格；文件中的任何制表符（tab）都会导致注释标记失效（YAML 失效）。
