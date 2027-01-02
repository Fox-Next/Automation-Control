[English](README.md) | [Deutsch](README.de.md) | [Русский](README.ru.md) | [简体中文](README.zh.md) | [Türkçe](README.tr.md) | [हिन्दी](README.hi.md) | [Українська](README.uk.md) | [O‘zbekcha](README.uz.md) | [Bahasa Indonesia](README.id.md) | [فارسی](README.fa.md)

<p align="center"><img src="assets/foxnext-logo.png" alt="Fox Next" width="88" /></p>

# Fox Next 的 Automation Control (ACFN)

Automation Control 是面向企业的工作空间，用于协调八个 AI 智能体、创建和审核内容、管理已连接的网站、商店、社交渠道与客户沟通，并跟踪商品目录和订单。可用操作取决于版本、套餐、已验证的连接和工作空间权限。

[产品官方网站](https://foxnext.online/zh/) · [Web 工作空间](https://app.foxnext.online/) · [下载](https://foxnext.online/zh/download.html)

## 主要功能

- 维护企业信息、来源优先级以及经过验证的商品规格、库存、价格和购买链接；连接兼容商店或仓储以查询订单与库存。
- 与单个智能体对话或在会议室中协作；保留业务背景、审核工作计划并确认敏感操作。
- 在符合套餐条件时创建和审核图片、横幅、标志与视频草稿，准备有限数量的营销活动草稿；审核后选择授权账号及发布时间。
- 对公开 HTTPS 网站执行 SEO 分析，每个网站只需登记一次。商店验证与执行修改的权限是独立的。

## 八个智能体

- **TiTil** — 协调工作、制定计划并选择合适的专家。
- **Knowledge** — 整理经过验证的企业信息、来源和商品目录。
- **Sales** — 匹配产品规格及已验证的价格，协助处理客户咨询和订单。
- **Support** — 排查设置、连接错误以及客户回复问题。
- **Platform** — 诊断已授权的平台和设备连接。
- **Finance** — 检查套餐使用情况、订单和支付状态，不发起资金转账。
- **Marketing** — 规划营销活动、审核社交分析并准备发布。
- **Designer** — 创建和审核视觉素材、媒体草稿及视频时间线。

## 支持的平台与集成

支持 Instagram、Telegram、YouTube、X (Twitter)、LinkedIn、WhatsApp、TikTok 和 Facebook 八个平台。Facebook、Instagram、YouTube、LinkedIn 和 TikTok 通过各平台的开发者应用一键登录账号进行连接，无需手动输入 API 密钥。Telegram 使用机器人令牌连接；X (Twitter) 和 WhatsApp 使用基于 API 的连接。公开资料链接不等同于可操作的账号连接。每项操作需要相应的账号授权及权限；并非每个平台都支持所有回复、分析或发布方式。Free 支持两个可操作账号：Telegram 和 Meta (Facebook/Instagram) 各最多一个。Basic、Pro、Pro Plus 和 Lifetime 均支持总计最多八个社交账号，其中 Telegram 最多两个。Creator 和 Business 的社交账号总数上限分别为 12 和 20；Meta 和 TikTok 分别为 2 和 4，LinkedIn 分别为 1 和 2。具体连接仍受平台权限限制。符合条件的付费/Lifetime 账号可单独连接 Google Drive；Google 登录不代表 Drive 已授权。电子邮件、桌面浏览器扩展、AI 服务商和模型配置及支持的 MCP 工具取决于套餐、版本及授权。尚未提供公开开发者 API 文档。

### ACFN 如何为您工作？

首次启动时，智能体通过几个问题了解您、您的业务、受众、语气、需求和目标。您通过回答和指导设定优先事项。智能体据此规划工作、协调专业智能体并完成交办的任务。

ACFN 根据您的目标及各平台格式编写创意方案、脚本、帖子、标题和描述，生成文字、图片、音频和视频预告，并准备发布。它分析社交账号表现及受众，审查公开网站的 SEO，帮助提升内容和在线影响力。

- **Instagram**: ACFN 根据品牌和受众准备帖子文字、文案、图片及短视频，发布主页帖子、Reels 和限时动态。按照您的回复规则处理帖子评论和文字私信，也可为选定原帖的评论设置私下回复。
- **Telegram**: 您在 Telegram 的智能私人秘书：通过文字和语音与 TiTil 双向交流，跟进请求、协调任务和预约。连接的机器人在群组和话题中回复，并在频道发布内容。 Telegram 私人秘书 (TiTil) 仅在 Pro Plus、Lifetime、Creator 和 Business 方案提供；Free、Basic 和 Pro 不提供。
- **Smart Support Bot**: ACFN 中的 Smart Support Bot 集成仅限 Creator 和 Business：机器人基于智能销售和客户支持目录回答客户问题。独立的 Smart Support Bot 仍然免费且开源。 [GitHub](https://github.com/Fox-Next/smart-support-bot).
- **MCP / A2A**: MCP 和 A2A 仅适用于 Pro、Pro Plus、Lifetime、Creator 和 Business；Free 和 Basic 不提供这两项功能。
- **YouTube**: ACFN 制定短视频创意、脚本、标题和描述，制作 YouTube Shorts 并发布到已连接频道。它读取并回复视频评论，保持与观众的互动。
- **X (Twitter)**: ACFN 根据目标和语气撰写并发布帖子，读取提及和会话、准备公开回复，并处理已连接账号的私信，帮助维护受众互动。
- **LinkedIn**: ACFN 根据业务、专业领域和目标受众准备专业帖子与描述，并发布到已连接的个人主页或组织页面。它读取并回复组织帖子评论。
- **WhatsApp**: ACFN 处理已连接 WhatsApp Business 号码的客户文字消息，依据您的回复规则、业务知识和产品目录，回答有关服务、商品、价格和库存的问题。回复在客户会话中发送，适当的外发消息使用获批模板。
- **TikTok**: ACFN 为 TikTok 准备创意、脚本、文案和短视频。可按选定隐私设置直接发布，或将视频作为草稿发送到账号供审核，并跟踪发布状态。
- **Facebook**: ACFN 根据内容计划准备并发布 Facebook 主页帖子，读取和回复主页帖子评论与 Messenger 消息，包括相关客户咨询。

[ACFN 如何为您工作？](https://foxnext.online/docs/zh/acfn-overview.html)

[连接与支持的平台](https://foxnext.online/zh/integrations.html)

## 套餐与版本

### 个人方案

| 功能 | Free | Basic | Pro | Pro Plus |
| --- | --- | --- | --- | --- |
| 价格（美元） | $0 | $5/月 / $50/年 | $12/月 / $120/年 | $19/月 / $190/年 |
| 每月 AI 令牌 | [当前额度](https://app.foxnext.online/api/public/pricing) | [当前额度](https://app.foxnext.online/api/public/pricing) | [当前额度](https://app.foxnext.online/api/public/pricing) | [当前额度](https://app.foxnext.online/api/public/pricing) |
| 存储 | 20 MB | 200 MB | 200 MB | 200 MB |
| 连接网站 | 1 | 10 | 10 | 10 |
| 每月 SEO 页面（共享） | 50 | 300 | 600 | 900 |
| 社交账号 | 2 | 8 | 8 | 8 |
| 电子邮件账号 | 0 | 1 | 2 | 3 |
| 每日活动草稿 | 5 | 15 | 30 | 60 |
| 最长视频时长 | 10 秒 | 30 秒 | 40 秒 | 50 秒 |
| 每个工作空间最多两个自定义智能体 | ✗ | ✓ | ✓ | ✓ |
| Windows 客户端免费渲染 | ✓ | ✓ | ✓ | ✓ |
| Telegram 私人秘书 (TiTil) | ✗ | ✗ | ✗ | ✓ |

### 专业方案

| 功能 | Lifetime | Creator | Business |
| --- | --- | --- | --- |
| 价格（美元） | $49 (一次性) | $49/月 / $529/年 | $99/月 / $1,069/年 |
| 每月 AI 令牌 | 自有资源/API | Pro Plus 的 2.5 倍（187,500,000） | Pro Plus 的 5 倍（375,000,000） |
| 存储 | 自有存储（服务器或 Windows；无 Fox Next 云存储） | 500 MB | 500 MB |
| 连接网站 | 10 | 15 | 30 |
| 每月 SEO 页面（共享） | 无共享月度配额（经验证的个人版本） | 2,250 | 4,500 |
| 社交账号 | 8 | 12 | 20 |
| 电子邮件账号 | 3 | 5 | 10 |
| 每日活动草稿 | ∞ | 150 | 300 |
| 最长视频时长 | 60 秒 (自有资源/API) | 60 秒 | 60 秒 |
| 每个工作空间最多两个自定义智能体 | ✓ | ✓ | ✓ |
| Windows 客户端免费渲染 | ✓ | ✓ | ✓ |
| Telegram 私人秘书 (TiTil) | ✓ | ✓ | ✓ |
| 滚动 5 小时额度限制 | 不适用（自有资源） | 无 | 无 |
| Google Drive | 取决于平台授权 | 建议用于大容量媒体文件 | 建议用于大容量媒体文件 |
| Meta 账户 | 1 | 2 | 4 |
| TikTok 账户 | 1 | 2 | 4 |
| LinkedIn 账户 | 1 | 1 | 2 |

年度付款：个人付费方案赠送两个月。Creator 和 Business 年付享 10% 折扣（四舍五入至整数美元）。年度云端订阅每月发放年度配额的 1/12，未用配额可累计顺延 2–3 个月。

[官方公开定价 API](https://app.foxnext.online/api/public/pricing) 是实时价格与托管 AI 令牌额度的唯一权威来源。上方表格是静态文档快照，并非动态 API 响应；若 API 尚无 Creator 或 Business 记录，所列数字为已批准的套餐数值，而非已验证的实时记录。实际可用额度还取决于账号资格和使用时间窗口，以工作空间显示的余额为准。所有套餐的 ACFN 软件支持相同，请求按先到先处理（FIFO）的顺序执行，不提供付费优先权或速度保证。

各套餐明确规定的视频及宣传预告制作时长上限适用于所有渲染方式，包括 API、Windows 本地渲染和任何其他方式。 Free 为长期套餐，非试用。付费 Cloud 套餐受存储配额限制；个人云端方案设有滚动 5 小时额度限制。Creator 和 Business 不受滚动 5 小时限制，但月度配额、套餐与服务商限制仍适用。Free 支持生成最长 10 秒的视频。桌面浏览器扩展和 Android 支持视频生成，无须强制安装 Windows；移动浏览器不支持视频生成。媒体处理取决于套餐、兼容硬件和配置的服务。Lifetime 是授权的个人服务器版本，而非云订阅。用户自行选择购买 AI API 和模型并提供硬件，输出质量和运行成本取决于这些选择。Fox Next 不对第三方 API 的质量、费用、中断或运行负责，相关问题应联系 API 提供商。所有套餐的 ACFN 软件支持相同。下载链接在正式发布获准前保持禁用。

自带 API（BYOK）适用于 Basic、Pro、Pro Plus、Lifetime、Creator 和 Business，Free 不适用。所有付费套餐（包括 Lifetime）均可在每个工作空间配置最多两个自定义智能体，Free 除外；它们仅能访问允许的工具和信息，不继承受保护的核心智能体权限。每批营销活动可请求最多 1000 份草稿，但受每日处理量及实际提供商和套餐限制。

[套餐](https://foxnext.online/zh/plans.html) · [完整图形化套餐比较](https://foxnext.online/zh/plan-comparison.html)

## 架构与安全

托管网络工作空间、Windows 和 Android 客户端以及个人 Linux 服务器均可访问智能体工作空间。智能体使用业务知识、权限、存储和记忆；内容先创建审核，再通过授权渠道交付。重型媒体处理使用已配置的提供商 API 或用户资源，而非托管控制服务器。工作空间相互隔离；凭证应仅在专用设置页面输入，切勿在公开 issue 或聊天中分享。敏感操作需要相应批准或所有者授权流程。Google Drive、社交媒体及商店的操作连接均需独立授权。

[安装与系统兼容性](https://foxnext.online/zh/system-requirements.html) · [架构、安全与技术文档](https://foxnext.online/zh/technical-documentation.html)

## 快速入门

1. 打开官方工作空间并登录，选择相应版本。个人服务器及安装版客户端请遵循官方指南，待下载启用后使用已验证的下载地址。
2. 添加业务信息和可信来源，设置商品目录、价格与库存。
3. 连接实际账号或已验证的商店域名，检查权限；选择智能体、定义任务并审核结果。
4. 创建并审核一份草稿，再选择已授权的发布目标。批量任务前查看套餐配额及存储。

## 真实产品截图

[![ACFN 真实界面 — 仪表板](https://foxnext.online/assets/img/app-v1/dashboard-20261223-en.png)](https://foxnext.online/zh/program-images.html)

[![ACFN 真实界面 — 设置](https://foxnext.online/assets/img/app-v1/settings-20261222-en.png)](https://foxnext.online/zh/program-images.html)

[![ACFN 真实界面 — 会议室](https://foxnext.online/assets/img/app-v1/meeting-20261223-en.png)](https://foxnext.online/zh/program-images.html)

## 官方文档

- [用户指南](https://foxnext.online/docs/zh/)
- [完整图形化套餐比较](https://foxnext.online/zh/plan-comparison.html)
- [连接与支持的平台](https://foxnext.online/zh/integrations.html)
- [安装与系统兼容性](https://foxnext.online/zh/system-requirements.html)
- [架构、安全与技术文档](https://foxnext.online/zh/technical-documentation.html)
- [架构](ARCHITECTURE.md)
- [安全](SECURITY.md)
- [伦理准则](CODE_OF_ETHICS.md)
- [许可证](LICENSE)
