# 设置 Sweepy

> 使用 YAML 配置文件或交互式设置向导来创建您的搜索资料。

您已经安装了 Sweepy，现在需要创建一个搜索资料。本指南将帮助您完成资料的设置并启动首次搜索。

配置资料会指定您的目标地点、要搜索的职位名称以及用于评估这些职位的简历文件。

配置资料是一个采用 YAML 格式的文本文件。该文件通过缩进、冒号和换行符来组织数据；您无需编写代码——只要您能阅读购物清单，就能理解这个文件的格式。

## 选项 A：运行交互式设置向导

设置向导会根据您的回答自动生成一个可用的搜索资料，并在填写问卷前打开搜索界面，同时为您生成配置文件。

运行以下命令：

```powershell title="终端（Terminal）"
sweepy --setup
```

向导会先显示其提示信息，随后打开搜索界面。界面下方的状态栏会显示当前加载的配置文件内容（例如 `Current profile: Alex Rivera  /  4 titles  /  Ready`）。如果尚未加载任何资料，界面会显示 `Current profile: none loaded  /  build one to start`。

启动面板上显示六个图标。**开始扫描**可运行已加载的配置文件。**加载配置文件**可打开已保存的搜索。**创建配置文件**可启动新的搜索，并以通俗易懂的语言提出问题。**扫描设置**用于控制排名、卡片、支付货币和历史记录。 **Sweepy 工具箱**包含配置文件编辑、引擎管理、聚合器管理、API 搜索密钥、控制台输出详情、调试开关、帮助、最近日志、文档转换和更新等功能。**退出 Sweepy** 会保存您的更改并关闭向导。

