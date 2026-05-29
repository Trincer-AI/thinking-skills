---
name: modelThinker
description: |
  多模型思维技能包。用于面对复杂问题、需要从多个角度分析、选择正确模型、或避免思维陷阱时激活。
  典型信号：模型选择困惑、多角度分析需求、预测判断、分布与风险评估、制度与机制设计。
  不适用于：信息完全对称的简单问题、单模型足够的情况、不需要预测的描述性查询。
  核心方法论：REDCAPE七用途 + 多模型组合交叉验证。
source_book: 《模型思维》Scott E. Page (2019)
---

# 模型思维 (The Model Thinker) — 技能包

## 目标

围绕 **"多模型交叉验证才能生成智慧"** 核心命题，提供从数据到智慧的分析框架。覆盖多模型思维基础、模型评估选择、分布与风险、行为与政策、系统动态、失败模式警示六大领域。

---

## 何时使用

用户面临以下场景时触发本技能包：

1. **复杂问题决策**：需要多角度分析、没有单一正确答案
2. **模型选择困惑**：面对多个模型不知如何选择
3. **预测与判断**：需要提升预测准确性的场合
4. **分布与风险评估**：极端事件可能性分析
5. **制度与机制设计**：理解为何某些制度失效
6. **团队与群体决策**：如何聚合多人智慧

**语言信号**（满足任一即应激活）：
- "应该用什么思维框架？"
- "为什么多人判断比一个人准？"
- "这个模型假设太简单了"
- "历史数据能预测未来吗？"
- "幂律分布还是正态分布？"
- "为什么每次变革都失败？"
- "相关性不等于因果性"
- "模型太多导致无法决策"

---

## 核心职责

1. 提供**多模型思维**基础框架（为何必须用多个模型）
2. 提供**模型评估**工具（偏差-方差权衡、过拟合、奥卡姆剃刀）
3. 提供**分布与风险**识别（幂律分布、尾部风险、小样本异常）
4. 提供**行为与政策**分析（理性基准、卢卡斯批判、行为反应）
5. 提供**系统动态**模型（马尔可夫模型、路径依赖、崎岖景观）
6. 提供**失败模式**警示（分析瘫痪、单模型偏见、相关性陷阱）

---

## 子技能分类

### 多模型思维基础 (Multi-Model Thinking Foundations)
| Skill | 名称 | 触发场景 |
|-------|------|----------|
| `multi-model-thinking` | 多模型思维 | 核心基础，其他所有skill的前置 |
| `multi-model-thinking-princ` | 多模型思考者原则 | 必须成为多模型思考者 |
| `all-models-wrong-useful` | 所有模型都是错的但有用 | 对模型持有正确态度 |
| `model-selection-wisdom` | 智慧是选择正确模型的能力 | 模型选择与智慧关系 |
| `multi-model-principle` | 多模型原则 | 用多个模型而非单一模型 |
| `diversity-prediction` | 多样性预测定理 | 模型多样性的误差抵消价值 |
| `condorcet-jury` | 孔多塞陪审团定理 | 多数投票准确率的数学证明 |
| `redcape` | REDCAPE七用途框架 | 模型的7大用途 |
| `wisdom-hierarchy` | 智慧层次结构 | 数据→信息→知识→智慧 |
| `more-models-not-fewer` | 更多模型而非更少 | 不确定性下的模型策略 |

### 模型评估与选择 (Model Evaluation)
| Skill | 名称 | 触发场景 |
|-------|------|----------|
| `bias-variance-tradeoff` | 偏差-方差权衡 | 模型复杂度选择 |
| `overfitting` | 过度拟合 | 高R²但泛化能力差 |
| `occams-razor` | 奥卡姆剃刀 | 不可过于简单化 |
| `model-reveals-conditions` | 模型揭示条件 | 条件性思维 |

### 分布与风险 (Distribution & Risk)
| Skill | 名称 | 触发场景 |
|-------|------|----------|
| `distribution-decision` | 分布决策 | 认识分布决定决策质量 |
| `distribution-neglect` | 分布忽略 | 只看均值忽略尾部 |
| `tail-risk` | 尾部风险 | 大事件可能性被低估 |
| `power-law-distribution` | 幂律分布 | 识别幂律特征 |
| `square-root-law` | 平方根法则 | 群体越小变差越大 |
| `small-sample-paradox` | 小样本悖论 | 小群体极端事件 |

### 决策与行为 (Decision & Behavior)
| Skill | 名称 | 触发场景 |
|-------|------|----------|
| `rational-actor-model` | 理性行为者模型 | 黄金基准而非现实 |
| `human-behavior-between` | 人类行为两极端之间 | 真实行为特征 |
| `lucas-critique` | 卢卡斯批判 | 政策变化引起行为反应 |
| `lucas-critique-counter` | 卢卡斯批判反制 | 历史数据模型失效警告 |

### 时间与变化 (Time & Change)
| Skill | 名称 | 触发场景 |
|-------|------|----------|
| `markov-model` | 马尔可夫模型 | 无记忆性统计均衡 |
| `path-dependence-critical-point` | 路径依赖与临界点 | 历史累积与突变时刻 |

### 系统与协调 (Systems & Coordination)
| Skill | 名称 | 触发场景 |
|-------|------|----------|
| `mechanism-design` | 机制设计四要素 | 制度失效诊断 |
| `fitness-landscape` | 崎岖景观模型 | 局部最优陷阱 |
| `one-to-many` | 一对多思维 | 跨领域模型迁移 |

