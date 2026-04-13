# Agent Memory Architecture — 定位、分发与推广方案

> 状态：Draft v1
> 目标：把“分层记忆架构”从内部工作方法，包装成对外可传播、可上手、可扩散的开源项目

---

## 1. 先说结论

这个项目**不要包装成“记忆优化技巧”**，也不要先包装成“OpenClaw 迁移 Claude Code 教程”。

最优定位是：

**Portable project memory for AI coding agents**

中文：

**让 AI 编程项目在换工具、换 agent、换窗口后，依然不断档的分层记忆架构。**

它的本质卖点不是“记得更多”，而是：

1. **项目可迁移** —— 从 OpenClaw/Lobster 切到 Claude Code，不会失忆
2. **多 agent 不打架** —— 每个 agent 有自己的记忆，但项目真相只有一个
3. **长项目可持续** —— 上下文压缩、窗口重开、模型切换后仍能继续干活
4. **不绑定单一平台** —— OpenClaw、Claude Code、其他 agent 框架都能套同一结构

---

## 2. 真正打中的用户痛点

### P0 痛点：工具一换，项目连续性断掉
用户已经用一个 agent 平台搭了一半项目，但平台政策、模型权限、价格、稳定性变了，只能迁移。

现状：
- 代码能带走
- 记忆带不走
- 经验教训带不走
- 项目背景带不走
- 多 agent 协作规则带不走

用户真正痛的不是“embedding 没有了”，而是：

**“我不想重新训练下一个 agent 理解这个项目。”**

### P1 痛点：vibe coding 很快，但越做越乱
常见现象：
- 对话很长，压缩后信息丢失
- 新窗口要重新喂大量上下文
- 不同 agent 给出互相冲突的结论
- 之前做过的方案、决策、踩坑找不到
- 最后只能靠人脑记住“哪件事已经定过了”

### P2 痛点：多 agent 协作没有“共享真相层”
现在很多人说多 agent，但实际上只是多个对话窗口并行。

问题是：
- 每个 agent 有自己的“记忆”
- 但项目没有统一事实源
- 所以不是“协作”，而是“多份分叉理解”

### P3 痛点：开源社区大多讲 prompting，不讲 memory architecture
市面上常见内容：
- 某某 prompt 模板
- 某某 agent workflow
- 某某 CLI 工具推荐

真正缺的内容：

**如何给 AI coding 项目建立一套可迁移、可审计、可并行的记忆架构。**

这正是这个项目的空位。

---

## 3. 最佳市场切入口（wedge）

不要一上来讲一个很大的“AI memory framework”。

最好的切入口是：

### Wedge 1：从 OpenClaw/Lobster/旧工作流迁移到 Claude Code
这是最具体、最有传播力的故事。

故事模板：
> 我已经用 A 工具做了一个项目，后来因为模型政策/成本/稳定性问题必须迁到 B 工具。
> 代码能迁，但 agent 记忆迁不了。
> 所以我做了一套 portable memory architecture。

优点：
- 真实
- 有代入感
- 能立刻打到一群正在迁移的人
- 不需要先教育用户“什么是记忆架构”

### Wedge 2：多 agent 并行开发
第二层叙事是：

> 你可以让多个 agent 并行，但前提是项目要有共享真相层。

这个适合吸引更重度的 AI builder。

### Wedge 3：长项目 continuity
第三层叙事是：

> 上下文压缩不可怕，可怕的是项目没有结构化记忆。

这是通用价值，但不适合当第一枪主标题。

---

## 4. 产品应该怎么命名

### 命名原则
名字要同时满足 4 点：
1. **让人知道和 AI coding / agent 有关**
2. **让人知道和 memory / continuity / migration 有关**
3. **不过度绑死某个平台**
4. **GitHub 看起来像一个 serious repo，不像一篇笔记**

### 候选名

#### A. `agent-memory-architecture`
优点：直白、准确、适合作为方法论 repo
缺点：偏学术，传播感稍弱

#### B. `shared-project-memory`
优点：一句话就表达“可迁移”
缺点：稍微有点抽象

#### C. `ai-project-memory`
优点：更偏用户视角，容易理解
缺点：少了 agent / multi-agent 的味道

