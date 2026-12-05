# 当‘92%’代表不同含义时

> 这是一项关于Sweepy终端界面中某些字符串（这些字符串能够自行解释其含义）的UX写作案例研究。研究内容包括得分标签、状态信息、提示信息、阶段标识以及MCP（Model Context Protocol）的延迟处理机制。

关于在纯文本界面中某些字符串如何自行解释其含义的UX写作案例研究。

Sweepy是一款基于终端的求职工具，其界面使用绘图字符和彩色文本来展示信息，并能读取用户的键盘输入。所有说明都必须直接包含在文本中（因为工具没有提示功能）。该工具的状态信息会被截断在屏幕边缘，无法完整显示；如果字符串超出屏幕宽度，其结尾部分也会被截断。

由此得出了一个设计原则：**每个字符串都必须自行解释其含义**。例如，得分标签会标明分数的来源；状态信息也遵循这一规则（从工具的启动界面底部到每个提示信息的格式说明都是一致的）。其中，得分部分的处理较为复杂——无论用户是否了解工具的具体计算方式，百分比数值本身都具有参考价值。

## 两种评分方式，两个问题

Sweepy通过两种不同的方式对求职申请和简历进行评分：

第一个是确定性评分器，每次扫描都会运行它。`sweepy` 打开启动平台，`START SWEEP` 对扫描找到的每张卡片进行评分。`sweepy --run` 不打开向导，重复最后保存的配置文件。此轮次比较两份文档。它会统计简历与招聘启事之间的共享词汇，将需求重叠占比 60% 与关键词重叠占比 40% 相结合，然后按 `resume.keywords_weight` 缩放结果。只有当某个词同时出现在双方内容中时才会被计入。该评分器从不推导读者是否能够胜任该工作。

第二种评分方法是“代理评估”（agent assessment），通过“模型上下文协议”（Model Context Protocol, MCP）实现：代理会同时读取解析后的简历和招聘信息，然后判断求职者是否符合职位要求，并通过`submit_judgments`提交自己的评分结果。

单词共享统计结果与机器人的判断会回答不同的问题：单词共享统计仅反映文本的相似度，而非匹配程度；因此标签必须标明文档的作者。该统计显示简历与招聘信息中重复出现的文字数量。而机器人则会评估某人是否适合某个职位。即使简历完全照搬了招聘信息中的表述，也可能说明匹配度较低；反之，使用不同词汇的简历可能表明匹配度较高。单词共享统计只能发现第一种情况，而机器人则能同时考虑这两种因素。

该卡片显示一个评分结果。这个评分由最新的文档作者设置，之后系统会根据新的评分重新对报告进行排序。机器人的评估结果会取代原有的固定评分，而不是简单地与其并列显示。仅显示百分比的话，读者无法判断评分是由哪位作者提供的。

在读者打开招聘信息之前，系统必须在徽章区域注明文档的作者。界面的其他部分也遵循这一规则。

## 整个流程依次为：启动平台（launchpad）→ 设置向导（setup wizard）→ 数据分析（sweep）→ 结果展示（results）。

当数据分析耗时超过客户设定的时间限制时，系统会将该任务的状态更改为“可投票”状态，并保持该状态直到分析完成。

第3至第8张卡片按照上述顺序排列。第2张卡片展示评分结果（该评分仅在数据分析完成后才会生成），其余卡片则基于此评分进行内容展示。第1张卡片介绍问题背景，第9张卡片说明各卡片内容所遵循的约束条件。

### 每个评分项对应两位可能的作者。每次数据分析都会使用固定的重叠字数统计方法为每张卡片打分；但MCP（Machine Learning Controller）的评估结果会用其自身的逻辑覆盖这个分数。如果缺乏明确的标识区分，读者将无法判断评分的来源，也无法判断信息的可信度。因此，关键在于在徽章区域内用简短的文字明确标注作者信息。

如何区分统计结果与机器人的判断？

### 如下是两张PDF格式的评分报告示例：

![显示排名第一职位 92% MATCH 的 PDF 成绩单](./screenshots/sweepy-10-pdf-score-report.png)

![显示排名第一职位 92% KEYWORD OVERLAP 的 PDF 成绩单](./screenshots/sweepy-11-pdf-keyword-label.png)

![显示排名第三职位的 PDF 排名行，其中包含 88% KEYWORD OVERLAP、提交轨道徽章以及扩展回复徽章](./screenshots/sweepy-11-pdf-extended-status.png)

