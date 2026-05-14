---
name: optimize-prompt
description: 用三种模式之一优化 prompt — system（重写系统 prompt 的角色/约束/输出格式）、user（澄清 user prompt 的意图与上下文）、iterate（基于上一版差异精炼）。每次产出存为 `.claude/prompts/<name>/v<n>.md` 新版本，永不破坏旧版。Use when 用户要求优化、改写、提升某个 prompt 的质量。
derived-from: linshenkx/prompt-optimizer (AGPL-3.0; adapt-and-attribute, personal non-distribution use)
---

# optimize-prompt

针对**三种动词**触发不同 meta-prompt。每个动词解决不同问题，不要混用。

## 子命令

### `system <名称> [现有 prompt 或路径]`
重写**系统 prompt**：定义模型的角色、能力边界、输出格式、拒答条件。
- meta-prompt：`templates/system.md`
- 不改 user 意图，只改 system 框架。

### `user <名称> [现有 prompt 或路径]`
重写**用户 prompt**：澄清意图、补充上下文、显式化约束。
- meta-prompt：`templates/user.md`
- 不重新定义角色，只让一次性请求更清晰。

### `iterate <名称> [反馈]`
基于上一版差异精炼：读取最新 `vN.md` + 用户的不满意点，产出 `v(N+1).md`。
- meta-prompt：`templates/iterate.md`
- 必须能 grep 出上一版改了什么、为什么。

## 版本约定

- 路径：`.claude/prompts/<名称>/v<n>.md`
- frontmatter 必填：`version`, `mode` (system|user|iterate), `parent` (上一版相对路径或 null), `rationale` (本版改了什么)
- 永不覆盖旧版本；`iterate` 取最高 `v<n>` 作为父版本

## 流程

1. 若已有 `.claude/prompts/<名称>/` 目录 → 取 `vN.md` 最高版作为输入；否则要求用户提供原始 prompt
2. 读取 `templates/<mode>.md` 作为 meta-prompt
3. 把原 prompt 注入 meta-prompt 的 `{{INPUT}}` 占位符，调用模型
4. 落盘 `v(N+1).md`，frontmatter 完整
5. 输出：新版本路径 + 一句话改动摘要

## 与其它 skill 的关系

- 优化完成后建议跟 `/compare-prompts` 横向打分（如果有 ≥2 个候选）
- 复杂场景调用 `prompt-engineer` subagent（`~/.claude/agents/prompt-engineer.md`）做更深入的角色设计

## 边界

- 不修改用户原始 prompt 文件；只在 `.claude/prompts/<名称>/` 下新增
- 不接受同时 `system` + `user` 混合优化请求；提示用户分两步
