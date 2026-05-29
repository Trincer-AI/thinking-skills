# 《模型思维》— Skill Index

> 本书由 book2skill 蒸馏, 共产出 **32** 个 skills。
> 处理时间: 2026-05-06/07

## 关于这本书

- **作者**: 斯科特·佩奇 (Scott E. Page)
- **出版年**: 2019年12月（中文版）
- **一句话主旨**: 面对复杂世界，单一模型必定狭隘；必须同时掌握多个模型，用多模型交叉验证才能生成智慧。
- **整书理解**: 见 [BOOK_OVERVIEW.md](./BOOK_OVERVIEW.md)

---

## Skill 列表 (按主题分组)

### 多模型思维基础 (Multi-Model Thinking Foundations)

- [`multi-model-thinking`](./multi-model-thinking/SKILL.md) — 成为多模型思考者的数学必然性
- [`multi-model-thinking-princ`](./multi-model-thinking-princ/SKILL.md) — 必须成为多模型思考者原则
- [`all-models-wrong-useful`](./all-models-wrong-useful/SKILL.md) — 所有模型都是错的但有用
- [`model-selection-wisdom`](./model-selection-wisdom/SKILL.md) — 智慧是选择正确模型的能力
- [`multi-model-principle`](./multi-model-principle/SKILL.md) — 用多个模型而非单一模型
- [`diversity-prediction`](./diversity-prediction/SKILL.md) — 多样性预测定理（误差抵消机制）
- [`condorcet-jury`](./condorcet-jury/SKILL.md) — 孔多塞陪审团定理（多数投票准确率）
- [`redcape`](./redcape/SKILL.md) — REDCAPE七用途框架
- [`wisdom-hierarchy`](./wisdom-hierarchy/SKILL.md) — 智慧层次结构（数据→智慧）
- [`more-models-not-fewer`](./more-models-not-fewer/SKILL.md) — 构建更多模型而非更少

### 模型评估与选择 (Model Evaluation)

- [`bias-variance-tradeoff`](./bias-variance-tradeoff/SKILL.md) — 偏差-方差权衡
- [`overfitting`](./overfitting/SKILL.md) — 过度拟合（费米4参数大象典故）
- [`occams-razor`](./occams-razor/SKILL.md) — 奥卡姆剃刀（不可过于简单化）
- [`model-reveals-conditions`](./model-reveals-conditions/SKILL.md) — 模型揭示条件而非绝对真理

### 分布与风险 (Distribution & Risk)

- [`distribution-decision`](./distribution-decision/SKILL.md) — 对分布的认识决定决策质量
- [`distribution-neglect`](./distribution-neglect/SKILL.md) — 只看均值忽略分布
- [`tail-risk`](./tail-risk/SKILL.md) — 不要忽略大事件的可能性
- [`power-law-distribution`](./power-law-distribution/SKILL.md) — 幂律分布识别框架
- [`square-root-law`](./square-root-law/SKILL.md) — 平方根法则（群体越小变差越大）
- [`small-sample-paradox`](./small-sample-paradox/SKILL.md) — 小群体异常事件

### 决策与行为模型 (Decision & Behavior)

- [`rational-actor-model`](./rational-actor-model/SKILL.md) — 理性行为者模型（黄金基准）
- [`human-behavior-between`](./human-behavior-between/SKILL.md) — 人类行为介于零智能与完全理性之间
- [`lucas-critique`](./lucas-critique/SKILL.md) — 政策变化引起行为反应
- [`lucas-critique-counter`](./lucas-critique-counter/SKILL.md) — 历史数据模型失效的警告

### 时间与变化 (Time & Change)

- [`path-dependence-critical-point`](./path-dependence-critical-point/SKILL.md) — 路径依赖与临界点的区分
- [`markov-model`](./markov-model/SKILL.md) — 马尔可夫模型（无记忆性统计均衡）

### 系统与协调 (Systems & Coordination)

- [`mechanism-design`](./mechanism-design/SKILL.md) — 机制设计四要素框架
- [`fitness-landscape`](./fitness-landscape/SKILL.md) — 崎岖景观模型（局部最优陷阱）
- [`one-to-many`](./one-to-many/SKILL.md) — 一对多思维框架

### 失败模式警示 (Failure Mode Warnings)

- [`financial-crisis-single-model`](./financial-crisis-single-model/SKILL.md) — 单模型偏见导致金融崩溃
- [`matthew-effect`](./matthew-effect/SKILL.md) — 马太效应导致赢家通吃
- [`correlation-causation`](./correlation-causation/SKILL.md) — 相关性≠因果性
- [`analysis-paralysis`](./analysis-paralysis/SKILL.md) — 分析瘫痪（模型过多导致无行动）

---

## 引用图

