# 应用指南：把本 repo 内容合并到 `~/.claude/`

本 repo 镜像了 `~/.claude/` 的目录结构，包含**新增**的 skills/agents/memory 文件。
另外有三类**修改型**改动无法在本 session 完成（因为本 repo 是空的，没有你本机的现有文件），需要你在本机手动应用：

1. T1.4 — ECC commands 加 `model:` frontmatter
2. T1.3 — `~/.claude/MEMORY.md` 顶部插入"读写约束"段
3. T2.2 — `~/.claude/settings.json` 加 PreToolUse(Task) hook
4. T2.1 — Hermes VPS 上创建 `memory-janitor` cron

## 应用顺序

```
1. 备份：cp -r ~/.claude ~/.claude.bak.$(date +%Y%m%d-%H%M%S)
2. 同步新文件（见下方"同步命令"）
3. 应用三类修改型改动（见下方）
4. 触发 Hermes cron 创建（见下方）
5. 跑验证（见原 plan 验证计划）
```

## 同步新文件

从本 repo（假设你 clone 到 `/path/to/repo`）：

```bash
# 直接覆盖式同步（已备份，安全）
rsync -av --ignore-existing /path/to/repo/.claude/ ~/.claude/
```

`--ignore-existing` 保护你既有的文件不被空 repo 中的（不存在的）版本覆盖。
**重要**：本 repo 完全没有触碰你的 `~/.claude/MEMORY.md`、`~/.claude/settings.json`、`~/.claude/commands/`、`~/.claude/projects/*/MEMORY.md` 等既有文件。

新增的 paths：
- `.claude/skills/optimize-prompt/{SKILL.md, templates/system.md, templates/user.md, templates/iterate.md}`
- `.claude/skills/compare-prompts/SKILL.md`
- `.claude/skills/memory-hygiene/SKILL.md`
- `.claude/skills/planning-scope/SKILL.md`
- `.claude/agents/prompt-engineer.md`
- `.claude/agents/architect-review.md`
- `.claude/agents/database-architect.md`
- `.claude/projects/-Users-chris0810-Documents-Claude/memory/external_tools_evaluation.md`

## 1. T1.4 — ECC commands `model:` 字段

对每个文件，在 frontmatter 中加/改 `model:` 字段。命令（按需调整路径）：

```bash
# 高质量评审 → opus
for f in ~/.claude/commands/ecc/security-review.md \
         ~/.claude/commands/ecc/review.md \
         ~/.claude/commands/ecc/quality-gate.md; do
  if ! grep -q '^model:' "$f"; then
    # 在 frontmatter 第一个 --- 之后插入
    sed -i.bak '0,/^---$/{//!b};/^---$/a\
model: opus
' "$f"
  else
    sed -i.bak 's/^model:.*/model: opus/' "$f"
  fi
done

# 低复杂度任务 → haiku
for f in ~/.claude/commands/ecc/update-docs.md; do
  if ! grep -q '^model:' "$f"; then
    sed -i.bak '0,/^---$/{//!b};/^---$/a\
model: haiku
' "$f"
  else
    sed -i.bak 's/^model:.*/model: haiku/' "$f"
  fi
done

# 其它 ECC commands 留空（继承）或 model: sonnet — 按需添加
```

**验证**：
```bash
grep -l '^model:' ~/.claude/commands/ecc/*.md
```

**不要做**：不要给 `~/.claude/skills/**/SKILL.md` 加 `model:` 字段 — 该字段对 skills 无效。

## 2. T1.3 — `~/.claude/MEMORY.md` 顶部插入"读写约束"段

把下面这段插入到 `~/.claude/MEMORY.md` 最顶部（在原有内容之前，但在任何 frontmatter 之后）：

````markdown
## 读写约束（每次读写记忆都要遵守）