使用相同的个人资料和编号，但由两位不同的作者完成填写。第一张卡片的内容由代理设置（因此显示为 `92% MATCH`），第二张卡片的内容由评分系统设置（因此显示为 `92% KEYWORD OVERLAP`）。标签用于标识作者的身份。如果读者只能看到其中92%的信息，他们将无法区分这两张卡片的内容。评估结果会覆盖同一位置上的重复分数，因为评分标准和判断依据不同。

- “`92% KEYWORD OVERLAP`”表示简历与招聘信息中共同出现的词汇数量。
- “`92% MATCH`”表示代理通过分析读者是否符合职位要求得出的评分结果。

“Sweepy”会在生成的每张卡片上记录该评分结果；无论这些卡片是通过终端输入的，还是通过 `run_sweep` 在 MCP 系统中生成的，只有当评分结果为 `match_pct` 时，才会被替换为 `MATCH`。

PDF 格式的文件会在排名信息栏中以括号的形式显示标签（`#1 // COMPANY | [92% MATCH]` 或 `[92% KEYWORD OVERLAP]`）；CSV 格式则会在 `match_kind` 旁边显示 `match_value`，以便读者能够以机器可读的方式获取相同的信息。有时还会在匹配分数旁边显示第三种评分结果（`[88% PORTFOLIO FIT]`），这是因为这些评分标准与简历所回答的问题不同。

应用程序的徽标首先以文本形式显示，颜色作为次要信息。`[STANDARD / QUICK APPLY]` 表示标准提交的申请；`[EXTENDED RESPONSES REQUIRED]` 表示需要提交写作样本的职位。第三张卡片会在排名信息栏中显示 `[EXTENDED RESPONSES REQUIRED]`，同时也会列出申请者的简历信息。这两种标签都可以无颜色显示，这对于提高可访问性以及那些无法显示颜色的终端设备来说非常重要。

### 一行内容中包含身份、工作范围以及申请者的准备情况。

![Sweepy 启动界面，状态栏显示“当前个人资料未加载 / 请创建个人资料以开始操作”](./screenshots/sweepy-01-launchpad-empty.png)

![Sweepy 启动界面，显示已加载的个人资料信息：Alex Rivera，拥有 4 个头衔，状态为“已准备好”](./screenshots/sweepy-02-launchpad-loaded.png)

`Current profile: none loaded  /  build one to start` 一行内容同时说明了个人资料的缺失状态及下一步操作；`Current profile: Alex Rivera  /  4 titles  /  Ready` 则在第一栏确认了申请者的姓名，在最后一栏确认了其准备情况。每个斜杠用于分隔不同的信息项，且该行内容会紧贴界面边缘显示（不会换行）。当保存的个人资料中没有简历路径时，`Resume missing` 会替换 `Ready`。

在终端设备中，状态栏是唯一持续显示的信息来源；它既充当标题，也起到准备状态指示的作用。

### 先列出动词/对象，再说明读者的目标。

![启动界面中的瓷砖上显示了动词与宾语的组合，每个用户目标的副标题下方都展示了这样的组合](./screenshots/sweepy-03-tile-subtitles.png)

`START SWEEP`与`Run your job search now`配对显示；每个评分项会输出两行内容：名称以及用求职者自己的话解释该评分项的作用。`SWEEP SETTINGS`负责读取`Ranking, cards, tracking`中的评分结果，`SWEEPY'S TOOLBOX`负责读取`Edit profile, logs, help`中的评分结果，`EXIT SWEEPY`负责读取`Save changes and close`中的评分说明（承诺会保存用户的评分数据）。

行动相关的瓷砖以动词及其宾语的形式呈现；其他瓷砖则标注了具体位置或退出路径。副标题用通俗的语言解释了其中的专业术语。两位数用于标识每个瓷砖，而非表示网格的顺序。顶部行将01与04配对；新增的瓷砖会直接加入网格，而不会改变其他瓷砖的编号顺序。导航功能通过箭头键和“Enter”键实现。

### 提示信息中的格式说明：

![评估工具提示：“您正在寻找哪些职位？”格式提示：“多个职位名称之间用逗号分隔”](./screenshots/sweepy-04-wizard-titles.png)

![薪资相关提示，问题中说明了薪资的可选性规则](./screenshots/sweepy-05-wizard-salary.png)

薪资提示中还说明了可以跳过某些选项的规则。

```text title="职位"
What job titles are you looking for?
  (Separate multiple titles with a comma)
```

