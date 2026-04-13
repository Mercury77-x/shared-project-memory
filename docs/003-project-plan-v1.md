# shared-project-memory — 项目规划 v1

> 日期：2026-04-13
> 状态：Draft v1
> 目标：把现有 CryptoSniper / Claude Code / OpenClaw 的真实记忆体系，抽象成一个可开源、可传播、可复用的项目

---

## 1. 先说结论

这个项目现在不该先做成“另一个 claude-mem”。

我们不抢它的 runtime 插件位，不先卷：
- 自动 hook
- 自动压缩注入
- 单平台深绑定记忆增强

我们的第一阶段，应该做的是更上层、也更稀缺的东西：

**让 Claude Code、OpenClaw，以及后续加入的 agent，共享同一个项目记忆与真相层。**

也就是：
- 不是只让某个 agent 更会“记住”
- 而是让整个项目在换 agent、换窗口、换工具后，仍然连续
- 并且让新 agent 能按同一套方式加入项目

一句话：

**Make Claude Code and OpenClaw share the same project memory.**

技术副标题：

**A shared truth layer that lets multiple coding agents join the same project without losing context.**

扩展版：

**One project memory for every coding agent. Start with Claude Code and OpenClaw, then bring every new agent into the same project truth layer.**

---

## 2. 这个项目真正要卖什么

不是“永久记忆”四个字本身。

真正卖的是 4 个结果：

### 2.1 新 agent 能直接接手
不用重新讲一遍：
- 项目是什么
- 做到哪了
- 哪些坑踩过了
- 哪些规则已经定了
- 谁负责什么

### 2.2 换工具不失忆
Claude Code 换到 OpenClaw，或者 OpenClaw 并行 Claude Code：
- 项目知识不丢
- 决策不丢
- handoff 不靠人脑

### 2.3 多 agent 不再各记各的
把“每个 agent 都有自己理解”变成：
- agent 各自有身份记忆
- 但项目事实只认共享真相层

### 2.4 长项目不会越做越乱
让长期开发项目形成：
- 工作台
- 决策档案
- 踩坑库
- 代码地图
- 恢复机制
- 归档机制

而不是把这些东西全塞进聊天记录。

---

## 3. 我们手里已经有的，不是概念，而是参考实现

你刚刚给的那套 CryptoSniper 记忆体系，不是“背景材料”。

它其实就是这个开源项目的第一个旗舰样本。

### 那套体系已经证明了什么
它已经证明：
- 新窗口可以快速恢复
- 经验教训可以跨会话积累
- 规则可以自动加载，减少重复犯错
- 当前状态和下一步可以通过工作台持续接力
- Claude Code 和 OpenClaw 可以通过 handoff / 共享文档对齐

所以这个新项目的起点，不应该是“凭空发明一个 memory framework”。

而应该是：

**把 CryptoSniper 这套真实跑过的体系，提炼成通用架构 + 模板 + 迁移方法。**

---

## 4. 产品定义：我们到底在交付什么

第一阶段产品不是“工具”，而是一个 **可直接套用的项目级记忆体系 starter kit**。

### 4.1 产品本体
第一版交付 4 样东西：

#### 1）架构方法
定义项目记忆怎么分层，哪些文件放什么，哪些信息进共享真相层，哪些属于 agent 私有记忆。

#### 2）模板目录
让用户能直接复制到项目里，而不是只看懂理念。

#### 3）平台适配说明
先支持：
- Claude Code
- OpenClaw

后续再扩：
- Gemini CLI
- Cursor / Codex / 其他 agent runtime

#### 4）迁移与协作指南
讲清楚：
- 单 agent 项目怎么接
- 多 agent 项目怎么接
- OpenClaw ↔ Claude Code 怎么迁
- 新 agent 怎么 onboarding

---

## 5. 产品边界，先别做什么

这一段很重要，不然项目会立刻失控。

### 第一版不做
- 不先做重型 MCP / RAG 平台
- 不先做自动向量索引服务
- 不先做 Web SaaS
- 不先做“万能插件”
- 不先做所有 agent 的深度 hook 集成
- 不先做云同步平台

### 第一版要做
- 明确架构模型
- 给可复制模板
- 给真实案例
- 给迁移路径
- 给协作规范
- 给最低限度的 quickstart

原则：

**先把项目记忆这件事“产品化为结构”，再决定是否“工程化为工具”。**

---

## 6. 从 CryptoSniper 当前体系，抽象出通用模型

