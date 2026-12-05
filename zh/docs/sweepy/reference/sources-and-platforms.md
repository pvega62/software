# 抓取源与平台支持

> 审查Sweepy读取的每个源、启用该源的设置、其背后的种子文件，以及每个源在请求方面的成本。

Sweepy拥有四个内置引擎、三个可选引擎，以及选择器背后的79个看板。雇主读取器会打开申请跟踪系统（ATS）和Built In NYC，而21个读取器覆盖全国性招聘看板。无密钥源会发布JSON，四个聚合器需要一个免费密钥。本页面记录每个源及启用该源的设置。

## 内置引擎

| 引擎 | 所读取内容 | 所需密钥 | 每次扫描的请求数 |
|:-------|:--------------|:-----------|:-------------------|
| `jobspy` | LinkedIn、Indeed、Glassdoor、ZipRecruiter、Google Jobs、Bayt、Naukri、BDJobs | 无 | 每个看板每个职位一次 |
| `ats` | 雇主看板、Computrabajo、全国性看板 | 无 | 每个看板或雇主一次 |
| `free_api` | 返回JSON的公共源 | 无 | 每个源一次 |
| `keyed_api` | Adzuna、Jooble、USAJobs、Findwork | 每个提供商一个免费密钥 | 每个提供商每个职位一次 |

`sources.enabled`列出要运行的引擎。省略密钥时，Sweepy会运行`jobspy`以及原生ATS读取器：

```yaml title="profiles/london.yaml"
sources:
  enabled: [jobspy, ats, keyed_api]
```

## 雇主看板

这九个ATS读取器直接打开职业系统，每个都调用一个公共端点，因此请求中不包含账户、浏览器或代理。Built In NYC则读取公共招聘板。

| 读取器 | 配置键 | 种子文件 | 端点 | 国家行为 |
|:-------|:-----------|:----------|:---------|:-----------------|
| Greenhouse | `sources.greenhouse` | `data/sources/greenhouse_boards.txt` (30) | `boards-api.greenhouse.io/v1/boards/{board}/jobs?content=true` | 未标记的种子会回复每个个人资料 |
| Ashby | `sources.ashby` | `data/sources/ashby_orgs.txt` (38) | `api.ashbyhq.com/posting-api/job-board/{org}` | 未标记的种子会回复每个个人资料 |
| Lever | `sources.lever` | `data/sources/lever_companies.txt` (8) | `api.lever.co/v0/postings/{company}?mode=json` | 未标记的种子会回复每个个人资料 |
| Workable | `sources.workable` | `data/sources/workable_slugs.txt` (9) | `apply.workable.com/api/v1/widget/accounts/{slug}?details=true` | 未标记的种子会回复每个个人资料 |
| SmartRecruiters | `sources.smartrecruiters` | `data/sources/smartrecruiters_slugs.txt` (11) | `api.smartrecruiters.com/v1/companies/{slug}/postings` | `country` 在获取请求体之前进行过滤 |
| Personio | `sources.personio` | `data/sources/personio_tenants.txt` (6) | `{tenant}.jobs.personio.de/xml?language=en` | 仅读取其种子所指定的国家 |
| Recruitee | `sources.recruitee` | `data/sources/recruitee_tenants.txt` (3) | `{tenant}.recruitee.com/api/offers/` | 仅读取其种子所指定的国家 |
| Rippling | `sources.rippling` | `data/sources/rippling_slugs.txt` (1) | `api.rippling.com/platform/api/ats/v1/board/{slug}/jobs` | 仅读取其种子所指定的国家 |
| Workday | `sources.workday` | `data/sources/workday_boards.txt` (36) | `{tenant}.{host}.myworkdayjobs.com/wday/cxs/{tenant}/{site}/jobs` | 种子以 `US`、`CA` 或 `ALL` 结尾 |
| Built In NYC | `sources.builtinnyc` | `data/sources/builtin_categories.txt` (5) | `builtinnyc.com/{category}` | 仅纽约 |

每个读取器都使用自己的`enabled`标志、种子列表和详情预算：

```yaml title="profiles/paralegal_nyc.yaml"
sources:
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
  builtinnyc:
    enabled: true
    categories: ["jobs/legal", "jobs/legal/search/paralegal"]
    detail_pages: false
```

### 种子和国家标签的工作原理

