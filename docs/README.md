# Claude Code 源码深度解析文档

本文档集合基于 `@anthropic-ai/claude-code@2.1.88` 的源码（从 npm 包的 source map 中提取），对 Claude Code 的核心机制进行深度讲解。

## 文档目录

| 文档 | 内容摘要 |
|------|----------|
| [01-architecture-overview.md](./01-architecture-overview.md) | 整体架构：目录结构、核心模块、数据流 |
| [02-system-prompt-assembly.md](./02-system-prompt-assembly.md) | System Prompt 的拼凑机制：静态/动态分区、缓存策略、Section 注册 |
| [03-context-compression.md](./03-context-compression.md) | 上下文压缩：AutoCompact、MicroCompact、Compact Prompt 设计 |
| [04-tool-lazy-loading.md](./04-tool-lazy-loading.md) | Tool 的懒加载（Deferred Tools）：ToolSearch 机制、defer_loading 协议 |
| [05-memory-system.md](./05-memory-system.md) | 多层 Memory 系统：CLAUDE.md、auto memory、team memory、Agent memory |
| [06-tool-architecture.md](./06-tool-architecture.md) | Tool 架构：Tool 接口设计、buildTool、权限系统、并发安全 |
| [07-prompt-caching.md](./07-prompt-caching.md) | Prompt Cache 机制：全局 cache scope、动态边界标记、cache break 检测 |
| [08-context-window-management.md](./08-context-window-management.md) | Context Window 管理：Token 计数、上下文分析、阈值决策 |
| [09-agent-subagent-system.md](./09-agent-subagent-system.md) | Agent 与 Subagent 系统：Fork Subagent、并发控制、上下文隔离 |
| [10-mcp-integration.md](./10-mcp-integration.md) | MCP 集成：MCP 服务器连接、工具注册、资源管理 |
| [11-claudemd-loading.md](./11-claudemd-loading.md) | CLAUDE.md 加载机制：层级加载、@include 指令、nested_memory 注入 |
| [12-hooks-system.md](./12-hooks-system.md) | Hooks 系统：PreToolUse/PostToolUse、权限 Hook、异步 Hook |
| [13-attachments-and-context-injection.md](./13-attachments-and-context-injection.md) | Attachments 与上下文注入：附件类型、归一化、去重机制 |
| [14-permissions-security.md](./14-permissions-security.md) | 权限与安全：PermissionMode、YOLO 分类器、计划模式 |
| [15-message-types.md](./15-message-types.md) | 消息类型系统：Message 联合类型、SystemMessage、流式事件 |
| [16-feature-flags-analytics.md](./16-feature-flags-analytics.md) | Feature Flags 与 Analytics：GrowthBook、Bun 编译时 DCE、BQ 数据驱动 |

## 源码版本

- 版本：`@anthropic-ai/claude-code@2.1.88`
- 源码提取方式：从 `cli.js.map` source map 中提取（见 README.md）
- 主要语言：TypeScript / TSX
- 构建工具：Bun bundler

## 快速索引

### 关键文件路径

```
source/src/
├── constants/
│   ├── prompts.ts          # System Prompt 核心构建逻辑
│   └── systemPromptSections.ts  # Section 注册与缓存
├── services/compact/
│   ├── autoCompact.ts      # 自动压缩触发逻辑
│   ├── compact.ts          # 压缩核心实现
│   ├── microCompact.ts     # 微压缩（Tool Result 清除）
│   └── prompt.ts           # 压缩用的 Prompt 模板
├── utils/
│   ├── context.ts          # Context Window 大小管理
│   ├── analyzeContext.ts   # Context 使用量分析
│   ├── toolSearch.ts       # Tool 懒加载逻辑
│   ├── api.ts              # API 调用层（工具 schema、cache_control）
│   └── messages.ts         # 消息类型定义与处理
├── memdir/
│   └── memdir.ts           # Memory 系统核心
├── Tool.ts                 # Tool 接口定义
└── tools/
    └── ToolSearchTool/     # ToolSearch 工具实现
```
