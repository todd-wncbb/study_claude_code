# Hooks 系统

## 概述

Claude Code 的 Hooks 系统允许用户在工具调用生命周期的关键节点执行自定义 Shell 脚本，实现自动化控制和集成。

核心文件：`source/src/utils/hooks.ts`

## Hook 事件类型

```typescript
type HookEvent =
  // 工具调用
  | 'PreToolUse'            // 工具调用前（可以阻止或修改）
  | 'PostToolUse'           // 工具调用成功后
  | 'PostToolUseFailure'    // 工具调用失败后
  
  // 会话生命周期
  | 'SessionStart'          // 会话开始
  | 'SessionEnd'            // 会话结束
  | 'SubagentStart'         // 子 Agent 启动
  | 'SubagentStop'          // 子 Agent 停止
  | 'Stop'                  // Claude 停止响应
  | 'StopFailure'           // Stop hook 失败
  
  // 用户交互
  | 'UserPromptSubmit'      // 用户提交消息
  | 'PermissionRequest'     // 权限请求
  | 'PermissionDenied'      // 权限被拒绝
  
  // 压缩
  | 'PreCompact'            // 压缩前
  | 'PostCompact'           // 压缩后
  
  // 文件/配置变化
  | 'FileChanged'           // 文件被修改
  | 'CwdChanged'            // 工作目录改变
  | 'ConfigChange'          // 配置改变
  | 'InstructionsLoaded'    // CLAUDE.md 加载
  
  // 任务
  | 'TaskCreated'           // 任务创建
  | 'TaskCompleted'         // 任务完成
```

## Hook 配置格式

在 `settings.json` 中配置 hooks：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "echo 'About to run bash command'"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit",
        "hooks": [
          {
            "type": "command",
            "command": "/usr/local/bin/lint-check"
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "osascript -e 'display notification \"Claude stopped\"'"
          }
        ]
      }
    ]
  }
}
```

## Hook 匹配器（Matcher）

不同 hook 类型支持不同的匹配粒度：

```typescript
type HookMatcher = {
  matcher?: string    // 工具名匹配（如 "Bash", "Edit", "Bash(git *)"）
  // 对于 Bash 等工具，可以带参数模式
}
```

`Bash(git *)` 这种语法允许只在特定 Bash 命令时触发 hook，通过 `Tool.preparePermissionMatcher()` 实现：

```typescript
// 工具为 hooks 提供 if 条件匹配器
preparePermissionMatcher?(input): Promise<(pattern: string) => boolean>
```

例如 BashTool 可以将 `git *` 模式匹配到 `git commit`、`git push` 等命令。

## Hook 输入（环境变量形式）

Hook 脚本通过**标准输入（stdin）接收 JSON**，同时有环境变量：

```typescript
// PreToolUse Hook 的输入
type PreToolUseHookInput = {
  session_id: string
  transcript_path: string
  tool_name: string
  tool_input: Record<string, unknown>  // 工具参数
  agent_id?: string                    // 子 Agent ID（如果是子 Agent 调用）
}
```

```typescript
// PostToolUse Hook 的输入
type PostToolUseHookInput = {
  session_id: string
  transcript_path: string
  tool_name: string
  tool_input: Record<string, unknown>
  tool_response: string | object  // 工具执行结果
}
```

## Hook 输出协议

Hook 脚本的退出码和 stdout 控制行为：

### PreToolUse Hook

```typescript
type SyncHookJSONOutput = {
  continue?: boolean      // false = 阻止工具执行
  stopReason?: string     // 阻止原因
  suppressOutput?: boolean // 隐藏 hook 输出
  
  // 权限相关
  permissionDecision?: 'allow' | 'deny' | 'skip'
  updatedInput?: Record<string, unknown>  // 修改工具输入
  
  // 向模型注入额外信息
  outputMessage?: string  // 注入到会话的额外消息
}
```

**关键能力**：
- `continue: false` → 阻止工具执行（类似 deny）
- `permissionDecision: 'allow'` → 自动批准（跳过用户确认）
- `updatedInput` → 修改工具参数（如规范化路径）

### PostToolUse Hook

PostToolUse Hook 可以向模型注入额外的反馈：

```typescript
type SyncHookJSONOutput = {
  outputMessage?: string  // 追加到工具结果后，作为额外上下文
  continue?: boolean      // false = 中断当前任务
}
```

用例：lint 工具在 Edit 后运行，发现错误时通过 `outputMessage` 告诉模型"你的代码有这些 lint 错误，请修复"。

## 异步 Hook

Hook 可以以异步模式运行（后台执行，不阻塞工具调用）：

```typescript
// Hook 脚本输出带 async: true
// { "async": true, "outputMessage": "..." }