[命令参考](https://pvega62.github.io/software/zh/docs/sweepy/reference/cli-reference.md) 中列出了每个功能的详细参数说明。

以下是 Alex 第一次使用向导时的终端输出示例（选择了 **创建新资料** 功能）：

```powershell title="Launchpad"
╭────────────────────────────────────────────────────────────────────────────╮
│  SWEEPY  /  SEARCH LAUNCHPAD                                               │
├────────────────────────────────────────────────────────────────────────────┤
│  ╭────────────────────────────────╮   ╭────────────────────────────────╮   │
│  │ 01  START SWEEP                │   │ 04  BUILD PROFILE              │   │
│  │ Run your job search now        │   │ Set up your job search         │   │
│  ╰────────────────────────────────╯   ╰────────────────────────────────╯   │
│  ╭────────────────────────────────╮   ╭────────────────────────────────╮   │
│  │ 02  LOAD PROFILE               │   │ 05  SWEEP SETTINGS             │   │
│  │ Open a search you saved        │   │ Ranking, cards, tracking       │   │
│  ╰────────────────────────────────╯   ╰────────────────────────────────╯   │
│  ╭────────────────────────────────╮   ╭────────────────────────────────╮   │
│  │ 03  SWEEPY'S TOOLBOX           │   │ 06  EXIT SWEEPY                │   │
│  │ Edit profile, logs, help       │   │ Save changes and close         │   │
│  ╰────────────────────────────────╯   ╰────────────────────────────────╯   │
├────────────────────────────────────────────────────────────────────────────┤
│  Current profile: none loaded  /  build one to start                       │
│  ↑ ↓ ← → navigate   Enter select   Esc exit                                │
╰────────────────────────────────────────────────────────────────────────────╯
```
```powershell title="个人资料问题（Profile questions）"
Selected: 04  BUILD PROFILE

What is your name? Alex Rivera
What job titles are you looking for?
  (Separate multiple titles with a comma)
  > Paralegal, Legal Assistant, Litigation Support Specialist, Legal Secretary

Where do you want to work? (City, Country, or City, State): New York, NY

ZIP or postal code for your search area? (Leave blank to skip): 10032

How far from 10032 should the search reach, in miles? (Leave blank to search the city alone): 25

Do you want to see remote-only roles? (yes/no): no

Do you want to include hybrid roles? (yes/no): yes

What is the path to your resume PDF?
  Hint: In File Explorer, select the file and press Ctrl+Shift+C (Windows 11); on older Windows, Shift+right-click and pick Copy as path.
  > Alex_Rivera_Resume.pdf

What is your minimum target salary? (Leave blank to skip): 65000

Which boards do you want to search? Employer boards, national boards, and downloaded engines are grouped.
  ── jobspy · built in ──
  ● LinkedIn  [jobspy · built in]
  ● Indeed  [jobspy · built in]
  ● Glassdoor  [jobspy · built in]
  ● ZipRecruiter  [jobspy · built in]
  ○ Google Jobs  [jobspy · built in]
  ○ Bayt  [jobspy · built in]
  ○ Naukri  [jobspy · built in]
  ○ BDJobs  [jobspy · built in]
  ── ats · built in ──
  ● Greenhouse  [ats · built in]
  ● Ashby  [ats · built in]
  ● Lever  [ats · built in]
  ● Workable  [ats · built in]
  ● Workday  [ats · built in]
  ● SmartRecruiters  [ats · built in]
  ● Personio  [ats · built in]
  ● Recruitee  [ats · built in]
  ● Rippling  [ats · built in]
  ● Built In NYC  [ats · built in]
  ● Computrabajo  [ats · built in]
  ○ Locale boards  [ats · built in]
  ── free_api · built in ──
  ○ Remotive  [free_api · built in]
  ○ RemoteOK  [free_api · built in]
  ○ Arbeitnow  [free_api · built in]
  ○ Jobicy  [free_api · built in]
  ○ Himalayas  [free_api · built in]
  ○ Working Nomads  [free_api · built in]
  ── keyed_api · built in ──
  ○ Adzuna  [keyed_api · built in]
  ○ Jooble  [keyed_api · built in]
  ○ USAJobs  [keyed_api · built in]
  ○ Findwork  [keyed_api · built in]

Do you want to add custom platforms or ATS domains? (yes/no): yes

Enter custom platform names and domains (format: Name:domain.com, comma-separated):
  e.g. SmartRecruiters:smartrecruiters.com, Breezy HR:breezy.hr
  > SmartRecruiters:smartrecruiters.com, Breezy HR:breezy.hr

Enter must-have skills or keywords to prioritize (comma-separated, leave blank to extract from resume): Westlaw, LexisNexis, e-discovery, Contract Review, Legal Research

What export formats do you want?
  [x] PDF Report
  [x] CSV Spreadsheet
  [ ] JSON Data

Add job-tracking columns to the CSV? (date applied, status, interview stage, offer, follow-up date, contact, notes): (yes/no): yes

Do you want to configure multiple resume tracks (e.g. Tech Writer vs UX Writer)? (yes/no): no

Do you have a portfolio, writing samples, or case studies to submit with applications? (yes/no): no

Enable debug logging? (Logs are saved under logs/ in the application directory): (yes/no): no

What would you like to do?
  1. Submit profile
  2. Edit an answer
  3. Toggle job tracking columns
  4. Manage job engines
  5. Adjust engine performance
  6. Download job engines
  7. Convert a document to PDF (bonus)
  8. Show help
  9. Show recent logs
  10. Start over
```

向导会列出 Sweepy 可以搜索的数据源类型，这些数据源按对应的引擎分类显示。

![向导界面展示了可搜索的数据源列表（包括 jobspy、ats、free_api、keyed_api 等），其中 jobspy 和 ats 被默认选中](./screenshots/sweepy-12-board-picker.png)

:::tip
您可以随时重新运行 `sweepy --setup` 命令来创建新资料或编辑现有资料；向导只会修改指定的文件，不会影响其他资料。

如果想跳过搜索界面直接编辑已保存的资料，请使用相应的参数（`--profile`）。

```powershell title="终端（Terminal）"
sweepy --setup --profile profiles/paralegal_nyc.yaml
```

:::

## 选项 B：手动编辑配置文件

如需直接输入设置内容，请复制示例模板并在记事本（Notepad）或 Visual Studio Code 等纯文本编辑器中打开该文件。请避免使用文字处理软件，因为它们可能会改变引号的格式。

**Windows**

```powershell title="终端（Terminal）"
copy config.sample.yaml profiles\alex_rivera_paralegal.yaml
notepad profiles\alex_rivera_paralegal.yaml
```

**macOS / Linux**

```bash title="终端（Terminal）"
cp config.sample.yaml profiles/alex_rivera_paralegal.yaml
open profiles/alex_rivera_paralegal.yaml    # macOS
# or: nano profiles/alex_rivera_paralegal.yaml   # Linux
```

### Alex 的配置文件示例

向导会将配置文件保存到 `profiles/alex_rivera_paralegal.yaml` 路径下；以 `#` 开头的行是注释内容，Sweepy 会忽略这些注释。对于未填写的部分，系统会使用默认值。

```yaml title="profiles/alex_rivera_paralegal.yaml"
# ─────────────────────────────────────────────────
# Sweepy — Alex's Paralegal Profile
# ─────────────────────────────────────────────────

# Your name (appears in the PDF report header)
name: "Alex Rivera"

# ─── Job Search Settings ──────────────────────────
search:
  # List every job title you want to find.
  # The engine searches for ALL of these titles simultaneously.
  titles:
    - "Paralegal"
    - "Legal Assistant"
    - "Litigation Support Specialist"
    - "Legal Secretary"

  # Your target city and state.
  location: "New York, NY"

  # Set to true to ONLY see remote roles.
  # Set to false to see remote, hybrid, and on-site roles.
  remote_only: false

  # Set to false to exclude hybrid positions.
  include_hybrid: true

  # Minimum annual salary filter (optional).
  # Leave as 0 or remove this line to skip salary filtering.
  min_salary: 65000

# ─── Resume Settings ─────────────────────────────
resume:
  # The full path to your resume PDF on your computer.
  # On Windows, use double backslashes (\\) or forward slashes (/).
  path: "Alex_Rivera_Resume.pdf"

  # Must-have skills to prioritize for the match percentage.
  must_have_skills:
    - "Westlaw"
    - "LexisNexis"
    - "e-discovery"
    - "Contract Review"
    - "Legal Research"

  # How heavily to weigh keyword matches when scoring roles.
  # 1.0 = standard weight. Increase to 2.0 if you want
  # exact skill matches to dominate the score.
  keywords_weight: 1.5

# ─── Source Settings ──────────────────────────────
# The wizard writes `sources`, which names the engines and the boards.
sources:
  enabled: [jobspy, ats]
  seed_lists:
    enabled: false
  routing:
    enabled: true

  jobspy:
    sites: [linkedin, indeed, glassdoor, zip_recruiter]
    request_delay_seconds: 1
    fetch_descriptions: false

  greenhouse:
    enabled: true
    boards: []           # e.g. ["relativity", "rocketlawyer"]; empty requires seed_lists.enabled: true
  ashby:
    enabled: true
    orgs: []
  lever:
    enabled: true
    companies: []
  workable:
    enabled: true
    slugs: []
  smartrecruiters:
    enabled: true
    slugs: []
  workday:
    enabled: true
    boards: []           # empty reads the 36 verified seeds

# Optional: extra domains Sweepy has no reader for.
platforms:
  custom:
    - name: "Dice"
      domain: "dice.com"
      enabled: true
    - name: "Breezy HR"
      domain: "breezy.hr"
      enabled: true

# ─── Export Settings ──────────────────────────────
export:
  # Comma-separated list of output formats.
  # Options: pdf, csv, json
  format: "pdf,csv"

  # Where to save the output files.
  # The engine creates this folder if it does not exist.
  output_dir: "results"
```

:::caution
**在 Windows 上**：路径中使用双反斜杠（`\\`）或单反斜杠（`/`）；单反斜杠（`\`）会导致格式错误。

✅ 正确的格式：`"C:\\Users\\Alex\\Documents\\resume.pdf"` 或 `"C:/Users/Alex/Documents/resume.pdf"`

❌ 错误的格式：`"C:\Users\Alex\Documents\resume.pdf"`
:::

## 使用预设资料

Sweepy 在 `profiles/` 文件夹中提供了现成的职业资料模板。这些模板涵盖了常见的搜索需求，而另一个通用模板则适用于所有职业领域。

| 文件名 | 职业路径 | 搜索范围 |
|:-----|:------------|:-----------------|
| `paralegal_nyc.yaml` | 法律行业 | 法律助理、诉讼支持专员、法律秘书 |
| `frontend_developer.yaml` | 软件工程 | 前端开发人员、React 开发者、UI 工程师 |
| `tech_writer.yaml` | 技术写作 | 从技术作家到本地化经理等 23 个职位 |
| `healthcare.yaml` | 医疗保健 | 包含 9 个职位名称和 52 个公认的岗位名称 |
| `retail.yaml` | 零售行业 | 包含 8 个职位名称和 45 个公认的岗位名称 |
| `warehouse_ops.yaml` | 物流行业 | 包含 7 个职位名称和 37 个公认的岗位名称 |
| `london.yaml` | 在英国的销售额 | 属于第41行业（`London, UK`）；产品采用英国当地的名称/品牌。 |
| `k_jenkins_teacher.yaml` | 教育行业 | 教师 |
| `template_custom.yaml` | 其他所有职业 | 可以自行替换的示例职位名称；每个设置都配有说明。 |

要使用预设模板，请在运行 Sweepy 时传入该模板的文件名。

```powershell title="终端（Terminal）"
sweepy --profile profiles/frontend_developer.yaml
```

:::tip
您可以根据需要创建任意数量的职业资料模板；为不同的职位名称或目标城市分别保存不同的模板，并通过 `--profile` 标志快速切换它们。
:::

## Sweepy 的工具箱

工具箱中的两项设置会改变 Sweepy 的耗电量和打印量。

**设置 API 搜索** 会存储一个搜索提供商密钥，以便 Sweepy 能够查找那些未被任何目录收录的招聘网站域名上的职位发布。 向导会询问提供商名称，通过隐藏提示框获取密钥，执行一次实时查询进行验证，确认无误后才将其存储在操作系统的密钥库中。该密钥绝不会写入用户配置文件。最后一个问题是查询频率，并会显示其成本：

```text
How often should each job board be checked?
  > Every sweep      all 7 boards each run   ~84 queries/sweep, ~2,520/month
    Weekly rotation  ~1 board each run       ~12 queries/sweep,   ~360/month
    Custom interval  every N days            shown once N is entered
```

选择您能负担得起的更新频率。在“每日”配置文件下，每周轮换一次，会在一周内检查每个论坛中约1/7的查询。`sweepy --forget-search-key` 删除已存储的键。

**“扫描输出详细程度”** 用于设置扫描的打印范围。`Grouped` 写入阶段标题，并为未返回任何结果的源写入一行，`Verbose` 针对每个源、板和链接各写一行，并且`Quiet` 仅写入阶段头和结束块。每次运行时均可选择此选项，具体方式为`--verbose-sources` 或`-q`.

## 选项 C：使用 Antigravity 桌面应用自动化搜索

Google Antigravity 是一款免费的桌面应用程序，专为 AI 代理设计。它通过 Model Context Protocol (MCP) 与 Sweepy 连接，让您无需打开终端即可进行求职搜索。

### 为什么通过 MCP 来运行 Sweepy？

* **分析求职者的资格条件。** Gemini 会阅读完整的职位描述，并识别出缺失的技能；而使用终端进行搜索时只能匹配精确的关键词。
* **利用您的 Google 账户配额。** 通过 Antigravity 使用您的标准 Google 账户配额，从而无需额外订阅第三方 API。
* **在聊天中直接发起搜索。** 只需在对话框中描述目标职位，Antigravity 便会自动生成职业资料和最终的 PDF 报告。

### 各选项对比

| 功能 | 选项 A（向导式） | 选项 B（手动使用 YAML） | 选项 C（Antigravity MCP） |
| :--- | :--- | :--- | :--- |
| **界面** | 终端命令行界面 | 文本编辑器 | 桌面图形用户界面 |
| **资料设置** | 引导式问卷 | 手动编辑文件 | 通过命令或 `/sweepy` 标志进行设置 |
| **评分方式** | 关键词匹配 | 关键词匹配 | 语义匹配（基于求职者资格） |
| **外部大型语言模型（LLM）的使用成本** | 无 | 无 | 无（使用 Google 账户配额） |
| **先决条件** | Python 运行环境 | Python 运行环境 | Python 运行环境 + Antigravity 桌面应用程序 |

### 快速设置

在 Antigravity 中设置 Sweepy 需要两个组件：用于搜索工具的 MCP 服务器，以及用于创建 `/sweepy` 快捷键的相应技能（或功能）。

:::note[下载 Antigravity]
从官方的[Antigravity页面](https://antigravity.google)下载最新版本的Antigravity。
:::

#### 方法一：询问代理

打开 Antigravity 桌面应用程序，开始一个聊天会话，然后发送以下提示：

> > “帮我配置Sweepy：注册其本地的MCP服务器（使用`python <PATH_TO_SWEEPY>/server.py`），并从`<PATH_TO_SWEEPY>/skills/sweepy`安装相应的技能。”

“Antigravity”会自动生成相应的配置文件，并将这些技能文件添加到您的系统中。

#### 方法二：手动设置

按照以下步骤自行配置该应用程序：

1. **添加MCP服务器**：
   - 在 Antigravity 桌面应用中，打开“设置”（齿轮图标）> “MCP 服务器”。
   - 添加 Sweepy 服务器：
     - **名称**: `sweepy`
     - **命令**: `python`
     - **参数**：`["<PATH_TO_SWEEPY>/server.py"]`

2. **安装该技能。** 该技能文件会启用 `/sweepy` 菜单快捷方式。
   - 打开您电脑上的“技能”文件夹：
     - 在 **Windows** 系统上，按下 <kbd>Win</kbd>+<kbd>R</kbd>，然后输入 `%USERPROFILE%\.gemini\config\skills`。
     - 在 macOS 的 Finder 中，按下 <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>G</kbd>，然后输入 `~/.gemini/config/skills`。
   - 将 `sweepy` 文件夹直接从 `sweepy/skills/sweepy` 目录复制到 `skills` 目录中。
   - 重启 Antigravity 桌面应用程序。

3. **开始搜索。** 在聊天框中输入 `/sweepy`，或直接提问：
   > 从地址 `C:/path/to/resume.pdf` 使用我的简历创建一个个人资料，搜索远程兼职律师职位，并执行我的第一次职位搜索。

如需配置其他客户端（如 VS Code），请参阅[MCP 集成参考文档](https://pvega62.github.io/software/zh/docs/sweepy/reference/mcp-integration.md)。

## 查看 Sweepy 在哪里搜索职位

Sweepy 不需要使用雇主的种子文件（即预先提供的员工信息文件）。用户可以直接在个人资料中填写 Greenhouse、Ashby、Lever、Workable、SmartRecruiters、Workday、Personio、Rekrutee 或 Rippling 等招聘平台的 ID。若需添加额外的招聘平台列表，可将 `sources.seed_lists.enabled: true` 设置为相应的值。新创建的个人资料会自动使用该国家可用的招聘平台列表（如 JobSpy）。

可选的工具/引擎（engines）可用于添加招聘信息板（boards）。HireHunt、OpenRoles 和 JobDrop 需要分别下载相应的软件。OpenRoles 在使用前需要先获取公司列表；而 JobDrop 与 JobSpy 的依赖关系存在冲突。通过设置向导中的 “Download job engines” 选项可以完成这些工具的安装。

美国境外的个人资料可使用24个国家版块、18个Computrabajo网站以及覆盖19个国家的Adzuna索引。Sweepy会将每个信息源仅定向至其所覆盖的市场。当Computrabajo或键值数据源符合您的搜索条件时，您可以启用它们。

[“来源与平台”](https://pvega62.github.io/software/zh/docs/sweepy/reference/sources-and-platforms.md)页面介绍了可选的引擎、种子文件、自定义平台信息以及兼容性注意事项。

您的个人资料已就绪。现在可以[运行第一次职位搜索](https://pvega62.github.io/software/zh/docs/sweepy/first-sweep.md)。
