# Claude-mem 调研与对标分析

> 日期：2026-04-13
> 目的：研究 Claude-mem 的产品逻辑、传播逻辑，以及它对 `shared-project-memory` 的借鉴意义
> 说明：本分析基于公开 README / GitHub 页面 / 可见安装与功能说明，不假设其私有实现细节

---

## 1. 先说结论

Claude-mem 不是一个“skill”。

它更像是一个 **面向 Claude Code 的持久记忆插件 / 运行时记忆系统**：
- 通过 Claude Code 生命周期 hooks 自动捕获行为
- 用 AI 压缩上下文与观察
- 存入本地数据库
- 在后续会话中按需注入相关上下文
- 还提供搜索工具、Web UI、安装器和文档站

它卖的不是“记忆架构”，而是一个非常直给的结果：

**Claude Code 拥有了永久记忆。**

这句话传播力极强。

但它和我们现在要做的东西不是同一个层级。

Claude-mem 解决的是：
**单个平台内，agent 会话如何持续记住。**

我们要做的核心应该是：
**项目在换工具、换 agent、换窗口后，如何保持连续性与共享真相。**

换句话说：
- Claude-mem 更像 **记忆引擎 / 运行时插件**
- shared-project-memory 更像 **项目级记忆架构 / 可迁移真相层**

这不是谁替代谁，而是抽象层级不同。

---

## 2. Claude-mem 的设计逻辑

从公开信息看，它的设计逻辑很清晰，基本是 5 步链路：

### 2.1 自动捕获
它不是让用户手写 memory 文件，而是自动监听 Claude Code 会话过程。

公开材料里提到的触发点包括：
- SessionStart
- UserPromptSubmit
- PostToolUse
- Stop
- SessionEnd

这意味着它抓的是“行为流”，不是“事后总结”。

### 2.2 压缩而不是原样塞回
它主打 memory compression，不是简单 transcript 存档。

也就是说它的核心假设是：
**真正有价值的不是记住所有内容，而是把有价值的上下文压缩出来。**

这也是它敢打“token 减少很多”的原因。

### 2.3 检索分层，不一次性灌回全部历史
它公开强调了 **progressive disclosure**。

也就是：
- 先返回轻量索引
- 再看时间线
- 最后按 ID 拉完整观察

这是很好的产品设计，因为它把“记忆”从一个大黑盒，变成一个可控、可解释、可逐层展开的系统。

### 2.4 产品化程度很高
它不是一个概念 repo，而是完整产品形态：
- 一键安装
- 插件市场安装
- Web Viewer UI
- 文档站
- 配置项
- 搜索工具
- OpenClaw 集成脚本

这会直接拉高用户信任。

### 2.5 平台绑定换来极致体验
它强绑定 Claude Code hooks / plugin lifecycle，这让它能做到：
- 自动工作
- 不需要用户改习惯
- 效果立刻可感知

代价是：
**平台耦合高。**

一旦离开 Claude Code，它的主叙事会明显变弱，除非继续做 Gemini / OpenClaw / Cursor 等适配层。

---

## 3. Claude-mem 的强项

### 强项 1：一句话就懂
**Claude Code 拥有了永久记忆。**

这是典型的强传播句：
- 主体明确：Claude Code
- 收益明确：永久记忆
- 不讲原理，直接讲结果

用户不需要先理解“分层记忆架构”“共享真相层”“跨平台迁移”。

### 强项 2：结果导向，不讲方法论
它不是先教育用户“什么是 memory architecture”，而是先告诉用户：
- 少喂上下文
- 少丢历史
- 会话能接着干

这更像产品，不像论文。

### 强项 3：安装动作极短
`npx claude-mem install`

这非常重要。
传播里最有杀伤力的不是“架构很先进”，而是：

**我现在就能装，我现在就能试。**

### 强项 4：视觉和品牌已经产品化
从 logo、网站、Web UI、插件市场、文档结构看，它已经不是“开源笔记”，而是一个完整品牌。

