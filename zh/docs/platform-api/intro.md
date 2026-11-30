# Blüdhaven Pets API简介

> Blüdhaven Pets企业级API的概述，涵盖动物接收、兽医健康检查、领养预约锁定以及店铺库存管理功能。

Blüdhaven Pets API（`api.bludhavenpets.com`）支持多渠道的动物接收服务、法定许可流程、兽医健康检查、领养预约的30分钟等待机制以及零售销售点的库存管理。

## 系统架构

Blüdhaven Pets将三个实体收容所及零售设施与一个在线领养平台和物资目录连接起来。
- **Harbor Branch**（`loc_harbor_04`）负责接收患者、进行隔离观察、实施外科手术以及术后康复护理。
- **市中心零售区**（`loc_downtown_01`）负责宠物领养服务、零售用品销售、营养咨询以及宠物美容预约服务。
- **西区收容所**（`loc_westend_08`）负责为来自合作组织的动物提供长期过渡性照料及救助服务。

## 可用的模块

### [交互式 API 参考](https://pvega62.github.io/software/zh/docs/platform-api/reference.md)
在 Scalar 的三栏参考界面中，您可以探索各个端点（endpoints），查看 JSON 的数据结构（schemas），并测试实际的请求（live requests）。

### [领域模型](https://pvega62.github.io/software/zh/docs/platform-api/domain-model.md)
检查核心实体模型、兽医记录、状态机生命周期（`INTAKE` 至 `ADOPTED`）以及不变量规则。

### [锁与并发](https://pvega62.github.io/software/zh/docs/platform-api/holds-and-concurrency.md)
### [费用与退款](https://pvega62.github.io/software/zh/docs/platform-api/fees-and-refunds.md)

### [合规性与许可](https://pvega62.github.io/software/zh/docs/platform-api/compliance-and-licensing.md)
阅读 ISO 11784/11785 标准中关于宠物微芯片的要求，了解强制性的狂犬病观察期规定，以及各城市宠物许可证发放的相关费用标准。

### [测试请求](https://pvega62.github.io/software/zh/docs/platform-api/test-requests.md)
可通过该网站上的交互式参考功能，将实时通话发送到沙箱网关或浏览器演示环境中。

### [身份验证与权限范围](https://pvega62.github.io/software/zh/docs/platform-api/authentication.md)
在同意页面上点击“同意”，或使用 curl 生成一个令牌，然后查看该令牌可携带的十个权限范围。

### [错误与问题详情](https://pvega62.github.io/software/zh/docs/platform-api/errors.md)
阅读 RFC 9457 的相关规范，接着分析平台返回的九种错误类型。

### [分页](https://pvega62.github.io/software/zh/docs/platform-api/pagination.md)
逐页遍历 `GET /animals`，并在遇到 `has_more` 时停止，而不是在遇到空数组时停止。

### [速率限制](https://pvega62.github.io/software/zh/docs/platform-api/rate-limits.md)
从文件`429`中读取内容（即`Retry-After`），并在读取过程中确保不会导致任何错误或异常（例如程序崩溃）。

### [版本管理](https://pvega62.github.io/software/zh/docs/platform-api/versioning.md)
将 `/v1` 路径与合同版本号区分开来，了解哪些更改属于重大更新的一部分。

### [故障排除](https://pvega62.github.io/software/zh/docs/platform-api/troubleshooting.md)
将症状与其根本原因对应起来，并找到能够解决该问题的方法。

### [Webhooks与签名](https://pvega62.github.io/software/zh/docs/platform-api/webhooks.md)
验证出站平台事件中的HMAC至SHA256签名，并使用沙箱调度端点测试数据传输过程。

## API访问与环境

| 环境 | 基本URL | 用途 |
了解该平台如何管理30分钟的预订锁定，以及如何解决各门店收银系统和在线结账过程中出现的HTTP `409 Conflict` 竞争条件问题。
请仔细核对收养申请表中的费用明细、不可退还的预订押金，以及关于退款的资格期限。
|---|---|---|
| 沙箱网关 | `https://sandbox.bludhaven-pets.workers.dev` | 用示例数据响应所有请求，并运行OAuth 2.0授权服务器；模拟清算和支付流程；当边缘节点重启时，相关功能会重置。 |
| 浏览器演示 | `/software/api-mock` | 在参考页面内使用，无需账号即可查看系统功能。 |
| 生产环境网关 | `https://api.bludhavenpets.com/v1` | 实时同步店铺POS数据并处理用户申请；需要使用合同规定的凭证。 |

服务器下拉菜单按上述顺序显示这三个环境，其中沙箱网关排在首位；生产环境需要使用合同规定的凭证。

### 端点组

- `animals`：处理用户信息录入、申请资格审核以及照片上传。
- `adoptions`：处理30分钟的临时限制、限制解除、申请提交及退款操作。
- `applicants`：管理用户账户和会话令牌。
- `retail`：管理库存信息及补货订单。
- `veterinary`：处理狂犬病疫苗接种证明、绝育认证以及隔离解除相关流程。
- `webhooks` 部分涵盖了已签署事件的传递及测试调度流程；这两个事件相关信息存储在合同的 `webhooks` 部分，而调度路径则位于 `paths` 下，以便控制台能够执行相应的发送操作。

### 认证机制

有五种请求路径不需要任何安全验证措施。

- `GET /animals` 列出了所有接收记录。
- `GET /animals/{animalId}` 返回一条动物资料。
- `POST /applicants` 用于创建新账户。
- `POST /sessions` 用于将凭据兑换为会话令牌。
- `POST /webhooks/test-dispatch` 会返回一个针对接收者 test 的已签名示例投递。

目录页面保持公开状态，因为潜在的领养者在注册前需要先浏览该目录；出于同样的原因，注册和登录功能也是开放的（此时用户尚未拥有账户）。调度路由也保持开放状态，以便在系统集成完成之前接收方可以进行测试。

其他所有请求都遵循以下两种认证方案之一：

- **OAuth 2.0 承载令牌（Bearer Token）** 用于授权员工门户和合作伙伴救援组织。请点击“连接”（Connect）以批准同意屏幕上的相关设置，或使用客户端凭据生成令牌。该令牌具有区分读取权限与写入权限的功能，并将兽医相关操作限制在持证从业者范围内。
- **API密钥**用于验证服务器之间的数据传输以及POS收银机终端的操作。请将其放在`X-API-Key`头部字段中发送。每个API密钥都对应特定的使用范围；因此，该密钥仅适用于零售库存相关的操作，不能用于其他用途。

沙箱网关会验证用户的凭证信息。它会检查令牌的签名、有效期以及权限范围（scope），同时会在其注册表中查找相应的密钥。如果凭证缺失或未被识别，系统会返回 “`401`”；如果凭证的权限范围不符合系统要求，系统会返回 “`403`”。

如需获取测试凭证或注册集成合作伙伴的应用程序，请联系 **budbaker@bludhavenpets.com**。
