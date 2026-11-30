# 交互式 API 参考

> 在 Scalar 的三窗格参考系统中探索和测试 Blüdhaven Pets 的 OpenAPI 3.1 合同。

Blüdhaven Pets 平台发布了 OpenAPI 3.1 合同，涵盖了动物接收、市政许可、兽医审批、领养等待以及商店库存等信息。请通过下方的控制台发送请求。点击 打开独立参考页面以获得全屏显示。

## 选择服务器

Scalar 会根据服务器地址对它们进行标记；选择器会显示三个 URL。

第一条记录的编号是`https://sandbox.bludhaven-pets.workers.dev`。它位于列表的开头，用于说明公共路由（public routes）可以接收匿名请求；而受保护的路由（secured routes）则需要来自沙箱授权服务器（sandbox authorization server）的认证凭证。

第二条记录的编号也是`/software/api-mock`，用于启动浏览器演示（browser demo）。这些请求在页面内部进行处理，无需任何认证凭证。用户首次访问该页面时，页面会加载演示程序生成的响应数据（response table）。请注意：展示的内容仅为示例数据，并非实时状态；此外，演示程序会忽略所有查询参数（如`limit`）。

第三个条目是 `https://api.bludhavenpets.com/v1`。它针对的是生产环境中的网关（production gateway），使用该网关需要输入已签约的认证凭据（contracted credentials）。

侧边栏中有一个“Open API Client”按钮，该按钮会将相关数据传递给Scalar的客户端应用程序。该应用程序会直接下载规范文件本身。这种导入方式仅适用于已部署的网站；在本地主机或局域网地址上无法访问该文件。

## 接下来该去哪里

- [测试请求](https://pvega62.github.io/software/zh/docs/platform-api/test-requests.md)：从该控制台发送请求，然后在本地验证相关协议（合同）。
- [身份验证与权限范围](https://pvega62.github.io/software/zh/docs/platform-api/authentication.md)：涉及交换机制（exchange）、API密钥以及权限范围（scope）的管理。
- [故障排除](https://pvega62.github.io/software/zh/docs/platform-api/troubleshooting.md)：包括问题的症状、当前状态、根本原因及解决方法。
