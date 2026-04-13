# shared-project-memory — 交付形态与文档架构规划

> 日期：2026-04-13
> 状态：Draft v1
> 目的：回答三个问题
> 1. 这个项目最后能不能做到“来之即用”
> 2. 它应该以什么形式交付，skill、模板、脚手架还是别的
> 3. 文档和目录应该怎么分层，怎么存，存什么

---

## 1. 先说结论

**能做到“相对傻瓜式”，但不是第一天就靠一个 skill 搞定。**

正确路线不是：
- 先造一个很神的 agent skill
- 然后希望它自动理解任何项目

而是分三层推进：

### 第一层：Starter Kit
先交付一个 **可复制的项目记忆结构**。
用户复制模板，就能获得：
- 项目状态文件
- 决策档案
- handoff 结构
- 规则 / 检查清单
- 工作台
- 平台适配入口

这是最重要的一层，因为没有结构，后面任何自动化都不稳。

### 第二层：Guided Setup
再做一个 **引导式初始化**。
比如：
- 一个初始化脚本
- 一个问答式配置器
- 一个“你在用 Claude Code 还是 OpenClaw？”的 onboarding flow

它负责根据用户项目情况，把模板拷进来、改名、生成基础文件。

### 第三层：Advisor / Skill Layer
最后再做“像助理一样教你用”的层。
这一层可以是：
- Claude Code skill
- OpenClaw skill
- 文档里的固定 onboarding prompt
- 或一个独立的 `pam doctor / plan / bootstrap` 命令

它的职责不是替代结构，而是：
- 分析当前项目
- 判断缺了哪些记忆层
- 给出最优落地路径
- 逐步引导补齐

所以答案是：

**可以做到“来之即用”，但前提是先把共享项目记忆的标准结构做出来，再叠初始化和引导层。**

---

## 2. 这项目最后应该长成什么样

我建议把它定义成一个“三段式产品”：

## 2.1 Phase 1 产品形态：Starter Kit
这是第一版必须落地的核心。

交付物：
- README
- 架构文档
- 平台迁移文档
- 模板目录
- 示例项目

用户使用方式：
- clone / copy 模板
- 选 Claude Code 或 OpenClaw adapter
- 把现有项目资料放入指定层级
- 按模板开始跑

价值：
- 马上可用
- 无需复杂安装
- 最容易传播

局限：
- 还不够“傻瓜”
- 用户需要手动理解一些概念

## 2.2 Phase 2 产品形态：Project Bootstrapper
第二阶段应该补这个。

交付物可以是：
- `npx shared-project-memory init`
- `pam init`
- 一个 shell/python 初始化器

它会问：
- 你当前项目是什么类型？Web app / CLI / agent project / backend
- 你在用什么 agent？Claude Code / OpenClaw / both
- 是否已有现成项目文档？
- 是否已有 handoff / 决策 / 状态文件？

然后自动生成：
- 目录骨架
- 初始 README 片段
- 状态文件模板
- 规则文件模板
- migration 说明

价值：
- 上手门槛明显下降
- 用户更容易说“我今天就试试”

## 2.3 Phase 3 产品形态：Project Memory Advisor
这是你说的“它还能帮我分析项目、给规划路径”的那层。

我建议不要把它先理解成单一“skill”，而理解成一个 **advisory capability**。

它未来可以有 3 个入口：

### 入口 A：文档化使用
README 里给一个固定 prompt：
> Read the project memory structure. Audit the repo. Tell me which layers are missing, what should be created first, and propose the best rollout plan.

### 入口 B：平台 skill
分别提供：
- Claude Code onboarding skill
- OpenClaw onboarding skill

作用：
- 扫描项目
- 识别缺失层
- 建议先落什么文件
- 指导用户一步步补齐

### 入口 C：命令行 doctor
比如：
- `pam doctor`
- `pam plan`
- `pam bootstrap`

它负责：
- 检查项目当前是否具备工作台 / 决策 / handoff / codebase map / rules
- 给出缺失报告
- 生成推荐落地顺序

这三者不是互斥，而是递进关系。

---

## 3. 所以它会不会是一个 skill？

### 结论
**会有 skill，但不能只做成 skill。**

