# 多层 Memory 系统

Claude Code 有一套**分层的持久化记忆系统**，让模型能跨会话记住用户偏好、项目背景和反馈。

核心文件：
- `source/src/memdir/memdir.ts` — Memory 系统主逻辑
- `source/src/utils/claudemd.ts` — CLAUDE.md 文件加载
- `source/src/memdir/memoryTypes.ts` — Memory 类型定义

## 整体架构

```
Memory 层级（从宏观到微观）

L4: CLAUDE.md 文件（项目级）
  ├── ~/.claude/CLAUDE.md                    # 全局用户指令
  ├── {project}/CLAUDE.md                    # 项目级指令
  └── {any-dir}/CLAUDE.md                    # 子目录指令（递归加载）

L3: Auto Memory（个人持久记忆）
  └── ~/.claude/projects/{project-slug}/memory/
      ├── MEMORY.md                          # 索引（总 ≤200 行）
      ├── user_role.md                       # 用户信息类记忆
      ├── feedback_testing.md                # 反馈类记忆
      └── project_auth_rewrite.md            # 项目类记忆

L2: Team Memory（团队共享记忆）
  └── ~/.claude/projects/{project-slug}/memory/team/
      ├── MEMORY.md                          # 团队索引
      └── ...                               # 团队共享记忆文件

L1: Agent Memory（子 Agent 独立记忆）
  └── ~/.claude/agents/{agent-type}/memory/
      ├── MEMORY.md
      └── ...
```

## CLAUDE.md 文件（项目指令）

CLAUDE.md 文件是**最基础的记忆层**，存储不变的项目指令和约定：

```typescript
// claudemd.ts
export async function getMemoryFiles(): Promise<MemoryFile[]> {
  const files: MemoryFile[] = []
  
  // 1. 全局 CLAUDE.md（~/.claude/CLAUDE.md）
  const globalFile = await readMemoryFile(getGlobalClaudeMdPath())
  if (globalFile) files.push({ ...globalFile, type: 'global' })
  
  // 2. 从 CWD 向上遍历，找到所有 CLAUDE.md
  let dir = getCwd()
  while (dir !== path.dirname(dir)) {
    const file = await readMemoryFile(path.join(dir, 'CLAUDE.md'))
    if (file) files.push({ ...file, type: 'project' })
    dir = path.dirname(dir)
  }
  
  // 3. 当前目录下的子目录 CLAUDE.md（@import 或嵌套）
  // ...
  
  return files
}
```

CLAUDE.md 文件作为 "nested_memory" 附件（`AttachmentMessage`）注入对话，不占用 system prompt 空间。

## Auto Memory 系统

### 设计原则

Auto Memory 是 Claude Code 实现**跨会话学习**的核心机制。它遵循**类型化记忆**设计：

```typescript
// memoryTypes.ts 中定义了 4 种记忆类型
export const MEMORY_TYPE_VALUES = ['user', 'feedback', 'project', 'reference'] as const
```

| 类型 | 用途 | 何时保存 |
|------|------|----------|
| `user` | 用户角色、目标、知识背景 | 了解用户特征时 |
| `feedback` | 用户对 Claude 行为的反馈和偏好 | 用户纠正或确认某种方式时 |
| `project` | 正在进行的工作、目标、决策 | 了解项目背景、截止日期时 |
| `reference` | 外部系统的位置指针 | 了解 Dashboard、Issue Tracker 等位置时 |

### MEMORY.md 索引

所有记忆文件通过 `MEMORY.md` 索引文件统一管理：

```typescript
export const ENTRYPOINT_NAME = 'MEMORY.md'
export const MAX_ENTRYPOINT_LINES = 200      // 索引不超过 200 行
export const MAX_ENTRYPOINT_BYTES = 25_000   // 约 25KB
```

MEMORY.md 始终被加载到对话上下文中（通过 system prompt），而具体记忆文件只在被读取时才进入上下文。这是"索引轻量化"的设计思路。

### 截断保护

