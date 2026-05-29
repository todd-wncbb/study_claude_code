# 上下文压缩机制

Claude Code 有一套完整的**三层上下文压缩体系**，从轻量到重量依次处理对话历史膨胀问题：

| 层级 | 名称 | 触发时机 | 代价 |
|------|------|----------|------|
| L1 | MicroCompact | 每次 API 调用前 | 极低（不调用 LLM） |
| L2 | AutoCompact | Token 超过阈值 | 中（一次 LLM 调用） |
| L3 | Manual Compact | 用户手动 `/compact` | 中（一次 LLM 调用） |

## L1：MicroCompact（微压缩）

### 作用

MicroCompact **不生成摘要**，只清除历史工具调用的结果内容。这是最廉价的上下文瘦身方式。

文件：`source/src/services/compact/microCompact.ts`

### 可清除的工具类型

```typescript
// 只有这些工具的结果会被清除
const COMPACTABLE_TOOLS = new Set<string>([
  FILE_READ_TOOL_NAME,     // Read
  ...SHELL_TOOL_NAMES,     // Bash
  GREP_TOOL_NAME,          // Grep
  GLOB_TOOL_NAME,          // Glob
  WEB_SEARCH_TOOL_NAME,    // WebSearch
  WEB_FETCH_TOOL_NAME,     // WebFetch
  FILE_EDIT_TOOL_NAME,     // Edit
  FILE_WRITE_TOOL_NAME,    // Write
])
```

关键设计：**不清除 user 消息和 assistant 文本**，只清除工具结果。这样对话脉络仍然完整，但不再携带大量重复的文件内容。

### 两种执行路径

#### 路径 A：Cached MicroCompact（ant-only，主路径）

利用 API 的 **Cache Editing** 能力，**不改变消息内容**，而是通过 `cache_edits` 指令告诉服务端"删除这些 tool result 的缓存条目"：

```typescript
async function cachedMicrocompactPath(messages, querySource) {
  // 1. 扫描所有可清除的工具 ID
  const compactableToolIds = collectCompactableToolIds(messages)
  
  // 2. 向 CachedMCState 注册（追踪哪些已发送到 API）
  for (const message of messages) {
    if (message.type === 'user') {
      for (const block of message.message.content) {
        if (block.type === 'tool_result' && compactableToolIds.has(block.tool_use_id)) {
          mod.registerToolResult(state, block.tool_use_id)
        }
      }
    }
  }
  
  // 3. 决定删除哪些（超过 triggerThreshold 则删，保留最近 keepRecent 个）
  const toolsToDelete = mod.getToolResultsToDelete(state)
  
  if (toolsToDelete.length > 0) {
    // 4. 生成 cache_edits 指令（不改本地消息！）
    const cacheEdits = mod.createCacheEditsBlock(state, toolsToDelete)
    pendingCacheEdits = cacheEdits  // 等待 API 层插入
    
    return { messages }  // 原始消息不变
  }
}
```

这种方式的优势：**无需让服务端重新处理消息历史**，只更新缓存映射，成本极低。

#### 路径 B：时间触发清除（Time-Based MicroCompact）

当距上次 assistant 消息已超过一定时间（如 5 分钟），服务端 cache 已过期，此时直接**内容清除**旧工具结果：

```typescript
function maybeTimeBasedMicrocompact(messages, querySource) {
  const config = getTimeBasedMCConfig()
  const lastAssistant = messages.findLast(m => m.type === 'assistant')
  const gapMinutes = (Date.now() - new Date(lastAssistant.timestamp)) / 60_000
  
  if (gapMinutes < config.gapThresholdMinutes) return null  // 未超时
  
  // 保留最近 keepRecent 个，清除其余
  const keepSet = new Set(compactableIds.slice(-keepRecent))
  const clearSet = new Set(compactableIds.filter(id => !keepSet.has(id)))
  
  // 直接替换内容为占位符
  return messages.map(msg => {
    if (msg.type !== 'user') return msg
    return {
      ...msg,
      message: {
        ...msg.message,
        content: msg.message.content.map(block => {
          if (block.type === 'tool_result' && clearSet.has(block.tool_use_id)) {
            return { ...block, content: '[Old tool result content cleared]' }
          }
          return block
        })
      }
    }
  })
}
```

**为什么时间过期就可以直接清除？** 因为服务端 prompt cache 有 5 分钟 TTL，超时后无论如何都要重新上传完整 prompt，此时顺便清掉旧内容可以节省 token。

## L2：AutoCompact（自动全量压缩）