原因很简单：

### 如果只做 skill
优点：
- 看起来“很智能”
- 演示效果好
- 容易让人觉得是 agent-native

问题：
- 绑平台
- 结构不稳定时容易胡说
- 换平台价值就掉
- 用户没有真实文件层，skill 一失效就没了

### 如果只做模板
优点：
- 最稳
- 最可迁移
- 最适合开源

问题：
- 不够顺滑
- 不够“哇”
- 传播没那么炸

### 正确答案
**底层做模板和结构，上层再做 skill / doctor / advisor。**

也就是：
- 基础资产必须是文件和目录
- 技能层只是引导和加速器

这才是长期正确路线。

---

## 4. “一键傻瓜式”到底应该做到什么程度

不能把目标定义成“纯小白完全不用懂”。

这个项目更现实的目标应该是：

**让已经会用 Claude Code / OpenClaw 的 builder，在 10-20 分钟内，把项目接入一套可持续的项目记忆结构。**

不是零基础用户。

所以“傻瓜式”的标准不是：
- 他什么都不懂也能搞定

而是：
- 他已经会跑 agent
- 但不懂怎么搭项目记忆体系
- 我们帮他把这件事变成一个低门槛流程

这个定位更真实，也更容易落地。

---

## 5. 推荐的落地顺序

## Phase 1：文档先行
先把“什么是对的”写清楚。

交付：
- README
- architecture
- migration
- storage contract
- examples

### 为什么先文档
因为你现在手里最强的资产，不是代码，而是：
- 真实项目方法论
- 已经跑过的结构
- 真实踩坑
- Claude Code / OpenClaw 双平台经验

这些东西最适合先文档化。

## Phase 2：模板可复制
交付：
- `templates/shared-project/`
- `templates/claude-code/`
- `templates/openclaw/`
- `examples/minimal-web-app/`

目标：
- 用户今天就能 copy 进去用

## Phase 3：脚手架初始化
交付：
- `pam init`
- 基础配置问答
- 自动生成项目骨架

## Phase 4：doctor / advisor
交付：
- `pam doctor`
- 平台 skill
- 项目分析 / 分层建议 / rollout plan

---

## 6. 文档结构应该怎么规划

我建议用四层信息架构。

## 6.1 Layer 1：入口层
回答“这是什么，为什么值得用，我怎么开始”。

建议放：
- `README.md`
- `docs/quickstart.md`
- `docs/use-cases.md`

### README 应该承担什么
只做四件事：
1. 一句话讲清价值
2. 一张图讲清结构
3. 一段 quickstart
4. 链接去更深文档

不要把 README 写成百科全书。

## 6.2 Layer 2：概念层
回答“它背后的核心模型是什么”。

建议放：
- `docs/architecture.md`
- `docs/layers.md`
- `docs/shared-truth-vs-agent-memory.md`
- `docs/storage-contract.md`

这一层讲抽象，但必须讲人话。

## 6.3 Layer 3：操作层
回答“我具体怎么接到自己项目里”。

建议放：
- `docs/claude-code-openclaw-migration.md`
- `docs/bootstrapping-an-existing-project.md`
- `docs/onboarding-a-new-agent.md`
- `docs/maintenance-routine.md`

这一层必须尽量 checklist 化。

## 6.4 Layer 4：参考层
回答“给我看一个完整样例”。

建议放：
- `examples/cryptosniper-like/`
- `examples/minimal-web-app/`
- `templates/`
- `docs/reference/`

这一层是建立信任最关键的地方。

---

## 7. 文件和目录应该怎么存

这里建议把“项目记忆体系”拆成三大块：

## 7.1 平台适配层
存放各平台怎么接。

建议目录：
- `templates/claude-code/`
- `templates/openclaw/`
- `docs/adapters/claude-code.md`
- `docs/adapters/openclaw.md`

内容：
- 各平台入口文件模板
- 各平台推荐 hooks / startup / shutdown 流程
- 各平台特有注意事项

## 7.2 共享项目真相层
这是项目核心。

建议目录模板：
- `project-memory/STATUS.md`
- `project-memory/WORKBENCH.md`
- `project-memory/decisions/`
- `project-memory/handoff/`
- `project-memory/rules/`
- `project-memory/codebase/`
- `project-memory/archive/`

