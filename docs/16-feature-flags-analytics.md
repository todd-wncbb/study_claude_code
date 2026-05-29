# Feature Flags 与 Analytics 系统

## Feature Flag 系统：GrowthBook + Statsig

Claude Code 同时使用两个 Feature Flag 平台：

- **GrowthBook**：主要用于 A/B 实验、渐进式功能推出
- **Statsig**：主要用于 Feature Gate（功能开关）

```typescript
// GrowthBook API
getFeatureValue_CACHED_MAY_BE_STALE('feature_name', defaultValue)
getFeatureValue('feature_name', defaultValue)  // 阻塞等待就绪

// Statsig API
checkStatsigFeatureGate_CACHED_MAY_BE_STALE('gate_name')
```

### `_CACHED_MAY_BE_STALE` 的含义

GrowthBook 初始化是异步的（需要从服务器拉取配置）。在 GrowthBook 就绪前：
- `getFeatureValue_CACHED_MAY_BE_STALE` 返回上次缓存的值（或默认值）
- 这个值可能是旧的（"stale"），但不会阻塞代码执行

**命名规范是强制的**：所有使用缓存值的调用都必须用这个长名字，提醒开发者"这个值可能不是最新的"。阻塞等待就绪的版本（无后缀）用于初始化阶段。

## Bun 编译时 Feature Flags

除了运行时的 GrowthBook，还有**编译时**的 feature flags：

```typescript
import { feature } from 'bun:bundle'

// 这是 Bun 打包器的编译时宏
// 在构建时会被替换为 true 或 false
// 使用 false 的分支会被 Dead Code Elimination (DCE) 删除
if (feature('ANT_ONLY_FEATURE')) {
  // 这段代码在外部 build 中不存在
  const module = require('./ant-only-module.js')
}
```

编译时 feature flag 的主要作用：

1. **DCE（死代码消除）**：外部 build 中不包含内部功能的代码
2. **Bundle 大小控制**：不同 build target 可以有不同的功能集
3. **字符串泄露防护**：功能名称、内部代号不会出现在外部 bundle 中

```typescript
// excluded-strings.txt 中列出了不应出现在外部 build 中的字符串
// DCE 确保这些字符串不在最终 bundle 中
```

### 已知的编译时 Feature Flags

```typescript
// 内部功能（ant-only）
feature('TEAMMEM')           // 团队记忆
feature('KAIROS')            // 长期自主 Agent
feature('KAIROS_BRIEF')      // Brief 工具
feature('PROACTIVE')         // 主动模式
feature('FORK_SUBAGENT')     // Fork 子 Agent
feature('COORDINATOR')       // Coordinator 模式
feature('VERIFICATION_AGENT') // 验证 Agent
feature('CONTEXT_COLLAPSE')  // 上下文折叠
feature('REACTIVE_COMPACT')  // 响应式压缩
feature('CACHED_MICROCOMPACT') // 缓存微压缩
feature('TOKEN_BUDGET')      // Token 预算显示
feature('TRANSCRIPT_CLASSIFIER') // Transcript 分类器
feature('EXPERIMENTAL_SKILL_SEARCH') // 技能搜索
feature('PROMPT_CACHE_BREAK_DETECTION') // Cache break 检测

// 外部可用
feature('CONTEXT_1M')        // 1M 上下文（已废弃，用 GrowthBook 控制）
```

## Analytics 系统

### logEvent()

```typescript
// 上报事件到 Anthropic 内部分析系统
export function logEvent(
  eventName: string,
  metadata: Record<string, AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS>,
): void
```

`AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` 是一个**特殊的类型别名**（实际上就是 `string | number | boolean`），但名字本身是一个强制声明：**"我已验证这里没有代码或文件路径"**。

任何包含代码片段、文件路径、用户数据的字段都不能直接传入，需要先脱敏（hash 或截断）。

### 事件命名规范

事件名以 `tengu_` 为前缀（tengu = 天狗，Claude Code 的内部代号）：

```typescript
logEvent('tengu_cached_microcompact', { toolsDeleted: 3 })
logEvent('tengu_tool_search_mode_decision', { enabled: true, mode: 'tst' })
logEvent('tengu_memdir_loaded', { total_file_count: 5 })
logEvent('tengu_deferred_tools_pool_change', { addedCount: 2 })
```

### 遥测事件（OTel）

```typescript
// 更结构化的遥测（OpenTelemetry 格式）
logOTelEvent(eventName, attributes)
```

用于性能追踪（spans、traces），特别是在 Perfetto 追踪模式下。

## clientDataCache：模型侧数据读取

GrowthBook 配置可以被模型（Claude 本身）读取：

```typescript
export function getGlobalConfig() {
  return {
    clientDataCache: {
      'coral_reef_sonnet': 'true',  // Sonnet 1M 实验分组
      // ...其他数据
    }
  }
}
```

这让 A/B 实验的分组决策能传递到运行时逻辑，如 `getSonnet1mExpTreatmentEnabled()` 读取 `coral_reef_sonnet` 来决定是否启用 1M 上下文。

## 实验分组的稳定性

为了避免 GrowthBook 状态从"冷"变"热"导致的中途 prompt 变化（破坏 cache），某些 Feature Gate 使用 `_CACHED` 版本并在 Section 初始化时一次性锁定：

```typescript
// systemPromptSections.ts
systemPromptSection('session_guidance', () => {
  // session_guidance 缓存后不再重新计算
  // 即使 GrowthBook 状态变化，当前 session 内的指令保持一致
  return getSessionSpecificGuidanceSection(enabledTools, skillToolCommands)
})
```

vs.

```typescript
// mcp_instructions 必须每次重新计算（MCP 服务器连接状态可能变化）
DANGEROUS_uncachedSystemPromptSection('mcp_instructions', () => ...)
```

## 用户配置中的 Feature Flag

某些功能可通过 settings 启用/禁用：

```typescript
type Settings = {
  autoCompactEnabled: boolean     // 自动压缩（default: true）
  autoMemoryEnabled: boolean      // 自动记忆（default: true）
  preferredNotifChannel?: string  // 通知渠道偏好
}
```

这些配置由 `getInitialSettings()` 在 session 开始时读取并缓存（不是每次动态查询）。

## isAnalyticsDisabled()

用户可以选择不参与分析：

```typescript
// services/analytics/config.ts
export function isAnalyticsDisabled(): boolean {
  return isEnvTruthy(process.env.CLAUDE_CODE_DISABLE_ANALYTICS)
}
```

禁用后，`logEvent()` 调用变为 no-op。

## BigQuery（BQ）注释

代码中频繁出现 `BQ` 注释，表示这个决策有数据支撑：

```typescript
// BQ p99.99 of compact summary output being 17,387 tokens.
export const MAX_OUTPUT_TOKENS_FOR_SUMMARY = 20_000

// BQ 2026-03-10: 1,279 sessions had 50+ consecutive failures
// in a single session, wasting ~250K API calls/day globally.
const MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES = 3
```

这种"注释中引用数据分析"的文化确保了参数设置有据可查，而不是随意的幻数。
