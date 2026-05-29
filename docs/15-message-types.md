# 消息类型系统

## Message 联合类型

Claude Code 的消息系统比标准 API 消息格式复杂得多。本地消息历史使用丰富的联合类型：

```typescript
type Message =
  | UserMessage           // 用户消息
  | AssistantMessage      // Claude 响应
  | AttachmentMessage     // 系统附件（git状态、CLAUDE.md等）
  | SystemMessage         // 系统状态消息（仅 UI 显示）
  | ProgressMessage       // 工具执行进度
  | TombstoneMessage      // 已删除消息的占位符
  | HookResultMessage     // Hook 执行结果
  | ToolUseSummaryMessage // 工具使用摘要
```

## SystemMessage 子类型

`SystemMessage` 是最复杂的类型，有数十个子类型：

```typescript
type SystemMessage =
  | SystemCompactBoundaryMessage    // 压缩发生点标记
  | SystemMicrocompactBoundaryMessage // 微压缩标记
  | SystemAPIErrorMessage           // API 错误
  | SystemInformationalMessage      // 一般信息
  | SystemAwaySummaryMessage        // 用户离开期间的摘要
  | SystemPermissionRetryMessage    // 权限重试
  | SystemBridgeStatusMessage       // Bridge 连接状态
  | SystemMemorySavedMessage        // Memory 保存通知
  | SystemLocalCommandMessage       // 本地命令执行结果
  | SystemStopHookSummaryMessage    // Stop hook 摘要
  | SystemTurnDurationMessage       // 轮次耗时
  | SystemAgentsKilledMessage       // Agent 被终止
  | SystemApiMetricsMessage         // API 指标
  | SystemScheduledTaskFireMessage  // 定时任务触发
```

**关键设计**：`SystemMessage` 在 `normalizeMessagesForAPI()` 时**完全过滤掉**，只用于 UI 展示。这意味着：

```typescript
// 追加一条 UI-only system 消息
appendSystemMessage?: (
  msg: Exclude<SystemMessage, SystemLocalCommandMessage>
) => void
```

`SystemLocalCommandMessage` 被排除（`Exclude<>` 类型约束），说明某些系统消息不应该通过这个接口注入。

## TombstoneMessage：删除消息的占位符

当消息被删除（如压缩后）时，不是从数组中移除，而是替换为 Tombstone：

```typescript
type TombstoneMessage = {
  type: 'tombstone'
  uuid: string
  reason?: string  // 删除原因（"compacted", "interrupted", 等）
}
```

这保持了消息数组的索引稳定性，对于需要通过位置引用消息的代码（如 diff 视图）很重要。

## AssistantMessage 中的内容块

assistant 消息内容是多种块类型的数组：

```typescript
type AssistantMessage = {
  type: 'assistant'
  message: {
    role: 'assistant'
    content: (
      | TextBlock           // 文本
      | ToolUseBlock        // 工具调用
      | ThinkingBlock       // 思考（扩展思考功能）
      | RedactedThinkingBlock // 删除的思考内容
    )[]
    usage?: TokenUsage
  }
  timestamp: string
  uuid: string
}
```

### ThinkingBlock（扩展思考）

```typescript
type ThinkingBlock = {
  type: 'thinking'
  thinking: string    // 实际思考内容
  signature: string   // 签名（防篡改）
}

type RedactedThinkingBlock = {
  type: 'redacted_thinking'
  data: string        // 加密/压缩的思考内容
}
```

扩展思考启用时，Claude 的思考过程会以 `thinking` 块的形式出现，对用户可见。`RedactedThinkingBlock` 是 API 返回的特殊形式，内容已被混淆。

## UserMessage 内容

user 消息可以包含工具结果：

```typescript
type UserMessage = {
  type: 'user'
  message: {
    role: 'user'
    content: string | (
      | TextBlockParam
      | ToolResultBlockParam  // 工具调用的结果
      | ImageBlockParam       // 图片（粘贴或截图）
      | DocumentBlockParam    // 文档（PDF等）
    )[]
  }
  // ...
}
```