你给的那套现状，可以抽象成下面 6 个模块。

### 模块 1：身份与行为规则层
对应：
- `CLAUDE.md`
- rules/*
- user profile

作用：
- 定义 agent 是谁
- 定义怎么沟通
- 定义工作原则
- 定义不可违背的检查与纪律

这层是 **agent 行为对齐层**，不是项目真相层。

### 模块 2：项目恢复入口层
对应：
- `WORKBENCH.md`
- SessionStart 注入
- 最近改动 / 当前状态 / 阻塞

作用：
- 新窗口 30 秒进入状态
- 快速知道现在该干什么

这层是 **工作恢复层**。

### 模块 3：共享项目真相层
对应：
- `STATUS.md`
- `decisions/*.md`
- `handoff/*.md`
- codebase map

作用：
- 项目事实归一
- 决策有出处
- 多 agent 对齐
- 换平台可迁移

这层是整个项目的核心，应该是本项目主打卖点。

### 模块 4：经验反馈层
对应：
- feedback_* memory
- rules 更新
- checklist 更新

作用：
- 把踩坑变成可继承经验
- 把纠错变成系统纪律

这层解决的是：

**项目不是只保存状态，还会保存成长。**

### 模块 5：生命周期 hook 层
对应：
- SessionStart
- PreCompact
- Stop

作用：
- 自动提醒恢复
- 压缩前先归档
- 会话结束前收尾

这层不是核心卖点，但会显著提升体验。

### 模块 6：检索与冷档案层
对应：
- Basic Memory / 语义检索
- 路由表 + grep 兜底
- 冷档案手动 read

作用：
- 模糊回忆
- 文档定位
- 历史问题回溯

这层是增强层，不是主叙事。

---

## 7. 所以我们的开源项目应该怎么拆

建议拆成三层产品结构：

## 7.1 核心层：Shared Project Truth
这是最核心的 repo 内容。

文件结构应该覆盖：
- 当前状态
- 决策记录
- handoff
- 项目地图
- 规则 / 检查清单
- 最近工作台

这层解决的是：

**不管谁进来，先看到的是项目真相。**

## 7.2 适配层：Platform Adapters
先做两个：
- Claude Code adapter
- OpenClaw adapter

它们负责：
- 各自如何自动加载入口文件
- 各自如何做启动恢复
- 各自如何做 stop/归档提醒
- 各自如何接入检索

这层让我们既能吃到平台流量，又不被平台锁死。

## 7.3 样板层：Reference Projects
最少给两个：
- `examples/cryptosniper-like/`，复杂真实项目
- `examples/minimal-web-app/`，最小示例

复杂样本用来证明体系真的跑过。
最小样本用来降低上手门槛。

---

## 8. 第一版最小可发布内容（MVP）

### 必须有

#### 1）README 首屏
第一屏就讲：
- Claude Code + OpenClaw
- shared project memory
- new agent joins without losing context

#### 2）架构总文档
建议文件：
- `docs/architecture.md`

讲清：
- 哪些是 agent 私有记忆
- 哪些是项目共享真相
- 哪些是工作台
- 哪些是归档
- 哪些是检索增强

#### 3）迁移文档
建议文件：
- `docs/claude-code-openclaw-migration.md`

讲清：
- 如果你已经在 Claude Code 工作，怎么接 OpenClaw
- 如果你已经在 OpenClaw 工作，怎么接 Claude Code
- 双方怎么只共享项目真相，不共享人格记忆

#### 4）模板目录
建议目录：
- `templates/shared-project/`
- `templates/claude-code/`
- `templates/openclaw/`

#### 5）最小示例
- 一个极简 web coding 项目模板
- 一个复杂真实项目样板

#### 6）对比文档
建议文件：
- `docs/why-not-just-chat-history.md`
- `docs/claude-mem-vs-project-memory.md`

不是为了踩别人，而是为了帮助用户迅速理解层级差异。

---

## 9. README 首屏应该怎么写

建议 Hero 结构如下：

### 标题
**Make Claude Code and OpenClaw share the same project memory**

### 副标题
**A shared truth layer that lets multiple coding agents join the same project without losing context.**

### 补充一句
**One project memory for every coding agent. Start with Claude Code and OpenClaw, then bring every new agent into the same project truth layer.**

### 痛点 bullets
- New agents need the same project explained again
- Claude Code and OpenClaw drift into different versions of the truth
- Long-running projects lose decisions, lessons, and working context
- Tool switching breaks project continuity

### 结果 bullets
- Keep one shared project memory across agents
- Onboard new agents without re-explaining everything
- Preserve decisions, lessons, and workflow rules
- Migrate across tools without losing project continuity

---

## 10. 运营与传播怎么打

## 10.1 第一枪不要打“memory architecture”
第一枪要打用户结果。

最好的传播句：
- **Make Claude Code and OpenClaw share the same project memory**
- **One project memory for every coding agent**
- **Switch agents without losing project truth**

### 中文版可以打
- **让 Claude Code 和 OpenClaw 共享同一个项目记忆**
- **换 agent 不失忆，换工具不重来**
- **把项目知识、决策和踩坑经验，从聊天窗口里解放出来**

## 10.2 第一波内容矩阵

### 内容 1：真实案例帖
主题：
> 我们把一个真实 AI coding 项目的记忆体系，从单窗口经验，整理成了 Claude Code + OpenClaw 共享的项目真相层。

重点不是抽象理论，而是“真实项目已经这么跑”。

### 内容 2：架构图帖
一张图讲清：
- agent private memory
- shared project truth
- workbench
- lifecycle hooks
- archive / retrieval

### 内容 3：starter kit 帖
核心话术：
> 这不是理念，是你今天就能复制到项目里的 starter kit。

### 内容 4：对比帖
方向：
- 聊天记录 ≠ 项目记忆
- 单 agent 记忆 ≠ 多 agent 共享真相
- runtime memory ≠ project truth layer

---

## 11. 开发路线图

## Phase 0：定位锁定（现在）
目标：先把话说清楚。

交付：
- README Hero 文案定稿
- 命名定稿
- 目录结构定稿
- 核心架构图草稿

## Phase 1：开源 Starter Kit
目标：让别人能复制、能理解、能上手。

交付：
- README v1
- `docs/architecture.md`
- migration guide
- templates
- examples
- 图示

成功标准：
- 用户 30 秒能知道这是什么
- 用户 10 分钟能知道该怎么套
- 用户看完会说“这就是我现在缺的”

## Phase 2：适配增强
目标：让 Claude Code / OpenClaw 用起来更顺。

可做项：
- 各自 adapter 模板增强
- SessionStart / Stop 推荐配置
- 自动检查缺失文件的小脚本
- 初始化脚手架命令

## Phase 3：轻工具化
目标：在结构稳定后，再加自动化。

可做项：
- repo 初始化命令
- handoff 生成器
- decision / workbench 更新助手
- memory lint / completeness check

## Phase 4：深集成（后期）
目标：再考虑更深的 runtime integration。

可做项：
- 与检索系统联动
- 与本地索引联动
- 与 agent hooks 更深集成
- 可视化 viewer

顺序不能反。

---

## 12. 最关键的产品原则

### 原则 1：项目真相优先于 agent 记忆
agent 可以有自己的风格、经验、习惯。
但项目事实必须有共享来源。

### 原则 2：结构先于自动化
没有结构的自动化，只会把混乱放大。

### 原则 3：先支持两大入口，再谈平台无关
对外先明确支持：
- Claude Code
- OpenClaw

但底层架构必须保留平台无关性。

### 原则 4：必须有真实案例，不做空心方法论
CryptoSniper 就是我们的第一块金字招牌。

### 原则 5：先做“可复制”，再做“很智能”
第一版最重要的不是聪明，而是能用。

---

## 13. 立刻执行清单

### 现在马上做
1. 重写 README 首屏
2. 定义 repo 顶层目录结构
3. 写 `docs/architecture.md`
4. 写 `docs/claude-code-openclaw-migration.md`
5. 做最小模板目录
6. 准备架构图

### 本轮先不做
1. 自动 hook 程序
2. 向量数据库服务
3. 云端同步
4. Web 产品化

---

## 14. 最终建议

这个项目第一阶段的正确姿势不是：

> 我们发明了一套新的 AI memory 技术。

而是：

> 我们把一个真实跑过的 AI coding 项目记忆体系，整理成了一个可以让 Claude Code 和 OpenClaw 共享项目真相的 starter kit。

这句话更真，也更容易让人信。

它既能借 Claude Code / OpenClaw 的现有用户池，
又不会把我们锁死在某一个平台的 runtime 特性里。

所以第一阶段的本质不是“造引擎”，而是：

**先定义并交付共享项目记忆的标准结构。**
