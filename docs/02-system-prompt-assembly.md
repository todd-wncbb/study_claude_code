# System Prompt 的拼凑机制

## 概述

Claude Code 的 System Prompt 并非一个固定字符串，而是由多个**段（Section）**动态拼凑而成。整个机制被精心设计以最大化**Prompt Cache 命中率**，同时支持运行时动态内容（如 MCP 服务器指令、内存文件内容）。

核心文件：
- `source/src/constants/prompts.ts` — 主构建逻辑
- `source/src/constants/systemPromptSections.ts` — Section 注册与缓存框架

## 整体结构：静态 + 动态分区

System Prompt 被切分为两个区域，以 **`SYSTEM_PROMPT_DYNAMIC_BOUNDARY`** 为界：

```typescript
// prompts.ts:114
export const SYSTEM_PROMPT_DYNAMIC_BOUNDARY = '__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__'
```

### 静态区（Boundary 之前）

这部分内容在会话内不变，可以跨 org 共享缓存（`cacheScope: 'global'`）：

```
[静态段]
1. getSimpleIntroSection()     - "You are Claude Code..."
2. getSimpleSystemSection()    - 工具使用说明、system-reminder 解释
3. getSimpleDoingTasksSection() - 编程任务行为准则
4. getActionsSection()         - 危险操作确认原则
5. getUsingYourToolsSection()  - 如何选择合适工具
6. getSimpleToneAndStyleSection() - 语气和风格
7. getOutputEfficiencySection() - 输出简洁性
=== SYSTEM_PROMPT_DYNAMIC_BOUNDARY ===
[动态段]
8. session_guidance            - 会话特定引导（工具可用性相关）
9. memory                      - auto memory 系统提示
10. env_info_simple            - 环境信息（CWD、Git、OS、模型）
11. language                   - 语言偏好
12. output_style               - 输出风格
13. mcp_instructions           - MCP 服务器指令（DANGEROUS_uncached）
14. scratchpad                 - 临时目录指令
...
```

### 为什么要分区？

```typescript
// api.ts 中将边界之前的内容标记为 global cache
...(shouldUseGlobalCacheScope() ? [SYSTEM_PROMPT_DYNAMIC_BOUNDARY] : []),
```

边界前的静态内容哈希稳定，所有用户、所有 org 都可以共享同一个 cache entry，**大幅降低 API 成本**。边界后的动态内容包含用户特定信息（内存、CWD、MCP 服务器），每个会话不同，无法跨用户缓存。

## Section 注册系统

### 两种 Section 类型

```typescript
// systemPromptSections.ts

// 1. 普通缓存 Section：计算一次，缓存到 /clear 或 /compact
export function systemPromptSection(
  name: string,
  compute: ComputeFn,
): SystemPromptSection {
  return { name, compute, cacheBreak: false }
}

// 2. 危险的非缓存 Section：每次都重新计算（会破坏 Prompt Cache）
export function DANGEROUS_uncachedSystemPromptSection(
  name: string,
  compute: ComputeFn,
  _reason: string,  // 强制要求写明原因
): SystemPromptSection {
  return { name, compute, cacheBreak: true }
}
```

`DANGEROUS_` 前缀是一个命名约定，提醒开发者"这会破坏 cache，必须说明理由"。

### Section 解析流程

```typescript
export async function resolveSystemPromptSections(
  sections: SystemPromptSection[],
): Promise<(string | null)[]> {
  const cache = getSystemPromptSectionCache()

  return Promise.all(
    sections.map(async s => {
      // cacheBreak=false 且缓存命中 → 直接返回缓存
      if (!s.cacheBreak && cache.has(s.name)) {
        return cache.get(s.name) ?? null
      }
      // 否则重新计算并存入缓存
      const value = await s.compute()
      setSystemPromptSectionCacheEntry(s.name, value)
      return value
    }),
  )
}
```

### 缓存何时失效？

```typescript
// /clear 和 /compact 命令会清除所有 section 缓存
export function clearSystemPromptSections(): void {
  clearSystemPromptSectionState()
  clearBetaHeaderLatches()
}
```

## 主要 Section 内容详解

### 1. 环境信息（env_info_simple）

```typescript
async function computeSimpleEnvInfo(modelId, additionalWorkingDirectories) {
  const [isGit, unameSR] = await Promise.all([getIsGit(), getUnameSR()])
  
  // 包含：CWD、Git 状态、额外工作目录、平台、Shell、OS、模型信息
  return `# Environment
You have been invoked in the following environment: 
 - Primary working directory: ${cwd}
 - Is a git repository: ${isGit}
 - Platform: ${env.platform}
 - Shell: ${shellName}
 - OS Version: ${unameSR}
 - You are powered by the model named ${marketingName}. ...
 - The most recent Claude model family is Claude 4.5/4.6. ...`
}
```

### 2. MCP 服务器指令（mcp_instructions）

这是**唯一标记为 `DANGEROUS_uncached` 的内置 Section**，因为 MCP 服务器可能在会话中途连接/断开：