规则会出现在用户做出选择的那一行；此时用户无需离开屏幕（因为终端没有提示工具）。

```text title="薪资"
What is your minimum target salary? (Leave blank to skip):
```

不需要重新运行向导即可修改答案。

### 这五个步骤的阶段标签

![向导后的菜单，`Edit an answer` 列为首要选项](./screenshots/sweepy-06-post-wizard-menu.png)

向导执行十七个步骤，Esc 每次将用户退回到上一个问题。半径步骤：当用户提供邮政编码时，以该编码为测量起点；否则以城市为测量起点。审阅界面列出十一个条目：`← Back`，接着是`Submit profile`，再接着是九个操作。`Edit an answer` 直接位于`Submit profile`下方。修订与提交相隔一行。想要更改答案的读者无需重新运行所有提示。

### 这五个步骤的阶段标签

![终端输出显示了五个编号的扫描阶段](./screenshots/sweepy-07-progress-mid.png)

命令行运行会标记出五个编号的阶段，每个阶段都说明了相应的操作内容。

```text
[1/5] Loading profile...
[2/5] Discovering roles...
[3/5] Validating URLs...
[4/5] Scoring against resume...
[5/5] Generating reports...
```

日志记录中会显示当前的阶段编号；而来自MCP的进度数据则会实际报告执行的具体工作内容（例如`step 3`、`total 5`、`Validating URLs`）。`Scoring roles`阶段会记录评分结果。读者可以据此了解当前运行的状态以及剩余的工作内容。不过，进度条可能会给人一种工具能够预测完成时间的错觉，但实际上工具无法做到这一点。

### 返回作业ID的等待过程

实时扫描可能需要一分钟或更长时间才能完成。在MCP模式下，工具会立即返回运行状态，而不会等待整个扫描过程结束。这样既能避免超出客户端的超时限制，也能让调用者知道任务仍在继续进行中。

默认情况下，`run_sweep`阶段的等待时间为45秒；`wait_seconds`阶段可以调整这个时间范围（介于0到600秒之间）；`SWEEPY_MCP_WAIT_SECONDS`阶段则针对资源受限的主机进一步缩短等待时间。运行状态包括`job_id`、`progress`对象、`elapsed_seconds`值以及`message`信息。

```json title="MCP运行状态"
{
  "status": "ok",
  "sweep_status": "running",
  "job_id": "<job id>",
  "progress": { "step": 3, "total": 5, "label": "Validating URLs" },
  "elapsed_seconds": 41.2,
  "debug_log": "<path>",
  "message": "The sweep is still running. Call get_sweep_status to wait for it, then continue with get_jobs."
}
```

客户端会持续向 `get_sweep_status` 发送请求，并与 `job_id` 进行交互，直到 `sweep_status` 读取到 `"completed"` 的内容为止。无论客户端是否保持连接状态，Sweepy 都会继续执行后续的处理流程。处理后的数据必须能够在规定的超时时间内被传输完毕，并且能够被重新连接的客户端正确地接收。这是一个持续运行的过程，用于实时显示处理进度。

45秒的等待时间是产品的默认设置，由`_DEFAULT_WAIT_SECONDS`阶段设定，并由`_MAX_WAIT_SECONDS`阶段进行上限控制；`progress`和`elapsed_seconds`阶段会根据每次运行的具体情况进行调整；`debug_log`阶段也会相应变化。`message`阶段用于标识下一次需要调用的工具。

### 没有地方可以隐藏信息：由于界面仅依赖文本显示，因此所有内容都必须清晰易懂。每个阶段的标签都必须独立完整地表达其含义——屏幕上没有任何其他提示信息可供参考。状态消息会直接告诉用户当前所处的阶段，也没有任何加载指示器（如旋转图标）。

该界面仅依赖文本，且框架会截断超出长度的内容。标签必须自成一体，因为屏幕上没有其他内容对其进行解释。状态消息会显示读者当前所在的位置，且没有旋转图标作为参考。

命名规则如下：`START SWEEP`、`LOAD PROFILE`和`BUILD PROFILE`以具体操作为主；它们的副标题会明确说明读者的目标，因此无需了解内部的“配置文件”概念就能理解接下来的步骤。数字标签也遵循相同的规则：`KEYWORD OVERLAP`表示确定的操作次数，`MATCH`则表示代理的判断结果。

## 界面会截断过长的字符串