当 token 使用量超过阈值时，触发完整的对话压缩，**调用 Claude 本身来生成对话摘要**。

### 阈值计算

文件：`source/src/services/compact/autoCompact.ts`

```typescript
// 有效上下文窗口 = 模型上下文窗口 - 压缩输出预留（最多 20k）
export function getEffectiveContextWindowSize(model: string): number {
  const reservedTokensForSummary = Math.min(
    getMaxOutputTokensForModel(model),
    MAX_OUTPUT_TOKENS_FOR_SUMMARY,  // 20_000
  )
  return contextWindow - reservedTokensForSummary
}

// AutoCompact 触发阈值 = 有效窗口 - 缓冲（13k）
export function getAutoCompactThreshold(model: string): number {
  return getEffectiveContextWindowSize(model) - AUTOCOMPACT_BUFFER_TOKENS  // 13_000
}
```

对于 200k 上下文的模型：
- 上下文窗口：200,000 tokens
- 减去摘要预留：- 20,000
- 减去 AutoCompact 缓冲：- 13,000
- **触发阈值约 167,000 tokens**

### 触发逻辑

```typescript
export async function shouldAutoCompact(
  messages: Message[],
  model: string,
  querySource?: QuerySource,
  snipTokensFreed = 0,
): Promise<boolean> {
  // 递归保护：compact/session_memory 子进程不触发
  if (querySource === 'session_memory' || querySource === 'compact') return false
  
  // 功能开关检查
  if (!isAutoCompactEnabled()) return false
  
  // Context Collapse 模式下不触发（另一套机制）
  if (isContextCollapseEnabled()) return false
  
  const tokenCount = tokenCountWithEstimation(messages) - snipTokensFreed
  const threshold = getAutoCompactThreshold(model)
  
  return tokenCount >= threshold
}
```

### 熔断机制

```typescript
// 连续失败 3 次后停止重试（防止无限循环浪费 API）
const MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES = 3

if (tracking?.consecutiveFailures >= MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES) {
  return { wasCompacted: false }
}
```

### AutoCompact 执行流程

```typescript
export async function autoCompactIfNeeded(messages, toolUseContext, ...) {
  // 1. 先尝试 Session Memory 压缩（更轻量）
  const sessionMemoryResult = await trySessionMemoryCompaction(
    messages, toolUseContext.agentId, autoCompactThreshold
  )
  if (sessionMemoryResult) return { wasCompacted: true, compactionResult: sessionMemoryResult }
  
  // 2. 回退到完整压缩
  const compactionResult = await compactConversation(
    messages, toolUseContext, cacheSafeParams,
    true,      // suppressUserQuestions（自动模式不问用户）
    undefined, // no custom instructions
    true,      // isAutoCompact
    recompactionInfo
  )
  
  return { wasCompacted: true, compactionResult }
}
```

## 压缩核心：compactConversation()

文件：`source/src/services/compact/compact.ts`

这是整个压缩机制的核心函数，无论是 AutoCompact 还是手动 `/compact` 都会调用它。

### Compact 的 Prompt 设计

压缩 prompt 要求模型生成**结构化摘要**，包含 9 个必填章节：

```
1. Primary Request and Intent    - 用户意图
2. Key Technical Concepts        - 技术概念
3. Files and Code Sections       - 涉及的文件和代码片段
4. Errors and fixes              - 错误及修复
5. Problem Solving               - 问题解决
6. All user messages             - 所有用户消息（非工具结果）
7. Pending Tasks                 - 待办任务
8. Current Work                  - 当前工作
9. Optional Next Step            - 下一步（附上原始引用）
```

这个结构的关键设计：
- **第 6 节"All user messages"** 确保用户的明确反馈不会丢失
- **第 9 节"Next Step"** 要求附带原文引用，防止任务漂移（drift）
- 要求先写 `<analysis>` 思考块，再写 `<summary>` 输出（提升质量）

### 防止模型调用工具

压缩时不应该让模型用工具（那会启动新的工具调用链），所以 prompt 的开头有强硬的禁止指令：

```typescript
const NO_TOOLS_PREAMBLE = `CRITICAL: Respond with TEXT ONLY. Do NOT call any tools.

- Do NOT use Read, Bash, Grep, Glob, Edit, Write, or ANY other tool.
- You already have all the context you need in the conversation above.
- Tool calls will be REJECTED and will waste your only turn — you will fail the task.
- Your entire response must be plain text: an <analysis> block followed by a <summary> block.
`

const NO_TOOLS_TRAILER =
  '\n\nREMINDER: Do NOT call any tools. Respond with plain text only — ' +
  'an <analysis> block followed by a <summary> block. ' +
  'Tool calls will be rejected and you will fail the task.'
```