### 失败模式警示 (Failure Mode Warnings)
| Skill | 名称 | 作用 |
|-------|------|------|
| `analysis-paralysis` | 分析瘫痪 | 模型过多导致无行动 |
| `financial-crisis-single-model` | 单模型偏见 | 单一模型导致金融崩溃 |
| `matthew-effect` | 马太效应 | 不平等自我强化 |
| `correlation-causation` | 相关性≠因果性 | 回归揭示相关不证明因果 |

---

## 路由原则

### 决策树

```
用户问题是什么类型？
│
├─ 我需要理解为什么要用多个模型？
│  └─ multi-model-thinking → redcape → all-models-wrong-useful
│
├─ 多个模型一起为什么效果更好？（数学原理）
│  └─ condorcet-jury + diversity-prediction
│
├─ 我应该如何选择/评估模型？
│  ├─ 模型太复杂/过拟合 → bias-variance-tradeoff → overfitting
│  ├─ 模型太简单 → bias-variance-tradeoff → occams-razor
│  └─ 模型揭示什么 → model-reveals-conditions
│
├─ 我在分析数据时是否考虑了分布形态？
│  ├─ 只看均值 → distribution-neglect → distribution-decision
│  ├─ 幂律分布特征 → power-law-distribution
│  ├─ 尾部风险 → tail-risk
│  └─ 小样本极端值 → square-root-law / small-sample-paradox
│
├─ 政策/环境变化会影响行为吗？
│  ├─ 是 → lucas-critique
│  └─ 历史数据预测失效 → lucas-critique-counter
│
├─ 如何设计一个激励相容的机制？
│  └─ mechanism-design（四要素诊断）
│
├─ 系统长期会走向何方？
│  ├─ 无记忆性状态转移 → markov-model
│  ├─ 历史累积与突变 → path-dependence-critical-point
│  └─ 局部最优陷阱 → fitness-landscape
│
├─ 如何提升预测/决策质量？
│  └─ more-models-not-fewer → model-selection-wisdom
│
└─ 我是否陷入了某种思维陷阱？
   ├─ 分析过多无法行动 → analysis-paralysis
   ├─ 单一模型偏见 → financial-crisis-single-model
   ├─ 相关性当因果性 → correlation-causation
   └─ 不平等的自我强化 → matthew-effect
```

### 学习路径（8层递进）

| 层级 | 内容 | 代表技能 |
|------|------|----------|
| 第1层 | 入门基础 | multi-model-thinking, redcape, all-models-wrong-useful |
| 第2层 | 数学支撑 | condorcet-jury, diversity-prediction, wisdom-hierarchy |
| 第3层 | 评估工具 | bias-variance-tradeoff, overfitting, occams-razor |
| 第4层 | 分布与风险 | distribution-decision, power-law, tail-risk |
| 第5层 | 行为与政策 | rational-actor-model, lucas-critique |
| 第6层 | 系统动态 | markov-model, fitness-landscape, mechanism-design |
| 第7层 | 应用实践 | more-models-not-fewer, one-to-many |
| 第8层 | 失败模式 | analysis-paralysis, correlation-causation |

---

## 多技能串联策略

| 场景 | 技能组合 | 说明 |
|------|----------|------|
| 多模型价值（数学） | `condorcet-jury + diversity-prediction` | 多数投票准确率 + 误差抵消机制 |
| 政策评估（完整） | `lucas-critique + mechanism-design` | 行为反应分析 + 制度失效诊断 |
| 模型评估（完整） | `bias-variance-tradeoff + overfitting + occams-razor` | 复杂度权衡 + 两端问题 |
| 系统动态（完整） | `markov-model + fitness-landscape` | 均衡收敛 + 局部最优陷阱 |
| 分布风险（完整） | `distribution-decision + power-law-distribution + tail-risk` | 分布认知 + 幂律识别 + 尾部风险 |
| 行为模型（完整） | `rational-actor-model + human-behavior-between` | 理性基准 + 真实行为特征 |

---

## 失败与回退策略

| 情况 | 回退方案 |
|------|----------|
| 模型选择困惑 | 回退到 `multi-model-thinking` 重新理解多模型价值 |
| 分析过多无法行动 | `analysis-paralysis` + 设置决策截止日期 + 模型上限(≤3) |
| 预测失效 | 检查是否过度依赖单模型 → `financial-crisis-single-model` |
| 相关性误当因果 | `correlation-causation` 检验三种因果可能性 |
| 变革总是失败 | `fitness-landscape` 分析转型成本与局部最优陷阱 |
| 政策效果与预期不符 | `lucas-critique` 检查行为反应 |
| 历史数据预测失效 | `lucas-critique-counter` + `distribution-decision` 检查分布变化 |

---

## 示例

### 示例1: 模型选择困惑
**用户**: "我应该用什么思维框架来分析这个问题？"

路由过程：
1. 确认问题类型 → 多角度分析需求
2. 激活基础框架 → `multi-model-thinking`
3. 若需理解模型用途 → + `redcape`
4. 若需理解为何单模型不够 → + `all-models-wrong-useful`

### 示例2: 预测质量提升
**用户**: "为什么多人判断比一个人判断更准？"

路由过程：
1. 数学原理解释 → `condorcet-jury`（多数投票准确率）
2. 误差抵消机制 → + `diversity-prediction`（多样性预测定理）
3. 实际应用 → `more-models-not-fewer`

### 示例3: 变革失败分析
**用户**: "为什么我们每次组织变革都走回头路？"

路由过程：
1. 系统动态分析 → `fitness-landscape`（崎岖景观模型）
2. 识别局部最优陷阱 → 分析转型成本
3. 若涉及制度问题 → + `mechanism-design`（四要素诊断）

---

## 审计信息

- **技能包版本**: v1.0
- **子技能数量**: 32
- **构建时间**: 2026-05-29
- **源材料**: 《模型思维》Scott E. Page (2019)