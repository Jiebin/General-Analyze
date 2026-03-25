---
name: analyze2-will
description: "深度分析 skill 套件。触发词：'analyze', 'deep dive', 'research', '分析', '深度分析', '研究一下', '帮我分析'。子 skill 可单独触发：/frame（问题拆解）、/collect（数据搜集）、/draft（报告撰写）、/critique（审查任意文档）、/quick（快速分析）。"
---

# analyze2-will

对 `$ARGUMENTS` 执行结构化深度分析。

## 子 skill 直接调用

以下 skill 可脱离 /analyze2-will 单独使用：

| 命令 | 用途 | 典型场景 |
|------|------|---------|
| `/frame <主题>` | 拆解研究框架 | 只需要研究框架，不想跑全流程 |
| `/collect <框架>` | 执行数据搜集 | 已有框架，直接搜集 |
| `/draft <数据包>` | 撰写分析报告 | 已有数据，直接写报告 |
| `/critique <文档>` | 审查任意 Markdown 文档 | 审查报告、方案、分析结论 |
| `/quick <主题>` | 快速3步分析 | 初步了解、时间紧迫 |

---

## /analyze2-will 全量流程

### Step 1 — Frame

调用 `/frame`，拆解研究框架，输出包含核心问题的 Framework JSON。

### Step 2 — 用户确认 ⏸️

展示研究框架，明确询问：
- 问题覆盖是否到位？
- 需要增删维度？
- 分析深度是否合适？

等待用户确认后继续。如用户直接确认，原样使用。

### Step 3 — Collect

调用 `/collect`，按 Task Card 格式逐问题搜集数据。
涉及加密货币主题时自动调用 Glassnode MCP。
输出标准化数据包。

### Step 4 — Draft

调用 `/draft`，基于数据包撰写结构化分析报告。

### Step 5 — Critique

调用 `/critique`，对报告做严格审查，输出评分与问题清单。
- 评分 ≥ 8 → 跳过修订，进入 Step 6
- 评分 < 8 → 针对问题清单定向修订，最多迭代 2 轮

### Step 6 — 输出

将最终报告写入 `分析报告_{主题}_{YYYYMMDD}.md`，保存至 `/mnt/user-data/outputs/`，并在对话中给出 3-5 句核心摘要。

---

## 异常处理

- **主题过宽**：核心问题超过 6 个时，主动建议用户缩窄范围或分批分析
- **数据空白**：某问题完全无数据时，在报告中标注「数据空白」，不用文字填充
- **用户中途调整**：Step 2 大幅修改框架后，从 Step 3 重新开始