前置 + 后置双重提醒，是因为 Sonnet 4.6 的自适应思考模式有时仍会尝试工具调用（2.79% 的失败率）。

### 摘要格式化

压缩完成后，`formatCompactSummary()` 会：
1. 删除 `<analysis>` 块（这是模型的草稿，对后续会话无价值）
2. 将 `<summary>` 标签替换为可读的"Summary:"头部

```typescript
export function formatCompactSummary(summary: string): string {
  // 删除分析草稿
  formattedSummary = formattedSummary.replace(/<analysis>[\s\S]*?<\/analysis>/, '')
  
  // 提取并格式化 summary 节
  const summaryMatch = formattedSummary.match(/<summary>([\s\S]*?)<\/summary>/)
  if (summaryMatch) {
    formattedSummary = formattedSummary.replace(
      /<summary>[\s\S]*?<\/summary>/,
      `Summary:\n${summaryMatch[1].trim()}`
    )
  }
  
  return formattedSummary.trim()
}
```

### 压缩后的用户消息

压缩完成后，将摘要作为一条特殊用户消息注入到新对话的开头：

```typescript
export function getCompactUserSummaryMessage(
  summary: string,
  suppressFollowUpQuestions?: boolean,
  transcriptPath?: string,
  recentMessagesPreserved?: boolean,
): string {
  let baseSummary = `This session is being continued from a previous conversation that ran out of context. The summary below covers the earlier portion of the conversation.\n\n${formattedSummary}`

  if (transcriptPath) {
    baseSummary += `\n\nIf you need specific details from before compaction (like exact code snippets, error messages, or content you generated), read the full transcript at: ${transcriptPath}`
  }

  if (suppressFollowUpQuestions) {
    // AutoCompact 模式：不问用户，直接继续
    return `${baseSummary}\nContinue the conversation from where it left off without asking the user any further questions. Resume directly...`
  }
  
  return baseSummary
}
```

### 压缩后恢复：Post-Compact Cleanup

压缩完成后，执行一系列恢复操作（`postCompactCleanup.ts`）：

```typescript
// POST_COMPACT_MAX_FILES_TO_RESTORE = 5
// POST_COMPACT_TOKEN_BUDGET = 50_000
// POST_COMPACT_MAX_TOKENS_PER_FILE = 5_000
// POST_COMPACT_MAX_TOKENS_PER_SKILL = 5_000
// POST_COMPACT_SKILLS_TOKEN_BUDGET = 25_000
```

- 恢复最近读取的文件（最多 5 个，每个不超过 5k tokens）
- 恢复 Skills（最多 25k tokens 预算）
- 这确保模型压缩后还能继续当前任务，不需要重新读取刚刚看过的文件

## Partial Compact（局部压缩）

除了全量压缩，还支持**局部压缩**：只摘要一部分历史，保留最近的几轮对话原文。

有两个方向参数：
- `direction: 'from'`：摘要 compact 点之后的内容，保留之前的
- `direction: 'up_to'`：摘要 compact 点之前的内容，保留之后的

```typescript
export function getPartialCompactPrompt(
  customInstructions?: string,
  direction: PartialCompactDirection = 'from',
): string {
  const template = direction === 'up_to' 
    ? PARTIAL_COMPACT_UP_TO_PROMPT 
    : PARTIAL_COMPACT_PROMPT
  // ...
}
```

`up_to` 方向的摘要 prompt 还有额外的"Context for Continuing Work"章节，确保后续消息可以无缝接续。

## Compact Boundary 标记

系统在消息历史中插入 `compact_boundary` 标记消息，用于标识压缩发生的位置：

```typescript
// message.ts 中的类型
type SystemCompactBoundaryMessage = {
  type: 'system'
  subtype: 'compact_boundary'
  compactMetadata?: {
    preCompactDiscoveredTools?: string[]  // 压缩前发现的 deferred tools
    // ...
  }
}
```

这个标记在 ToolSearch 的 `extractDiscoveredToolNames()` 中被读取，用于在压缩后恢复"已发现工具"的状态，防止重复发现或遗漏工具。

## Pre/Post Compact Hooks

系统在压缩前后执行 hooks，允许用户自定义压缩行为：

```typescript
await executePreCompactHooks(querySource)
// ... 执行压缩 ...
await executePostCompactHooks(querySource)
```

这些 hooks 在 `settings.json` 中配置，让用户可以在压缩时执行自定义脚本（如保存当前状态、发送通知等）。