当 MEMORY.md 超过限制时，系统自动截断并添加警告：

```typescript
export function truncateEntrypointContent(raw: string): EntrypointTruncation {
  const wasLineTruncated = lineCount > MAX_ENTRYPOINT_LINES
  const wasByteTruncated = byteCount > MAX_ENTRYPOINT_BYTES
  
  if (!wasLineTruncated && !wasByteTruncated) {
    return { content: trimmed, ... }
  }
  
  // 先按行截断，再按字节截断
  let truncated = wasLineTruncated
    ? contentLines.slice(0, MAX_ENTRYPOINT_LINES).join('\n')
    : trimmed
  
  if (truncated.length > MAX_ENTRYPOINT_BYTES) {
    const cutAt = truncated.lastIndexOf('\n', MAX_ENTRYPOINT_BYTES)
    truncated = truncated.slice(0, cutAt > 0 ? cutAt : MAX_ENTRYPOINT_BYTES)
  }
  
  return {
    content: truncated + `\n\n> WARNING: MEMORY.md is ${reason}. Only part of it was loaded.`,
    ...
  }
}
```

### buildMemoryLines()：Memory 系统提示

这个函数生成注入 system prompt 的 memory 指令文本，是模型理解如何使用 memory 的核心：

```typescript
export function buildMemoryLines(displayName, memoryDir, extraGuidelines?, skipIndex?) {
  return [
    `# ${displayName}`,
    `You have a persistent, file-based memory system at \`${memoryDir}\`. This directory already exists — write to it directly with the Write tool.`,
    `You should build up this memory system over time so that future conversations can have a complete picture...`,
    
    // 四种记忆类型的详细说明（from TYPES_SECTION_INDIVIDUAL）
    // 何时不应该保存（from WHAT_NOT_TO_SAVE_SECTION）
    // 两步保存流程（from howToSave）
    // 何时读取记忆（from WHEN_TO_ACCESS_SECTION）
    // 验证记忆仍然有效（from TRUSTING_RECALL_SECTION）
    // Memory 与其他持久化的区别（Tasks、Plans）
    
    // 如果开启 "Searching past context" 功能（tengu_coral_fern）
    // 还会包含如何 grep 过去的 transcript 的指令
  ]
}
```

关键设计：`DIR_EXISTS_GUIDANCE = 'This directory already exists — write to it directly with the Write tool (do not run mkdir or check for its existence).'`

这句话的存在是因为模型经常在写文件前先 `ls` 或 `mkdir -p`，浪费工具调用轮次。明确告诉模型目录已存在，可以节省一轮交互。

### TRUSTING_RECALL_SECTION（记忆验证）

```
A memory that names a specific function, file, or flag is a claim that it existed when the memory was written. 
It may have been renamed, removed, or never merged.

