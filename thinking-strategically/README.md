# Thinking Strategically（策略思维）

> 在竞争性互动中，策略的本质是"向前展望，倒后推理"——预判对手反应，据此做出最优选择。

**来源**：《策略思维》(Thinking Strategically) — Avinash K. Dixit & Barry J. Nalebuff, 1991  
**技能包规模**：14 个子技能，覆盖博弈论核心框架

---

## 核心价值

| 问题 | 传统思维 | 策略思维 |
|------|---------|---------|
| "竞争对手降价了怎么办？" | 等着看 / 盲目跟进 | 倒后推理——预测对手后续反应，再决定是否跟进 |
| "谈判时先出价还是等？" | 看情况 / 凭直觉 | 先出价设定锚点，但要先倒后推理验证先动优势 |
| "威慑不被相信怎么办？" | 加强威胁力度 | 用风险迫使对方，而非确定性威胁（边缘政策） |
| "以牙还牙策略何时有效？" | 一直有效 | 需满足：无误会 + 无限次重复，否则会螺旋升级 |

---

## 技能包结构（4 大类 × 14 skills）

```
├── 核心方法论 Framework (9 skills)
│   ├── look-ahead-reason-back      # 向前展望，倒后推理（核心法则）
│   ├── dominant-strategy           # 优势策略识别
│   ├── iterated-dominance-elimination  # 劣势策略剔除
│   ├── nash-equilibrium            # 纳什均衡
│   ├── tft-four-principles         # 以牙还牙四原则
│   ├── eightfold-path-credible-commitment  # 可信承诺八正道
│   ├── mixed-strategy-unpredictability  # 混合策略与不可预测性
│   ├── f14-coordination-failure    # 协调失败
│   └── f16-condorcet-paradox       # 孔多塞投票悖论
│
├── 具体战术 Tactic (2 skills)
│   ├── p18-first-mover-advantage   # 先出价优势（"施比受更好"）
│   └── brinkmanship               # 边缘政策（创造风险迫使对方）
│
├── 理论基础 Theory (1 skill)
│   └── f13-minimax-theorem        # 最小最大定理
│
└── 失败模式警示 Warning (2 skills)
    ├── ce02-tft-misunderstanding  # TFT误会失效
    └── ce03-no-cooperation-finite-pd  # 有限次合作不产生
```

---

## 何时使用

**触发信号**（满足任一即应激活）：
- "竞争对手会怎么反应？"
- "如何让对方相信我会执行？"
- "这个局倒推回去会怎样？"
- "我应该先出价还是等对方先动？"
- "以牙还牙策略适合吗？"
- "确定性威胁对方不信怎么办？"
- "博弈论分析"

**不适用于**：单人决策（无互动）、完全合作场景（无需策略）、信息完全对称的简单市场

---

## 核心方法论：向前展望，倒后推理

**Look Ahead, Reason Back**

```
在决策树的末端（最后一步），谁有优势？
→ 倒数第二步的人！因为最后一步的人无法再选择
→ 以此倒推，每一步的最优选择是什么？
```

**关键洞察**：
- 最后一步往往是优势策略（没有"以后"需要考虑）
- 倒数第二步变成实质上的"最后一步"
- 连锁逻辑是分析有限次重复博弈的核心工具

---

## 技能路由决策树

```
用户问题是什么类型的博弈？
│
├─ 相继博弈（轮流出招，知道对手选择后再选）
│  └─ look-ahead-reason-back (f01)
│      ├─ 若需先出价分析 → + p18-first-mover-advantage
│      └─ 若涉及有限次重复 → + ce03-no-cooperation-finite-pd
│
├─ 同时博弈（双方同时选择，不知对手选什么）
│  ├─ 是否有"无论对手怎么选都更好"的策略？
│  │  ├─ 有 → dominant-strategy (f02) → iterated-dominance-elimination (f03) → nash-equilibrium (f04)
│  │  └─ 无 → 直接找均衡 → nash-equilibrium (f04)
│  └─ 是否需要不可预测性？
│     └─ mixed-strategy-unpredictability (f05) [依赖 f13-minimax-theorem]
│
├─ 重复博弈中的合作问题
│  ├─ 无误会/低风险 → tft-four-principles (f07)
│  ├─ 高误会概率 → ce02-tft-misunderstanding（配合f07使用）
│  └─ 有限次重复 → ce03-no-cooperation-finite-pd
│
├─ 承诺与威慑问题
│  ├─ 确定性承诺/威胁 → eightfold-path-credible-commitment (f09)
│  └─ 确定性威胁无效，需用风险 → brinkmanship (f08) [依赖f09]
│
├─ 多人/集体决策问题
│  ├─ 协调失败/多人囚徒困境 → f14-coordination-failure
│  └─ 投票循环/多数悖论 → f16-condorcet-paradox
│
└─ 零和博弈最优策略
   └─ minimax理论基础 → f13-minimax-theorem → mixed-strategy-unpredictability
```

