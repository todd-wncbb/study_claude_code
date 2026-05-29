# 权限与安全系统

## 权限模式（Permission Mode）

Claude Code 有四种权限模式，从最严格到最宽松：

```typescript
type PermissionMode =
  | 'default'            // 默认：危险操作需用户确认
  | 'acceptEdits'        // 自动接受文件编辑，其他需确认
  | 'bypassPermissions'  // 完全绕过权限检查（YOLO 模式）
  | 'plan'               // 计划模式：只允许只读工具
```

切换方式：
- `default` ↔ `acceptEdits`：通过 `--auto-approve-edit-tool` 或设置
- 进入 `bypassPermissions`：`--dangerously-skip-permissions`（仅某些场景可用）
- 进入 `plan`：`EnterPlanMode` 工具，退出通过 `ExitPlanMode`

## 权限规则系统

### 规则来源（Sources）

```typescript
type ToolPermissionRulesBySource = {
  project?: ToolPermissionRule[]   // 项目 settings.json
  user?: ToolPermissionRule[]      // 用户全局 settings.json
  managed?: ToolPermissionRule[]   // 管理员配置
  plugin?: ToolPermissionRule[]    // 插件注册的规则
}
```

### 规则类型

```typescript
type ToolPermissionRule = {
  toolName: string    // 工具名（如 "Bash", "Edit"）
  rule: string        // 规则值（如 "git *", "*.md"）
}
```

规则存在于三个列表中：
- `alwaysAllowRules`：自动允许
- `alwaysDenyRules`：自动拒绝
- `alwaysAskRules`：总是询问用户

### 规则匹配示例

```json
{
  "permissions": {
    "allow": [
      "Bash(git log)",
      "Bash(git status)",
      "Bash(git diff*)",
      "Read"
    ],
    "deny": [
      "Bash(rm -rf*)",
      "Bash(*--force-with-lease*)"
    ]
  }
}
```

`Bash(git *)` 格式通过 `preparePermissionMatcher()` 解析，匹配以 `git ` 开头的所有 Bash 命令。

## YOLO 模式自动分类器

当处于 `bypassPermissions` 模式时，系统使用**自动分类器**来判断操作风险：

```typescript
// utils/permissions/yoloClassifier.ts

export async function classifyToolUse(
  toolName: string,
  toolInput: unknown,
  classifierInput: unknown,  // tool.toAutoClassifierInput() 的返回值
): Promise<'safe' | 'risky'>
```

分类器基于**规则引擎**（不是 LLM），快速判断：
- `git commit` → safe
- `rm -rf /` → risky
- `curl ... | bash` → risky
- 文件读取 → safe
- 写入 `~/.bashrc` → risky

分类结果决定 YOLO 模式下是否自动批准。

## 权限拒绝追踪

```typescript
type DenialTrackingState = {
  consecutiveDenials: number     // 连续拒绝次数
  lastDeniedTool?: string        // 最后一个被拒绝的工具
  lastDeniedInput?: unknown
}
```

当同一工具被连续多次拒绝（`consecutiveDenials >= 3`）时，系统会：
1. 自动提示用户（`isAutoModeAvailable` 时）
2. 或直接提示模型换一种方式完成任务

这防止了模型在权限被拒绝后无限重试同一操作。

## prePlanMode 状态保存

进入计划模式时，当前权限模式被保存：

```typescript
type ToolPermissionContext = {
  mode: PermissionMode
  prePlanMode?: PermissionMode   // 进入 plan 模式前的状态
}
```

退出计划模式时恢复 `prePlanMode`，防止嵌套权限模式切换导致状态丢失。

## isBypassPermissionsModeAvailable

不是所有场景都允许绕过权限：

```typescript
type ToolPermissionContext = {
  isBypassPermissionsModeAvailable: boolean
}
```

以下场景中 `isBypassPermissionsModeAvailable = false`：
- 用户没有显式授权（未通过 trust dialog）
- 后台子 Agent（避免静默执行危险操作）
- MCP 工具（第三方工具有额外安全层）

## shouldAvoidPermissionPrompts

```typescript
type ToolPermissionContext = {
  shouldAvoidPermissionPrompts?: boolean
}
```

当 `true` 时，权限请求被自动拒绝（不显示 UI）。用于：
- 后台子 Agent（无法显示 UI）
- 非交互模式（`--print` 模式）

在这些场景中，模型必须只做已被预先授权的操作。

## awaitAutomatedChecksBeforeDialog

```typescript
type ToolPermissionContext = {
  awaitAutomatedChecksBeforeDialog?: boolean
}
```

当 `true` 时，在显示权限对话框前先等待：
- 自动分类器（YOLO classifier）
- Hooks（`PermissionRequest` hook）

这让 hooks 有机会自动批准/拒绝，减少用户看到的权限提示数量。

## Coordinator 模式的特殊权限

Coordinator 工作模式（ant-only 功能）下，工具调用先经过安全分类：

```typescript
// coordinator 模式下的权限流程
// 1. 收集所有工具调用
// 2. 并发运行安全检查（hooks + classifier）
// 3. 安全的调用自动批准
// 4. 需要用户确认的调用等待 UI 确认
// 5. 确认后才执行
```

## 磁盘持久化的权限规则

用户通过 UI 选择"始终允许"时，规则会持久化到 settings.json：

```typescript
// 用户点击 "Always allow Bash(git commit)"
// → 添加到 settings.json 的 permissions.allow 列表
// → 下次自动批准

{
  "permissions": {
    "allow": [
      "Bash(git commit*)"
    ]
  }
}
```

## Plugin-Only 模式

对于企业部署，管理员可以限制只允许使用 marketplace 插件：

```typescript
export function isRestrictedToPluginOnly(): boolean {
  return shouldAllowManagedHooksOnly() && !isSourceAdminTrusted('user')
}
```

在这种模式下：
- 用户无法修改权限设置
- 只有管理员批准的插件可以注册 hooks
- 自定义 Agent 被限制为只使用插件定义的 Agent

## 计划模式（Plan Mode）

计划模式是一种特殊的只读权限状态：

```typescript
// 进入计划模式
// 1. 保存当前 permissionMode 到 prePlanMode
// 2. 设置 permissionMode = 'plan'
// 3. 只有 isReadOnly: true 的工具可以执行
// 4. 模型生成计划但不实施变更

// 退出计划模式
// 1. 恢复 prePlanMode
// 2. 继续正常执行
```

用于"先计划再执行"的工作流，让用户在实施前审核计划。

## 敏感信息保护

Claude Code 有几个机制防止敏感信息泄露：

1. **`ANTHROPIC_HOOK_ENV_FILE`**：Hook 写入的环境变量不直接暴露在命令行参数中
2. **`AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS`**：强制开发者声明上报的 analytics 数据不包含代码或文件路径
3. **Undercover 模式**（ant-only）：隐藏模型名称和内部版本信息，防止泄露未公告的模型
