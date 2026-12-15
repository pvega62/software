# 数据抓取来源与平台支持

> 查看 Sweepy 的搜索引擎功能、雇主信息展示设置（employer-board settings）、可选的种子列表（seed lists），以及请求费用（request costs）。

Sweepy 拥有四个内置引擎、三个可选引擎，以及一个用于选择来源的界面。雇主可以使用这些工具来访问求职者跟踪系统（ATS）和 Built In NYC 等招聘平台；同时，还有 21 个工具可用于查询全国范围内的招聘网站。数据源可以通过“无密钥”方式直接获取（即无需特殊权限），也有四个聚合工具提供免费的密钥。Sweepy 运行时并不需要预先准备的雇主列表——只需提供具体的招聘平台 ID 即可；用户也可以选择使用经过筛选的雇主列表（通过选项 `sources.seed_lists.enabled`）。

## 内置引擎

| 引擎 | 所读取的内容 | 所需的关键信息 | 每次扫描处理的请求数量 |
|:-------|:--------------|:-----------|:-------------------|
| `jobspy` | 雅虎招聘（LinkedIn）、智联招聘（Indeed）、Glassdoor、ZipRecruiter、谷歌招聘（Google Jobs）、Bayt、Naukri、BDJobs | 无 | 每个职位名称对应一个板块 |
| `ats` | 雇主招聘平台（如Computrabajo、全国性的招聘网站） | 无限制 | 每个招聘平台或雇主对应一条记录 |
| `free_api` | 提供 JSON 数据的公共数据源 | 无限制 | 每个数据源对应一条记录 |
| `keyed_api` | Adzuna、Jooble、USAJobs、Findwork | 每个招聘平台提供一个免费访问密钥 | 每个职位名称对应一个密钥 |

`sources.enabled` 列出了需要运行的招聘系统（即用于发布招聘信息的工具）。如果您省略这一参数，Sweepy 会自动启用 JobSpy 以及所有服务于该搜索国家的招聘平台。当您指定了具体的招聘平台或选择了经过筛选的招聘列表时，相关的雇主招聘管理系统（ATS）也会被启动。

```yaml title="profiles/london.yaml"
sources:
  enabled: [jobspy, ats, keyed_api]
  seed_lists:
    enabled: false
```

## 雇主招聘信息板

这九个自动求职系统（ATS）直接访问招聘系统的相应端点（endpoint），因此在请求过程中不会涉及任何账户、浏览器或代理服务器。而 “Built In NYC” 则会从公开的招聘网站获取职位信息。默认情况下，系统不会显示内部招聘列表；如需显示特定雇主的招聘信息，请在个人资料中设置相应的参数（`sources.seed_lists.enabled: true`）。

| 读取器 | 配置键 | 可选种子列表 | 端点 | 国家行为 |
|:-------|:-----------|:----------|:---------|:-----------------|
| Greenhouse | `sources.greenhouse` | `data/sources/greenhouse_boards.txt` (30) | `boards-api.greenhouse.io/v1/boards/{board}/jobs` | 先读取列表，仅对匹配的职位标题抓取 `/jobs/{id}` |
| Ashby | `sources.ashby` | `data/sources/ashby_orgs.txt` (38) | `api.ashbyhq.com/posting-api/job-board/{org}` | 未标记的“种子”数据会用于回答所有用户的资料信息。 |
| 杠杆 | `sources.lever` | `data/sources/lever_companies.txt` (8) | `api.lever.co/v0/postings/{company}?mode=json` | 未标记的种子数据会用于回答所有用户资料的问题。 |
| 可行性 | `sources.workable` | `data/sources/workable_slugs.txt` (9) | `apply.workable.com/api/v1/widget/accounts/{slug}?details=true` | 未标记的“种子数据”会用于回答所有用户资料的问题。 |
| SmartRecruiters | `sources.smartrecruiters` | `data/sources/smartrecruiters_slugs.txt` (11) | `api.smartrecruiters.com/v1/companies/{slug}/postings` | `country` 在获取正文之前进行过滤，以及`sectors` 缩小了雇主范围 |
| Personio | `sources.personio` | `data/sources/personio_tenants.txt` (6) | `{tenant}.jobs.personio.de/xml?language=en` | 仅读取其种子数据中指定的国家名称 |
| 应聘者 | `sources.recruitee` | `data/sources/recruitee_tenants.txt` (3) | `{tenant}.recruitee.com/api/offers/` | 仅读取其“种子名称”所对应的国家信息 |
| Rippling | `sources.rippling` | `data/sources/rippling_slugs.txt` | `api.rippling.com/platform/api/ats/v1/board/{slug}/jobs` | 仅读取其种子名称所对应的国家信息。 |
| Workday | `sources.workday` | `data/sources/workday_boards.txt` (36) | `{tenant}.{host}.myworkdayjobs.com/wday/cxs/{tenant}/{site}/jobs` | 一个种子（seed）的结尾可以是 `US`、`CA` 或 `ALL`。 |
| 在纽约市制造 | `sources.builtinnyc` | `data/sources/builtin_categories.txt`（5个） | `builtinnyc.com/{category}` | 仅限纽约地区销售 |

