# 简介

> 本网站展示了使用 Markdown 和 MDX 编写的软件文档样本，包括开发者指南、基于 OpenAPI 的 API 参考资料以及 Sweepy 产品的文档。

## 欢迎来到我的技术写作作品集

本作品集涵盖六个项目的开发者指南、API 参考和案例研究。每个页面在仓库中都有对应的 Markdown 或 MDX 源文件，方便您对照渲染结果与源码。

## 作品集导航

按交付物类型和领域浏览示例。

### 开发者和系统指南
- [在 Google Chrome 中安装并应用主题](/docs/google-chrome-theme-installation)：一份详细的浏览器自定义指南，包含交互式用户界面选项卡和响应式布局的演示步骤。
- [从 Microsoft Word 到 GitHub Wiki 的工作流程（使用 Writage）](/docs/word-github-wiki-writage)：一份关于如何在 Microsoft Word 中编写 Markdown 文档，随后通过 GitHub Desktop 提交 Wiki 修改的指南。
- [使用 Postman 连接到 Stripe API](/docs/stripe-api/using-postman)：一份关于如何在 Postman 中进行身份验证和发送 API 请求的指南。
- [创建一个 Postman 模拟服务器](/docs/data-pipelines/creating-postman-mock-server)：一本实用教程，介绍如何配置模拟服务器以测试 Webhook 集成和 API 架构。
- [将云应用日志导入到数据管道中](/docs/data-pipelines/route-cloud-app-logs-guide)：一种用于收集和过滤云应用遥测数据的操作流程。
- [如何获取对象数据](/docs/typescript-tutorial/sui-data-fetcher)：一本教程，讲解如何使用 Sui TypeScript SDK 进行 RPC 请求（即远程过程调用）。
- [使用写入操作发送交易数据](/docs/typescript-tutorial/write-transaction-tutorial)：开发者指南，介绍如何签名并广播可编程交易信息。

