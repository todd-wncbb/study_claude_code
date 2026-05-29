# Context Window 管理

## 上下文窗口大小

Claude Code 支持多种大小的上下文窗口，由 `utils/context.ts` 统一管理：

```typescript
// 默认 200k（所有模型）
export const MODEL_CONTEXT_WINDOW_DEFAULT = 200_000

// 1M 上下文支持
export function getContextWindowForModel(model: string, betas?: string[]): number {
  // 1. 内部覆盖（ant-only）
  if (process.env.USER_TYPE === 'ant' && process.env.CLAUDE_CODE_MAX_CONTEXT_TOKENS) {
    return parseInt(process.env.CLAUDE_CODE_MAX_CONTEXT_TOKENS, 10)
  }
  
  // 2. [1m] 显式标记（客户端 opt-in）
  if (has1mContext(model)) return 1_000_000
  
  // 3. 从模型能力数据库查找
  const cap = getModelCapability(model)
  if (cap?.max_input_tokens >= 100_000) return cap.max_input_tokens
  
  // 4. beta header 启用的 1M
  if (betas?.includes(CONTEXT_1M_BETA_HEADER) && modelSupports1M(model)) return 1_000_000
  
  // 5. Sonnet 1M 实验（GrowthBook A/B）
  if (getSonnet1mExpTreatmentEnabled(model)) return 1_000_000
  
  // 6. 默认
  return MODEL_CONTEXT_WINDOW_DEFAULT
}
```

### 支持 1M 的模型（当前版本）

```typescript
export function modelSupports1M(model: string): boolean {
  const canonical = getCanonicalName(model)
  return canonical.includes('claude-sonnet-4') || canonical.includes('opus-4-6')
}
```

## 最大输出 Token

不同模型有不同的输出 token 上限：

```typescript
export function getModelMaxOutputTokens(model: string) {
  if (m.includes('opus-4-6')) {
    return { default: 64_000, upperLimit: 128_000 }
  } else if (m.includes('sonnet-4-6')) {
    return { default: 32_000, upperLimit: 128_000 }
  } else if (m.includes('opus-4-5') || m.includes('sonnet-4') || m.includes('haiku-4')) {
    return { default: 32_000, upperLimit: 64_000 }
  }
  // ...
}
```

### Slot-Reservation 优化

```typescript
// 用于 slot-reservation 优化的上限
export const CAPPED_DEFAULT_MAX_TOKENS = 8_000
export const ESCALATED_MAX_TOKENS = 64_000
```

BQ（BigQuery 分析）显示 p99 输出 token 为 4,911，但默认请求 32k/64k，过度预留槽位容量。通过将默认值限制为 8k，当超过时自动升级到 64k（一次重试），可以显著降低槽位预留。

## Token 计数策略

### 三种计数方式

```typescript
// 1. API 精确计数（最准，有网络开销）
export async function countMessagesTokensWithAPI(messages, tools): Promise<number | null>

// 2. Haiku 降级计数（API 不可用时的备选）
export async function countTokensViaHaikuFallback(messages, tools): Promise<number | null>

// 3. 粗略估算（纯本地，无 API 调用）
export function roughTokenCountEstimation(text: string): number {
  // 约 4 chars/token（英文）
  return Math.ceil(text.length / 4)
}
```

### 消息 Token 估算

```typescript
// utils/tokens.ts
export function tokenCountWithEstimation(messages: Message[]): number {
  // 从最新的 API 响应中获取精确计数
  const lastApiUsage = getCurrentUsage(messages)
  if (lastApiUsage) {
    return lastApiUsage.input_tokens 
      + lastApiUsage.cache_creation_input_tokens 
      + lastApiUsage.cache_read_input_tokens
  }
  
  // 没有 API 响应时，使用粗略估算
  return roughTokenCountEstimationForMessages(messages)
}
```

**关键设计**：优先使用 API 返回的实际 token 数（最准确），只有在没有历史 API 响应时才退化到估算。

## /context 命令的上下文分析

`analyzeContextUsage()` 函数（`utils/analyzeContext.ts`）提供完整的上下文使用分析，这正是 `/context` 命令显示的数据来源：

### 分析的 7 个维度（并发计算）

```typescript
const [
  { systemPromptTokens, systemPromptSections },  // 系统提示
  { claudeMdTokens, memoryFileDetails },          // Memory 文件
  { builtInToolTokens, deferredBuiltinDetails },  // 内置工具
  { mcpToolTokens, mcpToolDetails },              // MCP 工具
  { agentTokens, agentDetails },                  // 自定义 Agent
  { slashCommandTokens, commandInfo },            // Slash 命令
  messageBreakdown,                               // 消息历史
] = await Promise.all([
  countSystemTokens(effectiveSystemPrompt),
  countMemoryFileTokens(),
  countBuiltInToolTokens(tools, ...),
  countMcpToolTokens(tools, ...),
  countCustomAgentTokens(agentDefinitions),
  countSlashCommandTokens(tools, ...),
  approximateMessageTokens(messages),
])
```

### Context 使用的可视化数据

分析结果包含一个 Grid（可视化方格），在终端显示 context 使用情况：

```typescript
// 200k 模型：10×10 方格（100 个方块）
// 1M 模型：20×10 方格（200 个方块）
// 窄屏：5×5 方格
const GRID_WIDTH = contextWindow >= 1_000_000 
  ? (isNarrowScreen ? 5 : 20) 
  : (isNarrowScreen ? 5 : 10)
```