每位读者会获得自己的 `enabled` 标识符、可选的板卡 ID（board IDs），以及一份详细的预算信息。

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  seed_lists:
    enabled: false
  greenhouse:
    enabled: true
    boards: ["databricks", "gitlab", "cloudflare"]
    discovery: standard   # broad adds 619 bundled slugs
    concurrency: 1
  smartrecruiters:
    enabled: true
    slugs: ["SGS", "Aramark"]
    country: us
    max_details: 40
    sectors: ["53"]       # 仅显示被标记为第53行业类别的雇主
  builtinnyc:
    enabled: true
    categories: ["jobs/legal", "jobs/legal/search/paralegal"]
    detail_pages: false
```

### 可选的种子列表和国家标签

位于 `data/sources/` 目录下的文件中包含了可选的雇主名称，以及属于 “Built In NYC” 类别的相关路径信息。 如果目标列表为空，那么这些目标永远不会被加载到系统中（除非系统配置文件中设置了值 `sources.seed_lists.enabled: true`）。 即使没有设置这些参数，显式的板卡 ID（board IDs）以及内置的分类路径（built-in category paths）仍然可以正常使用。 “Greenhouse Broad Discovery”仍然是一个需要用户明确选择的选项；`discovery: broad`表示用户已经阅读了该选项所包含的所有相关信息（即该选项的详细列表）。

每一行代码的末尾都可以添加一个 `#` 标记。Sweepy 会读取这个标记中的内容：首先是用于记录该行被发布的次数，其次是表示国家代码的两个字母；其余部分将被忽略。

```text title="data/sources/workday_boards.txt"
bmo.wd3/External   # 918 postings, finance, BMO, CA
chipotle.wd5/chipotecareers   # 202 postings, food, Chipotle
```

- **“seed-list”开关用于控制备用数据源的启用/禁用。** 将`sources.seed_lists.enabled: true`设置为“true”时，系统会读取预打包好的雇主列表以及Built In NYC提供的分类信息；将其设置为“false”时，则仅使用指定的董事会ID和分类路径来获取数据。
- **命名列表具有优先级。** 当读者拥有特定的 ID 时，系统会优先使用这些 ID，而不是默认的列表内容。
- “国家门”负责选择需要查询的数据线。一个具有`GB`属性的节点会同时读取`GB`和`ALL`这两条数据线；因此，伦敦的系统永远不会查询柏林的系统中的数据。
- 未加标签的 Workday 相关内容会被视为 `US`；而在其他九种阅读器中，未加标签的行会适用于所有配置文件/设置。
- **“Harvested pools”仅在被启用时才会被添加到精选列表中。** 当用户设置国家信息时，`merge_harvested`会为该用户的资料添加`{reader}_harvested.txt`条目；如果用户的资料中没有国家信息，则相关条目会被从列表中删除。
- **Workday需要一份候选人名单。**由于没有公开的候选人数据库，`data/sources/workday_candidates.txt`中存储了来自17个行业的278家雇主的联系方式。`python tools/probe_workday_seeds.py --merge`会逐一核实这些雇主的信息，并将确认有效的雇主信息记录下来。

Workday 会通过发送请求来获取相关数据或信息。

