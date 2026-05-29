# Tool 懒加载（Deferred Tools）机制

## 问题背景

Claude Code 支持通过 MCP（Model Context Protocol）接入大量第三方工具。当 MCP 服务器提供几十甚至上百个工具时，把所有工具 schema 都放入每次 API 调用的上下文，会：

1. **消耗大量 token**（每个工具 schema 通常 100-500 tokens）
2. **破坏 Prompt Cache**（工具列表变化会让整个上下文失效）
3. **超过上下文限制**（100 个工具 × 200 tokens = 20k tokens）

解决方案是**懒加载（Deferred Loading）**：大多数工具不立即放入上下文，只在模型需要时按需加载。

核心文件：
- `source/src/utils/toolSearch.ts` — 懒加载决策逻辑
- `source/src/tools/ToolSearchTool/` — 工具搜索工具实现

## ToolSearch 协议

### defer_loading API 字段

Claude Code 利用 Anthropic API 的 `defer_loading` 扩展字段（beta 功能）标记"延迟加载"的工具：

```typescript
// api.ts 中 toolToAPISchema 生成的工具 schema 带有额外字段
type BetaToolWithExtras = BetaTool & {
  strict?: boolean
  defer_loading?: boolean  // 设为 true 表示此工具延迟加载
  cache_control?: { type: 'ephemeral'; scope?: 'global' | 'org' }
  eager_input_streaming?: boolean
}
```

### tool_reference 内容块

当模型通过 ToolSearchTool 搜索到某个工具后，API 返回 `tool_reference` 内容块（beta 内容类型）：

```typescript
// 这是 API 返回的 beta 类型，不在标准 SDK 中
// { type: 'tool_reference', tool_name: 'mcp__server__tool_name' }
export function isToolReferenceBlock(obj: unknown): boolean {
  return typeof obj === 'object'
    && obj !== null
    && 'type' in obj
    && (obj as { type: unknown }).type === 'tool_reference'
}
```

这个 `tool_reference` 块相当于 API 告知客户端："模型已经发现了这个工具，请在后续请求中将其完整 schema 附上"。

## 三种工具搜索模式

```typescript
export type ToolSearchMode = 'tst' | 'tst-auto' | 'standard'

export function getToolSearchMode(): ToolSearchMode {
  // 1. 禁用 experimental betas 时强制走标准模式
  if (isEnvTruthy(process.env.CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS)) {
    return 'standard'
  }

  const value = process.env.ENABLE_TOOL_SEARCH
  
  // auto:0 = 始终启用
  if (autoPercent === 0) return 'tst'
  // auto:100 = 始终禁用
  if (autoPercent === 100) return 'standard'
  // auto 或 auto:1-99 = 按阈值自动决定
  if (isAutoToolSearchMode(value)) return 'tst-auto'
  
  if (isEnvTruthy(value)) return 'tst'
  if (isEnvDefinedFalsy(value)) return 'standard'
  return 'tst'  // 默认：始终懒加载（MCP 和 shouldDefer 工具）
}
```

| 模式 | 说明 |
|------|------|
| `tst` | 所有 deferred 工具都延迟加载 |
| `tst-auto` | 当 deferred 工具超过上下文阈值（默认 10%）时才启用 |
| `standard` | 禁用懒加载，所有工具立即加载 |

## 哪些工具会被延迟加载？

```typescript
// ToolSearchTool/prompt.ts
export function isDeferredTool(tool: Tool): boolean {
  // 1. 有 shouldDefer: true 标记的内置工具
  if (tool.shouldDefer === true) return true
  
  // 2. 没有 alwaysLoad: true 的 MCP 工具
  if (tool.isMcp && !tool.alwaysLoad) return true
  
  return false
}
```

- **MCP 工具**：默认全部延迟加载（除非设置 `alwaysLoad: true`）
- **内置工具**：仅明确标记 `shouldDefer: true` 的工具（如某些大型工具）

`alwaysLoad: true` 可在 MCP 服务器配置中通过 `_meta['anthropic/alwaysLoad']` 设置，用于关键工具（模型第一轮就必须知道的工具）。

## 自动阈值决策（tst-auto 模式）

### Token 阈值

```typescript
const DEFAULT_AUTO_TOOL_SEARCH_PERCENTAGE = 10  // 10% of context window

function getAutoToolSearchTokenThreshold(model: string): number {
  const contextWindow = getContextWindowForModel(model, betas)
  const percentage = getAutoToolSearchPercentage() / 100
  return Math.floor(contextWindow * percentage)
}
```

对于 200k 上下文模型：阈值 = 200,000 × 10% = 20,000 tokens

### 决策流程

```typescript
async function checkAutoThreshold(tools, getToolPermissionContext, agents, model) {
  // 1. 优先使用精确 token 计数（有 API 支持时）
  const deferredToolTokens = await getDeferredToolTokenCount(
    tools, getToolPermissionContext, agents, model
  )
  
  if (deferredToolTokens !== null) {
    return { enabled: deferredToolTokens >= threshold, ... }
  }
  
  // 2. 降级：基于字符数的粗略估算（API 不可用时）
  const CHARS_PER_TOKEN = 2.5
  const deferredChars = await calculateDeferredToolDescriptionChars(...)
  const charThreshold = tokenThreshold * CHARS_PER_TOKEN
  return { enabled: deferredChars >= charThreshold, ... }
}
```