1. **Replace-not-append**：MEMORY.md 索引每段软上限 15 行。新增取代旧时改用新事实文件的 frontmatter `replaces: [[old_fact]]` 链接，而不是直接在 MEMORY.md 中累加。
2. **Dedup-at-write**：写新事实前 `grep -ri "<关键词>" memory/`。语义重复（≥80% 重合）则在新文件 frontmatter `merges: [[existing_fact]]` 链接而非新建。
3. **Progressive-disclosure**：读取顺序固定为 MEMORY.md 一行摘要 → 决定是否打开事实全文。每个事实文件第一行必须是 ≤80 字符摘要，独立成段。
4. **Cite-on-recall**：召回事实时必须显式引用 `[[fact_name]]`。无引用的"模型记得"视为不可信，必须先 grep 验证。

显式审计入口：`/memory-hygiene`（不自动改写，只产出修复提议）。
````

如果你的 `~/.claude/MEMORY.md` 是项目级而非全局（`~/.claude/projects/<...>/MEMORY.md`），把上段插入对应文件顶部即可。

## 3. T2.2 — `~/.claude/settings.json` 加 PreToolUse(Task) hook

把下面 hook 合并进 `~/.claude/settings.json`（如果已有 `hooks` 字段，合并到 `PreToolUse` 数组中）：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Task",
        "hooks": [
          {
            "type": "skill",
            "name": "planning-scope"
          }
        ]
      }
    ]
  }
}
```

如果你不确定 hook type 是否支持 `skill`（取决于你的 Claude Code 版本），改用 command 触发：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Task",
        "hooks": [
          {
            "type": "command",
            "command": "echo 'reminder: ensure scope.json exists in current task dir before dispatch'"
          }
        ]
      }
    ]
  }
}
```

然后在 planning-with-files 的 task 启动 prompt 里显式指示"派发子 Task 前必须先调用 `/planning-scope <task-id>` 生成 scope.json"。

## 4. T2.1 — Hermes 夜间 `memory-janitor` cron

通过 MCP 工具创建（在 Claude Code 内）：

```
mcp__hermes-ops__cron_create
  name: memory-janitor
  schedule: "0 3 * * *"
  task: |
    扫描 ~/.claude/projects/*/memory/ 与 ~/.claude/memory/，应用 4 条规则（同 /memory-hygiene），
    输出修复提议到 ~/.claude/projects/<最近活跃 project>/memory/review.md。
    绝不修改任何现有 memory/*.md 或 MEMORY.md。
  notify:
    bridge: telegram
    summary_only_on: weekly_monday  # 不每日噪音
```

确认创建后第一次跑：
```
mcp__hermes-ops__cron_run_now name=memory-janitor
```

24h 后检查 `memory/review.md` 应有 ≥1 条提议，且 `git status` 应只显示 `review.md` 新增，无其它 memory 文件变更。

## 验证清单（与原 plan 一致）

跑完上面 1–4 步后，按原 plan 验证 1–10 项跑一遍：

1. `/optimize-prompt system "<原 prompt>"` → 产出 `v1.md` 含系统级改动
2. 连跑 3 次 `iterate` → v1/v2/v3 存在
3. `/compare-prompts v1 v2 v3 test.json` → 三列分数 + rubric 理由
4. `/memory-hygiene` → 识别 ≥1 条重复
5. MEMORY.md 顶部规则段已生效（手动 trace 一次写入流程）
6. `/ecc:update-docs` → Langfuse trace `claude-haiku-*`；`/ecc:review` → `claude-opus-*`
7. cron 24h 后 review.md 存在且无自动改写
8. `/planning-scope <task-id>` → scope.json + progress.md 归因行存在
9. architect-review subagent 触发 → 架构层评审输出
10. 回滚演练：`mv ~/.claude.bak.<ts>/* ~/.claude/`（仅在测试机做）

## 回滚

```bash
# 全回滚（用之前备份的目录）
rm -rf ~/.claude
mv ~/.claude.bak.<timestamp> ~/.claude
```

或者按文件局部回滚 — 所有 `sed -i.bak` 命令都留下 `.bak` 文件，直接 `mv *.bak <原文件名>` 即可。
