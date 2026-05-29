# Attachments 与上下文注入机制

## AttachmentMessage 类型

Claude Code 使用 `AttachmentMessage` 来注入结构化上下文到对话中，这些消息不来自用户，而是由系统自动生成。

```typescript
type AttachmentMessage = {
  type: 'attachment'
  attachment: Attachment
  timestamp: string
  uuid: string
  origin?: MessageOrigin
}

type Attachment =
  | MemoryFileAttachment        // CLAUDE.md 文件
  | GitStatusAttachment         // Git 状态
  | TodoAttachment              // Todo 列表
  | TaskListAttachment          // Task 列表
  | PlanAttachment              // 当前计划
  | IDESelectionAttachment      // IDE 选中的代码
  | SkillListingAttachment      // 可用技能列表
  | DeferredToolsDeltaAttachment // 工具池变化通知
  | McpInstructionsDeltaAttachment // MCP 指令变化
  | McpResourceAttachment       // MCP 资源内容
  | SkillDiscoveryAttachment    // 技能发现结果
  | ImagePasteAttachment        // 粘贴的图片
  // ... 更多类型
```

## getAttachments()：附件收集函数

每次用户消息发送前，`getAttachments()` 被调用，收集所有需要注入的上下文：

```typescript
// 并发收集多种附件（简化版）
async function getAttachments(context, model, messages, ...): Promise<AttachmentMessage[]> {
  const attachments: AttachmentMessage[] = []
  
  // 1. CLAUDE.md 文件（nested_memory）
  const memoryFiles = await getMemoryFiles()
  for (const file of memoryFiles) {
    if (!loadedNestedMemoryPaths.has(file.path)) {
      attachments.push(createAttachmentMessage({
        type: 'nested_memory',
        path: file.path,
        content: file.content,
        memoryType: file.type,
      }))
      loadedNestedMemoryPaths.add(file.path)
    }
  }
  
  // 2. Git 状态
  if (shouldInjectGitStatus()) {
    const gitStatus = await getGitStatus()
    attachments.push(createAttachmentMessage({
      type: 'git_status',
      status: gitStatus,
    }))
  }
  
  // 3. Deferred Tools Delta（新/移除工具通知）
  const delta = getDeferredToolsDelta(tools, messages)
  if (delta) {
    attachments.push(createAttachmentMessage({
      type: 'deferred_tools_delta',
      addedNames: delta.addedNames,
      addedLines: delta.addedLines,
      removedNames: delta.removedNames,
    }))
  }
  
  // 4. Todo/Task 列表（如果启用）
  if (hasTodoTool) {
    const todos = await getTodoList()
    if (todos) attachments.push(createAttachmentMessage({ type: 'todo', todos }))
  }
  
  // 5. IDE 选中的代码
  const ideSelection = getIdeSelection()
  if (ideSelection) {
    attachments.push(createAttachmentMessage({
      type: 'ide_selection',
      ...ideSelection,
    }))
  }
  
  // ...更多附件
  
  return attachments
}
```

## 关键附件类型详解

### 1. Git Status 附件

```typescript
type GitStatusAttachment = {
  type: 'git_status'
  status: string       // git status 输出
  branch: string       // 当前分支
  recentCommits: string // 最近几条 commit
}
```

这是 `/context` 信息、`gitStatus` 上下文的来源。每次用户消息都可能包含这个附件（如果 git 状态发生变化）。

### 2. Todo/Task 附件

```typescript
type TodoAttachment = {
  type: 'todo'
  todos: Todo[]
}

type TaskListAttachment = {
  type: 'task_list'
  tasks: Task[]
  taskListId: string
}
```

Claude 维护的 Todo 和 Task 列表会在每轮对话中注入（作为上下文，让模型知道当前进度）。

### 3. Plan 附件

```typescript
// 当存在计划文件时注入
type PlanAttachment = {
  type: 'plan'
  planFilePath: string
  content: string  // 计划文件内容
}
```

### 4. IDE Selection 附件