#### D. `project-memory-for-agents`
优点：接近核心价值
缺点：名字略长

#### E. `vibe-coding-memory`
优点：很抓时代情绪
缺点：太绑 vibe coding，长期会变窄

### 推荐
**GitHub repo 名推荐：`shared-project-memory`**

然后副标题写：

**A layered memory architecture for AI coding agents**

这样兼顾：
- 迁移性
- 多 agent
- 长期方法论

---

## 5. 一句话价值主张

我建议准备 3 个版本，对应不同场景。

### GitHub 首页版
**Build once, switch tools later, keep project memory intact.**

### 中文介绍版
**让 AI 编程项目在换工具、换 agent、换窗口后，依然不断档。**

### 技术受众版
**A layered memory architecture that separates agent memory from project truth.**

第三句很关键，因为它点出了真正的新意：

**人格记忆 ≠ 项目真相**

---

## 6. 项目最值得打的亮点

### 亮点 1：分层，而不是把所有“记忆”混成一坨
你们内部已经跑出来的模型，可以抽象成：

#### 三个平面
- **运行平面**：启动注入 + 会话上下文
- **真相平面**：长期记忆 + 项目事实
- **取证平面**：原始档案

#### 五个层级
1. 注入层
2. 会话层
3. 长期记忆层
4. 项目事实层
5. 原始档案层

#### 一个横切能力
- 检索层（语义搜索 / 关键词 / 降级兜底）

这套结构比“写点 memory 文件”强很多，因为它是一个**架构模型**。

### 亮点 2：共享真相层
这是你们和多数所谓“多 agent 协作”的本质区别。

常见做法：
- 每个 agent 都有自己的记忆
- 然后大家互相发消息

你们的方法：
- 每个 agent 维护自己的身份和个人经验
- **但项目事实只写进共享真相层**

这能直接解决“多个 agent 记忆打架”。

### 亮点 3：平台无关
这很重要。

如果 repo 一开始写成：
- OpenClaw 方案
- Claude Code 方案

那别人会以为这是两个教程。

应该反过来写：
- 先讲**通用 memory architecture**
- 再提供：
  - OpenClaw adapter
  - Claude Code adapter
  - shared-project adapter

这样它才像一个真正可扩展的开源框架。

### 亮点 4：不是抽象理论，而是迁移实战产物
这个 repo 的可信度来自真实迁移场景。

可以公开讲：
- 项目已经在一个 agent 平台跑过
- 遇到模型/政策/平台问题必须迁移
- 所以不得不把“agent 记忆系统”工程化

这是最好的 credibility source。

---

## 7. 开源版产品结构（最小可发布版本）

第一版不要做重工具。

### 最小可发布内容

#### 1）核心文档
- `README.md`
- `docs/architecture.md`
- `docs/openclaw-to-claude-code-migration.md`
- `docs/multi-agent-collaboration.md`
- `docs/why-project-truth-matters.md`

#### 2）模板
- `templates/openclaw-workspace/`
- `templates/claude-code/`
- `templates/shared-project/`

#### 3）示例
- `examples/cryptosniper-style/`
- `examples/minimal-demo/`

### 第一版不要急着做的东西
- 大量自动化脚本
- 复杂 MCP 管理器
- 自己写一套 RAG 服务
- 重型 web UI

第一版的目标不是“做平台”，而是：

**让别人 10 分钟理解这个架构，30 分钟把模板套进自己的项目。**

---

## 8. README 首页该怎么打

README 首页建议结构：

### 第一屏
```md
# Portable Agent Memory

Build once, switch tools later, keep project memory intact.

A layered memory architecture for AI coding agents.
It helps you keep project continuity across:
- tool switches (OpenClaw → Claude Code)
- long sessions and context compaction
- multi-agent parallel development
```

### 第二屏：Problem
```md
## The problem

AI coding projects break in predictable ways:
- Context gets compacted and key decisions disappear
- New windows need the same project explained again
- Multiple agents remember different versions of the truth
- Switching tools means losing your project memory layer
```

### 第三屏：Core idea
```md
## The core idea

Separate:
- agent identity and personal memory
- shared project truth
- search/indexing
- cold archives

Once you separate these layers, your project becomes portable.
```

