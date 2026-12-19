[阅读目录：认识我、开发方法与更多笔记](https://github.com/lurcas-00/project-experience-notes/blob/main/INDEX.md)

# Dot 实测笔记：两条路线

这里整理了在 Mac 上探索 Dot 协作的两种方法。两篇文章分别记录操作、问题与验证范围；先看区别，再按需要进入正文。

## 路线一：Dot 派活，本机 Codex 执行

Dot 通过原生本机连接发起任务，本机 Codex 创建线程、分工并返回结果。本次使用中，用户观察到 Codex 额度被消耗；具体用量与限制以账户和官方规则为准。这条路线在本次项目中已停止。

[阅读：Dot × Codex 实测笔记](dot-codex-field-notes.md)

## 路线二：Dot 协调，MCP 提供本地工具

Dot 通过已连接的 MCP 使用受控工作区中的工具，并协调任务；本次方案不再调用本机 Codex。工具调用、子代理分工与最终产物需要分别核验，当前方案的额度归因尚未独立回读，不能据此承诺免费或无限。

[阅读：Dot、MCP 与多代理实践](dot-mcp-multi-agent-field-notes.md)

## 别把两条路线混为一谈

原生 Dot → Codex 不等于 Dot → Coding Tools MCP；后者是本地工具连接，不是接管已有 Codex 会话。曾探索的自建 Dot → Codex MCP Bridge 仅有阶段性离线与锁定态测试，尚未验证端到端派活。