Before recommending it:
- If the memory names a file path: check the file exists.
- If the memory names a function or flag: grep for it.
- If the user is about to act on your recommendation, verify first.
```

这段指令防止模型无条件相信旧记忆，避免因代码变更导致的幻觉。

## Team Memory 系统

Team Memory 是 Auto Memory 的扩展，允许团队成员共享记忆：

```typescript
// teamMemPaths.ts（TEAMMEM feature gate 后）
function getTeamMemPath(): string {
  // 团队记忆存在 auto memory 目录的 team/ 子目录下
  return path.join(getAutoMemPath(), 'team')
}
```

启用时，`loadMemoryPrompt()` 会生成**双目录提示**，告诉模型哪些记忆是个人的，哪些是团队共享的：

```typescript
if (teamMemPaths.isTeamMemoryEnabled()) {
  // 创建 team/ 目录（同时也创建了父级 auto 目录）
  await ensureMemoryDirExists(teamDir)
  
  return teamMemPrompts.buildCombinedMemoryPrompt(extraGuidelines, skipIndex)
}
```

注：Team Memory 需要 `TEAMMEM` feature flag 开启。

## KAIROS 模式下的 Memory：Daily Log

当处于 KAIROS（长期自主 Agent）模式时，Memory 系统切换为**日志追加模式**：

```typescript
function buildAssistantDailyLogPrompt(skipIndex = false): string {
  const logPathPattern = join(memoryDir, 'logs', 'YYYY', 'MM', 'YYYY-MM-DD.md')
  
  return [
    '# auto memory',
    `This session is long-lived. As you work, record anything worth remembering by **appending** to today's daily log file:`,
    `\`${logPathPattern}\``,
    
    'Write each entry as a short timestamped bullet.',
    'Create the file (and parent directories) on first write if it does not exist.',
    'Do not rewrite or reorganize the log — it is append-only.',
    'A separate nightly process distills these logs into MEMORY.md and topic files.',
  ].join('\n')
}
```

为什么 KAIROS 用 append-only 日志？
- **会话是持久的**（不像普通会话每次清空）
- **直接编辑 MEMORY.md 有竞争条件风险**（nightly distill 进程也会写）
- **日志追加速度更快**，不需要读取和解析现有内容
- 夜间 `/dream` skill 负责将日志提炼成结构化 topic 文件

## loadMemoryPrompt() 分发逻辑

```typescript
export async function loadMemoryPrompt(): Promise<string | null> {
  const autoEnabled = isAutoMemoryEnabled()
  
  // 分支 1：KAIROS 模式（长期自主 Agent）
  if (feature('KAIROS') && autoEnabled && getKairosActive()) {
    return buildAssistantDailyLogPrompt(skipIndex)
  }
  
  // 分支 2：Team Memory
  if (feature('TEAMMEM') && teamMemPaths.isTeamMemoryEnabled()) {
    await ensureMemoryDirExists(teamDir)
    return teamMemPrompts.buildCombinedMemoryPrompt(extraGuidelines, skipIndex)
  }
  
  // 分支 3：标准 Auto Memory
  if (autoEnabled) {
    await ensureMemoryDirExists(autoDir)
    return buildMemoryLines('auto memory', autoDir, extraGuidelines, skipIndex).join('\n')
  }
  
  // 分支 4：Memory 已禁用
  logEvent('tengu_memdir_disabled', { ... })
  return null
}
```

## 记忆文件格式

记忆文件使用 YAML frontmatter：

```markdown
---
name: user-prefers-bun
description: User prefers bun over npm for package management
metadata:
  type: feedback
---

Always use `bun` instead of `npm` for package operations.

**Why:** User explicitly corrected me when I used npm, saying they've standardized on bun.
**How to apply:** For install, run, test commands, always use bun equivalents.
```

frontmatter 字段：
- `name`：短横线分隔的标识符（也用于 `[[link]]` 引用）
- `description`：一行摘要（用于 MEMORY.md 索引）
- `metadata.type`：四种类型之一

## 何时不保存记忆

这是 memory 系统设计中最重要的部分之一，防止记忆污染：

```
不应该保存的内容（WHAT_NOT_TO_SAVE_SECTION）：
- 代码模式、约定、架构、文件路径 — 可以从当前项目状态推导
- Git 历史、最近变更、谁改了什么 — git log/blame 更权威
- 调试方案或修复步骤 — 修复在代码里，commit message 有上下文
- 已在 CLAUDE.md 中记录的内容
- 临时任务细节：进行中的工作、临时状态、当前对话上下文
```

这种"负面清单"设计防止记忆文件成为 git log 的重复，保持记忆系统的信噪比。

## 记忆路径生成

```typescript
// memdir/paths.ts
export function getAutoMemPath(): string {
  const projectSlug = slugifyPath(getOriginalCwd())
  return path.join(os.homedir(), '.claude', 'projects', projectSlug, 'memory', '')
}

function slugifyPath(p: string): string {
  // 将路径转换为安全的目录名
  // e.g. /Users/foo/my-project → -Users-foo-my-project
  return p.replace(/[/\\:]/g, '-')
}
```

每个项目有独立的 memory 目录，按 CWD 路径生成 slug 区分。