## NormalizedMessage：API 格式

发送给 API 的消息经过**归一化处理**：

```typescript
type NormalizedMessage =
  | NormalizedUserMessage
  | NormalizedAssistantMessage

type NormalizedUserMessage = {
  type: 'user'
  message: {
    role: 'user'
    content: ContentBlockParam[]
  }
}
```

归一化时：
1. `AttachmentMessage` → 合并到相邻 user 消息的 content
2. `SystemMessage` → 完全过滤掉
3. `TombstoneMessage` → 完全过滤掉
4. `ProgressMessage` → 完全过滤掉
5. 连续的 user 消息 → 合并为一条（API 要求严格的 user/assistant 交替）
6. system-reminder 内容 → 保留（已在 attachment 中包装好）

## CompactBoundaryMessage 的特殊作用

```typescript
type SystemCompactBoundaryMessage = {
  type: 'system'
  subtype: 'compact_boundary'
  compactMetadata?: {
    preCompactDiscoveredTools?: string[]
    // ...其他跨压缩需要保持的状态
  }
  compactSummary?: string  // 压缩生成的摘要
}
```

这个消息不在 API 请求中出现（被 filter 掉），但代码中多处会检查它：

```typescript
// 扫描 discovered tools 时跳过 boundary 前的内容
if (msg.type === 'system' && msg.subtype === 'compact_boundary') {
  // 从 compactMetadata 恢复压缩前的发现状态
  const carried = msg.compactMetadata?.preCompactDiscoveredTools
  // ...
}
```

它作为**检查点（checkpoint）**，记录压缩前的系统状态，让压缩后的新会话能无缝恢复。

## PartialCompactDirection

对于局部压缩，消息上有方向标记：

```typescript
type PartialCompactDirection = 'from' | 'up_to'

// 消息可以被标记为"压缩点"
type Message = {
  // ...
  compactDirection?: PartialCompactDirection
}
```

这标记了局部压缩的分界点，用于在 UI 中显示"以下消息已被压缩"的提示。

## StreamEvent 和 RequestStartEvent

流式响应有专门的事件类型：

```typescript
type RequestStartEvent = {
  type: 'request_start'
  requestId: string
  model: string
  // 请求开始时的元数据
}

type StreamEvent =
  | RequestStartEvent
  | { type: 'text'; text: string }
  | { type: 'tool_use_start'; id: string; name: string }
  | { type: 'tool_input_delta'; id: string; partial_json: string }
  | { type: 'tool_use_stop'; id: string }
  | { type: 'message_stop'; stop_reason: string; usage: Usage }
```

这些事件从 API 流式传输，UI 逐步更新渲染状态（包括工具参数的实时显示）。

## HookResultMessage

Hook 执行结果被记录到消息历史：

```typescript
type HookResultMessage = {
  type: 'hook_result'
  hookType: HookEvent
  toolName?: string
  result: string        // hook 的 stdout
  isError: boolean
  duration: number      // 执行时间（ms）
}
```

这让用户在 `/transcript` 视图中看到完整的 hook 执行历史。

## MessageOrigin

消息可以追踪其来源：

```typescript
type MessageOrigin =
  | { type: 'user' }
  | { type: 'agent'; agentId: string; agentType?: string }
  | { type: 'system' }
```

在多 Agent 场景中，`origin` 用于区分哪条消息来自哪个 Agent，便于调试和日志分析。

## timestamp 与 LRU Cache

所有消息都有 `timestamp`，这被 MicroCompact 的时间触发器使用：

```typescript
const gapMinutes = (Date.now() - new Date(lastAssistant.timestamp)) / 60_000
```

当距上次 assistant 消息超过阈值时间，触发时间基础的微压缩（清理旧工具结果）。
