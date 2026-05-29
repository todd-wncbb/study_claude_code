# Agent 与 Subagent 系统

Claude Code 有一套完整的**多 Agent 协作系统**，允许主线程 Agent 派生子 Agent 来并行处理独立任务，同时提供隔离、上下文管理和权限冒泡等机制。

核心文件：
- `source/src/tools/AgentTool/runAgent.ts` — Subagent 执行
- `source/src/tools/AgentTool/forkSubagent.ts` — Fork 模式
- `source/src/tools/AgentTool/loadAgentsDir.ts` — Agent 定义加载
- `source/src/utils/forkedAgent.ts` — 通用 fork 工具

## Agent 类型体系

```typescript
type AgentDefinition = {
  agentType: string          // 类型标识（如 "Explore", "code-reviewer"）
  whenToUse: string          // 描述何时使用（用于模型理解）
  tools: string[] | ['*']   // 允许的工具列表，'*' 表示全部
  maxTurns: number           // 最大轮次
  model: string | 'inherit'  // 使用的模型，'inherit' 继承父 Agent
  permissionMode: string     // 权限模式
  source: 'built-in' | 'project' | 'user' | 'plugin'
  // ...
}
```

### 内置 Agent

Claude Code 内置了几个特殊 Agent，来自 `tools/AgentTool/built-in/` 目录：

| Agent | 用途 |
|-------|------|
| Explore | 快速代码库探索（只读工具） |
| Plan | 软件架构规划 |
| code-reviewer | 代码审查 |
| general-purpose | 通用多步骤任务 |
| fork（实验性） | 后台并行执行（继承完整上下文） |

### 自定义 Agent

用户可以在 `.claude/agents/` 目录下定义自定义 Agent（markdown 文件，YAML frontmatter）：

```markdown
---
agentType: my-custom-agent
whenToUse: Use for specialized tasks in my domain
tools:
  - Bash
  - Read
  - Write
model: claude-haiku-4-5-20251001  # 使用更便宜的模型
maxTurns: 20
---

You are a specialized agent for...
```

## 标准 Subagent 执行流程

`runAgent()` 是所有 Subagent 的核心执行函数：

```typescript
// 简化的 runAgent 流程
async function runAgent(
  args: AgentToolInput,
  context: ToolUseContext,
  // ...
) {
  // 1. 创建子 Agent 上下文（隔离的 messages、设置）
  const subagentContext = createSubagentContext(context, agentId)
  
  // 2. 构建子 Agent 的系统提示
  const systemPrompt = await buildAgentSystemPrompt(agentDefinition, ...)
  
  // 3. 初始化子 Agent 专属的 MCP 服务器（如有）
  const { clients, tools } = await initializeAgentMcpServers(agentDefinition, ...)
  
  // 4. 执行子 Agent 的 query 循环
  for await (const event of query(subagentContext, systemPrompt, tools, ...)) {
    // 流式传递进度给父 Agent
    onProgress?.({ toolUseID, data: event })
  }
  
  // 5. 清理（MCP 连接、shell tasks、transcripts）
  await cleanup()
}
```

### createSubagentContext()

子 Agent 上下文与父 Agent 的关键区别：

```typescript
// forkedAgent.ts
export function createSubagentContext(
  parentContext: ToolUseContext,
  agentId: AgentId,
): ToolUseContext {
  return {
    ...parentContext,
    
    // 子 Agent 有独立的消息历史（从空开始）
    messages: [],
    
    // setAppState 是 no-op（子 Agent 不影响父 Agent 的 UI 状态）
    setAppState: (_f) => {},
    
    // 但 setAppStateForTasks 仍然指向根状态（后台任务可以跨层注册）
    setAppStateForTasks: parentContext.setAppStateForTasks ?? parentContext.setAppState,
    
    // 新的子 Agent ID
    agentId,
    
    // 工具结果预算状态（可以继承父 Agent 的，用于 cache 共享）
    contentReplacementState: cloneContentReplacementState(parentContext.contentReplacementState),
    
    // 文件读取缓存（独立副本）
    readFileState: cloneFileStateCache(parentContext.readFileState),
  }
}
```

**关键设计**：`setAppState` 变成 no-op，防止子 Agent 意外修改父 Agent 的 UI 状态。但 `setAppStateForTasks` 仍然有效，允许后台基础设施（定时任务、session hooks）在任意层级注册。

## Fork Subagent（实验性）

Fork 模式是更激进的 Subagent 形式：子 Agent 继承父 Agent 的**完整对话历史**，共享 Prompt Cache。

### 启用条件

```typescript
export function isForkSubagentEnabled(): boolean {
  if (feature('FORK_SUBAGENT')) {
    if (isCoordinatorMode()) return false  // 与 Coordinator 互斥
    if (getIsNonInteractiveSession()) return false  // 非交互模式不支持
    return true
  }
  return false
}
```

### Fork 的 Cache 共享机制

Fork 子 Agent 的核心价值在于**共享父 Agent 的 Prompt Cache**。这要求所有 Fork 子 Agent 的 API 请求前缀完全相同（字节级一致）：

