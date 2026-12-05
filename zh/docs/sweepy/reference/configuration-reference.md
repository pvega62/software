# 配置文件参考

> 查看Sweepy配置文件支持的所有设置，包括搜索过滤器、简历跟踪方式、职位来源、报告格式以及导出格式。

本页面列出了Sweepy配置文件支持的所有设置。在编辑个人资料时请保持此页面打开状态；如需详细操作指南，请参阅[设置Sweepy](https://pvega62.github.io/software/zh/docs/sweepy/setup.md)。

## 配置文件的存储位置

Sweepy从您Sweepy目录下的`profiles/`文件夹中读取配置文件。每个配置文件采用YAML格式编写（纯文本，通过缩进和冒号进行组织）。您可以使用记事本、VS Code或任何现有的文本编辑器来打开这些文件。

从`config.sample.yaml`文件或预设模板（如`profiles/paralegal_nyc.yaml`）开始，复制模板并修改其中的数值即可。

```powershell title="终端"
copy config.sample.yaml profiles\my_search.yaml
notepad profiles\my_search.yaml
```

然后使用Sweepy工具来应用这些配置文件。

```powershell title="终端"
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
  # Optional. Omit it and Sweepy runs JobSpy plus the native ATS readers.
  enabled: [jobspy, ats, keyed_api]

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

# ─── Exports ──────────────────────────────────────
export:
  format: "pdf,csv,json"  # add "png" for page images
  output_dir: "results"
  tracking: true          # job-tracking columns in the CSV
  description_chars: 1000 # posting excerpt length in the CSV and JSON
  timezone: "local"       # clock behind the report filename stamp
```

## 各项配置设置

Sweepy 对于您未指定的任何设置，都会回退至以下默认值。一次有效的扫描需要标题来源和一个地点：`search.titles` 或 `search.sectors`，以及 `search.location`、`search.locations` 或 `search.nationwide`。当 `must_have_skills` 提供评分项时，`resume.path` 是可选的。

| 分类 | 字段名 | 是否必填 | 默认值 | 说明 |
|:--------|:----|:--------:|:-------:|:------------|
| 顶层信息 | `name` | 否 | `"Job Seeker"` | 您的名字。会显示在 PDF 报告的标题栏中。 |
| 顶层设置 | `debug` | 否 | `false` | 将 `true` 设置为在 `logs/` 中生成循环迭代的调试日志。 |
| `search` | `titles` | 是* | `[]` | 您要针对的职位标题。Sweepy 会同时搜索所有标题。除非 `sectors` 填充该列表，否则此项为必需。 |
| `search` | `sectors` | 否 | `[]` | 标准职业分类（SOC）行业代码。请参阅 [职位行业](https://pvega62.github.io/software/zh/docs/sweepy/reference/sectors.md)。 |
| `search` | `sector` | 否 | `""` | `sectors` 的单行业简写。 |
| `search` | `title_aliases` | 否 | `{}` | 从某一职位到同样匹配它的词语的映射。别名也会成为查询。 |
| `search` | `exclude_titles` | 否 | `[]` | 外观相近但属于不同工作的职位。仅当没有选定的行业想要该职位时，才会应用排除规则。 |
| `search` | `location` | 是* | `""` | 您的市场，以 `"City, State"` 或 `"City, Country"` 表示。除非 `locations` 或 `nationwide` 覆盖搜索，否则此项为必需。 |
| `search` | `locations` | 否 | `[]` | 多个存放地点。它会覆盖用于过滤的 `location`。 |
| `search` | `primary_location` | 否 | `""` | 查询引擎进行搜索的那个唯一地点。会回退至 `location`，然后是 `locations` 中的第一条条目，接着是 `zip`。 |
| `search` | `country` | 否 | `""` | 两位字母代码或国家名称。它会设置 Indeed 和 Adzuna 索引、种子行、职位语言以及国家门禁。 |
| `search` | `zip` | 否 | `""` | 用于半径筛选的邮政编码。结账时会包含美国表。使用 `python tools/fetch_geo_data.py --postal <CC>` 构建另一个国家。若表中未收录某代码，则回退至城市。 |
| `search` | `radius_miles` | 否 | `0` | 以英里为单位的半径。`0` 会跳过扩展。 |
| `search` | `radius_km` | 否 | `0` | 半径，单位为公里。 |
| `search` | `radius_unit` | 否 | 国家 | `mi` 或 `km`。会覆盖该键所暗示的单位。 |
| `search` | `nationwide` | 否 | 无地点 | `true` 会忽略位置筛选器。仅当配置文件将此字段留空时，默认为 `true`。 |
| `search` | `remote_only` | 否 | `false` | 将 `true` 设置为仅保留远程角色。 |
| `search` | `include_remote` | 否 | `true` | 将 `false` 设为排除远程职位。 |
| `search` | `include_hybrid` | 否 | `true` | 将 `false` 设置为禁用混合角色（hybrid roles）。 |
| `search` | `min_salary` | 否 | `0` | 年薪下限，以配置文件所在国家的货币读取。`0` 会禁用该筛选器。 |
| `search` | `salary_from_description` | 否 | `true` | 当招聘板块未发布结构化薪资时，从招聘文案中读取薪资范围。 |
| `search` | `shifts` | 否 | `[]` | 保留这些班次。英文术语如 `first`、`second`、`third`、`night`、`rotating`。 |
| `search` | `schedules` | 否 | `[]` | 保留这些排班表。`full-time`、`part-time`、`weekend`、`seasonal`。 |
| `search` | `credentials_required` | 否 | `[]` | 保留提及以下任一术语的招聘信息。 |
| `search` | `credentials_excluded` | 否 | `[]` | 排除提及以下任一术语的招聘信息。 |
| `search` | `max_queries` | 否 | `12` | 每个位置发送的职位头衔数量。超过上限的头衔仍会识别招聘板块的招聘信息。 |
| `search` | `max_query_pairs` | 否 | `12` | 职位头衔与位置数量的上限。 |
| `search` | `max_locale_queries` | 否 | `4` | 每次扫描发送的本地语言标题。`0`发送全部。 |
| `search` | `unknown_location` | 否 | `"keep"` | `keep`保留包含无法读取位置的帖子。`drop`将其移除。 |
| `search` | `locale` | 否 | 国家 | 标题语言。覆盖国家映射。 |
| `search` | `backfill` | 否 | `true` | 获取未附带正文即到达的顶部职位的帖子文本。 |
| `search` | `backfill_limit` | 否 | `40` | 回填期间每次扫描获取的职位数量。 |
| `resume` | `path` | 否 | `""` | 您的简历PDF或Word（DOCX）文件的路径。留空则依据`must_have_skills`评分。 |
| `resume` | `must_have_skills` | 否 | `[]` | 获得最高评分的术语。 |
| `resume` | `keywords_weight` | 否 | `1.0` | 用于技能匹配的权重系数；数值越高，表示重叠部分的权重越大。|
| `resume` | `synonyms` | 否 | `[]` | 可互换的术语组；详见[简历同义词列表](#resume-synonyms)。|
| `resume` | `tracks` | 否 | `[]` | 每个职位类别对应一份简历；详见[简历分类体系](#resume-tracks)。|
| `resume.tracks[]` | `name` | 是 | 无 | 该标签会显示在成绩单和对应的职位分类徽章上。|
| `resume.tracks[]` | `path` | 是 | 无 | 该链接指向该职位分类对应的简历PDF文件或DOCX格式的文件。|
| `resume.tracks[]` | `color` | 否 | `#1D4ED8` | 徽章的颜色以十六进制代码或颜色名称（如`navy`）表示。|
| `resume.tracks[]` | `route_keywords` | 否 | `[]` | 用于将求职者分配到特定职位分类的关键词。|
| `platforms` | `greenhouse` | 否 | `true` | 运行Greenhouse搜索。 |
| `platforms` | `ashby` | 否 | `true` | 运行Ashby搜索。 |
| `platforms` | `lever` | 否 | `true` | 运行Lever搜索功能。|
| `platforms` | `workable` | 否 | `true` | 运行Workable搜索功能。|
| `platforms` | `smartrecruiters` | 否 | `true` | 运行SmartRecruiters搜索。 |
| `platforms` | `workday` | 否 | `true` | 运行Workday搜索。 |
| `platforms` | `personio` | 否 | `true` | 运行Personio搜索。 |
| `platforms` | `recruitee` | 否 | `true` | 运行Recruitee搜索。 |
| `platforms` | `rippling` | 否 | `true` | 运行 Rippling 搜索。 |
| `platforms` | `aggregators` | 否 | `false` | 使用Remotive、Adzuna等免费招聘信息聚合工具进行搜索。|
| `platforms` | `custom` | 否 | `[]` | 额外的求职者跟踪系统（ATS）相关域名；每个条目需要填写`name`、`domain`和`enabled`信息。|
| `sources` | `enabled` | 否 | `["jobspy", "ats"]` | 要运行的引擎。在安装或配置每个引擎后，添加 `hirehunt`、`openroles`、`jobdrop`、`free_api` 或 `keyed_api`。请参阅 [源与平台](https://pvega62.github.io/software/zh/docs/sweepy/reference/sources-and-platforms.md)。 |
| `sources` | `jobspy.linkedin` | 否 | `true` | 通过 `python-jobspy` 查询 LinkedIn。 |
| `sources` | `jobspy.indeed` | 否 | `true` | 通过 `python-jobspy` 查询 Indeed。 |
| `sources` | `jobspy.glassdoor` | 否 | `true` | 通过 `python-jobspy` 查询 Glassdoor。 |
| `sources` | `jobspy.zip_recruiter` | 否 | `true` | 通过 `python-jobspy` 查询 ZipRecruiter。 |
| `sources` | `jobspy.sites` | 否 | `["linkedin", "indeed", "glassdoor", "zip_recruiter"]` | JobSpy 布局以列表形式呈现。其优先级高于 `jobspy.linkedin` 风格的布尔值。 |
| `sources` | `jobspy.fetch_descriptions` | 否 | `true` | 为评分目的需要获取完整的职位发布内容；将 `false` 设置为 “较弱”的评分标准可加快扫描速度。 |
| `sources` | `jobspy.proxies` | 否 | `[]` | 代理目标被写为 `user:pass@host:port` 的形式。代理凭据会保存在您的机器上。 |
| `sources` | `jobspy.user_agent` | 否 | `null` | JobSpy 请求的用户代理。省略该值则使用内置的 Chrome 值。 |
| `sources` | `greenhouse.enabled` | 否 | `true` | 开启或关闭 Greenhouse 来源的访问控制。 |
| `sources` | `greenhouse.boards` | 否 | `[]` | Greenhouse 布局令牌。留空则回退至 `data/sources/greenhouse_boards.txt`。 |
| `sources` | `greenhouse.discovery` | 否 | `"standard"` | `broad` 会将 619 个捆绑的 slug 添加到任意 `boards` 名称中。 |
| `sources` | `greenhouse.concurrency` | 否 | `1` | 布局一次性读取。广域模式默认为 `20`。 |
| `sources` | `ashby.enabled` | 否 | `true` | 开启或关闭 Ashby 源端点。 |
| `sources` | `ashby.orgs` | 否 | `[]` | Ashby 组织短链接。为空时回退至 `data/sources/ashby_orgs.txt`。 |
| `sources` | `lever.enabled` | 否 | `true` | 用于控制“Lever”组件的开关状态。 |
| `sources` | `lever.companies` | 否 | `[]` | 公司代币。若未提供，则使用默认值 `data/sources/lever_companies.txt`。 |
| `sources` | `workable.enabled` | 否 | `true` | 控制是否启用可用的源代码。 |
| `sources` | `workable.slugs` | 否 | `[]` | 可用的账户名称（account slugs）。如果未指定，则使用默认值 `data/sources/workable_slugs.txt`。 |
| `sources` | `smartrecruiters.enabled` | 否 | `true` | 开启或关闭 SmartRecruiters 源端点。 |
| `sources` | `smartrecruiters.slugs` | 否 | `[]` | 公司标识符。为空时回退至 `data/sources/smartrecruiters_slugs.txt`。 |
| `sources` | `smartrecruiters.country` | 否 | `""` | 在读取器获取职位正文之前应用两字母 ISO 国家代码过滤器。 |
| `sources` | `smartrecruiters.max_details` | 否 | `40` | 标题匹配后，按雇主获取正文。 |
| `sources` | `workday.enabled` | 否 | `true` | 开启或关闭 Workday 源端点。 |
| `sources` | `workday.boards` | 否 | `[]` | `{tenant}.{host}/{site}` 条目。为空时回退至 36 个已验证种子。 |
| `sources` | `workday.pages` | 否 | `3` | 每个板块读取 20 条职位的分页内容。 |
| `sources` | `workday.search` | 否 | `true` | 向每个板块索取标题，该标题会指向列表中较靠后的职位。 |
| `sources` | `workday.max_searches` | 否 | `6` | 每个板块索取的标题数量。 |
| `sources` | `workday.max_details` | 否 | `15` | 每次扫描获取的职位正文数量。 |
| `sources` | `workday.max_boards` | 否 | `40` | 在种子模式下读取看板，按从大到小排序。 |
| `sources` | `workday.states` | 否 | `[]` | 状态过滤器。为空时从 `search.location` 推导得出。 |
| `sources` | `personio.enabled` | 否 | `true` | 开启或关闭 Personio 源的访问权限。仅读取其种子所指定的国家。 |
| `sources` | `personio.tenants` | 否 | `[]` | `{tenant}.jobs.personio.de` 的子域名。 |
| `sources` | `recruitee.enabled` | 否 | `true` | 开启或关闭 Recruitee 源的访问权限。 |
| `sources` | `recruitee.tenants` | 否 | `[]` | `{tenant}.recruitee.com` 的子域名。 |
| `sources` | `rippling.enabled` | 否 | `true` | 开启或关闭 Rippling 源的访问权限。 |
| `sources` | `rippling.boards` | 否 | `[]` | 位于 `api.rippling.com/platform/api/ats/v1/board/{board}/jobs` 的看板短链接。 |
| `sources` | `builtinnyc.enabled` | 否 | `true` | 可以控制是否显示 “Built In NYC” 来源的列表。 |
| `sources` | `builtinnyc.categories` | 否 | `[]` | “Built In NYC” 类别的路径（例如 `jobs/legal`）；如果路径为空，则使用默认值 `data/sources/builtin_categories.txt`。 |
| `sources` | `builtinnyc.detail_pages` | 否 | `false` | 从其详情页读取每条招聘信息的完整文本。Built In 在几次请求后会对这些页面发起挑战。 |
| `sources` | `computrabajo.enabled` | 否 | `true` | 开启或关闭 Computrabajo 源的访问权限。它仅读取设有站点的 18 个国家。 |
| `sources` | `computrabajo.queries` | 否 | `[]` | 要求看板填写的标题。为空时使用该行业的西班牙语标题。 |
| `sources` | `computrabajo.max_searches` | 否 | `6` | 每次扫描要求的标题数量。 |
| `sources` | `computrabajo.max_details` | 否 | `16` | 每次扫描读取的帖子页面数。 |
| `sources` | `locale_boards.enabled` | 否 | `false` | 开启21个国家版块。国家网关会选取适配您搜索的版块。 |
| `sources` | `locale_boards.sites` | 否 | `[]` | 仅限定为您指定的版块。留空则对个人资料所属国家使用所有版块。 |
| `sources` | `locale_boards.queries` | 否 | `[]` | 向每个版块要求的标题。留空则使用该行业的本地标题。 |
| `sources` | `locale_boards.max_searches` | 否 | `6` | 每次扫描向每个版块要求的标题。 |
| `sources` | `locale_boards.max_details` | 否 | `8` | 每次扫描读取的帖子页面数。 |
| `sources` | `free_api.enabled` | 否 | `false` | 开启六个无密钥源。 |
| `sources` | `free_api.providers` | 否 | `[]` | 需要读取的源：`remotive`, `remoteok`, `arbeitnow`, `jobicy`, `himalayas`, `working_nomads`。在您指定其中一个之前，Sweepy不会读取其中任何一个。 |
| `sources` | `free_api.max_age_days` | 否 | `0` | 过滤掉早于此时间的帖子。`0`保留所有帖子。 |
| `sources` | `keyed_api.enabled` | 否 | `false` | 开启四个带密钥的聚合器。 |
| `sources` | `keyed_api.providers` | 否 | `[]` | 需要读取的聚合器：`adzuna`, `jooble`, `usajobs`, `findwork`。在您指定它之前，没有任何一个会运行。 |
| `sources` | `keyed_api.results_per_title` | 否 | `25` | 每个标题请求的行数。 |
| `cache` | `enabled` | 否 | `true` | 可以在多次扫描之间重复使用之前的搜索结果。 |
| `cache` | `ttl_seconds` | 否 | `3600` | Sweepy 会在几秒内重用已缓存的搜索结果。 |
| `cache` | `path` | 否 | `null` | 缓存数据库的位置；`null` 使用的是 `~/.sweepy/cache.db` 的设置，`SWEEPY_CACHE_PATH` 会覆盖该设置。 |
| `history` | `enabled` | 否 | `true` | 系统会隐藏之前已经扫描过的职位信息。 |
| `history` | `retention_days` | 否 | `4` | Sweepy 会在指定天数后隐藏已报告的职位信息，直到该职位再次出现。 |
| `history` | `match` | 否 | `"url+role"` | `url` 仅匹配完全相同的职位地址；`url+role` 还会匹配标题、公司和地点相同的其他职位信息。 |
| `history` | `path` | 否 | `null` | 历史记录数据库的位置；`null` 使用的是 `~/.sweepy/history.db` 的设置，`SWEEPY_HISTORY_PATH` 会覆盖该设置。 |
| `orchestrator` | `timeout_per_source_seconds` | 否 | `180` | Sweepy 停止之前，单个源可运行的秒数。 |
| `orchestrator` | `circuit_breaker.failure_threshold` | 否 | `5` | 如果连续多次请求失败，Sweepy 会跳过该来源。 |
| `orchestrator` | `circuit_breaker.cooldown_seconds` | 否 | `30` | Sweepy 在尝试重新扫描被跳过的来源前会等待指定的秒数。 |
| `report` | `style` | 否 | `"cards"` | 报告的展示格式：可以选择 `cards` 或 `legacy`。 |
| `report` | `cards_per_page` | 否 | `6` | 每页 PDF 文件中应包含多少张卡片。 |
| `report` | `max_cards` | 否 | `24` | 卡片的最大数量。`0` 或更少会显示所有匹配项。`max_cards` 与 `max_postings` 中较小的值决定页数。 |
| `report` | `max_postings` | 否 | `300` | 达到 PDF 的评分列表上限。CSV 和 JSON 包含每一行。 |
| `report` | `destinations` | 否 | `[]` | 这些文件夹会接收 PDF 和 PNG 文件的副本。 |
| `report` | `assessment` | 否 | `"agent"` | 仅当任何卡片存在关键词重叠时，`agent` 就会阻止生成报告。`keyword` 允许不经过智能体判断的报告。 |
| `report` | `handoff` | 否 | `true` | 在 PDF 中为每个被阻止的渠道添加一个预填搜索链接。 |
| `report` | `handoff_titles` | 否 | `2` | 写入每个交接链接的标题。 |
| `export` | `format` | 否 | `"pdf,csv"` | 可以使用 `pdf`、`csv`、`json` 和 `png` 中的任意组合，各元素之间用逗号分隔。 |
| `export` | `output_dir` | 否 | `"results"` | 用于存放报告文件的文件夹。Sweepy会在该文件夹缺失时自动创建它。 |
| `export` | `tracking` | 否 | `true` | 将这些职位跟踪信息添加到 CSV 文件中（列号：`date_applied`、`status`、`interview_stage`、`offer_amount`、`offer_date`、`follow_up_date`、`contact`、`notes`）。Sweepy 会保留您输入的数据，以便后续对同一个人资料进行再次处理。请将 `false` 设置为仅用于存储原始数据。 |
| `export` | `description_chars` | 否 | `0` | 发布文本的字符数保存在 CSV 和 JSON 中。`0` 保存整个发布内容。正数会在句子边界处截断。 |
| `export` | `timezone` | 否 | `"local"` | 每个报告文件名中的日期和时间之后的时钟。`local` 随机器而定，`UTC` 固定协调世界时，一个如 `America/New_York` 的 IANA 名称跟随该时区，而如 `-05:00` 的偏移量无需时区数据库即可使用。在 Windows 上，IANA 名称需要 `tzdata` 包，Sweepy 会随其依赖项安装该包。 |

:::tip
关于来源和平台支持的详情见 [源与平台](https://pvega62.github.io/software/zh/docs/sweepy/reference/sources-and-platforms.md)。其中的门控规则说明了 `platforms.*` 和 `sources.*` 如何协同工作。可选的 `hirehunt`、`openroles` 和 `jobdrop` 阻块也归入 `sources` 管理，[命令行参考](https://pvega62.github.io/software/zh/docs/sweepy/reference/cli-reference.md) 列出了设置其键的标志。
:::

## 简历跟踪（Resume Tracking）

这些设置决定扫描读取本地市场还是美国市场。[区域注意事项](https://pvega62.github.io/software/zh/docs/sweepy/locale-caveats.md) 涵盖美国以外发生的变化，本表则涵盖相关机制。

| 设置 | 所决定的内容 | 备注 |
|:--------|:----------------|:------|
| `country` | 路由、门控、种子以及标题语言 | 接受 `GB` 或 `United Kingdom`。省略时从 `location` 解析得出。 |
| `locations` | 区域过滤器生效的每个位置 | 在过滤时覆盖 `location`。查询引擎仍需一个答案，该答案由 `primary_location` 提供。 |
| `radius_km` / `radius_miles` | 城市或邮政编码周围的距离 | 邮政编码需要其国家表。带有 `radius_km` 的城市使用内置城市列表。 |
| `radius_unit` | `mi` 或 `km` | 覆盖由键名所暗示的单位。 |
| `nationwide` | 区域过滤器是否运行 | `true` 忽略它。仅当配置文件将该字段留空时，默认为 `true`。 |
| `sectors` | 标题列表和识别列表 | [职业领域](https://pvega62.github.io/software/zh/docs/sweepy/reference/sectors.md) 列出全部 23 个。 |
| `locale` | 标题语言 | 没有领域块的代码，例如 `it`，保留英文规范形式。 |

所有市场均适用相同的限制。薪资解析器识别三种符号和五种代码，其余情况则回退至 `USD`。班次、排班和凭证过滤器仅匹配英文术语。这两项限制均出现在 [区域设置注意事项](https://pvega62.github.io/software/zh/docs/sweepy/locale-caveats.md) 中。

## 简历跟踪（Resume Tracking） \{#resume-tracks\}

每条记录包含四个字段：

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

简历同义词（Resume Synonyms）

- **`name`** 用于标记该条目。报告卡上会显示这个标签，请写上一两个描述性的词语来说明它的含义。
- **`path`** 指向该职位的简历 PDF 文件；**DOCX** 指向相应的文件。
- **`color`** 用于设置徽章的颜色。可以使用十六进制代码（如 `#1D4ED8`）或颜色名称（如 `navy`）来指定颜色。
- **`route_keywords`**：决定 Sweepy 应将哪些帖子分配到这个分类中。

Sweepy 根据关键词的匹配程度来分配帖子到相应的曲目中。它会比较帖子的标题和描述与每首曲目的 `route_keywords`（关键词）之间的全词匹配情况，并将帖子分配给匹配次数最多的曲目。如果有多首曲目的匹配次数相同，Sweepy 会优先选择列表中的第一首曲目。

:::tip
使用 `route_keywords` 将求职信息发布到招聘平台上，但招聘平台永远不会更改职位匹配的百分比（即职位匹配的准确性）。请在发布信息时添加每个职位类别实际使用的具体表述。
:::

省略 `tracks`；Sweepy 将 `resume.path` 视为一个隐含的跟踪（track）选项。

## 求职简历的同义词 \{#resume-synonyms\}

`resume.synonyms` 用于表示意思相同的词语组。在 Sweepy 中，这些词语中的每一个都被视为等同的；因此匹配操作可以双向进行（即可以从任意一个词语开始进行匹配）。有关更详细的格式要求，请参阅 [添加行业特定术语](https://pvega62.github.io/software/zh/docs/sweepy/guides/resume-tips.md#adding-industry-specific-terms)。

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
