# 策略思维 — Skill 地图

## 依赖图 (mermaid)

```mermaid
graph LR
    %% 核心博弈论路径
    f01[look-ahead-reason-back] --> p18[p18-first-mover-advantage]
    f01 --> ce03[ce03-no-cooperation-finite-pd]
    f02[dominant-strategy] --> f03[iterated-dominance-elimination]
    f03 --> f04[nash-equilibrium]

    %% 承诺与风险路径
    f09[eightfold-path-credible-commitment] --> f08[brinkmanship]
    f08 -.-> f05[mixed-strategy-unpredictability]

    %% 混合策略理论
    f13[f13-minimax-theorem] --> f05

    %% TFT 正反两面
    f07[tft-four-principles] <--> ce02[ce02-tft-misunderstanding]
    ce03 -.-> f07

    %% 协调与投票
    f14[f14-coordination-failure] <--> f16[f16-condorcet-paradox]

    %% 组合关系标注
    f01 & p18
    f02 & f03 & f04
    f07 & ce02
    f09 & f08
```

## Skill 列表

| Skill | 名称 | 类型 | 依赖 | 触发场景 |
|-------|------|------|------|----------|
| f01 | look-ahead-reason-back | framework | — | 相继博弈决策 |
| f02 | dominant-strategy | framework | — | 同时博弈找优势策略 |
| f03 | iterated-dominance-elimination | framework | f02 | 逐步剔除简化博弈 |
| f04 | nash-equilibrium | framework | f02/f03 | 稳定均衡分析 |
| f05 | mixed-strategy-unpredictability | framework | f13 | 随机混合策略 |
| f07 | tft-four-principles | framework | — | 重复博弈合作 |
| f08 | brinkmanship | tactic | f09 | 边缘政策与危机 |
| f09 | eightfold-path-credible-commitment | framework | — | 建立可信承诺 |
| f13 | f13-minimax-theorem | theory | — | 零和博弈最优混合 |
| f14 | f14-coordination-failure | framework | — | 协调失败与锁定 |
| f16 | f16-condorcet-paradox | framework | — | 投票循环与悖论 |
| p18 | p18-first-mover-advantage | tactic | f01 | 谈判先出价优势 |
| ce02 | ce02-tft-misunderstanding | warning | — | TFT误会失效 |
| ce03 | ce03-no-cooperation-finite-pd | warning | f01 | 有限次合作不产生 |

## 依赖关系说明

### depends-on（单向依赖）
- `f03` → `f02`：劣势策略剔除需要优势策略识别作为前置
- `f04` → `f02/f03`：均衡策略需要先做优势/劣势分析
- `f05` → `f13`：混合策略依赖最小最大定理的理论基础
- `f08` → `f09`：边缘政策需要可信承诺的基础框架
- `p18` → `f01`：先出价优势依赖倒后推理分析
- `ce03` → `f01`：有限次合作失败依赖倒后推理框架

### contrasts-with（对比/警示）
- `ce02` ↔ `f07`：TFT失效 vs TFT四原则——同一策略的成功与失败条件
- `f14` ↔ `f16`：协调失败 vs 投票循环——集体非理性的两种机制

### composes-with（组合）
- `f01 + p18` = 完整谈判分析（倒后推理 + 先出价锚定）
- `f02 + f03 + f04` = 同时博弈完整分析（优势识别 → 劣势剔除 → 找均衡）
- `f07 + ce02` = 完整合作策略（正面原则 + 失败警告）
- `f09 + f08` = 承诺与威胁完整框架（如何建立可信度 + 如何用风险迫使对方）
- `f13 + f05` = 混合策略完整框架（理论基础 + 应用实践）

## 关键路径

1. **入门路径**: `f01 → f02 → f03 → f04`（核心博弈论）
2. **谈判分析**: `f01 + p18`（倒后推理 + 先出价）
3. **合作策略**: `f07 + ce02`（正+反，TFT成功与失败条件）
4. **承诺与风险**: `f09 → f08`（可信承诺 → 边缘政策）
5. **混合策略**: `f13 → f05`（最小最大定理 → 不可预测性应用）
6. **高级应用**: `f14 + f16`（协调失败 + 投票悖论，集体非理性）

## Skill 详情

### f01 - look-ahead-reason-back
向前展望，倒后推理。用于分析相继出招的博弈（轮流出招、有明确决策顺序）。
**组合**: `p18`（谈判先出价）、`ce03`（有限次合作失败）

### f02 - dominant-strategy
优势策略。用于分析同时出招博弈中是否存在"无论对手怎么做都更好"的策略。
**组合**: `f03`（剔除法）、`f04`（均衡分析）

### f03 - iterated-dominance-elimination
劣势策略剔除法。用于同时博弈中逐步剔除被支配策略，缩小博弈规模。
**依赖**: `f02`
**组合**: `f02`、`f04`

### f04 - nash-equilibrium
均衡策略。用于分析没有优势/劣势策略时的稳定状态。
**依赖**: `f02`、`f03`

### f05 - mixed-strategy-unpredictability
混合策略与不可预测性。用于需要真正不可预测的随机策略时。
**依赖**: `f13`
**组合**: `f08`（边缘政策的不确定性）

### f07 - tft-four-principles
以牙还牙四原则。用于反复互动的长期关系中建立和维护合作。
**对比**: `ce02`（误会失效）
**组合**: `ce02`

### f08 - brinkmanship
边缘政策。用于需要通过创造风险（而非确定性威胁）来迫使对手妥协的场合。
**依赖**: `f09`
**组合**: `f09`（可信承诺框架）、`f05`（不可预测性）

### f09 - eightfold-path-credible-commitment
建立可信承诺八正道。用于需要建立可信承诺/威胁的场合。
**组合**: `f08`（边缘政策）

### f13 - f13-minimax-theorem
最小最大定理。零和博弈的理论基石，提供混合策略的数学证明。
**组合**: `f05`（应用层面）

### f14 - f14-coordination-failure
协调失败与多人囚徒困境。用于"明明大家都理智，集体结果却很糟糕"的情形。
**对比**: `f16`（投票循环）
**组合**: `f16`

### f16 - f16-condorcet-paradox
孔多塞悖论与投票循环。用于理解多数投票为什么选不出最佳方案。
**对比**: `f14`（协调失败）
**组合**: `f14`

### p18 - p18-first-mover-advantage
谈判中"施比受更好"。用于商业谈判中先出价决策。
**依赖**: `f01`
**组合**: `f01`

### ce02 - ce02-tft-misunderstanding
以牙还牙在误会存在时失效。揭示TFT在高误会概率环境中的危险。
**对比**: `f07`（TFT四原则）
**组合**: `f07`

### ce03 - ce03-no-cooperation-finite-pd
囚徒困境合作无法在有限次重复博弈中自发产生。揭示有明确终点时合作不会自然产生。
**依赖**: `f01`
**组合**: `f01`、`f07`（TFT合作需要无限次前提）