# 设置 Sweepy

> 使用 YAML 配置文件或交互式设置向导来创建您的搜索配置文件。

您已经安装了 Sweepy！现在需要创建一个搜索配置文件，以便开始首次搜索。

配置文件会指定搜索目标地点、要查找的职位名称以及用于评估这些职位的简历格式。

配置文件是一个采用 YAML 格式的文本文件（该格式与“camel”押韵）。它通过缩进、冒号和换行符来组织数据。您无需编写代码——只要能阅读购物清单，就能理解这个文件的格式。

## 选项 A：运行交互式设置向导

设置向导会根据您的回答自动生成一个可用的配置文件，并在完成填写后直接打开搜索界面并生成相应的配置文件。

运行以下命令：

```powershell title="终端"
sweepy --setup
```

向导会先显示其提示信息，随后打开搜索界面；状态栏会显示当前加载的配置文件内容（例如 `Current profile: Alex Rivera  /  4 titles  /  Ready`）。如果尚未加载任何配置文件，界面会显示默认提示（`Current profile: none loaded  /  build one to start`）。

搜索界面包含六个功能按钮：

[命令参考](https://pvega62.github.io/software/zh/docs/sweepy/reference/cli-reference.md) 中列出了每个功能的详细参数说明。

以下是 Alex 第一次使用向导时生成的配置文件内容（选择了“创建新配置文件”选项）：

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
```powershell title="配置文件问题"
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

选择器列出Sweepy可搜索的看板，按读取每个看板的引擎分组；内置四个引擎之外，每个可选引擎对应一组。

![向导看板选择器列出jobspy、ats、free_api和keyed_api组，jobspy源和ats读取器默认已勾选](./screenshots/sweepy-12-board-picker.png)

:::tip
随时可以重新运行 `sweepy --setup` 命令来创建新配置文件或修改现有配置文件；向导只会修改指定的文件，不会影响其他配置文件。

要跳过启动流程并直接编辑已保存的配置文件，请使用 `--profile` 标志：

```powershell title="终端"
sweepy --setup --profile profiles/paralegal_nyc.yaml
```

:::

## 选项 B：手动编辑配置文件

如需直接输入配置信息，请复制示例模板并在记事本（Notepad）或 Visual Studio Code 等纯文本编辑器中打开该文件。请避免使用文字处理软件，因为它们可能会破坏 YAML 格式（例如将单引号替换为双引号）。

**Windows**

```powershell title="终端"
copy config.sample.yaml profiles\alex_rivera_paralegal.yaml
notepad profiles\alex_rivera_paralegal.yaml
```

**macOS / Linux**

```bash title="终端"
cp config.sample.yaml profiles/alex_rivera_paralegal.yaml
open profiles/alex_rivera_paralegal.yaml    # macOS
# or: nano profiles/alex_rivera_paralegal.yaml   # Linux
```

### Alex 的配置文件示例

向导会将生成的配置文件保存到 `profiles/alex_rivera_paralegal.yaml` 路径下。以 `#` 开头的行是注释内容，Sweepy 会忽略这些注释；对于未填写的部分，系统会使用默认值。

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

  jobspy:
    linkedin: true
    indeed: true
    glassdoor: true
    zip_recruiter: true

  greenhouse:
    enabled: true
    boards: []           # empty reads data/sources/greenhouse_boards.txt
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

## 使用预设配置文件

Sweepy 提供了多个预设配置文件（位于 `profiles/` 文件夹中），适用于常见搜索场景：

| 文件 | 职业路径 | 搜索内容 |
|:-----|:------------|:-----------------|
| `paralegal_nyc.yaml` | 法律领域 | 法律助理、诉讼支持专员、法律秘书 |
| `frontend_developer.yaml` | 软件工程 | 前端开发人员、React开发人员、UI工程师 |
| `tech_writer.yaml` | 技术写作 | 23个职位头衔，从技术作家到本地化经理 |
| `healthcare.yaml` | 医疗保健 | 第29行业：九个职位头衔和52个已识别的角色名称 |
| `retail.yaml` | 零售 | 第41行业：八个职位头衔和45个已识别的角色名称 |
| `warehouse_ops.yaml` | 物流 | 第53行业：七个职位头衔和37个已识别的角色名称 |
| `london.yaml` | 英国销售 | 第41行业，`London, UK`，包含英国本地职位头衔 |
| `k_jenkins_teacher.yaml` | 教育 | 教师 |
| `template_custom.yaml` | 任何职业 | 这些都是示例职位名称，您可以根据实际情况替换。每个选项下方都有注释说明。 |

要使用预设配置文件，请在运行Sweepy时提供该文件的名称。

```powershell title="终端"
sweepy --profile profiles/frontend_developer.yaml
```

:::tip
您可以创建任意数量的求职资料模板；为不同的职位名称或目标城市分别保存不同的配置文件，并通过`--profile`标志快速切换它们。
:::

## 选项C：使用Antigravity桌面应用程序自动化搜索

Google Antigravity是一款免费的AI辅助工具，它通过Model Context Protocol（MCP）与Sweepy平台连接，让您无需打开终端即可进行求职搜索。

### 为什么通过MCP来使用Sweepy？

* **分析求职者的资格条件。** Gemini会阅读完整的职位描述，并识别出职位所需的技能；而使用终端命令时只能匹配精确的关键词。
* **利用您的Google账户配额。** 该工具会使用您的Google账户额度进行搜索，因此无需额外订阅第三方API服务。
* **通过聊天界面发起搜索。** 您只需在对话框中描述目标职位的信息，Antigravity便会自动生成求职资料和PDF报告。

### 各种方法的比较

| 功能 | 选项A（向导式） | 选项B（手动使用YAML） | 选项C（Antigravity MCP） |
| :--- | :--- | :--- | :--- |
| **用户界面** | 终端命令行界面 | 文本编辑器 | 桌面图形化界面 |
| **资料配置** | 引导式问卷填写 | 手动编辑文件 | 通过命令或`/sweepy`指令完成 |
| **评分方式** | 关键词匹配 | 关键词匹配 | 语义分析（基于求职者技能与职位要求的匹配度） |
| **外部大型语言模型（LLM）的使用成本** | 无 | 无 | 无（使用Google账户配额） |
| **系统要求** | 需安装Python环境 | 需安装Python环境 | 需安装Python环境及Antigravity桌面应用程序 |

### 快速设置步骤

在Antigravity中配置Sweepy需要两个组件：用于搜索的MCP服务器以及用于执行`/sweepy`命令的插件。

:::note[Antigravity 下载]
请从 [Antigravity 官方页面](https://antigravity.google) 下载最新版本。
:::

#### 方法1：通过AI助手完成设置

打开Antigravity桌面应用程序，开始聊天，然后发送以下指令：

> “帮我配置 Sweepy：注册其本地 MCP 服务器（运行地址为 `python <PATH_TO_SWEEPY>/server.py`），并从 `<PATH_TO_SWEEPY>/skills/sweepy` 安装相关技能。”

Antigravity会自动生成配置文件并将插件添加到您的系统中。

#### 方法 2：手动设置

按照以下步骤自行配置应用程序：

1. **添加 MCP 服务器**：
   - 在 Antigravity 桌面端，打开 **设置**（齿轮图标）> **MCP 服务器**。
   - 添加 Sweepy 服务器：
     - **名称**: `sweepy`
     - 可选扩展引擎包括 HireHunt、OpenRoles、JobDrop 和 Apify。使用 OpenRoles 之前需要先准备公司列表；Apify 需要使用 `python` 账户。JobDrop 与 JobSpy 的依赖关系存在冲突；通过设置向导的 **下载求职引擎** 选项可以安装这些扩展。
     - **参数**：`["<PATH_TO_SWEEPY>/server.py"]`

2. **安装该技能。** 该技能文件会启用 `/sweepy` 菜单快捷键的功能。
   - 打开您电脑上的“skills”文件夹：
     - 在 **Windows** 系统上，按下 <kbd>Win</kbd>+<kbd>R</kbd>，然后输入 `%USERPROFILE%\.gemini\config\skills`。
     - 在 macOS 系统中，使用 Finder 工具：按住 <kbd>、Cmd、</kbd>、<kbd>、Shift、</kbd>、<kbd> 和 </kbd> 键，然后输入 `~/.gemini/config/skills`。
   - 将 `sweepy` 文件夹直接从 `sweepy/skills/sweepy` 目录复制到 `skills` 目录中。
   - 重启 Antigravity 桌面应用程序。

3. **执行搜索。** 在聊天框中输入 `/sweepy`，或直接提问：
   > 从文件 `C:/path/to/resume.pdf` 中提取我的简历信息，创建一个个人资料，并搜索远程技术写作相关的职位；然后执行我的第一次数据抓取（即“数据抓取操作”）。

如需配置其他客户端（如 VS Code），请参阅[MCP 集成参考文档](https://pvega62.github.io/software/zh/docs/sweepy/reference/mcp-integration.md)。

## 查看 Sweepy 在哪里搜索职位

Sweepy默认读取十个雇主看板。这些读取器涵盖Greenhouse、Ashby、Lever、Workable、SmartRecruiters、Workday、Personio、Recruitee、Rippling以及Built In NYC。每个读取器都会回退到精选种子列表。新配置文件在首次运行时会发起请求。当您的配置文件启用时，来自LinkedIn、Indeed、Glassdoor和ZipRecruiter的聚合源会通过`python-jobspy`进行处理。

可选引擎可添加看板。HireHunt、OpenRoles和JobDrop各自都需要下载。OpenRoles在运行前需要公司列表，而JobDrop与JobSpy的依赖锁定存在冲突。设置向导中的**下载职位引擎**选项可安装它们。

美国境外的配置文件可获得21个国家看板、18个Computrabajo站点，以及适用于19个国家的Adzuna索引。国家看板默认处于关闭状态，国家网关会选取适合您搜索的那个看板。

“[来源与平台](https://pvega62.github.io/software/zh/docs/sweepy/reference/sources-and-platforms.md)”页面介绍了可选的引擎、种子文件、自定义平台设置，以及相关的兼容性注意事项。

您的个人资料已经准备好了。现在是时候[执行您的第一次数据收集操作](https://pvega62.github.io/software/zh/docs/sweepy/first-sweep.md)了。