```typescript
type IDESelectionAttachment = {
  type: 'ide_selection'
  filePath: string
  selectedText: string
  startLine: number
  endLine: number
  language?: string
}
```

当用户在 IDE 中选中代码并触发 Claude Code 时，选中的代码片段通过这个附件注入。

### 5. Deferred Tools Delta 附件

```typescript
type DeferredToolsDeltaAttachment = {
  type: 'deferred_tools_delta'
  addedNames: string[]
  addedLines: string[]   // 格式化的一行描述（供模型读取）
  removedNames: string[]
}
```

**示例注入内容**：

```
New deferred tools available:
- mcp__github__create_issue: Create a GitHub issue
- mcp__github__list_issues: List GitHub issues

Removed deferred tools:
- mcp__slack__send_message
```

### 6. Skill Discovery 附件

```typescript
type SkillDiscoveryAttachment = {
  type: 'skill_discovery'
  signals: DiscoverySignal[]
  skills: Array<{ name: string; description: string; source: string }>
}
```

当 `EXPERIMENTAL_SKILL_SEARCH` 启用时，系统会主动预取与当前任务相关的技能，通过这个附件注入。

## 附件如何出现在 API 请求中

`normalizeMessagesForAPI()` 将 `AttachmentMessage` 展开为标准 API 消息格式：

```typescript
// messages.ts
export function normalizeMessagesForAPI(messages: Message[]): NormalizedMessage[] {
  const result: NormalizedMessage[] = []
  
  for (const msg of messages) {
    if (msg.type === 'attachment') {
      // 附件转换为 user 消息中的内容块
      const content = attachmentToContentBlock(msg.attachment)
      
      // 尝试合并到前一个 user 消息
      const prevMsg = result[result.length - 1]
      if (prevMsg?.role === 'user') {
        prevMsg.content.push(...content)
      } else {
        result.push({ role: 'user', content })
      }
    } else if (msg.type === 'system') {
      // system 消息在 API 归一化时被过滤掉
      // 它们只是 UI 展示用的
    } else {
      result.push(normalizeMessage(msg))
    }
  }
  
  return result
}
```

### system-reminder 包装

某些附件内容被包装在 `<system-reminder>` XML 标签中：

```typescript
// 这些内容不是用户说的，是系统注入的元数据
function wrapInSystemReminder(content: string): string {
  return `<system-reminder>\n${content}\n</system-reminder>`
}
```

系统提示告诉模型：`<system-reminder>` 标签中的内容是系统自动添加的，与具体消息无关。

## 附件去重

`loadedNestedMemoryPaths` Set 防止同一 CLAUDE.md 文件重复注入：

```typescript
type ToolUseContext = {
  loadedNestedMemoryPaths?: Set<string>
  // LRU 缓存可能驱逐已加载文件的 key，导致重复注入
  // 这个 Set 是双重保险
}
```

**为什么需要双重保险？**

`readFileState`（`FileStateCache`）是有限大小的 LRU 缓存，在长会话中可能驱逐早期加载的文件记录。如果只用 LRU 缓存检查，CLAUDE.md 可能被注入数十次。

## 快照与恢复

压缩前，系统会读取当前附件状态并记录到 compact boundary 消息：

```typescript
// compact.ts
const compactBoundary = createCompactBoundaryMessage({
  preCompactDiscoveredTools: [...extractDiscoveredToolNames(messages)],
  // 其他需要跨压缩保持的状态
})
```

压缩后，新对话从 compact boundary 中恢复这些状态，继续正常工作。

## 条件性 CLAUDE.md 规则

支持条件性加载的 CLAUDE.md 规则（根据当前工作目录）：

```typescript
// 只在特定子目录中加载的规则
// .claude/rules/frontend.md（在 frontend/ 目录中工作时自动加载）

async function getConditionalRulesForCwdLevelDirectory(cwd: string) {
  // 检查当前目录是否匹配规则文件的适用范围
  // ...
}
```

这允许大型 monorepo 中不同子项目有不同的指令，不相关的子项目规则不会污染当前上下文。