每条种子行末尾可能带有`#`备注。Sweepy会读取该备注，以获取验证该行所需的发布数量以及位于末尾的两位字母国家代码，其余内容则忽略。

```text title="data/sources/workday_boards.txt"
bmo.wd3/External   # 918 postings, finance, BMO, CA
chipotle.wd5/chipotecareers   # 202 postings, food, Chipotle
```

- **空列表将回退到精选种子文件。**`boards: []`读取该文件。命名列表会替换它。
- **国家门控负责选择行。**`GB`配置文件会读取`GB`行以及`ALL`行，因此伦敦扫描永远不会查询柏林板块。
- **未标记的国家门控行按`US`处理。**其他九个读取器上的未标记行适用于所有配置文件。
- **采集到的池会扩展精选列表。**`merge_harvested`会为配置文件所在国家添加`{reader}_harvested.txt`条目。当配置文件设置了国家时，它会丢弃未标记的池行，因为未知板块会产生一个请求，而区域过滤器随后会将该请求丢弃。
- **Workday需要候选列表。**由于不存在公共目录，`data/sources/workday_candidates.txt`收录了分布在17个行业的278家雇主。`python tools/probe_workday_seeds.py --merge`会对每一家进行实时验证，并记录作出回复的板块。

Workday以请求换取覆盖范围：

| 设置 | 默认值 | 所改变的内容 |
|:--------|:--------|:----------------|
| `boards` | `[]` | 空列表会读取36个已验证种子，按板块规模从大到小排序 |
| `pages` | 3 | 每页20条发布，因此每个板块有60行 |
| `search` | `true` | 向板块请求标题，该标题会在数百行下方查找帖子 |
| `max_searches` | 6 | 每个板块请求的标题数量 |
| `max_details` | 15 | 每次扫描获取的帖子正文数量 |
| `max_boards` | 40 | 种子模式下读取的板块数量 |
| `states` | `[]` | 空状态从 `search.location` 推导得出 |

### Computrabajo

每个拉丁美洲国家一个站点，共计18个。读取器根据个人资料中的国家构建子域名。伦敦的个人资料会跳过该站点。每张卡片列出雇主、城市和薪资。每个帖子页面发布一个带有完整正文的 `schema.org` JobPosting

```yaml title="profiles/madrid.yaml"
sources:
  computrabajo:
    enabled: true
    queries: []        # empty uses the sector's Spanish titles
    max_searches: 6
    max_details: 16
    detail_pages: true
```

## 国家级板块

21个读取器覆盖15个国家。每个板块仅针对其自身市场作答，默认情况下整个区块处于关闭状态。美国个人资料会跳过该板块。

| 键 | 板块 | 市场 |
|:----|:------|:-------|
| `reed` | Reed | 英国 |
| `ba` | Arbeitsagentur Jobsuche | 德国 |
| `jobtech` | Arbetsformedlingen | 瑞典 |
| `mcf` | MyCareersFuture | 新加坡 |
| `bayt` | Bayt | 阿拉伯联合酋长国 |
| `jobbank` | Job Bank Canada | 加拿大 |
| `talentca` | Talent.com Canada | 加拿大 |
| `elempleo` | Elempleo | 哥伦比亚 |
| `empregos` | Empregos.com.br | 巴西 |
| `mjm:ng` | MyJobMag | 尼日利亚 |
| `mjm:ke` | MyJobMag | 肯尼亚 |
| `mjm:za` | MyJobMag | 南非 |
| `jbm:ng` | Jobberman | 尼日利亚 |
| `jbm:gh` | Jobberman | 加纳 |
| `jwk` | Jobweb Kenya | 肯尼亚 |
| `cj` | CareerJunction | 南非 |
| `tnj` | Tanitjobs | 突尼斯 |
| `jobswa` | Jobs WA | 西澳大利亚 |
| `qldjob` | SmartJobs Queensland | 昆士兰 |
| `ethical` | Ethical Jobs | 澳大利亚 |
| `nzgovt` | NZ Government Jobs | 新西兰 |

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

当该块处于关闭状态时，日志会报告服务于您所在市场的板块：

```text
Locale board MyCareersFuture serves SG; set sources.locale_boards.enabled: true to read it.
```

向导会列出个人资料所在国家的所有国家板块，并为每个板块标注地区。悉尼的个人资料会看到 Jobs WA（WA）、Ethical Jobs（AU）和 SmartJobs Queensland（QLD）。搜索时，地区筛选只读取覆盖该城市的板块，因此 Ethical Jobs 会运行，两个州级板块会在日志中记录为跳过。

