# CLAUDE.md 文件加载机制

## 文件加载顺序

CLAUDE.md 文件按以下顺序加载（后加载的优先级更高）：

```
优先级从低到高（后加载的覆盖之前的）：
1. Managed memory: /etc/claude-code/CLAUDE.md
   └── 系统管理员为所有用户设定的全局指令
   
2. User memory: ~/.claude/CLAUDE.md
   └── 用户的全局私人指令（所有项目通用）
   
3. Project memory: 从 CWD 向上到根目录查找：
   ├── CLAUDE.md
   ├── .claude/CLAUDE.md
   └── .claude/rules/*.md（所有 .md 文件）
   
4. Local memory（不提交到版本库）：
   └── CLAUDE.local.md（同样按层级查找）
```

核心代码：`source/src/utils/claudemd.ts`

## 目录遍历逻辑

```typescript
// 从当前目录向上遍历，直到根目录
// 越靠近 CWD 的文件优先级越高（因为后加载）
async function getProjectMemoryFiles(cwd: string): Promise<MemoryFile[]> {
  const files: MemoryFile[] = []
  let dir = cwd
  
  while (dir !== path.dirname(dir)) {  // 直到根目录
    // 检查 CLAUDE.md
    const claudeMd = await readMemoryFile(path.join(dir, 'CLAUDE.md'))
    if (claudeMd) files.unshift(claudeMd)  // unshift 使后面的覆盖前面的
    
    // 检查 .claude/CLAUDE.md
    const dotClaudeMd = await readMemoryFile(path.join(dir, '.claude', 'CLAUDE.md'))
    if (dotClaudeMd) files.unshift(dotClaudeMd)
    
    // 检查 .claude/rules/*.md
    const rulesDir = path.join(dir, '.claude', 'rules')
    const rulesFiles = await readRulesDir(rulesDir)
    files.unshift(...rulesFiles)
    
    dir = path.dirname(dir)
  }
  
  return files
}
```

**为什么越近越高优先级？**

因为 CLAUDE.md 文件按顺序拼接后发给模型，模型对最后出现的指令注意力更强。越接近当前工作目录的文件（通常是项目特定指令）比全局用户指令更具体，应该优先。

## @include 指令

CLAUDE.md 文件支持 `@` 包含其他文件的语法：

```markdown
# CLAUDE.md

@./shared-guidelines.md
@../common/rules.md
@~/personal-preferences.md

Project-specific instructions here...
```

```typescript
// 支持的格式：
// @path              相对路径（相对于当前文件）
// @./relative/path   明确的相对路径
// @~/home/path       家目录路径
// @/absolute/path    绝对路径

// 支持的文件扩展名（防止加载二进制文件）：
const TEXT_FILE_EXTENSIONS = new Set([
  '.md', '.txt', '.text',
  '.json', '.yaml', '.yml', '.toml',
  '.js', '.ts', '.py', '.rb', '.go', '.rs',
  // ... 代码文件
])
```

**循环引用防护**：`@include` 处理器追踪已处理的文件路径，防止 A → B → A 的循环引用。

**只在叶文本节点解析**：`@include` 在代码块（`\`\`\`` 或 `` ` ``）内部不生效，防止示例代码中的 `@import` 被意外解析。

## nested_memory 附件机制

CLAUDE.md 文件不直接放入 System Prompt，而是作为 **`nested_memory`** 类型的 `AttachmentMessage` 注入对话：

```typescript
// Tool.ts
type ToolUseContext = {
  nestedMemoryAttachmentTriggers?: Set<string>
  loadedNestedMemoryPaths?: Set<string>  // 已注入路径（防重复）
}
```

这个设计的好处：
1. **不污染 System Prompt**：CLAUDE.md 内容不会影响静态部分的 Cache 命中
2. **延迟加载**：按需注入，不是每次都加载所有 CLAUDE.md
3. **去重**：`loadedNestedMemoryPaths` 防止同一文件多次注入（LRU 缓存可能驱逐已加载文件的状态）

```typescript
// 注入 CLAUDE.md 为 nested_memory 附件
type AttachmentMessage = {
  type: 'attachment'
  attachment: {
    type: 'nested_memory'
    path: string       // CLAUDE.md 的绝对路径
    content: string    // 文件内容
    memoryType: 'user' | 'project' | 'local' | 'managed'
  }
}
```

## filterInjectedMemoryFiles()

`/context` 命令中的 Token 统计需要过滤掉通过 nested_memory 注入的文件（避免重复计算）：

```typescript
export function filterInjectedMemoryFiles(files: MemoryFile[]): MemoryFile[] {
  // 过滤掉通过 nested_memory 附件注入的文件
  // 这些文件的 tokens 会被单独计算
  return files.filter(f => f.type !== 'nested_memory')
}
```

## MEMORY_INSTRUCTION_PROMPT

所有 CLAUDE.md 文件内容前都会自动加一段提示：

```typescript
const MEMORY_INSTRUCTION_PROMPT =
  'Codebase and user instructions are shown below. Be sure to adhere to these instructions. IMPORTANT: These instructions OVERRIDE any default behavior and you MUST follow them exactly as written.'
```

这个强调语气是经过测试优化的，告诉模型 CLAUDE.md 的内容具有最高优先级，不应被其他指令覆盖。

## Max Character Count

```typescript
export const MAX_MEMORY_CHARACTER_COUNT = 40000  // 推荐最大 40k 字符
```

这是建议值而不是硬限制。超过此值时系统会给出警告，但仍然加载。实际上 CLAUDE.md 越长消耗的 token 越多，会加速上下文压缩的触发。

## CLAUDE.md vs auto memory 的区别

| 特性 | CLAUDE.md | auto memory |
|------|-----------|-------------|
| 由谁维护 | 人工编写 | Claude 自动维护 |
| 内容类型 | 指令、规范、约定 | 用户偏好、项目背景 |
| 提交版本库 | 通常提交（项目共享） | 不提交（个人/会话数据） |
| 变更频率 | 手动修改才变 | 每次对话可能更新 |
| 格式 | 自由格式 Markdown | 结构化 frontmatter |
| 加载时机 | 每次初始化 | 通过 MEMORY.md 索引按需读取 |

## InstructionsLoaded Hooks

当 CLAUDE.md 文件被加载时，可以触发 hooks：

```typescript
// 如果配置了 instructions_loaded hook，在文件加载后执行
if (hasInstructionsLoadedHook()) {
  await executeInstructionsLoadedHooks(memoryType, filePath, content)
}
```

这允许用户配置"当加载项目指令时做某些操作"的自动化脚本。