```typescript
DANGEROUS_uncachedSystemPromptSection(
  'mcp_instructions',
  () => isMcpInstructionsDeltaEnabled()
    ? null
    : getMcpInstructionsSection(mcpClients),
  'MCP servers connect/disconnect between turns',
),
```

如果 MCP 指令增量（Delta）模式开启，则通过 Attachment 的方式注入，而不是放在 system prompt 里，从而避免每次破坏 cache。

### 3. Session-Specific Guidance

根据当前可用工具动态生成引导文本：

```typescript
function getSessionSpecificGuidanceSection(enabledTools, skillToolCommands) {
  const items = [
    hasAskUserQuestionTool ? `If you do not understand...` : null,
    getIsNonInteractiveSession() ? null : `If you need the user to run...`,
    hasAgentTool ? getAgentToolSection() : null,
    hasSkills ? `/<skill-name>...` : null,
    // 验证 Agent 功能（ant-only A/B 实验）
    hasAgentTool && getFeatureValue('tengu_hive_evidence', false) 
      ? `The contract: when non-trivial implementation happens...` 
      : null,
  ].filter(Boolean)
}
```

### 4. Memory Section

```typescript
systemPromptSection('memory', () => loadMemoryPrompt()),
```

`loadMemoryPrompt()` 根据启用的 Memory 系统分支：
- KAIROS 模式 → `buildAssistantDailyLogPrompt()`（append-only 日志）
- Team Memory 启用 → `buildCombinedMemoryPrompt()`（个人 + 团队目录）
- 普通模式 → `buildMemoryLines()`（标准 MEMORY.md 索引）

详见 [05-memory-system.md](./05-memory-system.md)。

## Proactive 模式（KAIROS）

当处于 Proactive/KAIROS 模式时，System Prompt 结构完全不同：

```typescript
if (feature('PROACTIVE') || feature('KAIROS')) && proactiveModule?.isProactiveActive()) {
  return [
    `\nYou are an autonomous agent. Use the available tools to do useful work.\n...`,
    getSystemRemindersSection(),
    await loadMemoryPrompt(),
    envInfo,
    // ...
    getProactiveSection(),  // 自主工作模式的完整指令集
  ].filter(Boolean)
}
```

`getProactiveSection()` 包含：
- Tick 机制（保活心跳处理）
- Sleep 工具使用节奏
- 终端焦点感知（focused/unfocused 行为差异）
- 用户响应规则

## getSystemPrompt() 完整流程

```typescript
export async function getSystemPrompt(
  tools: Tools,
  model: string,
  additionalWorkingDirectories?: string[],
  mcpClients?: MCPServerConnection[],
): Promise<string[]> {
  // 1. SIMPLE 模式短路
  if (isEnvTruthy(process.env.CLAUDE_CODE_SIMPLE)) {
    return [`You are Claude Code...\nCWD: ${getCwd()}\nDate: ...`]
  }

  // 2. 并发加载依赖
  const [skillToolCommands, outputStyleConfig, envInfo] = await Promise.all([
    getSkillToolCommands(cwd),
    getOutputStyleConfig(),
    computeSimpleEnvInfo(model, additionalWorkingDirectories),
  ])

  // 3. 定义动态 section 列表
  const dynamicSections = [
    systemPromptSection('session_guidance', ...),
    systemPromptSection('memory', ...),
    systemPromptSection('env_info_simple', ...),
    // ...
    DANGEROUS_uncachedSystemPromptSection('mcp_instructions', ...),
    // ...
  ]

  // 4. 并发解析所有 sections（有缓存则命中）
  const resolvedDynamicSections = await resolveSystemPromptSections(dynamicSections)

  // 5. 拼接最终数组（返回 string[]，不是单个 string）
  return [
    getSimpleIntroSection(outputStyleConfig),   // 静态
    getSimpleSystemSection(),                    // 静态
    getSimpleDoingTasksSection(),                // 静态
    getActionsSection(),                         // 静态
    getUsingYourToolsSection(enabledTools),      // 静态
    getSimpleToneAndStyleSection(),              // 静态
    getOutputEfficiencySection(),                // 静态
    SYSTEM_PROMPT_DYNAMIC_BOUNDARY,              // === 边界 ===
    ...resolvedDynamicSections,                  // 动态
  ].filter(s => s !== null)
}
```

返回值是 `string[]`（数组），不是单个字符串。调用方 `api.ts` 会将其转换为 API 所需的 `system` 参数格式（带 `cache_control` 的 block 数组）。

## Ant-Only 特性

部分提示内容仅在 `process.env.USER_TYPE === 'ant'`（即 Anthropic 内部用户）时出现：

```typescript
// 代码注释规范（外部用户默认不加，ant 用户有更严格要求）
...(process.env.USER_TYPE === 'ant' ? [
  `Default to writing no comments. Only add one when the WHY is non-obvious...`,
  `Don't explain WHAT the code does...`,
  // 防止幻觉的特殊指令
  `Report outcomes faithfully: if tests fail, say so...`,
] : []),
```

这种设计允许 Anthropic 对内部用户做更细粒度的行为调优，而不影响外部发布版本。