终端负责设定显示规则；只有文本层能够提供完整的信息，而界面会自动截断过长的内容。错误信息必须在同一行中同时说明问题及解决方法。读者无法跳过当前行去查看其他内容。

这些字符串本身就包含了所需的上下文信息：`Could not parse salary %r. Enter a number like 65000, 65,000, or 65k.`用于报告出错的内容以及应输入的修正值；`%r`则用于替换被拒绝的数据项；`Current profile: none loaded  /  build one to start`用于处理缺失的配置文件。图形用户界面（GUI）可以将这两部分信息分别显示在工具提示框中，但这里的代码直接将它们合并在同一行中。

## 标签是唯一的解释来源

分数标签会显示数据的来源（例如“`MATCH`”表示数据来自某人的判断，“`KEYWORD OVERLAP`”表示数据来自多人讨论的结果）。每个标签会单独打印在卡片上，读者在查看详细信息前就能知道数据的来源。

每个标签还会说明生成该数值的具体比较依据：`KEYWORD OVERLAP`用于对比两份文档，`MATCH`用于对比个人与工作表现等。如果读者误以为这两个数值应该一致，就会产生误解。

标签记录的是数据的生成者，而非界面的设计方式；即使没有提供百分比，系统仍会使用默认的标签（如“`KEYWORD OVERLAP`”）。执行路径等信息存储在系统外部，报告文件名会用`mcp`标记MCP（Machine Learning Pipeline）的执行结果，日志头则会显示具体的执行方法。

图标的命名遵循相同的规则：`BUILD PROFILE`部分说明了图标的功能，其副标题`Set up your job search`则用更通俗的语言向用户解释该图标的实际用途。`LOAD PROFILE`部分引用了`Open a search you saved`的描述，进一步说明该图标的具体作用。

## 我的编写过程及验证方法

**职责。** 这个案例研究中的所有产品相关文本（包括标题、提示信息、进度提示以及验证结果等）都是我亲自编写的。其中，关于分数来源的标签以及客户传递的“MCP handoff `message`”部分也是由我完成的。我使用 Copilot 和 Gemini 工具进行代码编写，并遵循了仓库级别的开发规范及持续集成（CI）的质量控制流程。在完成编写后，我还将所有产品文本与 Sweepy 源代码进行了逐一核对。

## 先评估信任度，再采取行动

在根据分数做出决策之前，读者应先评估系统的可靠性，并了解系统在处理数据时的具体流程。界面本身无法解释数据是如何生成的或某个任务耗时多久；标签和状态信息会用最简洁的方式说明这些细节，即使在没有视觉辅助的情况下也能让读者理解。

## 十七个提示的顺序

向导执行十七个步骤。十七个顶层提示按顺序出现，是/否问题则以是/否选择器形式呈现。半径提示紧随邮政编码之后。当回答中包含邮政编码时，以该编码为测量起点；否则以城市为测量起点。

```powershell title="向导提示"
? What is your name?
> 

? What job titles are you looking for?
  (Separate multiple titles with a comma)
>

? Where do you want to work? (City, Country, or City, State):
>

? ZIP or postal code for your search area?
  (Leave blank to skip)
>

? How far from 10032 should the search reach, in miles?
  (Leave blank to search the city alone)
>

? Do you want to see remote-only roles? (Y/n)

? Do you want to include hybrid roles? (Y/n)

? What is the path to your resume PDF?
>

? What is your minimum target salary? (Leave blank to skip):
>

? Which boards do you want to search? Employer boards, national boards, and downloaded engines are grouped.

? Do you want to add custom platforms or ATS domains? (Y/n)

? Enter must-have skills or keywords to prioritize
  (comma-separated, leave blank to extract from resume):
>

? What export formats do you want?
  [x] PDF Report
  [x] CSV Spreadsheet
  [ ] JSON Data

? Add job-tracking columns to the CSV? (date applied, status, interview stage,
  offer, follow-up date, contact, notes) (Y/n)

? Do you want to configure multiple resume tracks
  (e.g. Tech Writer vs UX Writer)? (Y/n)

? Do you have a portfolio, writing samples, or case studies to submit
  with applications? (Y/n)

? Enable debug logging? (Logs are saved under logs/ in the application
  directory): (Y/n)
```

## 在哪里验证字符串？

- **[Sweepy 的文档](https://pvega62.github.io/software/docs/category/sweepy)**
- **[Sweepy 的仓库](https://github.com/pvega62/sweepy)**

---
