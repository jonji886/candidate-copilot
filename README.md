# Candidate Copilot

Candidate Copilot 是一个面向技术求职的 Skill 工作区，不是传统应用仓库。它把候选人画像、岗位判断、招呼语、岗位版简历、申请台账和同步规则拆成可复用的文档与工作流，供新人和 AGENT 直接按流程执行。

## 为什么要用这个 Skill

这个 Skill 主要解决求职过程里的几个重复痛点：

- 每个 JD 都要重新判断一次，容易靠感觉而不是证据做决定。
- 招呼语、简历和台账分散在不同地方，改一次就容易漏一次。
- 候选人事实、硬约束和搜索策略如果不统一，前后口径很容易打架。
- 沟通、投递和复盘如果没有固定流程，就很难知道到底是岗位不对、表达不对，还是简历证据不够。

这个 Skill 的作用是把这些动作标准化：先统一事实和边界，再分析 JD，再生成招呼语和岗位版简历，最后把结果沉淀到台账里。这样新人能更快上手，AGENT 也能更稳定地按同一套规则工作。

## 适合谁

- 正在用 Boss 直聘做“少投但精准”的技术求职者。
- 想把 JD 分析、招呼语、简历和台账串成固定流程的人。
- 需要 AGENT 按同一套事实和边界稳定工作的场景。

## 不适合谁

- 只想做批量海投、自动投递或浏览器自动化的人。
- 主要目标是非技术岗位、纯商务岗位或长期工单支持的人。
- 不希望维护候选人事实、搜索策略和申请台账的人。

## 目录一览

```text
.
├── README.md
├── AGENTS.md
├── SKILL.md
├── SPEC.md
├── CONTEXT.md
├── PROFILE.md
├── CANDIDATE_FACTS.md
├── SEARCH_STRATEGY.md
├── applications.csv
├── skills/
├── docs/adr/
├── templates/workspace/
└── runtime/reports/
```

首次使用时，`applications.csv` 和大部分用户文件通常还不存在，这是正常的。它们会在初始化工作区、整理候选人事实和开始跟进岗位后逐步生成。

## 流程图

### 首次初始化

```mermaid
flowchart TD
    A[打开仓库] --> B[读 README / AGENTS / SKILL]
    B --> C[检查 PROFILE / CANDIDATE_FACTS / SEARCH_STRATEGY]
    C --> D{文件是否存在}
    D -- 否 --> E[走初始化工作流]
    E --> F[整理候选人事实]
    F --> G[生成画像与搜索策略]
    G --> H[创建 applications.csv]
    D -- 是 --> I[进入日常使用]
    H --> I
```

### 日常使用

```mermaid
flowchart LR
    J[读取 JD] --> K[JD 分析]
    K --> L{建议}
    L -->|优先申请/有条件申请| M[生成招呼语]
    M --> N[等待 HR 回复]
    N --> O{是否非拒绝回复}
    O -->|是| P[生成岗位版简历]
    P --> Q[投递前检查]
    Q --> R[更新台账]
    O -->|否| S[记录无回复或停止原因]
    R --> T{是否需要同步}
    T -->|是| U[同步低敏字段到飞书 Base]
    T -->|否| V[结束]
    S --> V
    U --> V
```

## 这是给谁看的

- 新人：快速理解这个仓库在做什么，哪些文件该先读，哪些内容可以改。
- AGENT：进入任务前先确定术语、边界和工作流，再开始分析 JD、生成文案或更新台账。

## 推荐阅读顺序

1. `README.md`：总览与入口。
2. `AGENTS.md`：仓库协作规则。
3. `SKILL.md`：Skill 入口和工作流导航。
4. `SPEC.md`：Skill 形态与实现目标。
5. `CONTEXT.md`：术语、事实与判断口径。
6. `PROJECT_DESIGN.md`：产品决策和流程说明。
7. `docs/adr/`：关键架构与数据决策。

## 目录说明

| 路径 | 作用 |
|---|---|
| `CANDIDATE_FACTS.md` | 候选人确认过的事实与硬约束，首次使用时可能尚未创建 |
| `PROFILE.md` | 候选人画像与目标岗位说明，首次使用时可能尚未创建 |
| `SEARCH_STRATEGY.md` | 岗位分层、搜索词和筛选策略，首次使用时可能尚未创建 |
| `applications.csv` | 申请台账，首次使用时通常不存在，初始化后再创建 |
| `skills/` | 具体工作流文档，如 JD 分析、招呼语、简历、台账、同步 |
| `templates/workspace/` | 空模板，只放结构，不放真实样本 |
| `runtime/reports/` | 运行报告、工具失败和同步问题 |
| `docs/adr/` | 架构和规则的决策记录 |

## 第一次进仓库

### 快速开始

如果你是新人，先按这 4 步走：

1. 先读 `README.md`，知道这是个什么工作区。
2. 再看 `PROFILE.md`、`CANDIDATE_FACTS.md`、`SEARCH_STRATEGY.md` 是否已存在；如果不存在，先走初始化流程。
3. 读 `CONTEXT.md`，把术语对齐。
4. 读 `SKILL.md` 和 `SPEC.md`，理解这个 Skill 的执行方式。

如果你是 AGENT，先读 `AGENTS.md`、`SKILL.md` 和 `CONTEXT.md`，再按当前任务进入对应的 `skills/*.md`。

### 更完整的阅读顺序

1. `README.md`：总览与入口。
2. `AGENTS.md`：仓库协作规则。
3. `SKILL.md`：Skill 入口和工作流导航。
4. `SPEC.md`：Skill 形态与实现目标。
5. `CONTEXT.md`：术语、事实与判断口径。
6. `PROJECT_DESIGN.md`：产品决策和流程说明。
7. `docs/adr/`：关键架构与数据决策。

## 典型工作流

1. 先从 `PROFILE.md`、`CANDIDATE_FACTS.md` 和 `SEARCH_STRATEGY.md` 确认候选人目标与边界。
2. 用 `skills/jd-analysis.md` 分析 JD，输出申请建议和澄清问题。
3. 需要沟通时，用 `skills/greeting.md` 生成三版招呼语。
4. 收到非拒绝回复后，用 `skills/resume.md` 生成岗位版 Markdown 简历。
5. 用 `skills/ledger.md` 更新台账、去重和状态流转。
6. 只有低敏状态字段才可以走 `skills/sync.md` 同步到飞书 Base。

## 给 AGENT 的规则

- 先读 `AGENTS.md`、`SKILL.md`、`CONTEXT.md`，再动手。
- 保持中文输出，除非用户明确要求英文。
- 不要把原始客户信息、未脱敏 JD 或简历正文写进公开文件。
- MVP 只做到“面试已约定”为止，不扩展到面试准备流程。
- 如果工作流有变化，优先更新 `SPEC.md` 和对应的 `skills/*.md`，再考虑实现文件。

## 当前状态

这个仓库当前以文档和工作流为主，重点是把求职流程做成稳定、可复用、可复盘的 Skill 结构。后续如果需要脚本或自动化，再把它作为 `skills/` 的补充资源加入。

公开仓库里，`PROFILE.md` 只保留模板结构，不放真实姓名、联系方式和其他个人身份信息；`applications.csv` 也只保留空表头，真实台账请放在本地私有副本里。

如果你是第一次使用这个仓库，请先初始化候选人工作区，再生成 `PROFILE.md`、`CANDIDATE_FACTS.md` 和 `applications.csv`，不要默认这些文件已经存在。
