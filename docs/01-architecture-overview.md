# Claude Code 整体架构概览

## 项目性质

Claude Code 是 Anthropic 官方开发的 CLI 工具，本质上是一个**在终端中运行的 AI 编码 Agent**，通过调用 Anthropic API（或兼容端点）来完成编程任务。源码使用 TypeScript 编写，用 Bun 打包成单一 `cli.js` 可执行文件。

## 目录结构

```
source/src/
├── assistant/          # Session history（OAuth 会话）
├── bootstrap/          # 全局启动状态（state.ts）
├── bridge/             # Desktop app ↔ CLI 桥接层
├── buddy/              # "Buddy" 模式（配对编程）
├── cli/                # CLI 入口、参数解析、transport 层
├── commands/           # /slash 命令处理器（/compact、/clear 等）
├── constants/          # 核心常量：prompts.ts、systemPromptSections.ts
├── context/            # 通知、系统上下文
├── entrypoints/        # SDK 入口点（Agent SDK）
├── hooks/              # canUseTool 等 hook 逻辑
├── ink/                # 终端 UI（基于 Ink/React）
├── memdir/             # Memory 目录系统（auto/team/agent）
├── services/
│   ├── analytics/      # GrowthBook feature flags、事件上报
│   ├── api/            # Claude API 封装（claude.ts、errors.ts）
│   ├── compact/        # 上下文压缩服务
│   ├── mcp/            # MCP 服务器集成
│   └── tokenEstimation.ts  # Token 估算
├── setup.ts            # 初始化入口
├── state/              # AppState（React 状态树）
├── tasks/              # Task 系统（进度跟踪）
├── Tool.ts             # Tool 接口定义（整个系统的核心类型）
├── tools/              # 所有工具实现
│   ├── AgentTool/      # 子 Agent 工具
│   ├── BashTool/       # Shell 命令
│   ├── FileEditTool/   # 文件编辑
│   ├── FileReadTool/   # 文件读取
│   ├── ToolSearchTool/ # 工具懒加载搜索
│   └── ...
├── types/              # 类型定义（message.ts、permissions.ts 等）
├── utils/              # 工具函数（api.ts、messages.ts、context.ts 等）
└── vim/                # Vim 模式支持
```

## 核心模块关系

```
┌─────────────────────────────────────────────────────────┐
│                       CLI Entry                          │
│              (cli/handlers, cli/transports)              │
└────────────────────────┬────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────┐
│                    Query Engine                          │
│         (services/api/claude.ts → query loop)            │
│                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │ System Prompt│  │  Messages    │  │   Tools       │  │
│  │  Assembly    │  │  (history)   │  │  (deferred)   │  │
│  └──────────────┘  └──────────────┘  └───────────────┘  │
└────────────────────────┬────────────────────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
┌───────▼──────┐ ┌───────▼──────┐ ┌──────▼──────┐
│  AutoCompact │ │  MicroCompact│ │  ToolSearch │
│  (full conv  │ │  (tool result│ │  (lazy load)│
│   summary)   │ │   clearing)  │ │             │
└──────────────┘ └──────────────┘ └─────────────┘
```

## 核心数据流：一次用户输入

1. **用户输入** → CLI 接收，包装成 `UserMessage`
2. **上下文准备**
   - 读取 CLAUDE.md 文件（memory files）
   - 构建 System Prompt（静态段 + 动态段）
   - 检查 deferred tools（ToolSearch）
3. **MicroCompact**：在发送 API 前，清除过期的工具结果
4. **AutoCompact 检查**：若 token 超过阈值，先执行完整压缩
5. **API 调用**（`claude.ts:queryModelWithStreaming`）
   - 带 `cache_control` 的系统提示
   - 工具定义（部分 deferred）
   - 消息历史
6. **流式响应处理**：解析 tool_use、文本块、thinking 块
7. **工具执行**：调用对应 Tool 的 `call()` 方法
8. **权限检查**：`checkPermissions()` → 用户确认（如需）
9. **结果返回** → 追加到消息历史，进入下一轮

## 关键类型：ToolUseContext

`ToolUseContext`（`Tool.ts`）是贯穿整个系统的**上下文对象**，包含：

```typescript
type ToolUseContext = {
  options: {
    commands: Command[]
    mainLoopModel: string
    tools: Tools
    mcpClients: MCPServerConnection[]
    agentDefinitions: AgentDefinitionsResult
    customSystemPrompt?: string
    appendSystemPrompt?: string
    // ...
  }
  messages: Message[]           // 当前会话消息历史
  abortController: AbortController
  readFileState: FileStateCache  // 已读文件缓存
  getAppState(): AppState
  setAppState(f): void
  // Compact 进度回调
  onCompactProgress?: (event: CompactProgressEvent) => void
  // 子 Agent 标识
  agentId?: AgentId
  agentType?: string
  // 内容替换状态（工具结果预算）
  contentReplacementState?: ContentReplacementState
  // 父级渲染好的系统提示（fork agent cache 共享用）
  renderedSystemPrompt?: SystemPrompt
  // ...
}
```

这个对象会在整个工具调用链中传递，是连接 Query Engine、Tool、Compact 服务等所有子系统的桥梁。

## Feature Flag 系统

Claude Code 使用 GrowthBook 作为 Feature Flag 系统，有两种查询方式：

```typescript
// 实时查询（可能阻塞）
getFeatureValue('feature_name', defaultValue)

// 缓存查询（非阻塞，可能略有延迟）
getFeatureValue_CACHED_MAY_BE_STALE('feature_name', defaultValue)
```

同时使用 Bun 的 `feature()` 编译时宏进行**死代码消除（DCE）**：

```typescript
// 这段代码在外部构建中会被完全删除
if (feature('ANT_ONLY_FEATURE')) {
  // ant 内部功能
}
```

这使得 ant 内部版本和外部发布版本可以共享同一份源码，但产出不同的 bundle。

## 构建特性

- **单文件打包**：整个项目打包为 13MB 的 `cli.js`
- **Source Map**：57MB 的 `cli.js.map` 包含所有原始 TypeScript 源码
- **Bun 特有 API**：`feature('FLAG')` 编译时宏、`bun:bundle` 导入
- **无法从源码重建**：缺少 build config、package.json（含几百个 dev deps）、tsconfig