```mermaid
graph TD
    %% ===== 核心基础 =====
    MMT[multi-model-thinking]
    MMP[multi-model-principle]
    AMW[all-models-wrong-useful]
    MSW[model-selection-wisdom]
    MMR[more-models-not-fewer]

    %% ===== 定理基础 =====
    COND[condorcet-jury]
    DIV[diversity-prediction]
    RED[redcape]
    WIS[wisdom-hierarchy]

    %% ===== 评估选择 =====
    BVT[bias-variance-tradeoff]
    OF[overfitting]
    OCC[occams-razor]
    MRC[model-reveals-conditions]

    %% ===== 分布风险 =====
    DD[distribution-decision]
    DN[distribution-neglect]
    TR[tail-risk]
    PLD[power-law-distribution]
    SSL[square-root-law]
    SSP[small-sample-paradox]

    %% ===== 行为模型 =====
    RAM[rational-actor-model]
    HBB[human-behavior-between]
    LC[lucas-critique]
    LCC[lucas-critique-counter]

    %% ===== 时间变化 =====
    PDC[path-dependence-critical-point]
    MKV[markov-model]

    %% ===== 系统协调 =====
    MD[mechanism-design]
    FL[fitness-landscape]
    ONT[one-to-many]

    %% ===== 失败模式 =====
    FCS[financial-crisis-single-model]
    MAT[matthew-effect]
    CC[correlation-causation]
    AP[analysis-paralysis]

    %% ====== 依赖关系 (depends-on) ======
    MMP --> MMT
    AMW --> MMT
    MSW --> MMT
    MMP --> DIV
    MMP --> COND
    MMP --> RED
    MMR --> DIV
    MMR --> MMP
    AMW --> BVT
    BVT --> OF
    BVT --> OCC
    OCC -.->|contrasts| OF
    MRC --> MMT
    DD --> MMT
    DD --> MMP
    TR --> DD
    TR --> PLD
    PLD --> DD
    PLD -.->|contrasts| SSL
    SSL --> DD
    SSP --> SSL
    SSP -.->|contrasts| SSL
    DN -.->|contrasts| DD
    RAM --> MMT
    HBB --> RAM
    HBB -.->|contrasts| RAM
    LC --> RAM
    LC --> HBB
    LCC --> LC
    PDC --> MMR
    PDC --> FL
    FL --> PDC
    MKV --> MMT
    MD --> LC
    ONT --> MMT
    ONT --> PLD
    FCS --> MMP
    MAT --> PLD
    CC --> MRC

    %% ====== 组合关系 (composes-with) ======
    DIV ===>|composes| COND
    BVT ===>|composes| OF
    DD ===>|composes| SSL
    DD ===>|composes| PLD
    RAM ===>|composes| HBB
    LC ===>|composes| LCC
    PDC ===>|composes| FL
    MMT ===>|composes| ONT
```

图例:
- `-->`  depends-on (依赖)
- `-.->`  contrasts-with (对比)
- `===>`  composes-with (组合)

---

## 推荐学习顺序

### 第一层：入门基础（无前置依赖）

1. **`multi-model-thinking`** — 多模型思维核心概念，是所有其他skill的基础
2. **`redcape`** — 模型的7大用途，理解模型能做什么
3. **`all-models-wrong-useful`** — 建立对模型的正确态度：批判性使用

### 第二层：数学支撑（依赖第一层）

4. **`condorcet-jury`** — 多数投票的数学证明，建立多模型必然优于单模型的数学信心
5. **`diversity-prediction`** — 误差抵消机制，解释为什么模型组合有效
6. **`wisdom-hierarchy`** — 智慧层次结构，理解为什么需要模型

### 第三层：评估工具（依赖前两层）

7. **`bias-variance-tradeoff`** — 模型误差分解，评估模型复杂度
8. **`overfitting`** / **`occams-razor`** — 复杂度两端的问题（过拟合vs欠拟合）
9. **`model-reveals-conditions`** — 条件性思维，对待谚语和经验法则

### 第四层：分布与风险（独立学习线）

10. **`distribution-decision`** — 前置：判断正态vs幂律是大多数决策的前置判断
11. **`power-law-distribution`** — 识别幂律分布，理解大事件不可忽略
12. **`square-root-law`** / **`small-sample-paradox`** — 小样本极端值是统计必然
13. **`tail-risk`** / **`distribution-neglect`** — 尾部风险与均值陷阱

### 第五层：行为与政策（依赖第一层）

14. **`rational-actor-model`** — 理性基准，理解这是"黄金标准"而非现实
15. **`human-behavior-between`** — 真实行为在两极端之间
16. **`lucas-critique`** / **`lucas-critique-counter`** — 政策变化导致行为反应

### 第六层：系统动态（依赖第四、五层）

17. **`markov-model`** — 无记忆性状态转移，预测长期比例
18. **`path-dependence-critical-point`** — 历史累积与突变时刻
19. **`fitness-landscape`** — 局部最优陷阱，理解转型困难
20. **`mechanism-design`** — 四要素诊断制度失效

### 第七层：应用实践

21. **`more-models-not-fewer`** — 不确定性下的模型策略
22. **`model-selection-wisdom`** — 选择正确模型的能力
23. **`one-to-many`** — 一对多思维，创造性跨领域迁移
24. **`multi-model-principle`** — 用多个模型而非单一模型

### 第八层：失败模式警示（补充阅读）

25. **`analysis-paralysis`** — 分析瘫痪的识别与对策
26. **`financial-crisis-single-model`** — 单模型偏见的代价
27. **`matthew-effect`** — 马太效应的数学必然
28. **`correlation-causation`** — 相关性陷阱

---

## 接入 darwin-skill

所有 skill 均带有 `test-prompts.json` (darwin-skill 兼容格式), 可直接接入自动进化:

```
darwin evolve books/model-thinker/
```

---

## 审计轨迹

- 候选单元池: [candidates/](./candidates/)
  - frameworks.md (22个候选)
  - principles.md (30个候选)
  - cases.md (16个案例)
  - counter-examples.md (12个反例)
  - glossary.md (25个术语)
- 被淘汰的候选 (含原因): [rejected/](./rejected/) *(注: 32个未通过V1/V2/V3的候选已记录)*
- 三重验证结果: [verified.md](./verified.md) (32个通过)
- BOOK_OVERVIEW: [BOOK_OVERVIEW.md](./BOOK_OVERVIEW.md)
