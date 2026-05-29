# Prompt Cache 机制

Anthropic API 支持 Prompt Caching，Claude Code 对此进行了深度优化，核心文件：
- `source/src/utils/api.ts` — cache_control 注入
- `source/src/utils/betas.ts` — 全局缓存 scope 判断
- `source/src/services/api/promptCacheBreakDetection.ts` — cache break 检测

## Anthropic Prompt Cache 基础

Prompt Cache 允许将频繁使用的 prompt 前缀缓存在服务端，后续请求命中缓存时：
- `cache_read_input_tokens` 计费（通常比普通 input token 便宜 90%）
- `cache_creation_input_tokens` 计费（第一次建立缓存时，略高于普通）

Cache 通过在 API 请求的 system 块或工具定义上添加 `cache_control` 字段启用：

```json
{
  "type": "text",
  "text": "...",
  "cache_control": { "type": "ephemeral" }
}
```

## 全局 Cache Scope（跨 org 共享）

Claude Code 的一个关键创新是**全局 cache scope**，允许相同内容的 prompt 在不同 organization 之间共享缓存：

```typescript
// api.ts
type BetaToolWithExtras = BetaTool & {
  cache_control?: {
    type: 'ephemeral'
    scope?: 'global' | 'org'   // 'global' = 跨 org，'org' = 同 org 内
    ttl?: '5m' | '1h'          // TTL 选项
  }
}
```

### 什么时候用 global scope？

只有**静态、不含用户特定内容**的 prompt 段才能用 global scope：

```typescript
// betas.ts
export function shouldUseGlobalCacheScope(): boolean {
  return checkStatsigFeatureGate_CACHED_MAY_BE_STALE('tengu_global_cache_scope')
}
```

通过 GrowthBook feature gate 控制是否启用 global scope（实验性功能）。

### SYSTEM_PROMPT_DYNAMIC_BOUNDARY 的作用

这个边界标记是全局缓存的关键：

```typescript
// prompts.ts
export const SYSTEM_PROMPT_DYNAMIC_BOUNDARY = '__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__'
```

在 `api.ts` 的 `buildSystemPromptBlocks()` 中：

```typescript
function buildSystemPromptBlocks(systemPromptParts: readonly string[]): SystemBlock[] {
  const blocks: SystemBlock[] = []
  let isBeforeBoundary = true
  
  for (const part of systemPromptParts) {
    if (part === SYSTEM_PROMPT_DYNAMIC_BOUNDARY) {
      isBeforeBoundary = false
      continue  // 边界标记本身不发送给 API
    }
    
    blocks.push({
      type: 'text',
      text: part,
      cache_control: isBeforeBoundary
        ? { type: 'ephemeral', scope: 'global' }  // 静态部分 → global cache
        : { type: 'ephemeral' }                    // 动态部分 → 普通缓存
    })
  }
  
  return blocks
}
```

边界之前的所有段：打上 `scope: 'global'`，全球所有用户共享一份缓存。
边界之后的所有段：普通缓存（同 API key 有效）。

## splitSysPromptPrefix()：静态/动态分割

```typescript
// utils/api.ts
export function splitSysPromptPrefix(
  promptParts: readonly string[],
): { staticParts: string[]; dynamicParts: string[] } {
  const boundaryIdx = promptParts.indexOf(SYSTEM_PROMPT_DYNAMIC_BOUNDARY)
  
  if (boundaryIdx === -1) {
    return { staticParts: [], dynamicParts: [...promptParts] }
  }
  
  return {
    staticParts: promptParts.slice(0, boundaryIdx),
    dynamicParts: promptParts.slice(boundaryIdx + 1),
  }
}
```

## 工具定义的缓存

工具 schema 也会被缓存。`toolToAPISchema()` 负责生成带 cache_control 的工具定义：

