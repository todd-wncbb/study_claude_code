# Tool 架构设计

## Tool 接口设计哲学

Claude Code 的 Tool 系统使用**单一接口 + 工厂函数**的设计模式，所有工具都实现同一个 `Tool<Input, Output, Progress>` 泛型接口。

核心文件：`source/src/Tool.ts`

## Tool 接口全景

```typescript
export type Tool<
  Input extends AnyObject = AnyObject,
  Output = unknown,
  P extends ToolProgressData = ToolProgressData,
> = {
  // === 基础标识 ===
  readonly name: string                    // 工具名（如 "Bash", "Read"）
  aliases?: string[]                       // 向后兼容别名
  readonly shouldDefer?: boolean           // 是否懒加载
  readonly alwaysLoad?: boolean            // 即使在懒加载模式也始终加载
  isMcp?: boolean                          // 是否为 MCP 工具
  isLsp?: boolean                          // 是否为 LSP 工具
  searchHint?: string                      // ToolSearch 搜索关键词（3-10 词）
  
  // === Schema ===
  readonly inputSchema: Input              // Zod schema（用于参数校验）
  readonly inputJSONSchema?: ToolInputJSONSchema  // MCP 工具用 JSON Schema
  outputSchema?: z.ZodType<unknown>
  
  // === 执行 ===
  call(
    args: z.infer<Input>,
    context: ToolUseContext,
    canUseTool: CanUseToolFn,
    parentMessage: AssistantMessage,
    onProgress?: ToolCallProgress<P>,
  ): Promise<ToolResult<Output>>
  
  // === 权限 ===
  checkPermissions(input, context): Promise<PermissionResult>
  validateInput?(input, context): Promise<ValidationResult>
  isReadOnly(input): boolean
  isDestructive?(input): boolean
  isConcurrencySafe(input): boolean
  
  // === 大小限制 ===
  maxResultSizeChars: number   // 超过此大小则持久化到磁盘
  
  // === 描述生成 ===
  prompt(options): Promise<string>           // 发送给 API 的工具描述
  description(input, options): Promise<string>  // UI 显示用描述
  
  // === 用户可见行为 ===
  userFacingName(input): string
  interruptBehavior?(): 'cancel' | 'block'  // 用户中断时的行为
  
  // === 分类判断 ===
  isSearchOrReadCommand?(input): { isSearch: boolean; isRead: boolean; isList?: boolean }
  isOpenWorld?(input): boolean
  requiresUserInteraction?(): boolean
  
  // === 安全 ===
  toAutoClassifierInput(input): unknown     // 自动权限分类器输入
  preparePermissionMatcher?(input): Promise<(pattern: string) => boolean>
  backfillObservableInput?(input): void     // 注入遗留/派生字段（不修改原始输入）
  
  // === UI 渲染 ===
  renderToolUseMessage(input, options): React.ReactNode
  renderToolResultMessage?(content, progressMessages, options): React.ReactNode
  renderToolUseProgressMessage?(progressMessages, options): React.ReactNode
  renderGroupedToolUse?(toolUses, options): React.ReactNode | null
  renderToolUseRejectedMessage?(input, options): React.ReactNode
  renderToolUseErrorMessage?(result, options): React.ReactNode
  renderToolUseTag?(input): React.ReactNode
  renderToolUseQueuedMessage?(): React.ReactNode
  
  // === 搜索 ===
  extractSearchText?(out: Output): string
  isResultTruncated?(output: Output): boolean
  getToolUseSummary?(input): string | null
  getActivityDescription?(input): string | null
  
  // === 性能 ===
  inputsEquivalent?(a, b): boolean         // 重复调用去重
  getPath?(input): string                  // 文件路径（用于工作树重写）
}
```

这个接口涵盖了工具的**运行时行为**、**权限控制**、**UI 渲染**和**性能优化**四个维度。

## buildTool()：工具工厂函数

为了避免每个工具都实现所有接口方法，`buildTool()` 提供安全默认值：

