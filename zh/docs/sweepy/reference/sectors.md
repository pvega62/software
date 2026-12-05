# 职业领域

> 选择标准职业分类（SOC）大类而非编写标题列表，即可查看每个领域提供的查询、职位名称和筛选条件。

一个领域是位于`data/sectors/`中的一个文件，其结构遵循标准职业分类（SOC）大类。为领域命名可替代手写标题列表，采用经过整理的列表。该文件提供用于识别招聘信息的搜索查询和职位名称，以及需排除的标题。它还会列出字段期望的资质要求以及本地语言变体。

Sweepy包含23个领域：190个搜索查询和1,005个已识别的职位名称。

## 领域文件字段

| 字段 | 最终结果 | 示例（领域53） |
|:------|:----------------|:--------------------|
| `titles` | 发送给招聘板的查询 | `warehouse manager`, `logistics manager`, `fleet manager` |
| `aliases` | 范围限定于某一规范标题的额外职位名称 | `warehouse manager`也与`distribution supervisor`、`fulfillment manager`匹配 |
| `exclude_titles` | 外观相近但属于不同工作的标题 | `product manager`, `project manager`, `case manager` |
| `locales` | 本地语言搜索及匹配标题 | `es`: `jefe de almacén` |
| `credentials` | 字段期望的资质词汇 | `forklift certification`, `OSHA 30`, `CDL-A` |
| `shifts` | 移动字段所使用的词语 | `1st shift`, `overnight`, `rotating shift` |
| `coverage` | 公开网络上进行的招聘规模 | `high` |
| `notes` | 关于预期内容的一段说明 | 招聘机构与第三方物流服务商通过 SmartRecruiters 和 Workable 发布内容 |

别名保留在其各自标题内。仓库别名无法扩大护理岗位搜索范围。Sweepy 将别名存储在以规范标题为键的映射中。

## 目录

| 代码 | 领域 | 覆盖范围 | 查询 | 已识别 | 本地块 |
|:-----|:-------|:---------|--------:|-----------:|:-------------|
| `11` | 管理 | 高 | 8 | 42 | 无 |
| `13` | 商业与财务运营 | 高 | 9 | 51 | `en-GB` |
| `15` | 计算机与数学 | 高 | 9 | 53 | `de`, `es`, `fr`, `nl`, `pt`, `sv` |
| `17` | 建筑与工程 | 中等 | 9 | 46 | 无 |
| `19` | 生命、物理与社会科学 | 中等 | 9 | 47 | 无 |
| `21` | 社区与社会服务 | 中等 | 8 | 49 | `en-GB` |
| `23` | 法律 | 低 | 7 | 32 | `en-GB` |
| `25` | 教育指导与图书馆 | 中等 | 9 | 47 | `en-CA`, `en-GB` |
| `27` | 艺术、设计、娱乐、体育和媒体 | 高 | 9 | 53 | 无 |
| `29` | 医疗从业者与技术 | 高 | 9 | 52 | `en-GB`, `es` |
| `31` | 医疗支持 | 高 | 8 | 44 | `en-CA`, `en-GB` |
| `33` | 保护服务 | 中等 | 8 | 41 | `en-GB` |
| `35` | 食品准备与服务相关 | 高 | 9 | 47 | `en-GB` |
| `37` | 建筑与场地清洁与维护 | 中等 | 8 | 38 | `en-GB` |
| `39` | 个人护理与服务 | 中等 | 9 | 43 | `en-GB` |
| `41` | 销售及相关 | 高 | 8 | 45 | `de`, `en-GB`, `es`, `fr`, `nl`, `pt`, `sv` |
| `43` | 办公与行政支持 | 高 | 8 | 45 | `de`, `en-GB`, `es`, `fr`, `nl`, `pt`, `sv` |
| `45` | 农业、渔业和林业 | 低 | 8 | 39 | `en-GB` |
| `47` | 构建与提取 | 低 | 9 | 46 | `en-GB` |
| `49` | 安装、维护与维修 | 中等 | 8 | 42 | `en-GB` |
| `51` | 生产 | 中等 | 8 | 46 | `en-GB` |
| `53` | 运输与物料搬运 | 高 | 7 | 37 | `de`, `en-CA`, `en-GB`, `es`, `fr`, `nl`, `pt`, `sv` |
| `55` | 军事专用 | 低 | 6 | 32 | 无 |

总计：23个领域，190个查询，跨领域去重后识别出1,005个角色名称。"已识别"列总和为1,017，因为十二个重复项在目录层面合并了。`high`覆盖率适用于十个领域，`medium`适用于九个领域，`low`适用于四个领域。

## 从领域选择到查询

一个领域提供两个标题列表，每个列表承担不同功能：

- **查询会消耗请求。** 查询引擎针对每个标题、每个位置、每个板块发送一个请求。
- **已识别角色名称是免费的。** 每个板块读取器返回其帖子，识别列表则确定其中哪些帖子符合条件。

第53领域显示出差距：7个查询和37个已识别角色名称。Sweepy请求七个词，仍能与标题为`distribution supervisor`的帖子匹配。

查询预算会缩减第一个列表，绝不会缩减第二个列表：

```text
  * Query budget: 12 of 190 titles go to the search engines; the other 178 still recognize board postings.
```

`search.max_queries`默认为12，`search.max_query_pairs`默认为12，这两者限定了标题与位置的组合数量。全部23个区域加起来达到上限，因此选择所有内容的扫描会发送12条查询，并识别出1,005个角色名称。