### Sweepy 工具的职位搜索功能说明
[Sweepy](https://github.com/pvega62/sweepy) 会查询覆盖 42 个国家/地区、79 个招聘平台的求职者跟踪系统和招聘网站，然后根据简历对每条职位发布进行排名。这个开源 Python 项目包含一套 16 页的文档。该文档集涵盖安装、配置文件设置、23 个行业领域以及 PDF 或 CSV 导出功能。此外，还详细说明了Model Context Protocol (MCP) 服务器，该服务器可通过AI助手执行搜索任务。

#### 入门指南
- [了解 Sweepy 的工作原理](/docs/sweepy/intro)：解释 Sweepy 的功能、数据处理流程（共五个阶段），以及它如何评估求职者的简历质量。
- [在 Windows、macOS 和 Linux 上安装 Sweepy](/docs/sweepy/installation)：指导用户如何在这些操作系统上配置 Python 环境、Git 以及代码仓库。
- [配置 Sweepy](/docs/sweepy/setup)：可通过设置向导或 YAML 文件来构建搜索配置文件。
- [首次运行 Sweepy](/docs/sweepy/first-sweep)：详细说明从创建搜索配置到查看搜索结果的全过程。

#### 查看搜索结果
- [解读搜索结果](/docs/sweepy/understanding-results)：解析 PDF 格式的搜索结果展示方式、匹配成功率、职位发布徽章，以及 CSV 格式的追踪数据列内容。
- [在美国以外的地区，您能信任 Sweepy 的搜索结果吗？](/docs/sweepy/locale-caveats)：说明了本地市场设置以及海外搜索的覆盖范围限制。
- [简历与匹配分数](/docs/category/resumes-and-match-scores)：介绍简历的格式要求，以及从简历到匹配百分比的评分流程。
- [Sweepy如何对简历进行评分](/docs/sweepy/guides/scoring-and-limits)：解释每个评分百分比背后的匹配逻辑，以及评分系统无法衡量的因素。

#### 参考资料与集成
- [Sweepy命令与配置参考](/docs/category/command-and-configuration-reference)：列出所有可用的命令、配置选项以及支持的工作来源类型。
- [职业领域](/docs/sweepy/reference/sectors)：涵盖了 23 个基于 SOC 的行业文件，以及其中提供的 190 个查询和 1,005 个职位名称。
- [Sweepy与MCP的集成](/docs/sweepy/reference/mcp-integration)：说明如何将Sweepy内置的MCP服务器连接到Antigravity、Claude Desktop或VS Code等工具。
- [Sweepy MCP工具参考](/docs/sweepy/reference/mcp-tool-reference)：详细介绍十七种相关工具的功能、参数及返回的数据格式。

[Sweepy文档索引](/docs/category/automated-job-search-with-sweepy)：汇总了所有文档内容，包括安装指南、开发者使用说明及用户体验案例研究。

### API参考
- [Stripe API](/docs/category/stripe-api)：针对支付基础设施的手写参考文档，每个API接口单独成页，并提供概念说明和快速入门指南。
  - [平衡APIs](/docs/category/balance-apis)
  - [支付意图 API](/docs/category/payment-intent-apis)
  - [退款API](/docs/category/refund-apis)
- [Blüdhaven Pets API](/docs/platform-api/intro)：用于企业管理宠物、处理市政许可申请以及管理零售库存的接口，基于 OpenAPI 3.1 规范进行文档编写。
  - [交互式 API 参考文档](/docs/platform-api/reference)
  - [领域模型](/docs/platform-api/domain-model)
  - [认证与权限控制](/docs/platform-api/authentication)
  - [错误信息及问题详情](/docs/platform-api/errors)
  - [分页功能](/docs/platform-api/pagination)
  - [速率限制与重试机制](/docs/platform-api/rate-limits)
  - [版本控制与变更策略](/docs/platform-api/versioning)
  - [Webhook 与签名验证](/docs/platform-api/webhooks)
  - [测试请求指南](/docs/platform-api/test-requests)
  - [故障排除方法](/docs/platform-api/troubleshooting)
  - [宠物领养流程与并发处理机制](/docs/platform-api/holds-and-concurrency)
  - [费用与退款](/docs/platform-api/fees-and-refunds)
  - [合规性与许可](/docs/platform-api/compliance-and-licensing)
- [Datadog日志采集API](/docs/data-pipelines/api-ingest-stream)：用于提交批量遥测数据的流式API参考文档。
- Sui TypeScript SDK参考文档：
  - [`SuiClient.getObject`](/docs/typescript-tutorial/api-reference/api-get-object)
  - [`SuiClient.multiGetObjects`](/docs/typescript-tutorial/api-reference/api-get-multi-objects)
  - [`SuiClient.getOwnedObjects`](/docs/typescript-tutorial/api-reference/api-get-owned-objects)

### 架构与概念性文档
- [Stripe API简介](/docs/stripe-api/intro)：支付流程的概述，包括关键参数、重试机制、分页功能及版本控制。
- [Stripe API核心概念](/docs/category/concepts)：资金在Stripe中的流动方式，以及每个API端点背后的通用行为（如身份验证、幂等性、错误处理、分页、扩展性、版本控制及测试模式）。
- [Stripe API快速入门](/docs/category/quickstart)：从接收卡片支付到通过经过验证的Webhook完成订单处理的完整流程指南。
- [事件流与可观测性管道](/docs/data-pipelines/concept-observability-pipelines)：流处理、边缘路由及数据转换的架构概述。
- [云与人工智能的并行可观测性](/docs/data-pipelines/before-you-begin)：一份为企业系统设计日志路由模型的架构指南。
- [SuiClient](/docs/typescript-tutorial/sui-client-concept)：解释分布式RPC客户端如何处理状态查询的机制。

### 提交信息与拉取请求
- [修复protobuf中F排序数组的处理问题](/docs/cm-pr/numpy-f-ordered-arrays)：来自一次课后写作练习的提交信息及拉取请求描述，附带相关代码补丁以供参考。
- [使ak.mean在JAX框架下具备可微分性](/docs/cm-pr/ak-mean-jax)：同样来自课后写作练习的提交信息及拉取请求描述，附带相关代码补丁以供参考。

### 案例研究
- [设计AI文档助手Artie](/docs/artie-case-study)：一项工程案例研究，探讨了提示工程、大型语言模型(LLM)的安全性以及检索式问答(RAG)的实现架构。
- [当“92%”代表不同含义时](/docs/sweepy/case-study)：一项关于Sweepy终端界面中分数标签、状态提示及用户提示设计的用户体验案例研究。

如需查看这些文档的原始Markdown源代码，请访问**[GitHub仓库](https://github.com/pvega62/software/tree/main/docs/raw-md-files)**。

## “文档即代码”的工作流程
- 使用VS Code和Antigravity工具以Markdown及MDX格式编写文档。
- 通过Vale工具对文档的排版和风格进行校验。
- 使用 DeepL 和 Lara 进行国际化与翻译工作。
- 使用 Mermaid 绘制系统架构图。
- 随着每次产品发布，为命令行工具及其管理控制台（MCP）服务器编写相应的文档。
- 通过 Git 和 GitHub 实现版本控制及代码协作审查。
- 利用 Postman 和 Swagger/OpenAPI 探索并验证 API 接口。
- 使用共享模式和 Scalar 工具编写 OpenAPI 3.1 合同，并将其渲染为交互式界面。
- 通过 Docusaurus 实现持续部署。

## 技术栈
- **Docusaurus**：用于生成静态网站、导航侧边栏以及多语言版本。
- **VS Code**：作为 Markdown 和 MDX 编写的主要编辑工具。
- **Postman**：用于验证 API 端点并生成请求/响应示例。
- **OpenAPI 3.1 和 Scalar**：用于定义 Blüdhaven Pets 的接口规范，并将其以交互式方式呈现。
- **Vale**: 用于检查技术文档是否符合 Google 开发者文档指南的标准。
- **Git 和 GitHub**: 用于跟踪代码库中的变更，并负责网站的部署。
- **Mermaid**: 用于生成流程图和数据管道图。
- **Python 和 MCP**: 负责运行 Sweepy 清理工具，以及将其与人工智能助手连接的工具服务器。
- **DeepL 和 Lara**: 用于将文档自动翻译成其他语言。

每个页面的源文件（Markdown 或 MDX 格式）都存储在同一个代码库中；生成的渲染结果会与原始文本进行对比。

> 所有示例文档都遵循相同的开发流程：从研究、起草到测试、审核，最后发布。
