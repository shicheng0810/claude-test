---
type: reference
date: 2026-05-14
tags: [evaluation, external-tools, decision-record]
related: [[memory_system]], [[ecc_workflow]], [[hermes_self_evolution_policy]]
---

# 外部工具评估 — 2026 年 5 月

评估了 6 个开源项目对当前 Claude 系统的提升点。**全部跳过整体安装**；每个借鉴 2–3 条 prompt 级或文件约定级洞见。

## 评估结论一览

| 项目 | 跳过原因 | 借鉴去向 |
|---|---|---|
| claude-mem | SQLite/FTS5/Chroma + 本地 worker，与文件式记忆 + MEMORY.md 索引架构敌对 | 2 条规则进 [[memory_hygiene]]（渐进披露 + 引用规范）|
| letta (前 MemGPT) | Postgres + REST + Web ADE 平台，与 Hermes 完全重叠 | 3 条 prompt 规则 + Hermes 夜间 janitor cron |
| deer-flow | LangGraph 多 agent runtime，与 planning-with-files + ECC long-task + Hermes 100% 重叠 | 2 条规则进 [[planning_scope]] wrapper（scope.json + 归因 progress）|
| prompt-optimizer | GUI Web 工具，AGPL-3.0；但能力空白 | 移植为新 skill [[optimize_prompt]] + [[compare_prompts]] |
| claude-flow / ruflo | Queen-worker + SQLite swarm + 27 hooks，70%+ 重叠且 alpha 抖动严重 | SPARC 五段模板备查（暂不做）|
| wshobson/agents | 185 个 agent 会把 ECC 埋葬 | 精选 3 个：prompt-engineer / architect-review / database-architect + `model:` frontmatter 约定 |

## 关键技术修正（相对初评）

- **`model:` frontmatter 适用范围**：仅 `~/.claude/commands/*.md` 与 `~/.claude/agents/*.md`，**不适用于 SKILL.md**（skills 在主上下文运行，没有独立模型字段）
- **AGPL-3.0 合规**：个人非分发使用不触发 AGPL 传染条款；prompt-optimizer 的 meta-prompt 采 adapt-and-attribute（frontmatter 标 `derived-from:`）

## 未来回看触发条件

下次重新评估的合理触发：
- 任一项目发布 2.0 重大架构变更
- 用户工作流出现明确缺口（如批量 prompt A/B 测试无法用 `/compare-prompts` 满足）
- 出现新项目填补"规范驱动开发"空白（届时考虑 [[sparc_skill]]）

否则**至少 12 个月**不重评同一批项目（避免重复研究消耗）。

## 落地产物

见对应记忆条目与 SKILL.md：
- [[optimize_prompt]] / [[compare_prompts]] / [[memory_hygiene]] / [[planning_scope]]
- `~/.claude/agents/prompt-engineer.md`
- `~/.claude/agents/architect-review.md`
- `~/.claude/agents/database-architect.md`
- ECC commands 的 `model:` 字段（见 CHANGES.md）
- Hermes cron `memory-janitor`（review-only）
