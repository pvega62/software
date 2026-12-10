# 在美国以外的地区，您能信任 Sweepy 的搜索结果吗？

> 在指向伦敦、拉各斯或圣弗朗西斯科-德马科里斯等地点进行搜索之前，请先了解该工具会忽略哪些信息、误解哪些内容，或者根本无法获取哪些数据，然后再决定是否信任搜索结果。

Sweepy 可以搜索全球任何地方的信息。本页面介绍了用于针对本地市场进行搜索的设置，以及影响搜索结果可信度的限制因素。

亚历克斯的指南仅适用于纽约地区的用户；当您的搜索目标位于伦敦、柏林、拉各斯、圣保罗或其他美国以外的地区时，请阅读此页面。

## 在首次海外搜索前的检查清单

请查阅 [配置参考文档](https://pvega62.github.io/software/zh/docs/sweepy/reference/configuration-reference.md) 中列出的所有默认设置和选项类型。

| 设置 | 说明 | 所产生的变化 |
|:--------|:--------|:----------------|
| `search.country` | `"GB"` | 确定搜索结果的来源网站（Indeed 网站）、显示的示例信息、国家筛选条件以及标题语言。 |
| `search.location` | `"London, UK"` | 当参数 `country` 的值为 “0” 时，该算法能够同时解决城市规划问题（city planning）和国家发展问题（national development）。 |
| `search.radius_km` | `40` | 距离参数：系统仅使用美国的邮政编码数据进行匹配。 |
| `search.min_salary` | `45000` | 货币单位：系统会使用目标国家的货币单位显示信息。 |
| `search.locale` | `"en-GB"` | 显示的职位名称：系统会优先使用目标国家的本地职位名称或英文标准名称。 |
| `sources.locale_boards.enabled` | `true` | 默认情况下，系统会使用该国家的国家职业信息数据库。 |
| `export.timezone` | `"Europe/London"` | 报告文件名中的时间格式。 |

以下是一个设置所有这些参数的示例：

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

## 国家路由规则

如果发布的招聘信息中列出的工作地点不是应聘者的所在国家，那么无论该职位的工作环境如何，该招聘信息都不会与应聘者的信息匹配。当应聘者的个人资料位于纽约时，系统将不再向该应聘者发送任何提示信息（`Toronto, Canada (Remote)` 或 `Remote - EMEA`）。

- “证据”是决定名称是否明确的依据。`Berlin, CT`、`Hamburg, PA` 和 `Toronto, OH` 这些术语应保持英文原样（即使用“Evidence”）。`Berlin, Germany` 和 `Toronto, Canada` 则应采用对应的中文译名（例如“证据”或“依据”）。
- **一个“空白国家”会导致相关功能无法正常使用。** 当输入为 “`location: London`” 时，系统会同时匹配伦敦（安大略省）和伦敦（英格兰）；因此，Sweepy 会显示所有相关的招聘信息，并查询美国的 Indeed 网站。请将输入值设置为 “`London, UK`” 或 “`country: GB`”，这样日志中就会显示相应的修正结果。
- **`unknown_location`** 负责判断内容是否无法被解析（即是否为无效或不可读的文本）。**`keep`** 是默认设置，会保留那些 **Sweepy** 无法解析的帖子。**`drop`** 则会直接删除这些帖子。
- **一个国家名称可以替代代码。** `country: "United Kingdom"` 会连接到 `GB`。

## 各国家的职业信息覆盖情况

| 来源 | 拓展美国以外的市场 |
|:-------|:-------------------------------|
| 的确，通过JobSpy | 252个国家中的第71个国家网站 |
| Glassdoor、ZipRecruiter | 仅限美国。在海外的全面行动则同时跳过了这两者 |
| Adzuna | 19个国家，一张通用凭证 |
| USAJobs | 仅美国 |
| Jooble、Findwork | 任何国家 |
| 原生ATS阅读器 | 指定雇主板，或可选的国家标签种子，当`sources.seed_lists.enabled` 是正确的 |
| Computrabajo | 18个拉丁美洲国家 |
| 国家委员会 | 分布于16个市场的24个委员会，其中包括两个澳大利亚州级委员会和一个加拿大省级委员会 |

如果某个国家没有Indeed的招聘信息，那么该国的Glassdoor和ZipRecruiter数据也会显示为“缺失”状态；Sweepy会记录`skipped_sources`的值以反映这一情况（而非简单地标记为“无数据”）。多米尼加共和国、老挝、马里和俄罗斯等国家都没有Indeed的招聘平台。

在其覆盖的19个国家之外，Sweepy会忽略Adzuna的数据，并将`no site for NG`的值记录为“缺失”。此时它不会使用美国的招聘数据作为替代。

## 货币

Sweepy 阅读`search.min_salary` 以贵国的货币计价。最低价标准永远不会进行换算，因为捆绑汇率会过时，从而掩盖了真实的职位。以其他货币计价的职位发布可以不受最低价标准的影响。

卡片上仍会显示该薪资折合你自己的货币是多少。`report.currency_conversion` 将转换后的数值打印在原始数值的旁边，并附上汇率日期，然后将其写入 CSV 和 JSON 文件中，格式为`converted_min_amount`,`fx_rate`，以及`fx_as_of`. 转换是一个显示层：它永远不会改变`min_amount`,`max_amount`，或`currency`，而且它从未遗漏过任何一条发布信息。利率数据来源于欧洲央行的参考数据源，通过`api.frankfurter.app`，这不需要密钥，而且`data/fx/rates.json` 是用于离线运行的已锁定快照。设置`enabled: false` 将其关闭。

薪资信息的解析格式有限制：

| 招聘信息文本 | 这是Sweepy实际存储的内容。 |
|---|---|
| `$85,000 - $110,000 a year` | 表示薪资范围（例如`85000 USD`至`110000 USD`）。 |
| `€45,000 - €55,000 a year` | `45000 EUR` / `55000 EUR` |
| `£45,000 - £55,000 a year` | `45000 GBP` / `55000 GBP` |
| `AED 18,000 - 25,000 per month` | `18000 USD` / `25000 USD` |
| `KES 560,000 - 720,000 per year` | `560000 USD` / `720000 USD` |
| `S$ 5,000 - 7,000 per month` | `5000 USD` / `7000 USD` |
| `R 45 000 - R 60 000 per month` | 表示“薪资信息未提供”。 |
| `R$ 8.000 - R$ 12.000 por mes` | 完全没有报酬 |
| `45.000 € - 55.000 €` | 完全没有报酬 |

解析器能识别三种符号和五种货币单位：`$`、`€`、`£`、USD、EUR、GBP和AUD；其他货币单位会被视为无效数据（`USD`），无法解析的文本也会显示为空。

当使用句点作为千位分隔符时，这种表示方法就会失效。`45.000 €`会被解析为浮点数`45.0`，导致数据范围无法正确显示，因此Sweepy会将其存储为空值。在德国、荷兰、意大利和葡萄牙的招聘信息中，薪资信息通常就是以这种方式呈现的；这四个市场的招聘列表中经常会出现空列。如果使用逗号来分隔欧元金额，则可以正常显示。

在解析器更新其支持格式之前，目前只能按上述规则进行处理。

- 在相信任何信息之前，请先查看`currency`列的内容。迪拜或拉各斯的卡片上可能标注为`USD`，但实际上印的是迪拉姆（dirhams）或奈拉（naira）。
- 在全国性的招聘平台上，如果出现空的 `min_amount`（占位符），应将其视为解析失败，而非薪资信息缺失。
- 将 `min_salary` 移出美元、欧元和英镑市场的描述部分，并改为按分数进行排名。

## 语言

各国的职位名称都是用该国自己的语言来表述的。Sweepy 将 42 个国家对应的职位名称映射到了 9 种不同的本地化表达方式中。

| 地区设置 | 相关国家 | 示例标题 |
|---|---|---|
| `en-GB` | 4 | `staff nurse`, `warehouse operative` |
| `en-CA` | 1 | `registered practical nurse` |
| `es` | 19 | `ejecutivo de ventas`, `enfermero` |
| `fr` | 6 | `chargé de clientèle` |
| `pt` | 5 | `assistente administrativo` |
| `de` | 3 | `Sachbearbeiter` |
| `it` | 2 | 尚无本地代码块。 |
| `sv` | 1 | `lagermedarbetare` |
| `nl` | 1 | `magazijnmedewerker` |

在`en-GB`中，本地语言支持17个领域；在`en-CA`中，本地语言支持3个领域，分别位于第25、31和53行。西班牙语支持5个领域，分别位于第15、29、41和53行。法语、德语、葡萄牙语、瑞典语和荷兰语各支持4个领域，也分别位于第15、41和53行。意大利语不支持任何领域。

- **每个本地标题都需要发起一个请求。** 每个代码块将 `search` 标题（这些标题需要通过请求来获取）与 `match` 标题（这些标题可以无需额外请求即可被识别）区分开来。`search.max_locale_queries` 默认情况下，每个请求最多包含四个标题；`0` 会发送所有本地标题。例如，一个马德里销售人员的资料会要求提供四个西班牙语标题，并自动识别其余的标题。
- **`search.locale`会覆盖国家设置。** 如果设置了`en-GB`，则使用默认的英文国家信息；否则会使用马德里地区的配置。
- 这是一份意大利地图的文件，但其中不包含任何区块信息。当文件中列出意大利地区的名称时，请设置占位符 `locale: "it"`；在此之前，文件中显示的是英文地区名称。

这些过滤器（filters）保持英文原样。`shifts`、`schedules`、`credentials_required` 和 `credentials_excluded` 对应英文单词，因此 `jornada completa` 与 `full-time` 不匹配，`turno de noche` 也与 `night` 不匹配。在非英语市场环境中，应将这四个字段留空；或者使用当地招聘信息中实际使用的术语来填充它们。

用英语撰写的简历在针对当地语言的招聘信息中的得分较低。关键词的重叠程度决定了简历的匹配度；西班牙语招聘信息中与英语简历共有的关键词非常少。在这种情况下，该得分可以被视为一种排名参考信号。

## 距离与地名

- **`radius_km`** 用于遍历地名数据库（gazetteer）。**`data/geo/cities.csv`** 列出了全球244个国家中人口超过15,000人的34,255个城市，该功能也包含在内。
- **一个小城镇可能无法被识别/处理。** GeoNames的识别范围仅限于人口不超过15,000人的地区，因此请使用最近的城市名称，并扩大搜索半径。
- **计量单位取决于所在国家/地区。** 美国的计量单位默认为英里（mile），其他国家的计量单位默认为公里（kilometre）。`search.radius_unit` 可以覆盖这一默认设置。
- **邮政编码需要对应的国家信息表，该表只需生成一次即可。** 结账流程中包含了美国的邮政编码信息表；如需英国或德国的邮政编码信息，请分别运行命令 `python tools/fetch_geo_data.py --postal GB` 或 `--postal DE`。之后系统会直接使用 `data/geo/postal/GB.csv` 中的数据进行处理，而无需修改任何配置文件。如果某个邮政编码对应的国家信息表缺失，或者某个国家根本没有相应的信息表，系统会自动切换为使用以该城市为中心的半径范围进行查询，而不会放弃对该地区的处理。
- **一个被命名的城市会“限制”这个国家的范围。** `locations: ["Hong Kong"]`保留了“香港”和“九龙”，同时去掉了“伦敦”和“纽约”。
- **重音的处理方式：** `São Paulo` 对应 `Sao Paulo`，`Köln` 对应 `Koln`。翻译后的名称应遵循地名录文件中的格式；`Munich` 的处理方式符合要求，而 `München` 则不符合。

## 时间

`export.timezone` 用于设置报告文件的命名规则。默认情况下，它使用 `local` 作为时间戳；用户也可以选择 `UTC`、某个时区（例如 `Europe/Berlin`），或者一个时间偏移量（例如 `+01:00`）。如果输入的值无效，数据抓取操作将无法开始。

Sweepy不会考虑公共假期、当地周末或营业时间等因素。在当地时间03:00进行的查询会访问相同的系统板（boards）。

## 国家层面的特殊规定/惯例

| 董事会 | 市场 | 特性/特点 |
|---|---|---|
| `reed` | 英国 | 每页显示27张卡片，内容包括薪资范围和所在城镇信息。 |
| `ba` | 德国 | 列出了雇主向招聘机构报告的空缺职位信息；具体内容来自第二次请求。 |
| `jobtech` | 瑞典 | 这个公共搜索API提供了“薪资类型”和“城镇名称”作为结构化字段。 |
| `mcf` | 新加坡 | 新加坡法律规定薪酬必须以结构化的方式发放。每个答案的文件大小约为253 KB，加载可能需要13秒。 |
| `bayt` | 阿联酋 | 每页显示30张卡片，回答时间为22秒；系统设置45秒的超时限制。 |
| `jobbank`, `talentca` | 加拿大 | 联邦和商业委员会；每页显示25张和20张卡片 |
| `elempleo`, `empregos` | 哥伦比亚、巴西 | 每页显示20张卡片，每张卡片上标明雇主名称。 |
| `mjm:ng`, `mjm:ke`, `mjm:za` | 尼日利亚、肯尼亚、南非 | 由三台服务器共同提供支持，价格以奈拉（naira）、先令（shilling）和兰特（rand）计价 |
| `cj`, `tnj` | 南非、突尼斯 | 兰德货币；法语版本的卡片 |
| `jbm:gh`, `jbm:ng`, `jwk` | 加纳、尼日利亚、肯尼亚 | 这一行的徽章信息列出了城镇名称、就业类型以及薪资水平。 |
| `jobswa`, `qldjob` | 西澳大利亚州、昆士兰州 | 这些内容仅适用于这些州的州级教育委员会；在其他州进行搜索时，这些信息将被忽略。 |
| `ethical`, `nzgovt` | 澳大利亚、新西兰 | 非营利组织和公共部门的国家级管理机构 |
| `eluta`,`alberta` | 加拿大，阿尔伯塔省 | Eluta 将每小时费率打印为`/hr` 以及一个没有后缀的年度数值，因此该数值本身即为单位。阿尔伯塔省是省级委员会：它仅对`AB`，而且它不会显示雇主信息，因为该省就是雇主 |
| `bandana` | 美国 | 一个“本地优先”索引，其检索对象是边界框而非地名。该索引的行不包含标题，因此每次查询最多会读取十二个索引页。对于无法定位的城市，该索引不会返回任何结果，而非返回来自美国各地的结果。 |

`jobswa` 和 `ethical` 分别匹配一个单词。两者都会声明 `head_word: true`，因此 `Shop Assistant` 搜索会查找 `shop` 并保留搜索结果。如果某个配置文件设置了 `sources.locale_boards.queries`，则会覆盖这一行为，直接返回该配置文件中指定的内容。

`jobswa`、`mcf` 和 `bayt` 拒绝了用户的简单请求；`jobswa` 发送了五个隐藏字段，并返回了一个名为 “Turbo Stream” 的数据格式；`mcf` 需要较长的等待时间（具体时长未说明）；`bayt` 则需要 45 秒才能完成处理。每个系统/服务都会独立处理自己的请求。如果某个系统在处理请求时遇到问题，它会抛出一个具体的错误信息，而不是简单地报告 “市场数据为空”。

## Sweepy在国外无法使用

- **无需签证或工作许可。** Sweepy仅根据招聘信息的内容进行判断，不会核实您的就业资格。
- **禁止进行货币转换。** 对于某种货币，会设定一个最低金额（“底限”）；而对于另一种货币，则其金额范围将不会被纳入比较范围。
- **该楼层不提供货币转换服务。** 卡片上显示了您与帖子中金额相邻的金额，但`min_salary` 仍然是用一种货币比较数值，而另一种货币的数值范围则不纳入比较范围。
- **无凭证等效性。** `credentials_required` 匹配的是文字内容，而非许可证信息；`C+E` 与 `CDL-A` 不匹配。
- **机器人界面后不允许设置任何展示板。** SEEK；CareerOne、I Work for New South Wales、hh.ru、Wuzzuf 等平台均遵循这一设计原则，故意不提供此类功能。

## 在首次运行后，请阅读日志文件

当路由发生变化时，日志会输出以下这些行之一：

```text title="记录那些涉及地区设置（locale）决策的日志行。"
Locale board MyCareersFuture serves SG; set sources.locale_boards.enabled: true to read it.
Country: undetermined, so Indeed is asked for the United States.
Locale board Jobs WA covers Western Australia only; this search is in Sydney, Australia, so the board is skipped.
Titles go to the boards in English: no local titles for Japan (JP) yet. Write the words you want with search.title_aliases.
```

- 第一行报告了该市场所支持的招聘平台（board）信息。系统默认配置的自动求职申请系统（ATS）允许用户搜索全国范围内的招聘平台；如果用户提供的个人资料中包含明确的 `sources.enabled` 列表，就可以通过 `sources.locale_boards` 和 `sites` 来进一步筛选搜索结果。
- 第二条规则表示日志中未找到相关国家的信息；请将该国家名称与所在地区信息一并记录下来。
- “第三”表示某个州的教育委员会（state board）负责管理另一个州的学校。Sweepy程序会忽略这个州的教育委员会的相关信息。
- 第四条规则表示该文档的标题语言尚未确定；目前发送的标题均为英文。

接下来，您可以阅读 [Sweepy 的源代码和平台信息](https://pvega62.github.io/software/zh/docs/sweepy/reference/sources-and-platforms.md) 以获取完整的平台列表；或者阅读 [评分规则与限制说明](https://pvega62.github.io/software/zh/docs/sweepy/guides/scoring-and-limits.md) 以了解百分比所代表的具体含义。