每个方块代表一定比例的上下文容量，颜色标记不同类别：
- 系统提示（蓝色）
- 工具（灰色）
- Memory 文件（橙色）
- 消息（紫色）
- 自由空间（浅色）
- 保留缓冲（深灰）

### 工具 Token 计数的开销补偿

```typescript
// API 在有工具时会添加约 500 token 的前导内容
export const TOOL_TOKEN_COUNT_OVERHEAD = 500

// 单独计算每个工具时都会有这个开销，需要减去
const distributable = Math.max(0, alwaysLoadedTokens - TOOL_TOKEN_COUNT_OVERHEAD)
```

当分别计算 N 个工具的 token 时，实际上是 N × overhead 而不是 1 × overhead，需要调整。

## AutoCompact 阈值计算链

```
Model Context Window (e.g. 200,000)
    │
    ├─ Compact Summary Reserve (20,000)
    │   └─ getEffectiveContextWindowSize() → 180,000
    │
    ├─ AutoCompact Buffer (13,000)  
    │   └─ getAutoCompactThreshold() → 167,000
    │
    ├─ Warning Threshold Buffer (20,000)
    │   └─ Warning shows when > 147,000
    │
    ├─ Error Threshold Buffer (20,000)
    │   └─ Error shows when > 147,000 (same as warning currently)
    │
    └─ Manual Compact Buffer (3,000)
        └─ Blocking limit → 177,000 (without auto-compact)
```

```typescript
export const AUTOCOMPACT_BUFFER_TOKENS = 13_000
export const WARNING_THRESHOLD_BUFFER_TOKENS = 20_000
export const ERROR_THRESHOLD_BUFFER_TOKENS = 20_000
export const MANUAL_COMPACT_BUFFER_TOKENS = 3_000
```

### calculateTokenWarningState()

```typescript
export function calculateTokenWarningState(tokenUsage: number, model: string) {
  const autoCompactThreshold = getAutoCompactThreshold(model)
  const threshold = isAutoCompactEnabled() ? autoCompactThreshold : effectiveWindow

  return {
    percentLeft: Math.max(0, ((threshold - tokenUsage) / threshold) * 100),
    isAboveWarningThreshold: tokenUsage >= warningThreshold,
    isAboveErrorThreshold: tokenUsage >= errorThreshold,
    isAboveAutoCompactThreshold: isAutoCompactEnabled() && tokenUsage >= autoCompactThreshold,
    isAtBlockingLimit: tokenUsage >= blockingLimit,
  }
}
```

状态优先级：
1. `isAtBlockingLimit` → 完全阻塞，必须先压缩
2. `isAboveAutoCompactThreshold` → 触发 AutoCompact
3. `isAboveErrorThreshold` → 显示红色警告
4. `isAboveWarningThreshold` → 显示黄色警告

## 内容替换状态（Tool Result 预算）

```typescript
// Tool.ts
type ToolUseContext = {
  /**
   * Per-conversation-thread content replacement state for the tool result budget.
   * When present, query.ts applies the aggregate tool result budget.
   */
  contentReplacementState?: ContentReplacementState
}
```

这个状态用于在工具结果过大时，用磁盘持久化代替内联内容，防止单次工具结果撑爆上下文。

## 1M 上下文的 A/B 实验

```typescript
export function getSonnet1mExpTreatmentEnabled(model: string): boolean {
  if (is1mContextDisabled()) return false
  if (has1mContext(model)) return false  // 已显式标记则不用实验
  if (!getCanonicalName(model).includes('sonnet-4-6')) return false
  
  // 通过 GrowthBook 控制实验分流
  return getGlobalConfig().clientDataCache?.['coral_reef_sonnet'] === 'true'
}
```

Anthropic 通过 A/B 实验逐步推广 Sonnet 4.6 的 1M 上下文能力，`coral_reef_sonnet` 是实验标识。

## HIPAA 合规：禁用 1M 上下文

```typescript
export function is1mContextDisabled(): boolean {
  return isEnvTruthy(process.env.CLAUDE_CODE_DISABLE_1M_CONTEXT)
}
```

对于 HIPAA 合规的组织，管理员可以通过设置 `CLAUDE_CODE_DISABLE_1M_CONTEXT=true` 禁用 1M 上下文。这是因为 1M 上下文可能需要不同的数据处理策略，某些合规环境要求限制上下文大小。

## 环境变量覆盖

```typescript
// 允许覆盖上下文窗口大小（ant-only）
if (process.env.USER_TYPE === 'ant' && process.env.CLAUDE_CODE_MAX_CONTEXT_TOKENS) {
  return parseInt(process.env.CLAUDE_CODE_MAX_CONTEXT_TOKENS, 10)
}

// AutoCompact 窗口大小上限覆盖
if (process.env.CLAUDE_CODE_AUTO_COMPACT_WINDOW) {
  contextWindow = Math.min(contextWindow, parseInt(process.env.CLAUDE_CODE_AUTO_COMPACT_WINDOW))
}

// AutoCompact 触发阈值百分比覆盖（用于测试）
if (process.env.CLAUDE_AUTOCOMPACT_PCT_OVERRIDE) {
  return Math.floor(effectiveContextWindow * (parsed / 100))
}
```

这些环境变量主要用于 Anthropic 内部测试，外部用户通常不需要设置。
