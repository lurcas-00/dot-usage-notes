[阅读目录：认识我、开发方法与更多笔记](https://github.com/lurcas-00/project-experience-notes/blob/main/INDEX.md)

# 我让 Dot 指挥本机 Codex 干活：子代理能跑起来吗？到底会不会耗额度？

> **交流联系：** 志同道合、想深入交流或一起学习实践的朋友，欢迎发邮件至 [1714524961@qq.com](mailto:1714524961@qq.com)，或通过 QQ 1714524961 联系我。

## 先看结论：已经跑通了哪一段？

**原生路线已做过本机实测：Dot 派发任务，本机 Codex 创建线程、调用子代理并返回结果。** 这不等同于“Dot 通过自建 MCP Bridge 控制 Codex”；后者仍未做端到端验证。

**额度与近况（2026-12-19 补充）：** 此前 Dot 派活、本机 Codex 执行的路线会使用 Codex 额度；本次用户观察到额度被消耗，不能将它视作无限额度。具体用量和限制以账户显示与官方规则为准。该路线在本次项目中已停止，当前改由 Dot 协调，不再调用本机 Codex。

**另一条路线也做过窄范围验证：** Dot 通过已连接的 Coding Tools MCP 对测试工作区执行过一次只读 `list_dir`。它是让 Dot 使用本机工具，不是接管已有 Codex 会话。一次成功不代表所有文件操作、命令或长期连接都已验收。

下方 2026-12-16 的调查和“未安装／未验证”描述保留为当时的快照；与后续结果不一致时，以本节实测范围为准。

## 原生路线：从派活到验收

第一步，在支持的桌面环境中连接本机并按界面授权，先确认设备在线、可访问；账户、工作区和功能开放情况可能不同。相关条件见下方 OpenAI 官方资料。

第二步，在 Dot 中说清目标、指定本机和工作目录、允许修改的范围、测试方法，以及不允许的动作。先用小任务验证，再交付真实项目。

第三步，查看本机 Codex 的实际线程：确认任务来自 Dot、目标机器与项目正确；展开子线程核对分工和运行状态。需要权限时按具体操作审阅，不把一次许可当成永久许可。

第四步，收回结果后检查实际文件与差异，运行适合项目的测试，再做独立功能验证。继续修复时在 Dot 中说明复现步骤、期望行为和边界，并核对 Codex 是否收到。

可以这样描述任务：“请在已连接的本机、指定工作目录内完成这个目标。先检查现状，再分工、修改和测试；只改这个项目，不安装依赖、不推送或发布。报告实际改动、测试结果和未完成项。”

## 本机实测证据

合成测试中，Dot 创建了本机 Codex 线程；子线程显示 GPT-6.3 Astra，并返回 17×19=323。界面标签和输出可见；原始运行元数据未由我直接查看。

随后用同一路线新建本地游戏原型。Codex 将开发、测试和审查分工；界面独立观察到三路活动重叠，六个具名分工分批启动，不能据此说六路同时运行。浏览器预览中实际操作过原型；微信真机并未验收。

后续修复请求也从 Dot 进入同一项目的 Codex 线程。任务是否完成，要看实际改动和验证结果，不能只凭“开始工作”或自述。

## MCP 路线：本地工具，不是 Codex 桥

Coding Tools MCP 的思路是本地服务、受控工作区、OAuth 和 HTTPS 隧道，再在 ChatGPT 中连接自定义应用并调用工具。先从空测试工作区和只读操作开始；项目的 safe 模式仍可能允许文件修改和受审查命令，macOS 上不是完整系统沙箱。不要公开口令、令牌、私有地址或本机路径。

本机曾重注册 OAuth 客户端，连接后一次 `list_dir` 返回空目录。该项目的动态客户端注册存于进程内，服务重启可能要求重新注册；这不是对持久稳定性或远程执行能力的验收。项目文档与原文链接保留在下方。

## 经常混淆的三件事

原生 Dot → Codex、Dot → Coding Tools MCP 和自建 Dot → Codex MCP Bridge 是三条不同路径，不能用其中一条的成功替另一条背书。

子代理“已启动”不等于完成，更不等于同时并行；模型标签、结果、文件和测试应分别核对。

套餐、功能开放和权限以当前账户及官方说明为准；本次实验没有证明免费、无限额度，也没有证明任意环境都可复现。

## 早期调查与桥接快照（2026-12-16）


探索原生本机连接与 MCP Bridge：梳理 X 上的方法，对照官方资料，记录实测进展与额度核查。

**当前进度（2026-12-16）：** 桥接草稿已通过 4 项离线模拟和隔离客户端的锁定态 MCP stdio 测试；尚未验证 Dot 调用该服务、真实 Codex 或子代理，也未证实免费或独立额度。以下区分官方说明、第三方自述与本机观察，持续更新。

## 桥接实测（阶段性）

- 在隔离副本中，4 项离线模拟通过：锁定、拒绝不可信输入、关联与限制，以及失败时关闭执行。没有调用真实 Codex。
- 使用 Python 3.13 和 MCP Python SDK 2.3.0 做本机锁定态 stdio 测试。首次因 SDK 隐藏普通异常详情而未通过；仅将明确的锁定拒绝改为 ToolError 后复测，输出 `PASS initialize -> tools/list [codex_check] -> tools/call [Bridge locked]`，退出码为 0。
- 测试通过本地子进程通信，未监听网络、未创建凭证或持久 MCP 配置。这只验证隔离客户端与锁定服务的交互，不等于 Dot 已调用该工具或 Codex 子代理已执行，也不能据此推断费用。

## 调查记录

调查日期：2026-12-16。先查 X 上的使用经验，再以官方资料核对。X 帖是作者的经历或演示，不代表当前账号和设备一定可用。

## 适合交给小芽的事
- 长期跟进：监测账单、房源或项目进度变化，整理结果并提醒；周期任务有频率和延迟限制，不能假定实时监控 X。
- 项目协调：汇总承诺与待办、发现可能阻碍发布的问题、准备后续跟进材料；实际效果取决于连接的数据与授权。
- 编程协作：让小芽发起或管理 Codex 任务、收回结果；连接本地电脑后，可在获准范围内使用本地文件和工具。执行前明确任务、机器和权限。
- 日常工作：使用已连接的邮件、日历或文件识别变化与冲突，准备草稿；对外发送或交易仍应由用户明确授权。

## X 上的桌面 Codex 线索
- @runes_leo 称其 Dot 能读取、创建和续接 Codex Cloud 与 Local 任务并接回结果；普通 Chat 的原对话在其测试中不能直接接收指令。https://x.com/runes_leo/status/2125785362429510094
- @WesRoth 介绍：从桌面 App 连接各台电脑，再告诉 Dot 在哪台机器运行任务；帖子未给出具体设置步骤。https://x.com/WesRoth/status/211995969177563388
- @gabrielchua 演示通过手机和 Dot 发起 Codex Cloud 任务，并用 computer use 在 Mac 复现 bug；这不单独证明可续接已有本地线程。https://x.com/gabrielchua/status/2125476177062355115
- @yeemio 提出只读审计：不修改文件、不点击、不新建任务，按本地窗口、仓库、浏览器、已有线程和额度分层要求可观察证据；其自述在 Mac 拉取了 3 个本地 Codex 线程，云 Work 状态不可读。https://x.com/yeemio/status/2129636873564004388
- @44Exploration 报告 Dot 连接 Mac 后列出或读取 Codex 桌面任务报错；故障报告说明能力可能受环境影响。https://x.com/44Exploration/status/2130914691417333765
- @testingcatalog 描述开发中的 Codex CLI Alpha 功能：从本地 CLI 用 /dot 打开主 Dot。它是从 CLI 访问 Dot 的另一方向，不等于 Dot 控制桌面已有线程；未在本机启用。https://x.com/testingcatalog/status/2130680085208289385

## 核对与边界
- OpenAI 文档称，启用本地电脑访问后，Dot 可创建本地 Work 或 Codex 线程并控制已有本地 Codex 线程。该企业文档注明可用性取决于工作区和 rollout；本次尚未验证本机已有线程的接续。https://learn.chatgpt.com/docs/enterprise/cloud-local-access
- Dot 启动的 Codex/ChatGPT Work 线程计入既有用量并按适用费率计费，不能据第三方“免费无限”说法推断不扣额度。https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/
- Scheduled Tasks 官方 FAQ：符合条件的付费计划周期任务最频繁每小时，且可能延迟；事件触发仅适用支持的事件。https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt

## 本次简单测试
18 × 23 = 414，结果正确。小芽自述委派 A、B 并一度同时显示运行中，但无法提供可独立查看的运行记录、查询时间戳或各自起止时间；后台实际模型与并行性尚不能独立验证。

后续：先确认桌面 App 的连接入口和权限，再用无副作用、只读任务验证指定的现有 Codex 线程；保留可观察证据，报告受阻项。

## 补充：ChatGPT + MCP 本地编码方案
- X 用户 @tiantangyes 描述用 Dot/ChatGPT 通过自定义 MCP 调用本机 Coding Tools MCP，再经 Cloudflare 隧道和 OAuth 连接。它能对指定项目读写、运行命令及测试；作者称 Codex 周额度归零时仍可用。这是作者自述，不是调用或接管现有桌面 Codex 会话。https://x.com/tiantangyes/status/2132521884214522186
- 项目仓库存在且开源（Apache-2.0）：https://github.com/xyTom/coding-tools-mcp 。README 自述支持工作区限制和分级权限；开源与活跃度不等于安全审计，本机未安装或验证。
- OpenAI 文档确认 ChatGPT 可在对话中连接自定义 MCP 服务器并使用工具；具体可用性取决于账户和工作区权限。https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt
- 文章要求 ChatGPT 订阅和域名，不能由此推断免费无限。作者关于额度的观察未在本机复现；若 Dot 启动原生 Codex 任务，官方说明仍计入适用套餐额度。

## 补充：Dot 到 Codex 的 MCP Bridge
- 12 月 13 日后续帖：https://x.com/chen_toms613/status/2131954298498273693 。帖子提供的是让智能体生成本地 MCP 服务的提示词，不是现成的 Bridge 项目或可复验的配置；是否能由 Dot 直接调用 Codex 子代理并取回结果仍待验证。
- 12 月 16 日一位用户自述桥接和自动测试已完成，但 Dot 直接调用子代理并取回结果仍未完成：https://x.com/TheOnlyhxvn/status/2133170625925820427 。该报告未展示可复核的实现或额度证据。
- 其他帖子关于“不扣额度”的说法缺少可复验的账单对比；不能据此认定免费或无限。当前账户的使用情况页面写明 ChatGPT 和 Codex 功能共用套餐额度。
- 本机状态：隔离副本已通过 4 项离线模拟和锁定态 MCP stdio 测试；尚未配置持久 MCP 连接或完成 Dot → Codex 端到端测试。详见上方“桥接实测”。

## 补充：原生连接与桥接线索
- 原生路径：OpenAI 开发者帖称 Dot 可借助 Codex 构建、测试并交回 PR，也可连接电脑处理本地文件和代码。https://x.com/OpenAIDevs/status/2104989680987238814
- 企业文档称，启用本地电脑访问后，Dot 可创建本地 Work/Codex 线程并控制已有本地 Codex 线程；适用范围取决于工作区和功能开放情况。https://learn.chatgpt.com/docs/enterprise/cloud-local-access
- 本机观察：小芽设备页最初显示此电脑无访问权限；用户授权后显示已允许访问。小芽刷新后报告电脑在线，但此次尚未接入本机或验证已有 Codex 线程。设备授权不等于 MCP Bridge 已连接。
- @yeemio 的只读审计帖自述在 macOS 拉出最近三个本地 Codex 线程；是个人报告，不是本机验证。https://x.com/yeemio/status/2129636873564004388
- @runes_leo 自述 Dot 能读取、创建、续接 Codex Cloud 和 Local 任务；@gabrielchua 的演示是 Cloud 任务配合 Mac computer use，不能单独证明续接已有本地线程。https://x.com/runes_leo/status/2125785362429510094  https://x.com/gabrielchua/status/2125476177062355115
- @testingcatalog 介绍 Codex CLI 内的 /dot 入口，这是从 CLI 打开 Dot 的另一方向，不等于 Dot 直接控制桌面 Codex。该功能未在本机配置或验证。https://x.com/testingcatalog/status/2130680085208289385
- @Lovislexus 提议添加 MCP Bridge 并委派 Astra 子代理，但未给出具体 Bridge 项目、配置或可复核的额度数据。https://x.com/Lovislexus/status/2131886564846477582
- @chen_toms613 的早期帖及评论同样缺少启动命令或地址；评论明确询问如何添加 Bridge。12 月 13 日后续则提供生成服务的提示词，而非现成可复验的实现。https://x.com/chen_toms613/status/2131609820667199912
- 桌面 ChatGPT 的“插件 → MCP 服务器”提供自定义 MCP 表单，可填 STDIO 启动命令/参数或流式 HTTP 地址；这只是配置入口，不能证明 Dot 可直接调用指定工具，也不是一键桥接。
- 本次准备与测试：Codex 根据后续帖在隔离目录编写源码、测试和说明并核查公开接口；离线模拟及锁定态 stdio 测试结果见上方。尚未证明 Dot 到子代理的端到端调用或真实 Codex 执行；请求特定模型不等于实际使用该模型。
- 额度：官方文章称 Dot 启动的 Codex/Work 线程计入套餐额度；当前设置页面也称 ChatGPT 与 Codex 功能共用额度。第三方“不扣常规额度/免费无限”说法尚无可复核的账单对比，不应视为结论。
- Codex 此次尝试打开 12 月 13 日 X 链接时未能读取正文，改以人工补充的内容核对。这只说明本次读取失败。


## 一起学习和交流

如果你也想学习或实践，欢迎[关注我的 GitHub](https://github.com/lurcas-00)，到[仓库的 Issues](https://github.com/lurcas-00/dot-usage-notes/issues)留言交流；想加入交流群也可以留言告诉我。需要进一步的实操指导，也欢迎联系，具体安排和费用另议。

如果这篇记录对你有帮助，欢迎给[仓库](https://github.com/lurcas-00/dot-usage-notes)点个 Star，关注后续更新。