```typescript
const TOOL_DEFAULTS = {
  isEnabled: () => true,
  isConcurrencySafe: (_input?) => false,      // 默认：不并发安全
  isReadOnly: (_input?) => false,             // 默认：有写操作
  isDestructive: (_input?) => false,
  checkPermissions: (input, _ctx?) => 
    Promise.resolve({ behavior: 'allow', updatedInput: input }),  // 默认：允许
  toAutoClassifierInput: (_input?) => '',     // 默认：跳过安全分类器
  userFacingName: (_input?) => '',
}

export function buildTool<D extends AnyToolDef>(def: D): BuiltTool<D> {
  return {
    ...TOOL_DEFAULTS,
    userFacingName: () => def.name,  // 默认：使用工具名
    ...def,                          // 用 def 覆盖所有默认值
  } as BuiltTool<D>
}
```

设计原则：**"fail-closed"**（安全默认）：
- `isConcurrencySafe: false` — 假设不能并发，出错时不会有竞争
- `isReadOnly: false` — 假设有写操作，出错时会触发权限检查
- `checkPermissions: allow` — 让通用权限系统处理，不重复逻辑

## 权限系统

### PermissionResult 类型

```typescript
type PermissionResult =
  | { behavior: 'allow'; updatedInput: Record<string, unknown> }
  | { behavior: 'deny'; message: string }
  | { behavior: 'ask'; message?: string; updatedInput?: Record<string, unknown> }
```

### 权限检查流程

1. `validateInput()` — 参数合法性检查（如路径是否在允许范围内）
2. `checkPermissions()` — 工具特定权限逻辑
3. 通用权限系统（`permissions.ts`）— alwaysAllow/alwaysDeny/alwaysAsk 规则
4. 用户确认（如果需要）

### 自动权限分类器

每个工具实现 `toAutoClassifierInput()` 提供分类器输入：

```typescript
// BashTool 示例
toAutoClassifierInput(input) {
  return input.command  // e.g. "git commit -m 'fix bug'"
}

// FileEditTool 示例
toAutoClassifierInput(input) {
  return `${input.file_path}: ${input.new_content?.slice(0, 200)}`
}

// 安全无关的工具返回空字符串（跳过分类器）
toAutoClassifierInput(_input) { return '' }
```

分类器会根据这些输入判断操作的安全性，在 YOLO 模式下自动批准安全操作。

## 并发安全性

`isConcurrencySafe()` 控制工具是否可以和其他工具调用并行执行：

```typescript
// 只读工具通常是并发安全的
isConcurrencySafe(input) {
  return true  // FileReadTool: 读文件无副作用
}

// 写操作工具通常不安全
isConcurrencySafe(input) {
  return false  // FileEditTool: 并发写可能导致冲突
}
```

当工具标记为 `isConcurrencySafe: false` 时，系统会等待其他正在执行的工具完成后才执行它（通过 `contextModifier` 机制序列化）。

## 工具结果大小控制

大型工具结果会被持久化到磁盘，模型只接收文件路径和预览：

```typescript
type Tool = {
  /**
   * Maximum size in characters for tool result before it gets persisted to disk.
   * Set to Infinity for tools whose output must never be persisted (e.g. Read,
   * where persisting creates a circular Read→file→Read loop).
   */
  maxResultSizeChars: number
}
```

- `FileReadTool.maxResultSizeChars = Infinity` — 读取结果不能持久化（会造成循环）
- `BashTool.maxResultSizeChars = 200_000` — Bash 结果超过 200k 字符持久化
- 工具结果持久化：`utils/toolResultStorage.ts`

持久化后，模型收到的 tool_result 类似：
```
<persisted-output>
Output too large (199.6KB). Full output saved to: /path/to/result.txt

Preview (first 2KB):
...
</persisted-output>
```

## backfillObservableInput()：观察前处理

这个方法允许工具在**不影响 Prompt Cache** 的情况下，为观察者（SDK stream、transcript、hooks）注入额外字段：

```typescript
/**
 * Called on copies of tool_use input before observers see it.
 * Mutate in place to add legacy/derived fields. Must be idempotent.
 * The original API-bound input is never mutated (preserves prompt cache).
 */
backfillObservableInput?(input: Record<string, unknown>): void
```