Token 计数结果被 `memoize` 缓存（按工具名称列表为 key），只有当 MCP 服务器连接/断开才会重新计算。

## isToolSearchEnabled() 完整检查链

调用 API 前，`isToolSearchEnabled()` 执行以下检查：

```typescript
export async function isToolSearchEnabled(
  model, tools, getToolPermissionContext, agents, source?
): Promise<boolean> {
  // 检查 1：模型支持 tool_reference（Haiku 不支持）
  if (!modelSupportsToolReference(model)) return false
  
  // 检查 2：ToolSearchTool 在工具列表中（可能被 disallowedTools 移除）
  if (!isToolSearchToolAvailable(tools)) return false
  
  const mode = getToolSearchMode()
  
  switch (mode) {
    case 'tst':
      return true  // 始终启用
      
    case 'tst-auto':
      // 超过阈值才启用
      const { enabled } = await checkAutoThreshold(...)
      return enabled
      
    case 'standard':
      return false  // 始终禁用
  }
}
```

**Haiku 不支持 tool_reference** 是当前已知的限制，通过 GrowthBook feature `tengu_tool_search_unsupported_models` 可以动态更新不支持列表。

## 已发现工具的追踪

### extractDiscoveredToolNames()

对话历史中的 `tool_reference` 块记录了"已经发现"的工具。压缩后需要从历史中恢复这个集合，才能在后续 API 调用中继续提供这些工具的完整 schema：

```typescript
export function extractDiscoveredToolNames(messages: Message[]): Set<string> {
  const discoveredTools = new Set<string>()
  
  for (const msg of messages) {
    // 从 compact_boundary 标记中恢复压缩前的发现状态
    if (msg.type === 'system' && msg.subtype === 'compact_boundary') {
      const carried = msg.compactMetadata?.preCompactDiscoveredTools
      if (carried) carried.forEach(name => discoveredTools.add(name))
      continue
    }
    
    if (msg.type !== 'user') continue
    
    // 扫描 tool_result 内容中的 tool_reference 块
    for (const block of msg.message.content) {
      if (isToolResultBlockWithContent(block)) {
        for (const item of block.content) {
          if (isToolReferenceWithName(item)) {
            discoveredTools.add(item.tool_name)
          }
        }
      }
    }
  }
  
  return discoveredTools
}
```

### Deferred Tools Delta（增量通知）

当可用工具集合发生变化（MCP 服务器连接/断开）时，通过 `deferred_tools_delta` 附件消息通知模型：

```typescript
export function getDeferredToolsDelta(tools, messages, scanContext?) {
  // 重建"已公告"的工具集合
  const announced = new Set<string>()
  for (const msg of messages) {
    if (msg.type === 'attachment' && msg.attachment.type === 'deferred_tools_delta') {
      msg.attachment.addedNames.forEach(n => announced.add(n))
      msg.attachment.removedNames.forEach(n => announced.delete(n))
    }
  }
  
  // 计算增量
  const deferred = tools.filter(isDeferredTool)
  const added = deferred.filter(t => !announced.has(t.name))
  const removed = [...announced].filter(n => 
    !deferredNames.has(n) && !poolNames.has(n)
  )
  
  if (added.length === 0 && removed.length === 0) return null
  
  return { addedNames, addedLines, removedNames }
}
```

这个增量附件会被注入到下一次用户消息中，让模型知道工具池的变化，而不需要重新列举所有工具。

## 代理不支持的情况处理

某些第三方 API 代理不支持 `tool_reference` beta 内容块，会返回 400 错误：

```typescript
// isToolSearchEnabledOptimistic() 中的代理检测逻辑
if (
  !process.env.ENABLE_TOOL_SEARCH &&  // 用户未显式配置
  getAPIProvider() === 'firstParty' &&
  !isFirstPartyAnthropicBaseUrl()      // URL 指向非 Anthropic 域名
) {
  // 自动禁用，避免 400 错误
  return false
}
```

如果用户使用代理但代理支持 `tool_reference`（如 LiteLLM passthrough），可以通过设置 `ENABLE_TOOL_SEARCH=true` 或 `ENABLE_TOOL_SEARCH=auto` 显式启用。

## ToolSearchTool 的搜索实现

`ToolSearchTool` 本身是一个内置工具，模型调用它来查找特定功能的工具。它的描述（prompt）包含所有 deferred 工具的**关键词摘要**：

```typescript
// Tool 接口中的 searchHint 字段
type Tool = {
  /**
   * One-line capability phrase used by ToolSearch for keyword matching.
   * 3–10 words, no trailing period.
   */
  searchHint?: string
  // ...
}
```

每个 deferred 工具的 `searchHint`（一行关键词描述）被打包进 ToolSearchTool 的 prompt，让模型可以通过关键词搜索找到正确工具，而无需看到完整 schema。

完整流程：
1. 模型看到 `ToolSearchTool` 的描述（含所有 deferred 工具的一行摘要）
2. 模型调用 `ToolSearchTool(query="jupyter notebook")`
3. ToolSearchTool 返回匹配工具的完整 schema（作为 `tool_reference` 块）
4. 下次 API 调用时，匹配工具的完整 schema 被附上
5. 模型可以调用这个工具
