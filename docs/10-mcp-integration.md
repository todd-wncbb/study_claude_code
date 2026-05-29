# MCP（Model Context Protocol）集成

Claude Code 通过 MCP 协议与外部工具服务器交互，实现无限扩展的工具能力。

核心文件：
- `source/src/services/mcp/client.ts` — MCP 客户端
- `source/src/services/mcp/types.ts` — MCP 类型定义
- `source/src/services/mcp/config.ts` — MCP 配置

## MCP 服务器连接状态

```typescript
type MCPServerConnection =
  | ConnectedMCPServer    // 已连接
  | PendingMCPServer      // 连接中
  | ErroredMCPServer      // 连接失败
  | DisabledMCPServer     // 已禁用

type ConnectedMCPServer = {
  type: 'connected'
  name: string
  client: Client              // MCP SDK 客户端
  tools: Tool[]               // 服务器提供的工具列表
  resources?: ServerResource[] // 服务器提供的资源
  instructions?: string        // 服务器提供的使用说明（注入系统提示）
}
```

## MCP 工具命名规则

MCP 工具有两种命名模式：

```typescript
// 默认：带服务器名前缀（避免工具名冲突）
// 格式：mcp__{serverName}__{toolName}
// 例：mcp__github__create_issue

// 无前缀模式（CLAUDE_AGENT_SDK_MCP_NO_PREFIX=true）
// 格式：{toolName}
// 例：create_issue
```

```typescript
// 无论哪种命名，mcpInfo 始终保留原始名称
type Tool = {
  mcpInfo?: {
    serverName: string   // "github"
    toolName: string     // "create_issue"
  }
}
```

## MCP 服务器指令注入

当 MCP 服务器提供 `instructions` 时，自动注入到系统提示：

```typescript
// prompts.ts
function getMcpInstructions(mcpClients: MCPServerConnection[]): string | null {
  const clientsWithInstructions = mcpClients
    .filter(c => c.type === 'connected')
    .filter(c => c.instructions)
  
  if (clientsWithInstructions.length === 0) return null
  
  const instructionBlocks = clientsWithInstructions
    .map(client => `## ${client.name}\n${client.instructions}`)
    .join('\n\n')
  
  return `# MCP Server Instructions\n\n${instructionBlocks}`
}
```

这个 Section 被标记为 `DANGEROUS_uncached`，因为 MCP 服务器可能在会话中途连接：

```typescript
DANGEROUS_uncachedSystemPromptSection(
  'mcp_instructions',
  () => getMcpInstructionsSection(mcpClients),
  'MCP servers connect/disconnect between turns',
)
```

## MCP Instructions Delta（增量模式）

为了避免 MCP 指令每次都破坏 Prompt Cache，引入了增量模式：

```typescript
// 当 isMcpInstructionsDeltaEnabled() 返回 true 时：
// 1. 系统提示中不包含 mcp_instructions
// 2. 通过 Attachment 消息增量通知模型 MCP 服务器变化
```

`getMcpInstructionsDeltaAttachment()` 生成 attachment 消息，内容格式类似：

```
New MCP server connected: github
Instructions: Use create_issue to create GitHub issues...

Previous MCP server disconnected: slack
```

这样只有发生变化时才注入新内容，避免完整的 MCP 指令块每次都出现在上下文中。

## MCP Resources

除了工具，MCP 服务器还可以提供**资源**（文件、数据库记录等）：

```typescript
type ServerResource = {
  uri: string           // 资源 URI（如 "file:///path/to/file"）
  name: string
  description?: string
  mimeType?: string
}
```

资源在 `ToolUseContext.options.mcpResources` 中维护，按服务器名索引：

```typescript
mcpResources: Record<string, ServerResource[]>
```

## 作用域 MCP 配置

Agent frontmatter 可以指定专属 MCP 服务器：

```yaml
# .claude/agents/my-agent.md
---
agentType: my-agent
mcpServers:
  - name: my-internal-server
    command: /path/to/server
    args: []
---
```

```typescript
type ScopedMcpServerConfig = {
  name: string
  command?: string       // stdio 模式：可执行文件路径
  args?: string[]
  env?: Record<string, string>
  url?: string           // SSE/WebSocket 模式：服务器 URL
  type?: 'stdio' | 'sse' | 'websocket'
}
```

## alwaysLoad 标记

对于关键 MCP 工具，可以通过 `_meta` 字段设置 `alwaysLoad: true`，绕过懒加载：

```typescript
// MCP 服务器在工具定义中设置：
{
  name: "critical_tool",
  description: "...",
  inputSchema: { ... },
  _meta: {
    "anthropic/alwaysLoad": true  // 始终立即加载
  }
}
```

这对于模型第一轮就必须知道的工具特别重要（如文件系统导航工具）。

## 资源预取

MCP 资源可以预取到系统提示：

```typescript
// services/mcp/client.ts
export async function prefetchAllMcpResources(
  clients: MCPServerConnection[],
): Promise<Record<string, ServerResource[]>> {
  const resources: Record<string, ServerResource[]> = {}
  
  for (const client of clients) {
    if (client.type !== 'connected') continue
    try {
      const serverResources = await client.client.listResources()
      resources[client.name] = serverResources.resources
    } catch {
      // 忽略错误，资源预取失败不阻断工具使用
    }
  }
  
  return resources
}
```

## MCP 工具的权限处理

MCP 工具默认继承通用权限系统，但有特殊处理：

```typescript
// MCP 工具的 checkPermissions 默认实现
checkPermissions: (input, _ctx) =>
  Promise.resolve({ behavior: 'allow', updatedInput: input })
```

MCP 工具通常设置为"允许"（`behavior: 'allow'`），让通用权限规则（`alwaysAllow/alwaysDeny`）处理具体决策。这是因为 MCP 工具由外部服务器提供，无法预知其权限需求，所以不在工具层面硬编码。

## 连接错误处理

```typescript
type ErroredMCPServer = {
  type: 'error'
  name: string
  error: string    // 错误描述
  errorDetails?: unknown
}
```

连接失败的 MCP 服务器会记录在 `ErroredMCPServer` 中，不阻断其他服务器的工具使用。用户通过 `/mcp` 命令可以查看连接状态。

## Tool Elicitation

MCP 协议支持"Elicitation"机制，允许工具请求用户交互（如 OAuth 登录）：

```typescript
type ToolUseContext = {
  handleElicitation?: (
    serverName: string,
    params: ElicitRequestURLParams,
    signal: AbortSignal,
  ) => Promise<ElicitResult>
}
```

在交互模式下，这会在 UI 中显示一个等待用户完成操作的对话框。在非交互（print/SDK）模式下，通过 `structuredIO.handleElicitation` 处理。

MCP elicitation 对应错误码 `-32042`，Claude Code 捕获这个特定错误码来触发 elicitation 流程。