type AsyncHookJSONOutput = {
  async: true
  outputMessage?: string  // 异步结果（通过 task-notification 返回）
}
```

异步 Hook 注册到 `AsyncHookRegistry`，结果通过 `<task-notification>` 消息返回给模型。

## UserPromptSubmit Hook

这个 hook 在用户消息提交时执行，可以修改消息内容或注入额外上下文：

```typescript
type UserPromptSubmitHookInput = {
  session_id: string
  transcript_path: string
  prompt: string  // 用户的原始输入
}
```

输出可以修改 prompt 或注入 system reminder：

```typescript
// 可以在用户消息前注入内容（作为 <user-prompt-submit-hook> 包装）
// Claude 被告知要把这些内容视为来自用户的消息处理
```

## PermissionRequest Hook（细粒度权限控制）

```typescript
type PermissionRequestHookInput = {
  session_id: string
  tool_name: string
  tool_input: Record<string, unknown>
  permission_requested: string  // 请求的权限描述
}

// Hook 输出
type PermissionRequestResult = {
  decision: 'allow' | 'deny' | 'skip'
  updatedInput?: Record<string, unknown>
  addToAlwaysAllow?: boolean  // 是否添加到 alwaysAllow 规则
}
```

这允许用户实现精细的权限自动化，如：
- 自动允许只读 Git 命令
- 自动拒绝向生产环境的推送
- 基于时间/情境的动态权限决策

## Hook 执行环境

```typescript
// Hook 脚本运行时获得的环境变量
{
  CLAUDE_SESSION_ID: string
  CLAUDE_TRANSCRIPT_PATH: string
  CLAUDE_CWD: string           // 当前工作目录
  CLAUDE_AGENT_ID?: string     // 子 Agent ID（子 Agent 调用时）
  ANTHROPIC_HOOK_ENV_FILE: string  // 可以写入新环境变量的文件路径
}
```

`ANTHROPIC_HOOK_ENV_FILE` 让 hook 脚本能持久化环境变量到下一个 hook 调用（类似 GitHub Actions 的 `$GITHUB_ENV`）。

## 插件 Hooks

插件（marketplace 插件）也可以注册 hooks，但受到额外的限制：

```typescript
// 只有官方 marketplace 白名单中的插件才能注册 hooks
const ALLOWED_OFFICIAL_MARKETPLACE_NAMES = [...]

if (!ALLOWED_OFFICIAL_MARKETPLACE_NAMES.includes(pluginName)) {
  // 阻止未授权插件注册 hooks
}
```

## Stop Hook

`Stop` hook 在 Claude 每次停止响应时执行：

```typescript
type StopHookInput = {
  session_id: string
  stop_hook_active: boolean  // 是否来自 Stop hook 触发
  transcript_path: string
}
```

用例：
- 播放音效通知用户 Claude 停止了
- 发送 Slack 消息
- 更新状态行（通过 `StatusLineCommandInput`）

## 状态行 Hook

```typescript
type StatusLineCommandInput = {
  command: 'status_line'
  status_line: string  // 显示在终端状态行的文本
}
```

Hook 脚本可以更新状态行，在 Claude 思考/工作时显示自定义状态。

## Hook 超时和错误处理

Hook 执行有超时控制：

```typescript
// 同步 hook 超时：影响工具调用，所以有较严格超时
// 异步 hook 超时：较宽松

// Hook 失败不会中断工具调用（除非明确 continue: false）
// 失败会记录到 transcript 但对模型透明
```

## 用于自动化的 PreToolUse Hook 模式

常见模式：自动批准安全操作

```bash
#!/bin/bash
# pre-tool-use.sh

INPUT=$(cat)
TOOL=$(echo $INPUT | jq -r '.tool_name')
COMMAND=$(echo $INPUT | jq -r '.tool_input.command // ""')

# 自动批准只读 git 命令
if [[ "$TOOL" == "Bash" ]] && [[ "$COMMAND" =~ ^git\ (status|log|diff|show|branch) ]]; then
  echo '{"permissionDecision": "allow"}'
  exit 0
fi

# 其他情况走默认流程
exit 0
```