### 第四屏：Use cases
```md
## Use cases

1. Migrate a project from OpenClaw/Lobster to Claude Code
2. Run multiple coding agents without memory conflicts
3. Keep long-running vibe coding projects coherent over time
```

### 第五屏：Quickstart
```md
## Quickstart

- Copy the shared-project template
- Pick your platform adapter (OpenClaw / Claude Code)
- Put decisions and status into the shared truth layer
- Add semantic search if available
```

### 第六屏：Architecture diagram
放一张三平面五层级图。

### 第七屏：Why this exists
写迁移故事。

---

## 9. 第一波传播内容怎么打

GitHub repo 只是地基，不是传播本身。

最好的第一波传播，不是只发 repo 链接，而是：

### 内容 1：迁移故事帖
标题方向：
- **I had to move an AI-built project from OpenClaw to Claude Code, and realized project memory is the real lock-in layer**
- **The hardest part of switching AI coding tools isn’t code, it’s memory**
- **AI coding projects need a portable memory layer**

这个内容最适合发：
- X / Twitter thread
- 独立博客
- Medium / Substack（如果要）
- Hacker News Show HN 的前置故事帖

### 内容 2：架构图帖
一张图讲清：
- agent identity
- shared project truth
- search layer
- cold archive

适合：
- X
- Discord 社区
- Reddit

### 内容 3：可直接拿去用的模板帖
不是讲理念，而是讲：

> 这是一个可以直接复制进你项目的 memory architecture starter kit。

适合：
- GitHub README
- Discord
- Reddit
- dev community

---

## 10. 推广渠道优先级

### 第一优先级
#### GitHub
这是主阵地。必须把 README、图、模板打磨好。

#### X / Twitter
AI builder 圈传播快，尤其适合迁移故事和架构图。

#### Discord 社区
重点是：
- OpenClaw 社区
- Claude Code 相关社区
- AI builder / vibe coding 社区

### 第二优先级
#### Hacker News
角度不是“memory tricks”，而是：

**Show HN: Portable project memory for AI coding agents**

要配真实 case，不然容易被当成概念项目。

#### Reddit
可以发：
- r/ClaudeAI
- r/ChatGPTCoding
- r/SideProject
- r/OpenSource

但 Reddit 要少营销，多讲具体痛点和实战。

### 第三优先级
#### 博客 / 长文
如果第一波反馈不错，再写系统化文章。

---

## 11. 第一版内容包装建议

### 推荐主标题
**Portable Agent Memory**

### 推荐副标题
**A layered memory architecture for AI coding agents**

### 推荐一句话卖点
**Build once, switch tools later, keep project memory intact.**

### 推荐中文副线
**不是让 agent 记住更多，而是让项目不再失忆。**

这个中文句子很有传播性。

---

## 12. 你后面做运营时应该怎么打

你后面如果要让我直接做推广运营，我建议路线是：

### Phase 1：先做“可信”
- 把 repo 做完整
- 图做清楚
- 故事讲明白
- 模板能直接用

### Phase 2：再做“扩散”
- 发迁移故事帖
- 发架构图
- 发 quickstart 模板
- 进社区做有针对性的分享

### Phase 3：再做“产品化”
如果验证到有人真在用，再考虑：
- 自动化脚手架
- 更强的 memory adapters
- 更标准的 handoff format
- 独立网站

先别倒过来。

---

## 13. 第一版执行清单

### 本周内应该产出的东西
1. 确认 repo 名
2. 写 README v1
3. 画一张核心架构图
4. 写 `docs/architecture.md`
5. 写 `docs/openclaw-to-claude-code-migration.md`
6. 做最小模板目录
7. 准备一条 X 帖和一条 GitHub 发布文案

### 成功标准
不是 star 数先爆，而是：
- 看的人 30 秒能懂这是什么
- 一个真实用户能知道该怎么套到自己项目里
- 他看完会说：
  **“对，这就是我现在痛的地方。”**

---

## 14. 最终建议

如果只选一个最强叙事，我建议你主打：

> **The real lock-in for AI coding tools is not code. It’s project memory.**

然后你们的 repo，就是解决这个问题的第一套清晰结构。

这句话很适合做：
- README 开头
- X 帖第一句
- HN 标题核心句
- 后续对外采访/介绍的主轴