注意：
这里不要直接叫 `.claude/` 或 `.openclaw/`，因为这是跨平台共享层。

## 7.3 agent 私有层
这层不由共享 starter kit 强行统一，但要给建议。

比如：
- Claude Code 的 `CLAUDE.md`
- OpenClaw 的 workspace-level identity / soul / memory
- agent-specific preferences

这层的原则是：

**允许不同，但必须通过 adapter 接到共享项目真相层。**

---

## 8. 共享真相层应该存什么，不应该存什么

这是最关键的存储边界。

## 应该存
### 1）项目当前状态
- 现在在做什么
- 下一步是什么
- 阻塞是什么
- 最近做了什么

### 2）项目长期事实
- 项目目标
- 架构全景
- 模块职责
- 数据流 / 调用关系

### 3）重大决策
- 做了什么决定
- 为什么这么定
- 放弃了什么路线
- 以后遇到什么条件需要重审

### 4）handoff 信息
- A agent 交给 B agent 时，最低必要信息
- 当前进度
- 未完成事项
- 风险点

### 5）规则与检查清单
- 数据真实性
- 开发纪律
- 审查 checklist
- 输出规范

### 6）经验反馈
- 踩过的坑
- Mercury / 团队的偏好
- 被纠正过的误区

## 不应该存
### 1）纯人格记忆
比如 agent 的自我叙事、私人语气、非项目级身份信息。

### 2）一次性聊天噪音
没有沉淀价值的对话，不要强行归档。

### 3）未经验证的猜测
不要把“可能是这样”直接写进项目真相层。

### 4）平台强绑定配置塞进共享层
比如只属于 Claude Code 的私有配置，不要污染共享真相层。

---

## 9. 顶层目录建议

我建议 repo 第一版就长这样：

```text
shared-project-memory/
├── README.md
├── docs/
│   ├── quickstart.md
│   ├── use-cases.md
│   ├── architecture.md
│   ├── layers.md
│   ├── storage-contract.md
│   ├── claude-code-openclaw-migration.md
│   ├── bootstrapping-an-existing-project.md
│   ├── onboarding-a-new-agent.md
│   ├── maintenance-routine.md
│   ├── adapters/
│   │   ├── claude-code.md
│   │   └── openclaw.md
│   └── reference/
├── templates/
│   ├── shared-project/
│   ├── claude-code/
│   └── openclaw/
├── examples/
│   ├── minimal-web-app/
│   └── cryptosniper-like/
└── tools/
    └── (phase 2/3 再加 init/doctor)
```

这个结构的核心好处：
- 文档和模板分开
- 平台适配和共享层分开
- 示例和正式模板分开
- 后续要加工具也有位置

---

## 10. 未来那个“会给建议的东西”怎么实现

你说的那个能力，我建议拆成两条线：

## 10.1 规则化建议
也就是先靠文档 + checklist + prompt 做到 80 分。

比如：
- 让 agent 先读 `storage-contract.md`
- 再 audit 当前 repo
- 然后输出缺失层与建议顺序

这条线最稳。

## 10.2 工具化建议
等结构稳定后，再把建议逻辑做成：
- CLI doctor
- skill
- bootstrap wizard

典型输出应该是这种：
- 你的项目现在有状态层，没有决策层
- 你有 agent 私有层，但没有共享真相层
- 你应该先补 STATUS、WORKBENCH、decisions
- 然后再接 Claude Code / OpenClaw adapters

这才是你说的“帮用户分析项目并建议最佳规划路径”。

---

## 11. 最终建议

这个项目最后完全可以走到：

**用户接入后，不只是得到一套目录，还能得到一套项目记忆诊断和落地建议。**

但正确路径必须是：

1. **先定义结构**
2. **再给模板**
3. **再做初始化脚手架**
4. **最后做 advisor / skill / doctor**

不要一上来就想靠一个 skill 解决所有问题。

那样短期演示会很炫，长期会很虚。

我们真正应该做的是：

**把共享项目记忆做成一套可复制、可迁移、可诊断、可扩展的标准结构。**
