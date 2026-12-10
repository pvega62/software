# 运行您的第一次自动化求职任务

> 运行您的第一次自动化求职任务，观看Sweepy如何实时发现、筛选并评估职位信息。

您已经创建好了配置文件。在本教程中，您将运行您的第一次自动化求职任务，并查看它生成的报告。

## 运行求职任务

1. 打开包含`sweepy`克隆文件的文件夹中的终端。如果您在上一步之后关闭了终端，请重新打开它，然后回到`sweepy`步骤。

    ```powershell title="终端"
    cd sweepy
    ```

2. 使用您的配置文件来运行Sweepy：

    ```powershell title="终端"
    sweepy --profile profiles/paralegal_nyc.yaml
    ```

Sweepy会将`paralegal_nyc.yaml`文件放在`profiles`文件夹中；使用该文件的简称也可以。

```powershell title="终端"
sweepy --run
```

`--run`会自动使用您上次保存的配置文件。

:::tip
如果您是通过向导创建配置文件的，Sweepy会将其命名为`profiles/alex_rivera_paralegal.yaml`（该名称由您的名字和您的第一份工作标题组成）。请使用这个路径，而不是默认的预设路径。
:::

## 理解终端输出

Sweepy在运行过程中会实时显示进度信息。您无需进行任何交互，只需观察等待即可。

下面的终端输出来自 Alex 的法律辅助工具（paralegal tool）的扫描结果。请注意：具体数量、文件名和评分结果每次运行时都可能发生变化。

```text title="终端输出"
================================================================================
Sweepy v4.0.0
Profile: Alex Rivera — Paralegal, Legal Assistant, Litigation Support Specialist, Legal Secretary (New York, NY)
Execution method: cli
================================================================================

[1/5] Loading profile...
  * Profile loaded: profiles/paralegal_nyc.yaml
  * Search titles: Paralegal, Legal Assistant, Litigation Support Specialist, Legal Secretary
  * Location: New York, NY (including remote)

[2/5] Discovering roles...
  * Cross-board duplicate checking: enabled
  -> Searching Greenhouse............... Found 0 postings
  -> Searching Ashby.................... Found 1 postings
  -> Searching Lever.................... Found 0 postings
  -> Searching Workable................. Found 1 postings
  -> Searching SmartRecruiters.......... Found 0 postings
  -> Searching Workday.................. Found 12 postings
  -> Searching Glassdoor................ Found 30 postings
  -> Searching Indeed................... Found 20 postings
  -> Searching LinkedIn................. Found 66 postings
  -> Searching Built In NYC............. Found 19 postings
  * Total discovered: 137 postings
  Coverage gaps (excluded from the counts above):
    [x] zip_recruiter: bot check, so the board answered nothing
  -> Dropped 8 postings outside the area filter

[3/5] Validating URLs...
  -> Checking all 137 links for active status...
  Keeping unverified (HTTP 403): https://www.glassdoor.com/job-listing/j?jl=1010301949473
  Keeping unverified (HTTP 403): https://www.glassdoor.com/job-listing/j?jl=1010301526719
  ...
  * 137 active postings remain (90 unverified)

[4/5] Scoring against resume...
  -> Parsing resume: Alex_Rivera_Resume.pdf
  -> Extracted 46 keywords: Westlaw, LexisNexis, e-discovery, Contract Review, Legal Research, Litigation Support, relativity, document management...
  -> Scoring 137 roles against keywords...
  * Scored all 137 roles (range: 3% — 92%)

[5/5] Generating reports...
  -> Building PDF: 4 pages (24 roles)
  * PDF saved: results\paralegal_nyc_2026-10-21-010656.pdf
  -> Building CSV: 137 rows, 48 columns
  * Tracking: ready to fill in Excel, Sheets, or Notion
  * CSV saved: results\paralegal_nyc_2026-10-21-010656.csv

================================================================================
Sweep Complete!
  Active roles found: 137
  Top match: Litigation Paralegal at Hoagland Longo Moran Dunst Doukas (92%)
  Reports saved to: results
================================================================================
```