![向导的澳大利亚国家板块组，列出带有 WA 标签的 Jobs WA、带有 AU 标签的 Ethical Jobs 以及带有 QLD 标签的 SmartJobs Queensland](../screenshots/sweepy-13-national-boards.png)

`mcf`、`bayt`、`nzgovt` 和 `jobswa` 需要特殊处理，每个读取器自行处理其对应情况。`mcf`、`bayt` 和 `nzgovt` 会延长超时时间，而 `jobswa` 会发布五个隐藏字段，并以 Turbo Stream 形式作答。返回机器人检查结果的板块会抛出命名错误，而不是报告市场为空。[区域注意事项](https://pvega62.github.io/software/zh/docs/sweepy/locale-caveats.md) 列出了各板块的特殊情况。

## 免费订阅源

这些端点发布JSON且不带密钥：

| 提供商 | 板块 |
|:---------|:------|
| `remotive` | Remotive |
| `remoteok` | RemoteOK |
| `arbeitnow` | Arbeitnow |
| `jobicy` | Jobicy |
| `himalayas` | Himalayas |
| `working_nomads` | Working Nomads |

```yaml title="profiles/remote.yaml"
sources:
  free_api:
    enabled: true
    providers: [jobicy, remoteok, working_nomads]
    max_age_days: 0    # 0 keeps every posting
```

该块默认处于关闭状态，因为每个源会发布一个较短的时间窗口。每次扫描针对每个源发起一个请求，而停止响应的源会记录跳过。

## 带密钥的聚合器 \{#keyed-aggregators\}

Adzuna、Jooble、USAJobs和Findwork各自发放一个免费密钥。每个密钥均来自环境变量而非个人资料，从而避免凭证出现在共享文件中。

| 提供商 | 变量 | 适用对象 |
|:---------|:----------|:-----------|
| `adzuna` | `ADZUNA_APP_ID`, `ADZUNA_APP_KEY` | 19个国家，每个国家都有各自的索引 |
| `jooble` | `JOOBLE_API_KEY` | 任意国家 |
| `usajobs` | `USAJOBS_API_KEY`, `USAJOBS_EMAIL` | 美国联邦招聘 |
| `findwork` | `FINDWORK_API_TOKEN` | 任意国家 |

```yaml title="profiles/london.yaml"
sources:
  keyed_api:
    enabled: true
    providers: [adzuna, jooble]
    results_per_title: 25
```

若启用提供者却未提供其密钥，则会在首个请求之前停止扫描并命名该变量。`sweepy --check-keys`会打印您环境中存在的密钥，而`sweepy --check-keys --live`会向每个服务索取三条真实数据行。

Adzuna会针对个人资料所在国家查询索引。在其19个国家之外，读取器会跳过Adzuna并记录`no site for NG`。它不会回退至美国索引。

## 聚合引擎

`jobspy`通过`python-jobspy`读取八个板块：

| 板块 | 覆盖范围 |
|:------|:------|
| LinkedIn | 全球 |
| Indeed | 252个国家中的71个国家的国家站点 |
| Glassdoor | 仅美国 |
| ZipRecruiter | 仅限美国 |
| Google Jobs | 配置文件国家设有站点的地区 |
| Bayt | 中东 |
| Naukri | 印度 |
| BDJobs | 孟加拉国 |

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  jobspy:
    linkedin: true
    indeed: true
    glassdoor: true
    zip_recruiter: true
    proxies: []          # opt-in, read from this file only
    fetch_descriptions: true
```

### 可选引擎 \{#optional-engines\}

可选引擎独立安装。每个引擎都会添加招聘板，而非替换内置引擎：

| 引擎 | 招聘板 | 安装前 |
|:-------|:-------|:-------------------|
| `hirehunt` | LinkedIn、Indeed、Naukri、Shine、Internshala、Unstop、Google Careers、Amazon、Meta、Apple、Netflix、Microsoft | 无 |
| `openroles` | 由您命名的 Greenhouse、Lever、Ashby 和 Workday 招聘板 | 一个 `companies` 列表 |
| `jobdrop` | 33 个招聘板，包括 Google、Wellfound、iCIMS、Dice 和 USAJobs | `--allow-engine-conflicts` 与 JobSpy 同时 |

```powershell title="终端"
sweepy --install-engines all
```

`all` 组合跳过 JobDrop，该组合固定 `curl-cffi<0.8`，而 JobSpy 需要 `curl_cffi>=0.16.2`。单独安装它：

```powershell title="终端"
sweepy --install-engines jobdrop --allow-engine-conflicts
```

设置向导的**下载作业引擎**选项会执行相同的安装。然后在`sources.enabled`下列出该引擎并设置其选项：

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  enabled: [jobspy, ats, openroles]
  openroles:
    ats: [greenhouse, lever, ashby, workday]
    companies: ["figma", "stripe", "notion"]
```

## 防御规则

当两个开关均处于开启状态时，读取器会运行：

1. `sources.enabled`为其引擎命名，或者配置文件省略该键，则Sweepy会运行`jobspy`以及`ats`。
2. `sources.<reader>.enabled`为真且`platforms.<reader>`为真，前提是二者均存在。

二者均默认为真。在`sources`扩充其种子之前编写的配置文件中，`platforms`块仍然有效，新配置文件应写入`sources`。

Built In NYC和Glassdoor会打破此模式：

- **Built In NYC**没有`platforms.builtinnyc`键，因此由`sources.builtinnyc.enabled`单独决定。
- **Glassdoor**会遍历`python-jobspy`并遵循`sources.jobspy.glassdoor`。不存在`platforms.glassdoor`键。

## 自定义平台

在`platforms.custom`下注册一个Sweepy尚无读取器的看板。该引擎会将其发现的每个职位链接与您的域名进行比对，并将匹配结果发送至其自身的报告目录。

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

| 字段 | 是否必填 | 功能 |
|:------|:--------:|:-------------|
| `name` | **是** | 报告中显示的 Sweepy 标签 |
| `domain` | **是** | 与每个职位链接进行比较的域名或路径 |
| `enabled` | 否 | `false` 保留条目并跳过匹配 |

## 请求成本

一次扫描每块板或每位雇主消耗一个请求，此外查询引擎上的每个职位也消耗一个请求。所有预算均由此拆分得出：

- `max_queries` (12) 对每个地点的职位数量设上限。
- `max_query_pairs` (12) 对职位数量与地点数量的乘积设上限。
- `max_searches` (6) 对每个国家板以及每个 Workday 板的职位数量设上限。
- `max_details` 对每位读者的正文获取次数设上限。

23 个行业的选择会发送约 190 个职位。查询预算发送 12 个，其余 178 个仍会识别来自板读取器的招聘信息，无论职位如何，这些都会按每位雇主计一个请求。日志如此说明：

```text
  * Query budget: 12 of 190 titles go to the search engines; the other 178 still recognize board postings.
```

`SWEEPY_SOURCE_DELAY` 设置请求之间的暂停时间，默认为 0.2 秒。较小的种子列表完成得更快，因此当扫描感觉缓慢时，应先缩减这些列表。

## 平台兼容性

Sweepy 无需无头浏览器即可读取 HTML 和 JSON。

| 平台类型 | 示例 | 兼容性 | 注意事项 |
|:--------------|:---------|:--------------|:--------|
| **公共 ATS JSON** | Greenhouse, Ashby, Lever, Workable, SmartRecruiters, Personio, Recruitee, Rippling, Workday | **完全支持** | 单个负载提供标题和职位地点。Greenhouse、Ashby、Lever、Workable、Personio 和 Recruitee 也会返回正文。SmartRecruiters 和 Workday 分别获取正文，受 `max_details` 限制。Rippling 基于标题进行评分，直到回填读取页面 |
| **服务器渲染 HTML** | Built In NYC, Reed, Bayt, CareerJunction | **支持** | 招聘帖正文可能需要第二次请求，受 `max_details` 限制 |
| **带身份验证墙的门户** | Handshake, 企业内网 | **不支持** | 这些需要会话 Cookie 或 SSO 凭据 |
| **带机器人墙的招聘板** | SEEK, CareerOne, I Work for NSW, NEOGOV, hh.ru, Wuzzuf | **拒绝** | 命名错误会替换空结果，且该招聘板按设计仍被排除在外 |

当聚合器包含该招聘板时，即使没有阅读器，该招聘板仍会出现在报告中。在 `platforms.custom` 下注册其域名，以便将这些招聘帖路由到其专属目录中。