```typescript
// 构建 Fork 子 Agent 的消息历史
function buildForkMessages(parentMessages: Message[], forkDirective: string) {
  // 1. 完全复制父 Agent 的消息历史
  // 2. 所有 tool_result 替换为相同的占位符（保证字节一致）
  // 3. 最后追加 Fork 指令消息
  
  const messages = parentMessages.map(msg => {
    if (msg.type === 'user') {
      return {
        ...msg,
        content: msg.content.map(block => {
          if (block.type === 'tool_result') {
            // 统一替换，确保所有 Fork 子 Agent 前缀相同
            return { ...block, content: FORK_PLACEHOLDER_RESULT }
          }
          return block
        })
      }
    }
    return msg  // assistant 消息完整保留（包括 tool_use、thinking、text）
  })
  
  // 追加 Fork 指令
  messages.push(createUserMessage(`<${FORK_BOILERPLATE_TAG}>\n${forkDirective}`))
  
  return messages
}
```

**为什么 assistant 消息完整保留但 user 的 tool_result 被替换？**

因为 Prompt Cache 是按前缀缓存的：
- assistant 消息中的 tool_use、thinking、text 是 Cache 前缀的一部分
- tool_result 通常内容很大且变化快，如果保留实际内容，不同时间点 Fork 的子 Agent 会有不同前缀

### 防止递归 Fork

```typescript
export function isInForkChild(messages: MessageType[]): boolean {
  return messages.some(m => {
    // 检测 Fork 注入的标记
    return m.message.content.some(
      block => block.type === 'text' && block.text.includes(`<${FORK_BOILERPLATE_TAG}>`)
    )
  })
}
```

Fork 子 Agent 不允许再次 Fork（避免无限递归）。

## Agent 的 MCP 服务器

每个 Agent 可以在 frontmatter 中定义专属 MCP 服务器：

```typescript
async function initializeAgentMcpServers(agentDefinition, parentClients) {
  // 1. 继承父 Agent 的所有 MCP 客户端
  let clients = [...parentClients]
  
  // 2. 连接 Agent 专属的 MCP 服务器（在 frontmatter 中定义）
  if (agentDefinition.mcpServers) {
    for (const serverConfig of agentDefinition.mcpServers) {
      const client = await connectToServer(serverConfig)
      clients.push(client)
    }
  }
  
  // 3. 获取所有工具
  const tools = await fetchToolsForClient(clients)
  
  return {
    clients,
    tools,
    cleanup: () => disconnectAgentMcpServers(agentDefinition, parentClients, clients)
  }
}
```

Agent 退出时，专属 MCP 服务器会被关闭，只保留父级继承来的连接。

## 权限冒泡（Permission Bubbling）

```typescript
type AgentDefinition = {
  permissionMode: 'bubble' | 'default' | 'bypassPermissions' | ...
}
```

当 `permissionMode: 'bubble'` 时，子 Agent 的权限请求会"冒泡"到父 Agent（主线程），在父终端显示确认对话框：

```typescript
// 权限冒泡实现
if (agentDefinition.permissionMode === 'bubble') {
  // 子 Agent 没有自己的 UI，权限请求通过 bridge 传递给父
  context.handlePermission = parentContext.handlePermission
}
```

这允许用户在主终端统一处理所有权限请求，而不是每个子 Agent 打开自己的对话框。

## Agent 工具过滤

```typescript
// resolveAgentTools()
async function resolveAgentTools(agentDefinition, parentTools) {
  if (agentDefinition.tools.includes('*')) {
    return parentTools  // 使用所有父工具
  }
  
  // 只保留 frontmatter 中指定的工具
  return parentTools.filter(tool => 
    agentDefinition.tools.some(name => toolMatchesName(tool, name))
  )
}
```

工具过滤在 Agent 启动时发生一次，之后 Agent 只能访问过滤后的工具集。

## 并发控制

Claude Code 默认支持多个工具并行执行（当 `isConcurrencySafe: true` 时）。但 Agent 本身是单线程的——一个 Agent 工具调用一个子 Agent，该子 Agent 串行执行其任务循环。

通过 AgentTool 并发调用多个子 Agent 实现并行：

```typescript
// 在 Agent 的响应中，模型可以同时发起多个 AgentTool 调用：
{
  tool_use: [
    { name: "Agent", input: { prompt: "Task A", subagent_type: "Explore" } },
    { name: "Agent", input: { prompt: "Task B", subagent_type: "Explore" } },
    { name: "Agent", input: { prompt: "Task C", subagent_type: "Explore" } },
  ]
}
```

当多个 AgentTool 调用都是 `isConcurrencySafe: false` 时，它们会被串行化。但通常 AgentTool 标记为可并发（因为子 Agent 有独立上下文）。

## Session 隔离

每个子 Agent 有独立的 Session ID（`agentId`），用于：

1. **Transcript 隔离**：`setAgentTranscriptSubdir(agentId)` 将子 Agent 的日志写到独立子目录
2. **Hook 区分**：`context.agentId` 让 hooks 能区分主线程和子 Agent 的调用
3. **Shell Task 清理**：`killShellTasksForAgent(agentId)` 按 Agent 清理遗留进程

```typescript
// sessionStorage.ts
export function setAgentTranscriptSubdir(agentId: AgentId): void {
  // 子 Agent 的 transcript 写到 sessions/{sessionId}/agents/{agentId}/
  currentTranscriptSubdir = `agents/${agentId}`
}
```

## Agent 元数据记录

每个子 Agent 启动时记录元数据，方便调试和分析：

```typescript
await writeAgentMetadata(agentId, {
  agentType: agentDefinition.agentType,
  parentAgentId: context.agentId,
  startTime: new Date().toISOString(),
  model: resolvedModel,
  // ...
})
```