```typescript
export async function toolToAPISchema(tool: Tool, options): Promise<BetaToolUnion> {
  // 工具 schema 基础部分（稳定，可缓存）
  const cacheKey = tool.inputJSONSchema
    ? `${tool.name}:${jsonStringify(tool.inputJSONSchema)}`
    : tool.name
  
  const cache = getToolSchemaCache()
  let base = cache.get(cacheKey)
  if (!base) {
    base = {
      name: tool.name,
      description: await tool.prompt(...),
      input_schema: zodToJsonSchema(tool.inputSchema),
    }
    cache.set(cacheKey, base)  // session 内缓存
  }
  
  // 附加运行时字段（不缓存）
  return {
    ...base,
    defer_loading: options.deferLoading,
    cache_control: options.cacheControl,
  }
}
```

**为什么工具 schema 需要 session 内缓存？**
- `tool.prompt()` 是异步的，每次调用可能不同（如果 GrowthBook 状态变化）
- 但 session 内工具描述应该保持一致（防止 prompt cache 中途失效）
- 因此每个 session 只计算一次工具 schema，session 内复用

## Cache Break 检测

当服务端 cache 意外失效时，后续请求的 `cache_read_input_tokens` 会大幅下降。Claude Code 内置了检测逻辑，用于诊断 cache 问题：

```typescript
// services/api/promptCacheBreakDetection.ts

export function notifyCompaction(querySource: string, agentId?: AgentId): void {
  // 压缩后重置 cache 基线
  // 下一次 API 响应的低 cache hit 是预期的，不是 break
}

export function notifyCacheDeletion(querySource: string): void {
  // MicroCompact 删除了 cache 条目
  // 通知检测器：即将到来的低 cache hit 是正常的
}
```

### Cache Break 的常见原因

1. **系统提示变化**：MCP 服务器连接/断开（DANGEROUS_uncached 段）
2. **手动压缩**：`/compact` 或 AutoCompact 后，全新的对话历史
3. **MicroCompact**：删除了工具结果缓存条目
4. **时间到期**：服务端 cache TTL 5 分钟过期
5. **GrowthBook 状态变化**：feature flag 切换导致系统提示内容变化

## Prompt Cache 与 Token 计费

Claude Code 的上下文分析工具（`/context` 命令）显示实际的 cache 使用情况：

```typescript
// utils/tokens.ts
export function getCurrentUsage(messages: Message[]) {
  // 从最后一条 assistant 消息中提取 API 返回的实际 token 计数
  return {
    input_tokens,
    cache_creation_input_tokens,
    cache_read_input_tokens,
    output_tokens,
  }
}
```

这些数字直接来自 API 响应，是最准确的计费依据。

## Fork Agent 的 cache 共享

当启动 Fork Subagent（后台子 Agent）时，会继承父 Agent 的已渲染系统提示，以便共享 cache：

```typescript
// Tool.ts
type ToolUseContext = {
  /**
   * Parent's rendered system prompt bytes, frozen at turn start.
   * Used by fork subagents to share the parent's prompt cache —
   * re-calling getSystemPrompt() at fork-spawn time can diverge
   * (GrowthBook cold→warm) and bust the cache.
   */
  renderedSystemPrompt?: SystemPrompt
}
```

如果 Fork Agent 在 spawn 时重新计算系统提示，可能因为 GrowthBook 状态变化而得到略微不同的内容（如 feature flag 从未就绪到就绪），导致 cache key 不匹配，损失父-子 Agent 之间的 cache 共享。

## Cache 相关的 Beta Headers

```typescript
// constants/betas.ts
export const CONTEXT_1M_BETA_HEADER = 'max-tokens-3-5-sonnet-2024-07-15'
// 其他 cache 相关的 beta headers...
```

Claude Code 通过 `anthropic-beta` header 告知 API 需要哪些 beta 功能：
- `cache_control` 字段支持
- `tool_reference` 内容块支持
- `defer_loading` 工具字段支持

这些 beta headers 由 `getMergedBetas()` 统一管理，根据 session 状态动态计算。