## 区域堆叠

`search.sectors`接受一个列表，因此相关字段会进行堆叠：

```yaml title="profiles/warehouse_ops.yaml"
search:
  sectors: ["53", "51"]
```

堆叠遵循两条规则：

- **重复项会被合并。** 出现在两个区域中的标题会合并为一条查询。
- **当另一个已选区域列出该标题时，Sweepy会移除排除项。** 第53区域将`case manager`作为不同职位进行排除，而第21区域则希望包含它。同时选中两者时会保留社会工作个案管理员，因为当所需标题与之匹配时，`_prune_excludes`会移除排除项。

相同的剪枝操作也会作用于`search.exclude_titles`，因此手动编写的排除项无法删除某个区域自身的标题。

## 本地标题

一个区域设置块会为每个规范标题存储两个列表：

| 键 | 其作用 |
|:----|:-------------|
| `search` | 本地标题会成为一条查询，处于`max_locale_queries`预算范围内 |
| `match` | 本地标题会加入识别列表，不单独形成查询 |

个人资料国家选择区块，`search.locale`会覆盖该选择。`GB`销售个人资料会将`sales assistant`、`sales advisor`和`sales executive`作为查询发送，并匹配到46个已识别的职位名称。`ES`个人资料可识别54个职位名称，并将七个西班牙语查询加入队列，其中四个符合默认`max_locale_queries`。

意大利对应两个国家，且目前尚无任何板块拥有意大利区块。意大利个人资料运行英文规范。[区域注意事项](https://pvega62.github.io/software/zh/docs/sweepy/locale-caveats.md)涵盖其余路由逻辑。

## 凭证与班次

一个板块列出某个字段所使用的凭证词和班次词。筛选条件来自个人资料自身的`shifts`、`credentials_required`和`credentials_excluded`列表：

```yaml title="profiles/warehouse_ops.yaml"
search:
  sectors: ["53"]
  shifts: [first, second]
  credentials_excluded: [CDL-A]
```

- **由板块提出建议，由个人资料作出决定。**第53板块列出六个班次词和六个凭证词，当个人资料设置其中一个时，Sweepy会执行筛选。
- **会导致扫描结果为空的筛选条件会取消并明确说明。**运行将继续进行，但该筛选条件将被关闭。
- **筛选条件为英文。**`jornada completa`与`full-time`不匹配，因此在非英语市场环境中请保持筛选条件为空。

## 覆盖范围

`coverage`标签用于衡量某个字段的招聘内容在开放端点上出现的比例：

| 标签 | 含义 | 板块 |
|:------|:--------|:--------|
| `high` | 大多数职位发布在Sweepy读取的板上 | 11, 13, 15, 27, 29, 31, 35, 41, 43, 53 |
| `medium` | 监督类和办公室类职位会发布。小时工岗位通常不会 | 17, 19, 21, 25, 33, 37, 39, 49, 51 |
| `low` | 大多数招聘通过推荐、工会或纸质流程进行 | 23, 45, 47, 55 |

A `low` 行业仍会返回招聘信息。返回的数量较少，而平静的结果对该领域的说明多于对搜索的说明。法律工作和军事岗位会得到 `low`，因为企业通过网络招聘，武装部队则通过其自有渠道招聘。

## 配置它

在个人资料中设置一个行业：

```yaml title="profiles/paralegal_nyc.yaml"
search:
  sectors: ["23"]
  titles: ["paralegal", "legal assistant"]   # optional, stacks on top
  location: "New York, NY"
  max_queries: 12
```

或从终端覆盖个人资料：

```powershell title="终端"
sweepy --sector 53 --location "Newark, NJ" --radius 25 --radius-unit mi
sweepy --sector 41,43 --locations "London, UK" --nationwide
```

`--sector` 接受一个代码、逗号分隔的列表或 `all`。设置向导则会收集职位名称，因此当您想要目录时，请将 `sectors` 添加到它所写入的个人资料中。

## 根据行业生成个人资料

`tools/make_sector_profile.py` 读取行业文件并检查您列出的雇主板块。随后它会写入一个与 `profiles/warehouse_ops.yaml` 结构相同的个人资料：

```powershell title="终端"
python tools/make_sector_profile.py --sector 29 --name "Healthcare" `
  --location "New York, NY" --zip 10029 --radius 20 `
  --companies "Mount Sinai" "Northwell Health" --out profiles/healthcare.yaml
```

| 标志 | 其作用 |
|:-----|:-------------|
| `--sector` | 一个代码或逗号分隔的列表 |
| `--companies` | 在每个公共板块端点上并行探测雇主名称 |
| `--workers` | 并行探测，默认为 8 |
| `--verify` | 读取一个实时页面并报告计数 |
| `--out` | 写入配置文件。省略时打印该配置文件 |

没有确认董事会的公司会被列入未经验证列表，并且不会进入该文件。配置文件绝不会包含猜测内容。

## 限制

- **行业是一个起点。** 为您的市场所使用的细分词汇添加 `titles`，因为一个行业涵盖整个 SOC 组。
- **覆盖标签并不衡量您的匹配度。** `high` 行业会返回更多招聘帖，而非更好的招聘帖。评分决定匹配度。
- **没有任何行业可以替代简历。** 匹配百分比仍然来自关键词重叠，而行业则决定哪些招聘帖进入比较。
- **本地区块滞后于目录。** 意大利语没有本地区块，尽管有两个国家对应意大利语。
