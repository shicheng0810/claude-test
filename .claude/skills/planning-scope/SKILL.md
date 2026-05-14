---
name: planning-scope
description: 在 planning-with-files 派发子 agent 前，生成显式 scope.json（task / allowed_tools / context_files / stop_condition / max_tokens）并写入 task 目录；并在每步完成后向 progress.md 追加归因行（step_id | agent | files_produced | tokens_used）。不修改 planning-with-files 源码；通过 PreToolUse(Task) hook 触发。Use when planning-with-files 正在派发子 agent，或用户手动要求生成子任务作用域。
---

# planning-scope

把 deer-flow 的两条规则（显式作用域包 + 归因感知 progress）叠加到 planning-with-files，**不动 plugin 源码**。

## 何时触发

两个入口：

1. **自动**：`PreToolUse(Task)` hook 调用本 skill（见 `settings.json` 片段）。每次 planning-with-files 准备 spawn 子 agent 时，hook 先跑此 skill 生成 scope.json。
2. **手动**：`/planning-scope <task-id>` 显式触发，用于检查现有 task 的 scope 完整性。

## scope.json 字段（强制）

```json
{
  "task_id": "T-2026-05-14-a3f",
  "task": "实现 /optimize-prompt 的 iterate 子命令",
  "allowed_tools": ["Read", "Edit", "Write", "Glob", "Grep"],
  "context_files": [
    ".claude/skills/optimize-prompt/SKILL.md",
    ".claude/skills/optimize-prompt/templates/iterate.md"
  ],
  "stop_condition": "新版本 v(N+1).md 已写入且 frontmatter 完整",
  "max_tokens": 8000,
  "parent_plan": "task_plan.md#section-3"
}
```

落盘到：`<task-dir>/scope.json`（task-dir 由 planning-with-files 决定）。

## progress.md 归因格式

每步追加一行（TSV 兼容）：
```
<ISO timestamp>\t<step_id>\t<agent_name>\t<files_produced_csv>\t<tokens_used>\t<status>
```

`status` ∈ {ok, partial, failed}。

## 实现要点

- scope.json 缺失时**阻止** Task 调用，提示用户补齐
- `allowed_tools` 与父任务允许工具的并集求交集；不允许放宽
- `max_tokens` 上限由父 plan 提供；超出时降到父值
- 写 progress.md 用 append-only，永不重写

## 配套 hook（settings.json 片段，见 CHANGES.md）

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Task",
        "hooks": [{"type": "skill", "name": "planning-scope"}]
      }
    ]
  }
}
```

## 边界

- ❌ 不修改 planning-with-files plugin 任何文件
- ❌ 不替子 agent 决策；只生成约束包
- ✅ 兼容用户已有 task_plan.md / findings.md / progress.md 文件结构