### 强项 5：敢给量化收益
哪怕外部传播里会有夸张成分，但“token 减少 95%”这种表达天然适合传播。
因为用户会立刻把它翻译成：
- 更省钱
- 更快
- 不用重复解释

---

## 4. Claude-mem 的弱项 / 边界

### 弱项 1：它主要卖“单 agent 会话持续性”
这很强，但也很窄。

它默认的问题定义更像：
**Claude 别忘。**

而不是：
**项目如何在多 agent、多平台、多阶段协作里保持同一个真相层。**

### 弱项 2：强绑定平台
它的体验强，部分原因就是深度吃 Claude Code 插件能力。

但这也意味着：
- 平台变化会影响它
- 切到别的 agent 框架时，迁移心智会变复杂
- 它天然不够“portable”

### 弱项 3：容易让人把“记住更多”误解成“项目治理更好”
会话记忆强，不等于项目治理就强。

一个 agent 即便记得很多，也可能：
- 没有统一决策层
- 没有共享事实源
- 没有 handoff 规范
- 没有跨 agent 冲突解决机制

这正是我们的切入口。

### 弱项 4：自动捕获强，但未必等于“可审计真相”
自动抓行为流很方便，但项目里真正最关键的信息往往是：
- 哪个决定已经拍板
- 哪个方案被否了
- 为什么这么定
- 哪些坑以后不能再踩

这些东西如果没有被明确沉淀到“共享真相层”，就仍然可能漂在系统里。

---

## 5. 和 shared-project-memory 的差异

## 5.1 问题定义不同

### Claude-mem 的问题定义
Claude Code 会忘上下文，跨会话连续性差。

### 我们的问题定义
AI coding 项目一旦：
- 对话很长
- agent 变多
- 工具切换
- 窗口重开
- 模型切换

项目真相就容易分叉、丢失、不可迁移。

一句话：

**Claude-mem 在解决“agent 别失忆”。**
**我们应该解决“项目别失忆”。**

这个差别非常关键。

## 5.2 抽象层级不同

### Claude-mem
是产品层 / 插件层 / runtime layer

### shared-project-memory
应该是架构层 / 项目层 / truth layer

它更接近：
- 目录结构规范
- 分层记忆模型
- agent 身份与项目事实分离
- handoff 规则
- 多 agent 协作边界
- 跨平台迁移方法

## 5.3 平台策略不同

### Claude-mem
故意绑定 Claude Code，以换取极致体验

### 我们
应该故意不绑定某个平台，以换取：
- 可迁移
- 可复用
- 可扩展到多个 agent 框架

## 5.4 价值呈现不同

### Claude-mem
“装上后 Claude 更像有脑子了”

### 我们
“即使你换脑子、换平台、换协作方式，项目还是同一个项目”

---

## 6. 对我们最大的启发，不是技术，是传播

Claude-mem 最值得学的不是它的 hook，而是它的表达方式。

### 6.1 它卖结果，不卖结构
它没有把标题写成：
- layered memory architecture
- multi-layer retrieval system
- project truth protocol

它写的是：
- persistent memory
- context survives across sessions
- install with one command

这就是用户语言。

### 6.2 它把“谁受益”说得非常具体
不是“AI agents”，而是“Claude Code”。

非常具体，所以非常好传播。

这也是我们现在的短板：

`shared-project-memory` 这个名字在 GitHub 上没问题，
但外部传播第一句还是太抽象。

### 6.3 它给用户一个能复述的钩子
“Claude Code 有永久记忆了。”

这句话任何看到视频的人都能转述。

而我们现在的表述，比如：
- 分层记忆架构
- 共享真相层
- continuity + migration + multi-agent truth

这些更像内部正确答案，不像外部传播句。

---

## 7. 我们应该怎么借鉴

### 7.1 Repo 名可以继续理性，但传播名必须更结果导向
我的建议是：

- **GitHub repo 名** 依然可以保留 `shared-project-memory`
- 但**对外主标题**不要直接打这个词

更好的对外打法是：

#### 方向 A：主打“项目永久记忆”
- **Give your AI coding project a permanent memory**
- **Permanent memory for AI coding projects**
- **Your AI coding project shouldn’t forget**

