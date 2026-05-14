---
name: memory-hygiene
description: 审计 MEMORY.md 与 memory/*.md，按 4 条规则（Replace-not-append / Dedup-at-write / Progressive-disclosure / Cite-on-recall）找出违规并产出修复提议。不自动改写文件。Use when 用户要求清理记忆、检查记忆健康度，或在大量新事实写入后做一次审计。
---

# memory-hygiene

被动规则已经在 `~/.claude/MEMORY.md` 顶部"读写约束"段强制每次读写都遵守。本 skill 用于**显式审计**：跑一次，找出历史违规，提出合并/链接/重写建议。

## 4 条规则（与 MEMORY.md 顶部一致）

1. **Replace-not-append**：MEMORY.md 索引每段软上限 N 行（默认 N=15）。新增取代旧时改用 frontmatter `replaces: [[old_fact]]` 链接，而不是直接覆盖。
2. **Dedup-at-write**：写新事实前 grep 现有事实；语义重复（≥80% 重合）则在新文件 frontmatter `merges: [[existing_fact]]` 链接而非新建。
3. **Progressive-disclosure**：读取顺序固定为 MEMORY.md 一行 → 决定是否打开事实全文。事实文件第一行必须是 ≤80 字符的摘要（独立成段）。
4. **Cite-on-recall**：召回事实时必须引用源 `[[fact_name]]`；无引用的"模型记得"视为不可信。

## 审计流程

```
/memory-hygiene [memory-dir]
```

默认 `memory-dir` = `~/.claude/projects/<当前 project>/memory/`。

按规则逐条扫描，输出报告到 `<memory-dir>/hygiene-report-<ISO日期>.md`：

### 规则 1 违规
- MEMORY.md 每段行数；超 N 的段列出，并列出该段中最旧的 3 条候选迁移

### 规则 2 违规
- 用文件名相似度 + 第一行摘要相似度做对偶比较（O(n²) 但 n 通常 <500，跑得动）
- 输出疑似重复对：`[[a]] ↔ [[b]]`，附上两条摘要原文供人工判定
- **不自动合并**；建议如何合并（哪个保留、哪个改 `merges:`）

### 规则 3 违规
- 列出"第一行不是摘要" 或 "摘要 >80 字" 的事实文件
- 提议改写后的摘要（候选，需用户确认）

### 规则 4 违规（best-effort）
- 扫近期 `<memory-dir>/review.md` 与 chat 转录（如果可读）找无 `[[...]]` 的事实表述
- 这条只能 best-effort，做不到也别假装做到

## 输出格式

```
# Hygiene Report — <ISO date>

## Summary
- 规则 1 违规：N 段
- 规则 2 违规：M 对疑似重复
- 规则 3 违规：K 条摘要不规范
- 规则 4 违规：L 处疑似（best-effort）

## 详情
<逐条列出，每条带建议但不自动应用>
```

## 边界

- ❌ 不自动改写任何 `memory/*.md` 或 `MEMORY.md`
- ❌ 不删文件（合并提议由用户执行）
- ✅ 可与 Hermes 夜间 cron `memory-janitor` 配合：cron 跑此 skill 的逻辑，结果写 `memory/review.md`，本 skill 是同逻辑的手动入口