| 设置 | 默认值 | 它会改变什么 |
|:--------|:--------|:----------------|
| `boards` | `[]` | 如果未启用种子列表（seed lists），该功能将不会显示任何招聘信息；启用种子模式后，系统会优先显示最多36个经过验证的招聘平台（按规模从大到小排序）。 |
| `pages` | 3 | 每页显示 20 条帖子，因此每个板块共有 60 行内容。 |
| `search` | `true` | 向董事会请求一个标题；该标题对应的是数百行之后的职位信息。 |
| `max_searches` | 6 | 每个板块要求的职位名称数量 |
| `max_details` | 15 | 每次数据扫描时获取的帖子内容数量 |
| `max_boards` | 40 | 在种子模式下读取的板（boards） |
| `states` | `[]` | “Empty”状态是从`search.location`状态派生而来的。 |

### Computrabajo

每个拉丁美洲国家对应一个网站，共计18个。读者可以根据所选国家的信息生成相应的子域名；伦敦的资料则无需使用子域名。每个职位信息卡片会列出雇主名称、所在城市以及薪资信息。每个招聘页面都会发布一个`schema.org`标记的职位详情（JobPosting），其中包含完整的职位描述内容。

```yaml title="profiles/madrid.yaml"
sources:
  computrabajo:
    enabled: true
    queries: []        # empty uses the sector's Spanish titles
    max_searches: 6
    max_details: 16
    detail_pages: true
```

## 国家委员会

24个读取器覆盖16个市场。每个板仅对其所属市场负责。隐式ATS配置会启用该搜索国家/地区可用的板。如果您设置`sources.enabled` 你自己，包括`ats` 并设置`sources.locale_boards.enabled: true` 阅读国家考试大纲。

| 关键字 | 股票代码 | 市场 | 覆盖范围 |
|:----|:------|:------- |:------|
| `reed` | 里德（Reed）| 英国 | 国家 |
| `ba` | 求职服务（通过职业介绍机构） | 德国 | 国家 |
| `jobtech` | Arbetsformedlingen | 瑞典 | 国家 |
| `mcf` | MyCareersFuture | 新加坡 | 国家 |
| `bayt` | Bayt | 阿联酋 | 国家 |
| `jobbank` | 加拿大就业银行（Job Bank Canada） | 加拿大 | 国家 |
| `talentca` | Talent.com Canada | 加拿大 | 国家 |
| `eluta` | Eluta | 加拿大 | 国家 |
| `alberta` | Alberta Job Postings | 阿尔伯塔省 | 省：`AB` 仅 |
| `bandana` | Bandana | 美国 | 国家，且需要一个可解析的城市 |
| `elempleo` | Elempleo | 哥伦比亚 | 国家 |
| `empregos` | Empregos.com.br | 巴西 | 国家 |
| `mjm:ng` | MyJobMag | 尼日利亚 | 国家 |
| `mjm:ke` | MyJobMag | 肯尼亚 | 国家 |
| `mjm:za` | MyJobMag | 南非 | 国家 |
| `jbm:ng` | Jobberman | 尼日利亚 | 国家 |
| `jbm:gh` | Jobberman | 加纳 | 国家 |
| `jwk` | Jobweb Kenya | 肯尼亚 | 国家 |
| `cj` | CareerJunction | 南非 | 国家 |
| `tnj` | Tanitjobs | 突尼斯 | 国家 |
| `jobswa` | Jobs WA | 西澳大利亚州 | 州：`WA` 仅 |
| `qldjob` | 智能招聘平台（SmartJobs Queensland） | 昆士兰州 | 州：`QLD` 仅 |
| `ethical` | 道德合规的职位 | 澳大利亚 | 国家 |
| `nzgovt` | 新西兰政府职位 | 新西兰 | 国家 |

```yaml title="profiles/london.yaml"
sources:
  locale_boards:
    enabled: true
    sites: []          # empty uses every board for the profile country
    queries: []        # empty uses the sector's local titles
    max_searches: 6
    max_details: 8
    detail_pages: true
```

当该功能处于关闭状态时，日志会显示负责处理您所在市场数据的服务器（即“端点”）的相关信息。