扫描过程需要几分钟时间，具体取决于您的网络速度、缓存状态以及所使用的平台数量。

日志打印出三条会改变结果的行：

- **`Country: US`** 指定 Sweepy 选择的路由。国家为空时读作 `undetermined`，Sweepy 会向 Indeed 查询美国。
- **`Location filter`** 打印半径、邮政编码以及地名词典新增的附近场所数量。
- **`Coverage gaps`** 列出所有未返回任何信息的来源。机器人检查后的看板会显示在此处，而不会消失在总计中。

### 扫描流程阶段：

| 阶段 | 执行操作 | 需要关注的内容 |
|:------|:-------------|:------------------|
| **配置文件加载** | 读取您的 YAML 配置文件 | 确认您的职位名称和所在地区与您的个人资料一致 |
| **数据收集** | 向每个招聘平台发送搜索请求 | 显示每个平台返回的原始招聘信息数量 |
| **内容验证** | 检查所有链接的有效性，然后删除无效的招聘信息 | 保留无法验证的信息，并将其标记为 `unverified` |
| **信息评分** | 从您的简历中提取相关关键词，并对每个职位进行评分 | 显示关键词的数量及评分范围 |
| **报告生成** | 创建 PDF 报告文件、CSV 导出文件以及其他支持的格式文件 | 显示引擎保存报告的文件路径 |

:::note
当招聘平台返回 404 错误（无论是硬错误还是软错误），或者连接失败时，Sweepy 会自动删除相应的招聘信息。
浏览器限制、机器人拦截、临时服务器错误或超时等情况都不会影响扫描结果。
在这些情况下，系统会返回 401、403、408、425、429、500、502、503 或 504 等错误代码，或者根本没有响应。
Sweepy会持续监控新发布的职位信息，并将这些职位标记为`unverified`。
:::

## 查找您的文件

扫描完成后，请打开您安装的 Sweepy 程序中的 `results` 文件夹。

```powershell title="终端"
Get-ChildItem results
```

该文件夹中会显示带有当前日期和时间戳的文件；文件名会记录扫描的完成时间（采用 24 小时制计时方式），时间依据 `export.timezone` 设置的区域标准进行显示，默认为系统时钟的时间。

```text title="终端输出"
    Directory: C:\Users\Alex\sweepy\results

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a---          10/21/2026 1:06 AM          19065 paralegal_nyc_2026-10-21-010656.pdf
-a---          10/21/2026 1:06 AM         215694 paralegal_nyc_2026-10-21-010656.csv
```

:::tip[在 Windows 上快速打开]
在“文件资源管理器”中双击该 PDF 文件，或在终端中运行以下命令以立即打开它：
```powershell title="Terminal"
start results\paralegal_nyc_2026-10-21-010656.pdf
```

:::

## Sweepy支持每日自动扫描功能：每天早上运行相同的命令即可获取最新职位信息。

Sweepy 支持每日抓取。每天早上运行同一条命令即可获取新发布的帖子：

```powershell title="终端"
sweepy --run
```

每次扫描到新职位信息时，文件名都会被更新为新的日期和时间戳；因此新的扫描结果不会覆盖之前的数据。如果未发现新职位，程序会输出 `No new postings since your last sweep` 并保持 `results` 文件不变。随着时间的推移，`results` 文件夹会逐渐积累您的求职历史记录。

:::tip[自动执行每日搜索]
在 Windows 上，您可以创建一个定时任务，让程序每天早上 8:00 自动执行扫描；在 macOS/Linux 上，则可以使用 `cron` 工作调度工具。相关命令行操作指南请参考 [此处](https://pvega62.github.io/software/zh/docs/sweepy/reference/cli-reference.md#schedule-daily-runs)。
:::

您已经完成了第一次自动化扫描。接下来，请打开生成的 PDF 文件，查看匹配结果及对应的颜色标识（用于区分职位的优先级）。

**[打开您的结果报告](https://pvega62.github.io/software/zh/docs/sweepy/understanding-results.md)。**