#### 方向 B：主打“换工具不失忆”
- **Switch AI coding tools without losing project memory**
- **Build once, switch tools later, keep project memory intact**
- **The portable memory layer for AI coding projects**

#### 方向 C：主打“共享真相”
- **One project, many agents, one source of truth**
- **Multi-agent coding needs a shared truth layer**

其中我最推荐：

**主标题：Give your AI coding project a permanent memory**
**副标题：A portable truth layer for long-running, multi-agent projects**

这样就兼顾了传播力和真实差异。

### 7.2 第一枪不要讲“架构”，要讲“项目不会断档”
用户最痛的不是“我没有一个很优雅的 memory architecture”。

用户真正痛的是：
- 我换工具了，要重新喂一遍
- 我开新窗口了，要重新讲一遍
- 我加了个 agent，结果它理解不一样
- 我知道之前定过，但找不到了

所以我们第一屏应该写用户痛，而不是写抽象概念。

### 7.3 要有一个极短、极狠、能转述的句子
建议备选：

1. **The real lock-in in AI coding is not code. It’s project memory.**
2. **Your AI coding project needs permanent memory, not longer prompts.**
3. **Projects break when memory lives only in chat.**
4. **Switch tools, keep the project brain.**

其中第 1 句最强，因为它有冲突感。

### 7.4 必须尽快有“可直接套用”的东西
Claude-mem 能爆，一个重要原因是：

**不是看懂就结束，而是看完能马上装。**

所以我们至少要尽快给出：
- 一个最小模板目录
- 一个迁移示例
- 一个“10 分钟套进项目”的 quickstart

否则很容易停留在“理念很好，但先收藏”。

---

## 8. 对命名的影响

目前看：

### 作为 repo 名
`shared-project-memory` 仍然是合理的。
因为它准确表达了：
- portable
- agent
- memory

### 作为传播标题
不够狠。

所以建议做 **双层命名**：

#### GitHub / 仓库名
`shared-project-memory`

#### 对外标题 / README Hero
**Permanent memory for AI coding projects**
或
**Give your AI coding project a permanent memory**

#### 技术副标题
**A portable truth layer for long-running, multi-agent AI workflows**

这样做的好处是：
- repo 名保持理性、可检索
- 传播标题更像产品
- 不必为了营销把 repo 名搞得过于夸张

---

## 9. 推荐的对外定位升级

基于 Claude-mem 的启发，我建议把我们当前定位从：

**Portable project memory for AI coding agents**

升级成两层表达。

### 面向外部传播的版本
**Give your AI coding project a permanent memory.**

### 面向 README / 技术解释的版本
**A portable memory architecture that separates agent memory from project truth.**

### 面向中文传播的版本
**不是让 agent 记住更多，而是让项目不再失忆。**

这三句一起用，会比现在更完整。

---

## 10. 我建议我们下一步立刻做什么

### P0
重写 README 首屏，不再从“architecture”起手，先从“项目失忆”起手。

### P0
确定双层命名策略：
- repo 名保留 `shared-project-memory`
- 对外 Hero 改成“permanent memory for AI coding projects”路线

### P1
补一个最小可用模板目录，不然传播承接不住。

### P1
准备一条对标 Claude-mem 但不撞车的传播句：

> Claude-mem gives Claude Code persistent memory.
> We’re solving the bigger problem: portable project memory across tools, agents, and sessions.

这句话适合内部对齐，不一定原样外发。

### P1
准备“竞品差异图”：
- Claude-mem：单平台、runtime、自动捕获、即插即用
- shared-project-memory：跨平台、项目级、共享真相层、可迁移

---

## 11. 最终判断

Claude-mem 值得尊重。

它强在：
- 入口清晰
- 安装极短
- 收益直给
- 产品感强
- 传播句狠

但它没有把我们这条路堵死，反而帮我们验证了一件事：

**“记忆”这个方向有人强烈买单。**

只不过它打的是：
**Claude 的永久记忆。**

我们更应该打的是：
**项目的永久记忆。**

这是一条更大，也更不容易被单平台锁死的路。
