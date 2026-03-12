---
name: howard-marks-checklist
description: Howard Marks风格的投资决策检查清单技能。用于在投前评估中执行风险优先、周期定位、估值纪律与情绪反向校准。适用于用户要求做市场温度评估、资产定价审查、组合防守检查、泡沫风险识别，或希望把主观判断转为结构化清单时。
---

# Howard Marks Checklist

## Overview

使用本技能把“主观市场感觉”转成“结构化检查流程”。
核心目标不是预测拐点，而是：
1) 先识别不可接受的下行风险；
2) 判断所处周期位置；
3) 检查价格是否已透支未来；
4) 根据证据决定防守、观望或进攻。

## Tool

可以调用google-ai-mode skill来获取最新的市场数据、分析师报告、宏观经济指标等证据来支持判断。

## Workflow

按以下顺序执行，不要跳步：

1. **Reality check（现实校准）**
   - 先描述“现在是什么”，不要先讲“应该是什么”。
   - 避免使用无法验证的宏观预测作为主结论。

2. **Checklist scoring（清单评估）**
   - 逐条评估《The Poor Man's Guide to Market Assessment》扩写条目。
   - 每条必须给出：判断 + 证据 + 置信度（高/中/低）。

3. **Regime classification（市场状态归类）**
   - 统计左列（过热）与右列（低迷）命中数。
   - 输出：Overheated / Balanced / Depressed。

4. **Risk-first decision（风险优先决策）**
   - 先写“为什么可能亏钱（永久性损失路径）”。
   - 再写“为什么可能赚钱（回报来源）”。

5. **Action stance（行动姿态）**
   - 产出三档建议：Defensive / Neutral / Selective Aggressive。
   - 每档都要给触发条件与禁行条件（red flags）。

6. **文档生成**
   - 生成报告并保存到所处文件夹，命名格式：`[Period分析的时期]_HowardMarksChecklist_[生成日期YYYYMMDD].md`。
   - 每档都要给触发条件与禁行条件（red flags）。

7. **文档后进行质检**
   - 检查输出是否符合以下Required Output Format要求。
   - 如果不符合，进行调整。

## Required Output Format

严格按以下结构输出：

1. **Market Temperature Summary（3-6行）**
2. **Checklist Evidence Table（逐条）**
3. **Top 5 Red Flags（按严重度排序）**
4. **Second-Level Thinking Note（与市场共识的差异）**
5. **Action Stance（当前姿态 + 触发条件）**

详细模板见：`references/output-template.md`

## Checklist Source and Expanded Wording

完整扩写版见：`references/checklist-expanded.md`

使用规则：
- 每个条目都要回答“这对未来回报和风险意味着什么？”
- 不允许只给标签（如“乐观”“高估”）而无证据。
- 证据尽量详细，包括当时的主要媒体报道。
- 如果证据冲突，必须显式标注冲突点与不确定性。

## Guardrails

- **不要把波动率当成风险本体**：优先讨论永久性损失风险。
- **不要把短期价格走势当成基本面证据**。
- **不要在证据不足时给强结论**：改为“条件性判断 + 需要补充的数据”。
- **不要因为市场一致乐观而降低标准**。

