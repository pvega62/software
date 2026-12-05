# 您能信任美国境外的Sweepy结果吗？

> 将扫描指向伦敦、拉各斯或圣弗朗西斯科-德马科里斯，然后在信任某项结果之前，查看引擎跳过了什么、读错了什么或从未收到什么。

Sweepy可读取世界任何地方的位置。本页面涵盖将扫描指向本地市场的设置，以及限制您所能信任内容的约束。

Alex的指南仅适用于纽约。当您的搜索位于伦敦、柏林、拉各斯、圣保罗或美国境外的其他任何地方时，请阅读本页面。

## 首次在国外进行扫描前的检查清单

在[配置参考](https://pvega62.github.io/software/zh/docs/sweepy/reference/configuration-reference.md)中查阅每个默认值和每种类型。

| 设置 | 示例 | 它所更改的内容 |
|:--------|:--------|:----------------|
| `search.country` | `"GB"` | Indeed站点、种子行、国家网关以及标题语言 |
| `search.location` | `"London, UK"` | 当`country`缺失时，解析城市和国家 |
| `search.radius_km` | `40` | 距离。结算包含仅针对美国的邮政表 |
| `search.min_salary` | `45000` | 楼层，以个人资料所在国家的货币读取 |
| `search.locale` | `"en-GB"` | 本地职位名称，或英文规范名称 |
| `sources.locale_boards.enabled` | `true` | 该国家的国家版块，默认关闭 |
| `export.timezone` | `"Europe/London"` | 报告文件名中的时钟 |

一个设置全部七个项的简短个人资料：

```yaml title="profiles/london.yaml"
name: "Martha Jones"
search:
  titles: ["Account Executive", "Sales Manager"]
  country: GB
  location: "London, UK"
  radius_km: 40
  min_salary: 45000
  locale: "en-GB"
  sectors: ["41"]
sources:
  locale_boards:
    enabled: true
export:
  timezone: "Europe/London"
```

## 国家路由

列出非您所在国家的招聘帖永远不会匹配，无论其工作地点为何。纽约个人资料将停止接收 `Toronto, Canada (Remote)` 和 `Remote - EMEA`。

- **证据决定歧义名称。** `Berlin, CT`、`Hamburg, PA` 和 `Toronto, OH` 保持为美国。`Berlin, Germany` 和 `Toronto, Canada` 解决海外情况。
- **空白国家会使门关闭。** `location: London` 与伦敦安大略的匹配频率与伦敦英格兰相同，因此 Sweepy 会保留所有招聘帖，并查询美国的 Indeed 网站。写入 `London, UK` 或设置 `country: GB`，日志将打印该修复内容。
- **`unknown_location` 决定无法读取的内容。** 默认值 `keep` 会保留 Sweepy 无法解析其地点的招聘帖。`drop` 会丢弃它。
- **国家名称可替代代码使用。** `country: "United Kingdom"` 会到达 `GB`。

## 按国家划分的版块覆盖范围

| 来源 | 覆盖美国以外地区 |
|:-------|:-------------------------------|
| Indeed，通过JobSpy | 涵盖252个国家中的71个国家的国家站点 |
| Glassdoor，ZipRecruiter | 仅美国。海外全面扫描会跳过这两个 |
| Adzuna | 一个免费凭证下覆盖19个国家 |
| USAJobs | 仅美国 |
| Jooble，Findwork | 任意国家 |
| 原生ATS读取器 | 36个已验证的Workday种子，加上其余九个读取器上的带国家标签的种子 |
| Computrabajo | 18个拉丁美洲国家 |
| 国家级招聘板 | 15个国家内的21个招聘板，包括两个澳大利亚州级招聘板 |

没有Indeed接入路径的国家将失去Indeed、Glassdoor和ZipRecruiter。该扫描会在`skipped_sources`中记录这一缺口，而非报告市场为空。多米尼加共和国、老挝、马里和俄罗斯没有Indeed站点，另有177个国家也是如此。

在其19个国家之外，Sweepy会跳过Adzuna并记录`no site for NG`。它不会回退到美国索引。

## 货币

Sweepy以您所在国家的货币读取`search.min_salary`。Sweepy不包含汇率，因为捆绑汇率会过时，进而掩盖真实职位。以其他货币标价的招聘帖子会原样通过下限阈值。

薪资解析器支持的格式少于看板：

| 发布文本 | Sweepy 存储的内容 |
|---|---|
| `$85,000 - $110,000 a year` | `85000 USD` / `110000 USD` |
| `€45,000 - €55,000 a year` | `45000 EUR` / `55000 EUR` |
| `£45,000 - £55,000 a year` | `45000 GBP` / `55000 GBP` |
| `AED 18,000 - 25,000 per month` | `18000 USD` / `25000 USD` |
| `KES 560,000 - 720,000 per year` | `560000 USD` / `720000 USD` |
| `S$ 5,000 - 7,000 per month` | `5000 USD` / `7000 USD` |
| `R 45 000 - R 60 000 per month` | 完全无薪资 |
| `R$ 8.000 - R$ 12.000 por mes` | 完全无薪资 |
| `45.000 € - 55.000 €` | 完全无薪资 |

解析器读取三个符号和五个代码：`$`、`€`、`£`、USD、EUR、GBP、CAD 和 AUD。其他任何内容均回退至 `USD`，不可读文本则留空。

使用句号作为千位分隔符会使其失效。`45.000 €`会被解读为浮点数`45.0`，因此范围会收缩，Sweepy会存储空值。德语、荷兰语、意大利语和葡萄牙语的招聘信息都是以这种方式书写薪资的。这四个市场最常出现空白列。使用逗号的欧元金额是可行的。

在解析器扩展之前应采取什么操作：

- 在信任下限之前，先读取`currency`列。迪拜或拉各斯的卡片可能会显示`USD`，而榜单上印的是迪拉姆或奈拉。
- 将全国棋盘上的空白 `min_amount` 视为解析失败，而非薪资缺失。
- 将`min_salary`排除在美元、欧元和英镑市场之外，并改为按得分排序。

## 语言

各国的职位名称均以其本族语呈现。Sweepy将42个国家映射到九个区域设置：

| 区域设置 | 国家 | 示例职位 |
|---|---|---|
| `en-GB` | 4 | `staff nurse`, `warehouse operative` |
| `en-CA` | 1 | `registered practical nurse` |
| `es` | 19 | `ejecutivo de ventas`, `enfermero` |
| `fr` | 6 | `chargé de clientèle` |
| `pt` | 5 | `assistente administrativo` |
| `de` | 3 | `Sachbearbeiter` |
| `it` | 2 | 尚无本地块 |
| `sv` | 1 | `lagermedarbetare` |
| `nl` | 1 | `magazijnmedewerker` |

本地块覆盖 `en-GB` 中的 17 个扇区以及 `en-CA` 中的三个扇区，位于 25、31 和 53 处。西班牙语占五个，位于 15、29、41、43 和 53 处。法语、德语、葡萄牙语、瑞典语和荷兰语各占四个，位于 15、41、43 和 53 处。意大利语没有。

- **一个本地标题消耗一个请求。** 每个块将 `search` 标题（会转化为请求）与 `match` 标题分隔开，后者可在不消耗请求的情况下提升识别度。`search.max_locale_queries` 默认将请求上限设为四个，而 `0` 会发送所有本地标题。随后，马德里销售档案会请求四个西班牙语标题，并识别其余标题。
- **`search.locale` 覆盖国家设置。** 设置了 `en-GB` 的马德里档案会保留英文规范项。
- **意大利语可映射但无块。** 在扇区文件列出意大利语标题后设置 `locale: "it"`。在此之前，将运行英文列表。

筛选条件保持为英文。`shifts`、`schedules`、`credentials_required` 和 `credentials_excluded` 均匹配英文词汇，因此 `jornada completa` 永远不会匹配 `full-time`，`turno de noche` 也永远不会匹配 `night`。在非英文市场时，请将这四个都留空，或者填写本地招聘帖实际使用的术语。

用英文撰写的简历在本地语言招聘帖上的得分较低。关键词重叠会比对词汇，而西班牙语招聘帖与英文简历的重合词汇很少。在这种情况下，可将该得分视为排名信号。

## 距离与地名

- **`radius_km` 遍历地名录进行展开。** `data/geo/cities.csv` 列出244个国家中人口15,000及以上的34,255个城市，结账流程包含此项。
- **小镇可能无法解析。** GeoNames 停止于15,000人，因此请指定最近的城市并扩大半径。
- **单位随国家而定。** 美国配置默认使用英里，其他所有国家默认使用公里。`search.radius_unit` 可覆盖任一默认值。
- **邮政编码需要其国家表，仅需构建一次。** 结账流程包含美国表。对英国运行`python tools/fetch_geo_data.py --postal GB`，对德国运行`--postal DE`。随后扫描会读取`data/geo/postal/GB.csv`，且不更改配置文件。若代码未命中该表，或国家没有对应表，则会回退为以城市为中心的半径范围，而非丢弃该区域。
- **已命名城市会限定国家范围。** `locations: ["Hong Kong"]` 保留香港和九龙，并排除伦敦和纽约。
- **重音会折叠。** `São Paulo` 与`Sao Paulo`匹配，`Köln`与`Koln`匹配。翻译后的名称需采用地名录文件中的形式：`Munich`可解析，`München`则不可。

## 时间

`export.timezone` 设置报告文件名中的时钟。它默认接受`local`、`UTC`、如`Europe/Berlin`所示的IANA时区，或如`+01:00`所示的偏移量。无效值会在抓取开始前导致失败。

Sweepy 不模拟公共假日、本地周末或营业时间。于当地时间03:00进行的扫描会查询相同的公告板。

## 国家公告板的特殊情况

| 公告板 | 市场 | 特殊情况 |
|---|---|---|
| `reed` | 英国 | 每页27张卡片，包含薪资范围和城镇 |
| `ba` | 德国 | 列出雇主向该机构报告的空缺职位。正文来自第二个请求 |
| `jobtech` | 瑞典 | 公开搜索API，薪资类型和城镇为结构化字段 |
| `mcf` | 新加坡 | 新加坡法律要求采用结构化薪资。每个响应大小为253 KB，可能需要13秒 |
| `bayt` | 阿拉伯联合酋长国 | 每页30张卡片，每个响应耗时22秒。面板设定45秒超时 |
| `jobbank`, `talentca` | 加拿大 | 联邦和商业面板，每页分别有25张和20张卡片 |
| `elempleo`, `empregos` | 哥伦比亚、巴西 | 每页20张卡片，每张均标明雇主 |
| `mjm:ng`, `mjm:ke`, `mjm:za` | 尼日利亚、肯尼亚、南非 | 三个主机上各一个读取器，按奈拉、先令和兰特计价 |
| `cj`, `tnj` | 南非、突尼斯 | 兰特区间及法语卡片 |
| `jbm:gh`, `jbm:ng`, `jwk` | 加纳、尼日利亚、肯尼亚 | 徽章行列出城镇、就业类型和薪资 |
| `jobswa`, `qldjob` | 西澳大利亚、昆士兰 | 州级面板。该州以外的搜索会跳过它们 |
| `ethical`, `nzgovt` | 澳大利亚、新西兰 | 非营利和公共部门的国家级面板 |

`jobswa` 和 `ethical` 逐词匹配。两者均声明 `head_word: true`，因此 `Shop Assistant` 搜索会请求 `shop` 并保留结果。设置 `sources.locale_boards.queries` 的配置文件会覆盖该设置，并发送其确切写入的内容

`jobswa`、`mcf`和`bayt`会拒绝普通请求。`jobswa`发送五个隐藏字段并返回Turbo Stream。`mcf`需要较长的超时时间，而`bayt`需要45秒。每个读取器处理其自身情况，且返回机器人检查的招聘板会抛出命名错误，而不是报告空市场。

## Sweepy在国外无法做到的事

- **无签证或工作许可筛选。** Sweepy仅读取招聘信息内容，并不了解您的工作权。
- **无货币转换。** 一种货币适用下限，另一种货币的范围则不纳入比较。
- **无本地语言评分。** 英文简历在其他语言的招聘信息中得分较低。
- **无资格认证等效性。** `credentials_required`匹配文字，而非执照。`C+E`与`CDL-A`不匹配。
- **无位于机器人防护墙后的招聘板。** SEEK、CareerOne、I Work for New South Wales、NEOGOV、hh.ru、Wuzzuf以及其余平台均按设计被排除在外。

## 在首次运行后读取日志

路由发生变化时，日志会打印以下其中一行：

```text title="记录标明区域设置决策的日志行"
Locale board MyCareersFuture serves SG; set sources.locale_boards.enabled: true to read it.
Country: undetermined, so Indeed is asked for the United States.
Locale board Jobs WA covers Western Australia only; this search is in Sydney, Australia, so the board is skipped.
Titles go to the boards in English: no local titles for Japan (JP) yet. Write the words you want with search.title_aliases.
```

- 第一行会报告在您的市场中存在的招聘板，此时屏蔽处于关闭状态。
- 第二行意味着日志从未找到国家。请将国家与地点一并写出。
- 第三行意味着州级招聘板覆盖了不同的州。Sweepy会跳过该招聘板。
- 第四种情况表示标题语言尚无词汇，扫描会发送英文标题。

接下来，请阅读[Sweepy的来源与平台](https://pvega62.github.io/software/zh/docs/sweepy/reference/sources-and-platforms.md)以获取完整的板列表，或阅读[评分与限制](https://pvega62.github.io/software/zh/docs/sweepy/guides/scoring-and-limits.md)以了解百分比所衡量的内容。