---

## 关键概念速查

### 1. 优势策略 (Dominant Strategy)
> 无论对手怎么选，自己都更好的策略

如果存在优势策略，**一定要用它**——这是博弈论最简单的结论。

### 2. 纳什均衡 (Nash Equilibrium)
> 每个参与者的行动都是对对方行动的最佳回应

**关键反直觉洞察**：均衡不等于最优。囚徒困境中双方都背叛是均衡，但显然不是帕累托最优。

### 3. 以牙还牙 (TFT) 的四原则
1. **清晰**：让对方知道你将如何回应
2. **善良**：先合作，不主动背叛
3. **可激怒**：对方背叛后立刻报复
4. **宽容**：惩罚后愿意恢复合作

**但 TFT 有一个致命弱点**：在高误会概率环境中会螺旋升级。

### 4. 可信承诺八正道
1. 建立声誉（牺牲短期利益证明可信度）
2. 写合同（物理约束）
3. 烧桥（不可逆转的承诺）
4. 威胁升级（让对方相信你会执行）
5. 建立联盟（共担后果）
6. 利用制度（外部规则强制执行）
7. 创造依赖（让对方需要你）
8. 展示诚意（先做出可信的小承诺）

### 5. 边缘政策 (Brinkmanship)
> 不是用确定性威胁迫使对手接受，而是用**风险**迫使对手妥协

**关键要素**：
- 风险必须超出你的控制（否则对方认为你随时可以撤回）
- 对方必须有退路（接受你的条件以降低风险）
- 古巴导弹危机是教科书案例

---

## 典型场景应用

### 场景 1：价格战决策

**问题**：竞争对手刚宣布降价30%，我们要不要跟进？

**路由**：
1. 这是**相继博弈**（一方动后另一方反应）→ `look-ahead-reason-back`
2. 倒后推理：最后降价的会赢 → 双方都会从第1轮就开始降
3. 若这是**有限次**博弈 → 补充 `ce03-no-cooperation-finite-pd`
4. 若竞争需要长期维护 → 补充 `tft-four-principles`

### 场景 2：谈判先出价还是等

**问题**：商业谈判时先出价好还是后出价好？

**路由**：
1. 核心分析 → `look-ahead-reason-back`（倒后推理）
2. 先出价决策 → + `p18-first-mover-advantage`（"施比受更好"锚定效应）
3. 先出价设定锚点，但需要预测对方反应后倒推

### 场景 3：威慑不被相信

**问题**："我告诉供应商如果质量不达标我就换别家，但他们不信，怎么办？"

**路由**：
1. 这是**可信承诺**问题 → `eightfold-path-credible-commitment`
2. 分析8种建立可信承诺的方法
3. 若确定性承诺无效 → `brinkmanship`（用风险而非确定性威胁）
4. 创造"制度性风险"使承诺不可撤回

---

## 技能组合对照表

| 场景 | 技能组合 | 说明 |
|------|----------|------|
| 完整同时博弈分析 | `f02 + f03 + f04` | 优势识别 → 劣势剔除 → 均衡分析 |
| 完整合作策略 | `f07 + ce02` | TFT正面原则 + 误会失效警示 |
| 完整承诺框架 | `f09 + f08` | 可信承诺建立 + 边缘政策运用 |
| 完整混合策略 | `f13 + f05` | 理论基础 + 应用实践 |
| 完整谈判分析 | `f01 + p18` | 倒后推理 + 先出价锚定 |
| 集体非理性分析 | `f14 + f16` | 协调失败 + 投票悖论 |

---

## 失败回退策略

| 情况 | 回退方案 |
|------|----------|
| 无法确定最优策略 | 回退到 `look-ahead-reason-back` 做倒后推理 |
| 策略分析不稳定 | 考虑 `mixed-strategy-unpredictability` 引入随机性 |
| 合作失败 | 检查是误会问题(`ce02`)还是有限次问题(`ce03`) |
| 承诺不被相信 | 从 `eightfold-path-credible-commitment` 重做可信度分析 |
| 边缘政策失败 | 评估是否应撤退到 `f09` 重新建立确定性承诺 |
| 均衡不存在或太多 | 使用 `mixed-strategy-unpredictability` 混合策略 |

---

## 依赖关系图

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
```

---

## 文件结构

```
thinking-strategically/
├── SKILL.md                          # 技能包入口 + 路由决策树
├── INDEX.md                          # 技能地图 + 依赖图 + 学习路径
├── BOOK_OVERVIEW.md                  # 整书理解
├── README.md                         # 本文件
└── <skill-name>/                     # 14 个子技能目录
    ├── SKILL.md                      # RIA 结构技能定义
    └── test-prompts.json             # darwin-skill 兼容测试
```

---

## darwin-skill 兼容性

所有 14 个子技能均带有 `test-prompts.json`，符合 darwin-skill 自动进化标准。

---

## 许可

MIT License — 可自由使用、修改、分发