```text
Locale board MyCareersFuture serves SG; set sources.locale_boards.enabled: true to read it.
```

向导会列出该个人资料所在国家的所有招聘平台，并为每个平台标注其所属地区。例如，悉尼地区的个人资料会看到“Jobs WA”（西澳州）、“Ethical Jobs”（澳大利亚）以及“SmartJobs Queensland”（昆士兰州）等招聘信息。在搜索时，系统只会显示覆盖该城市的招聘平台；因此，“Ethical Jobs”会被正常显示，而另外两个州的招聘平台则不会被显示。

![澳大利亚的全国性职业信息平台，其中 “Jobs WA” 被标记为 “WA”，“Ethical Jobs” 被标记为 “AU”，“SmartJobs Queensland” 被标记为 “QLD”。](../screenshots/sweepy-13-national-boards.png)

`mcf`、`bayt`、`nzgovt` 和 `jobswa` 需要特殊处理，每个阅读器（reader）会自行处理它们各自的情况。`mcf`、`bayt` 和 `nzgovt` 会延长超时时间；`jobswa` 会显示五个隐藏字段，并通过 Turbo Stream 返回答案。如果某个系统返回“机器人检测结果”（bot check），则会抛出一个具体的错误信息，而不会简单地报告“市场为空”（empty market）。[地区相关注意事项](https://pvega62.github.io/software/zh/docs/sweepy/locale-caveats.md) 列出了各个系统/平台的独特特性或差异。

各招聘板的解析器与传输特殊行为：

- **`eluta`** 在时薪后输出 `/hr`，并省略年薪的单位。读取器根据数值大小推断单位。该服务器还拒绝 Python 默认的 DHE 密码套件。Sweepy 会挂载不带 DHE 的 TLS 上下文，而不会降低安全级别。
- **`alberta`** 省略雇主字段，因为该省本身就是雇主。它声明了 `regions: ("AB",)`。Toronto 配置文件会跳过它，就像 Jobs WA 针对 Sydney 时一样。
- **`bandana`** 按地理边界框查询，搜索行中不包含职位标题。读取器会对美国城市中心进行地理编码，并最多读取十二个职位页面以提取标题。无法定位或非美国的城市返回零行。

## 免费数据源

这些端点会发布JSON，且不附带任何键（即不包含任何参数或标识信息）。

| 提供商 | 董事会 |
|:---------|:------|
| `remotive` | Remotive |
| `remoteok` | RemoteOK |
| `arbeitnow` | Arbeitnow |
| `jobicy` | Jobicy |
| `himalayas` | 喜马拉雅山脉 |
| `working_nomads` | 工作中的游牧者（指那些经常更换工作地点或职业的人） |

```yaml title="profiles/remote.yaml"
sources:
  free_api:
    enabled: true
    providers: [jobicy, remoteok, working_nomads]
    max_age_days: 0    # 0 keeps every posting
```

该功能默认是关闭的，因为每个数据源（feed）只会在特定的时间窗口内发布数据。每次扫描（sweep）每个数据源只会发送一次请求；如果某个数据源停止响应，则会记录为“跳过”（skip）。

## 关键聚合器 \{#keyed-aggregators\}

Adzuna、Jooble、USAJobs 和 Findwork 都会免费提供一个密钥（key）。这些密钥是从环境变量中获取的，而非从用户个人资料中提取的，这样可以确保用户的凭证不会被存储在共享文件中。

| 提供商 | 变量 | 适用范围 |
|:---------|:----------|:-----------|
| `adzuna` | `ADZUNA_APP_ID`, `ADZUNA_APP_KEY` | 共19个国家，每个国家都有自己的指数 |
| `jooble` | `JOOBLE_API_KEY` | 任何国家 |
| `usajobs` | `USAJOBS_API_KEY` | `USAJOBS_EMAIL` | 美国联邦政府招聘
| `findwork` | `FINDWORK_API_TOKEN` | 任何国家 |

```yaml title="profiles/london.yaml"
sources:
  keyed_api:
    enabled: true
    providers: [adzuna, jooble]
    results_per_title: 25
```

如果您启用了某个服务（provider）但未提供其对应的密钥（key），系统会在收到第一个请求之前停止扫描（sweep）操作，并会打印出当前环境中存在的所有密钥。`sweepy --check-keys`用于显示这些密钥；`sweepy --check-keys --live`则会向每个服务请求三条实际数据记录（real rows）。

Adzuna会从索引中查询用户的国籍信息。如果用户所在的国家不在其支持的19个国家范围内，系统会提示用户“Adzuna无法查询该用户的国籍信息”（`no site for NG`），并建议用户跳过该功能；此时系统不会切换到美国的索引进行查询。

## 聚合器引擎

`jobspy` 会读取从 `python-jobspy` 开始的八块数据板（或内容）。

| 董事会 | 覆盖范围 |
|:------|:------|
| 联想领英 | 全球范围 |
| Indeed | 一个为全球252个国家中的71个国家提供服务的招聘网站。 |
| Glassdoor | 仅限美国地区 |
| ZipRecruiter | 仅限美国地区 |
| 谷歌招聘 | 在该职位的招聘信息页面中，如果国家/地区字段存在相关内容的话 |
| Bayt | 中东 |
| Naukri | 印度 |
| BDJobs | 孟加拉国 |

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  routing:
    enabled: true
  jobspy:
    sites: [linkedin, indeed, glassdoor, zip_recruiter]
    proxies: []          # opt-in, read from this file only
    fetch_descriptions: false
```

设置 `sources.routing.enabled: true` 后，会依据 `data/sources/routing_yields.json` 中学习到的产出率，在 `jobspy` 和 `jobdrop` 之间为每个共享招聘板指定一个负责引擎。当负责引擎无结果或遇到 HTTP `429` 时，Sweepy 会在同级引擎上补抓该招聘板。每次补抓最多 3 个标题，每个标题限时 30 秒，并跳过在同一轮扫描中已遇到 `429` 的同级引擎。

### 可选引擎 \{#optional-engines\}

这些可选的引擎可以自行安装；它们会新增功能模块（boards），而不会替换系统内置的功能。

| 引擎 | 控制面板 | 在安装之前 |
|:-------|:-------|:-------------------|
| `hirehunt` | 雅虎LinkedIn、Indeed、Naukri、Shine、Internshala、Unstop、Google Careers、亚马逊（Amazon）、Meta、苹果（Apple）、Netflix、微软（Microsoft） | 无 |
| `openroles` | 您可以自定义的 Greenhouse、Lever、Ashby 和 Workday 等工具的列表 | 一个 `companies` 列表 |
| `jobdrop` | 包含 Google、Wellfound、iCIMS、Dice 和 USAJobs 等在内的 33 家公司/平台 | `--allow-engine-conflicts` 与 JobSpy 并列展示 |

```powershell title="终端"
sweepy --install-engines all
```

`all`集合会跳过JobDrop；JobDrop的作用是“固定”`curl-cffi<0.8`的状态，而JobSpy则需要使用`curl_cffi>=0.16.2`。因此，请单独安装JobSpy即可。

```powershell title="终端"
sweepy --install-engines jobdrop --allow-engine-conflicts
```

设置向导中的“下载作业引擎”选项会执行相同的安装流程。随后，将该引擎的详细信息列在`sources.enabled`下，并设置其相关选项：

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  enabled: [jobspy, ats, openroles]
  openroles:
    ats: [greenhouse, lever, ashby, workday]
    companies: ["figma", "stripe", "notion"]
```

## 访问控制规则

当两个开关都被按下时，读取器会启动运行。

1. `sources.enabled` 用于命名其引擎；如果配置文件中省略了相关键，Sweepy 会同时执行 `jobspy` 和 `ats`。
2. 当 `sources.<reader>.enabled` 和 `platforms.<reader>` 都存在时，它们的值为“true”。

两个阅读权限设置（reader gates）默认都为“true”，但它们并不会直接影响雇主的筛选。`sources.seed_lists.enabled`用于控制展示的雇主列表；`platforms`这个选项则保留用于那些在`sources`生成雇主种子列表之前的用户资料。新用户资料应使用`sources`来进行设置。

虽然这些公司都是在美国纽约市成立的，但 Glassdoor 的数据打破了这一常规（即“公司总部位于某个城市会导致员工对该公司评价较低”的普遍看法）。

- **“Built In NYC”** 这个术语没有对应的占位符（`platforms.builtinnyc`），因此由占位符`sources.builtinnyc.enabled`单独决定其处理方式/含义。
- **Glassdoor** 会执行 `python-jobspy` 中指定的操作，并遵循 `sources.jobspy.glassdoor` 中的规则。不存在 `platforms.glassdoor` 这个键。

## 自定义平台

在 `platforms.custom` 下注册 Sweepy 没有内置读取器的职位板。引擎会将发现的每个职位链接与您的域名进行比对，并将匹配结果发送到对应的报告目录。

```yaml title="profiles/paralegal_nyc.yaml"
platforms:
  custom:
    - name: "LawCrossing"
      domain: "lawcrossing.com"
      enabled: true
    - name: "Breezy HR"
      domain: "breezy.hr"
      enabled: true
```

| 字段 | 必填 | 它的作用 |
|:------|:--------:|:-------------|
| `name` | **是** | “Sweepy”这个标签会显示在报告中。 |
| `domain` | **是** | 该域名或路径与每个职位链接进行了比较。 |
| `enabled` | 否 | `false` | 保留该条目并跳过相应的匹配操作。

## 请求费用

每次扫描（sweep）操作需要为每个招聘板（board）或雇主（employer）支付一次费用；此外，在查询引擎（query engine）中，每个职位名称（title）也需要额外支付一次费用。所有预算都是根据这一费用分配原则来制定的。

- `max_queries`（12）：每个地点的标题均使用大写字母显示。
- `max_query_pairs`(12) 表示所有标题与地点的乘积结果。
- `max_searches`（6）：每个国家委员会以及每个Workday委员会的标题均需使用大写字母。
- `max_details`：每个读者会获取该内容的所有信息（即整个内容的全部数据）。

当选择23个行业/领域时，系统会显示约190个职位信息；而当使用特定查询条件（如预算范围）时，仅会显示12个职位。其余的178个职位信息仍由系统自动从招聘信息源中获取，每个职位的获取成本对雇主来说都是一样的（即每个雇主只需支付一次请求费用）。日志中明确记录了这一点。

```text
  * Query budget: 12 of 190 titles go to the search engines; the other 178 still recognize board postings.
```

`SWEEPY_SOURCE_DELAY` 用于设置请求之间的暂停时间，默认值为 0.2 秒。如果您选择使用“种子列表”（seed lists），处理速度会更快。

## 平台兼容性

这些内容可以通过非“无头浏览器”（headless browser）轻松阅读；对应的代码标记为 HTML 和 JSON。

| 平台类型 | 示例 | 兼容性 | 注意事项 |
|:--------------|:---------|:--------------|:--------|
| **公共ATS（Application Tracking System）JSON** | Greenhouse、Ashby、Lever、Workable、SmartRecruiters、Personio、Recuritee、Rippling、Workday | **完全支持** | 一个载荷提供标题和地点。Ashby、Lever、Workable、Personio 和 Recruitee 还会返回正文。Greenhouse 会为匹配的标题抓取 `/jobs/{id}`。SmartRecruiters 和 Workday 会单独抓取正文，受 `max_details` 限制。Rippling 在回填读取页面之前仅根据标题评分。 |
| **由服务器生成的HTML** | Built In NYC、Reed、Bayt、CareerJunction | **支持** | 帖子内容可能需要第二次请求（该请求的边界由`max_details`标识） |
| **受身份验证保护的门户网站** | 企业内网系统 | **不支持** | 这些系统需要会话cookie或单点登录（SSO）凭证才能访问。 |
| **被“机器人防护系统”屏蔽的招聘平台** | SEEK、CareerOne、I Work for NSW、NEOGOV、hh.ru、Wuzzuf | **被拒绝访问** | 系统会用具体的错误信息来替代空白的搜索结果；这些招聘平台被设计为无法被访问（即用户无法通过正常方式查看它们的信息）。 |

即使某个信息板（board）没有读者（reader），当聚合器（aggregator）包含该信息板时，它仍会显示在报告中。请将该信息板的域名注册到 `platforms.custom` 下，以便将相关内容路由到其专属的目录中。
