---
name: compare-prompts
description: 把 N 个 prompt 版本在同一测试输入上并排打分，输出对比表。复用 skill-creator 的 LLMJudge 评分；不用模型直觉。Use when 用户需要在 ≥2 个 prompt 版本中决定取舍。
---

# compare-prompts

不替用户选最优 prompt；只给可验证的并排分数让用户决定。

## 调用

```
/compare-prompts <版本 1 路径> <版本 2 路径> [...更多版本] <测试输入文件>
```

示例：
```
/compare-prompts .claude/prompts/login/v1.md v2.md v3.md tests/login.cases.json
```

## 输入约定

- **版本路径**：由 `/optimize-prompt` 产出的 `vN.md` 文件路径
- **测试输入文件**：JSON 数组，每个元素 `{"input": "...", "expected_traits": ["trait1", "trait2"]}`；traits 是可二值判定的输出特征（如"含 JSON 代码块"、"含错误处理建议"）
- 最少 2 个版本，最多 5 个；超过提示用户分批

## 评分协议（rubric，**不用模型直觉**）

针对每个 (版本, 测试输入) 组合：
1. 用该版本作为 prompt 调用模型，获取响应
2. 对 `expected_traits` 的每条做二值判定：响应是否包含/满足该 trait？
3. 调用 LLMJudge（来自 skill-creator）打总分 0–10，给出 ≤30 字理由
4. 记录 token 数（input + output）

## 输出格式

Markdown 表 + 推荐：

```
| 版本 | 测试 1 traits | 测试 2 traits | ... | 平均分 | 平均 tokens |
|---|---|---|---|---|---|
| v1 | 2/3 | 3/3 | ... | 7.2 | 320 |
| v2 | 3/3 | 3/3 | ... | 8.5 | 290 |
| v3 | 3/3 | 2/3 | ... | 7.8 | 410 |

最高分：v2（8.5）
最经济：v2（290 tokens）
理由：v2 在 trait 命中率最高的同时 token 最少；v3 输出膨胀但 trait 命中下降。
```

## 不做

- ❌ 不基于模型主观感觉打分；必须有 rubric + LLMJudge
- ❌ 不自动替用户选 prompt 替换原版；只输出报告
- ❌ 不在测试用例不足（<2 条）时给推荐；提示用户补测试