使用场景：工具重命名后，旧版 observers 可能期望旧字段名。`backfillObservableInput` 可以注入旧字段名（指向新字段的值），保持向后兼容。

## 中断行为

```typescript
interruptBehavior?(): 'cancel' | 'block'
```

- `'cancel'`：用户发新消息时取消正在运行的工具（适合搜索类工具）
- `'block'`（默认）：工具继续运行，新消息等待工具完成

## 渲染系统

每个工具可以自定义多种 UI 状态的渲染：

| 方法 | 触发时机 |
|------|----------|
| `renderToolUseMessage` | 工具被调用时（流式，参数可能不完整） |
| `renderToolUseProgressMessage` | 工具执行期间的进度更新 |
| `renderToolResultMessage` | 工具结果展示 |
| `renderToolUseRejectedMessage` | 用户拒绝工具调用时 |
| `renderToolUseErrorMessage` | 工具执行出错时 |
| `renderGroupedToolUse` | 多个同类型工具并行调用时的批量展示 |
| `renderToolUseQueuedMessage` | 工具在队列等待时 |

**注意**：`renderToolUseMessage` 的 `input` 是 `Partial<>`，因为渲染在流式接收参数时就开始了（模型还没输出完整的工具输入）。

## findToolByName() 与别名

```typescript
export function toolMatchesName(
  tool: { name: string; aliases?: string[] },
  name: string,
): boolean {
  return tool.name === name || (tool.aliases?.includes(name) ?? false)
}

export function findToolByName(tools: Tools, name: string): Tool | undefined {
  return tools.find(t => toolMatchesName(t, name))
}
```

工具可以有别名（`aliases`），用于向后兼容工具重命名。查找时同时检查主名称和别名。

## Tools 类型

```typescript
// 工具集合用 readonly 数组
export type Tools = readonly Tool[]
```

使用 `readonly` 防止运行时意外修改工具列表，提高类型安全性。

## MCP 工具的特殊处理

MCP 工具通过 `isMcp: true` 标记，有以下特点：

```typescript
type Tool = {
  isMcp?: boolean
  mcpInfo?: { serverName: string; toolName: string }  // 原始服务器名和工具名
}
```

MCP 工具的特殊逻辑：
1. 默认 `shouldDefer: true`（懒加载）
2. 使用 `inputJSONSchema` 而不是 Zod `inputSchema`
3. 工具名格式：`mcp__{serverName}__{toolName}`
4. 可通过 `_meta['anthropic/alwaysLoad']` 强制立即加载

## 完整工具列表索引

`source/src/tools/` 目录下的主要工具：

| 工具名 | 文件 | 功能 |
|--------|------|------|
| `Read` | FileReadTool | 读取文件内容 |
| `Write` | FileWriteTool | 写入文件 |
| `Edit` | FileEditTool | 精确字符串替换 |
| `Bash` | BashTool | 执行 Shell 命令 |
| `Glob` | GlobTool | 文件模式匹配 |
| `Grep` | GrepTool | 内容搜索 |
| `Agent` | AgentTool | 启动子 Agent |
| `ToolSearch` | ToolSearchTool | 懒加载工具搜索 |
| `Skill` | SkillTool | 执行 /slash 命令 |
| `WebFetch` | WebFetchTool | 获取网页内容 |
| `WebSearch` | WebSearchTool | 网络搜索 |
| `AskUserQuestion` | AskUserQuestionTool | 向用户提问 |
| `LSP` | LspTool | Language Server Protocol |
| `TodoWrite` | TodoWriteTool | Todo 列表管理 |
| `TaskCreate` | TaskCreateTool | 任务创建 |
| `NotebookEdit` | NotebookEditTool | Jupyter Notebook 编辑 |
| `SleepTool` | SleepTool | 等待（Proactive 模式） |
| `ExitPlanMode` | ExitPlanModeTool | 退出计划模式 |
| `EnterWorktree` | EnterWorktreeTool | 进入 Git Worktree |
