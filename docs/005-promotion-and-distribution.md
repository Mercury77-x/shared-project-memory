# Portable Agent Memory — 推广与分发方案

> 日期：2026-04-13
> 核心判断：好产品不够，必须有好传播。新时代纯产品主义者会输给会宣传的竞争对手。

---

## 1. 先说清楚我们卖什么

在写任何推广内容之前，先把这句话敲死：

**Make Claude Code and OpenClaw share the same project memory.**

这就是我们的核心叙事。所有推广内容都要回到这句话。

不能含糊成"分层记忆架构"、
不能抽象成"agent memory system"、
不能学术化成"shared truth layer for AI coding projects"。

就是这句话。反复用。用到目标用户听到就能接住。

---

## 2. 目标用户是谁

三类人，各有不同痛点，都被同一句话打中：

### 用户A：正在从 Claude Code 迁往 OpenClaw 的人
**痛点：** 迁过去以后发现项目记忆丢了，agent 要重新训练
**触发句：** "你们知道这种感觉吗——换了工具，但项目上下文全没了"

### 用户B：并行用 Claude Code + OpenClaw 的人
**痛点：** 两个工具里的 agent 对项目的理解不一样了，各说各话
**触发句：** "你的 Claude Code agent 和 OpenClaw agent 在讲两个不同的项目"

### 用户C：多 agent 协作团队
**痛点：** 每个 agent 有自己的记忆，项目没有统一真相，新 agent 加进来要从零学
**触发句：** "团队里每个 agent 都觉得自己才是对的，因为没有共享的项目大脑"

---

## 3. 传播内容矩阵

### 内容1：主标题句（所有地方的锚点）

**英文版：**
> Make Claude Code and OpenClaw share the same project memory.

**中文版：**
> 让 Claude Code 和 OpenClaw 共享同一个项目记忆。

这是所有内容的锚点。GitHub / X / 微信 / 任何地方都用这一句。

---

### 内容2：GitHub 发布文案（第一波主战场）

GitHub 发布文案不是 README，是一篇短文。

结构：
1. 一句话说明这东西是什么（用主标题句）
2. 一段痛点描述（用户A/B/C 各选一个）
3. 一段解决方案描述（我们做了什么）
4. 一段怎么用的快速演示（截图或代码块）
5. 一个 CTA

**发布文案草稿：**

---

**标题：**
Make Claude Code and OpenClaw share the same project memory.

**正文：**

I spent months building AI coding projects with Claude Code. Then I needed to switch tools.

The code moved fine.

The project memory didn't.

Every conversation about "what are we building", "what did we decide", "what went wrong last time" — all of it lived in Claude Code's session history. Switch tools, lose the project brain.

That's why I built this.

**Portable Agent Memory** is a shared project truth layer for AI coding projects. It gives Claude Code and OpenClaw (and any other agent you add later) the same project memory — decisions, status, rules, lessons learned, handoffs.

The core idea:

> Each agent keeps its own style and identity. But project facts — what the project is, what was decided, what was ruled out, what the current state is — lives in one shared layer that every agent can read.

If you've ever:
- Had to re-explain your project to a new agent session
- Watched two agents give conflicting advice because they each remembered different things
- Lost critical project context because you switched tools

— you know why this exists.

**Quick start:**

```bash
git clone [repo]
cd shared-project-memory
# Read the README. It takes 2 minutes.
# Copy templates/ into your project.
# Done.
```

Currently: Claude Code and OpenClaw adapters ready. Templates for shared project truth, decisions, rules, handoffs, and lifecycle hooks included.

Feedback welcome. Stars more welcome.

---

### 内容3：X / Twitter 推广线程

X 是我们的第一波主战场。格式要短，要狠，要让看到的人有转发冲动。

**推文1（钩子）：**
> The real lock-in in AI coding isn't your code.
> It's your project's memory.
>
> Switch tools → lose all context → re-train every agent from scratch.
>
> This is the problem we solved.

**推文2（解法）：**
> We built a shared project memory layer for AI coding agents.
>
> Claude Code and OpenClaw now read from the same source of truth.
>
> Decisions, rules, handoffs, lessons learned — all shared, not per-agent.
>
> No more "my agent forgot."

**推文3（对比）：**
> Before:
> - New agent → "What are we building?"
> - Switch tools → lose 3 months of context
> - Multiple agents → 4 different versions of "the truth"
>
> After:
> - New agent → reads project-memory/
> - Switch tools → nothing changes
> - Multiple agents → one shared project brain

**推文4（样本）：**
> The architecture isn't complicated:
>
> Layer 1: Agent identity
> Layer 2: Project recovery (WORKBENCH)
> Layer 3: Shared project truth ← this is the core
> Layer 4: Experience feedback (rules)
> Layer 5: Lifecycle hooks
> Layer 6: Retrieval
>
> We open-sourced the template:
> [link]

**推文5（CTA）：**
> If you're running AI coding projects with Claude Code or OpenClaw:
>
> You need this. Not someday. Now.
>
> [GitHub link]

---

### 内容4：中文推广内容（微信 / 即刻 / 知识星球）

**版本A：痛点直击**
> 换 AI 编程工具最大的坑是什么？
>
> 不是代码迁移。
>
> 是你的"项目记忆"迁移不了。
>
> ——你在旧工具里积累的所有上下文、决策、踩坑记录，换到新工具后全没了。
>
> 新 agent 每次都要重新学这个项目是做什么的。
>
> 我们做了个东西：让 Claude Code 和 OpenClaw 共享同一个项目记忆层。
>
> 换工具不失忆，多 agent 不各说各话。
>
> [GitHub链接]

**版本B：场景描述**
> 这种情况你有没有遇到过：
>
> 场景1：新 window 打开，agent 问"这个项目现在在做什么"
> 场景2：Claude Code 里做的决定，OpenClaw 里完全不认
> 场景3：换了个 agent，结果它给你提了一个三个月前已经被否掉的方案
>
> 本质都是同一个问题：项目没有共享真相层。
>
> 每个 agent 有自己的记忆，但没有"项目该知道什么"的统一答案。
>
> 我们的方案：
> [GitHub链接]

---

### 内容5：架构图（视觉传播）

纯文字不够，需要一张图让人秒懂。

图的结构建议：

```
┌─────────────────────────────────────────────────┐
│           Human starts new session                │
└──────────────────────┬──────────────────────────┘
                       │
        ┌──────────────▼──────────────┐
        │   Layer 5: Lifecycle Hooks   │
        │  (SessionStart / Stop)      │
        └──────────────┬──────────────┘
                       │
        ┌──────────────▼──────────────┐
        │  Layer 2: Project Recovery   │
        │  WORKBENCH inject            │
        └──────────────┬──────────────┘
                       │
        ┌──────────────▼──────────────┐
        │  Layer 3: Shared Truth ◀ CORE│
        │  STATUS / decisions / rules │
        │  handoff / codebase map      │
        └──────────────┬──────────────┘
                       │
        ┌──────────────▼──────────────┐
        │  Layer 1: Agent Identity     │
        │  (platform-specific)         │
        └─────────────────────────────┘
                       │
              ┌────────▼────────┐
              │ Claude Code    │
              │ OpenClaw       │
              │ Any new agent  │
              └────────────────┘
```

这张图要出现在：
- GitHub README
- X 推广线程
- 独立博客或文档站

---

## 4. 分发渠道优先级

### 第一优先级：GitHub + X

GitHub 是主阵地。README 要打磨到：
- 前 30 秒能让人知道这是什么
- 有图有真相
- 有 quickstart 让别人能立刻试

X 是放大器。每一篇内容都要适配 X 的格式：短、狠、有转发冲动。

### 第二优先级：技术社区

- **Hacker News / Indie Hackers**
- **Reddit** (r/ClaudeAI, r/ChatGPTCoding, r/SideProject)
- **X 上的 AI coding 社区**
- **Vibe coding Discord 社区**

在社区里不要硬广。要讲真实故事：
"我做了一个项目，换工具的时候发现项目记忆全丢了，所以做了这个。"

### 第三优先级：中文技术社区

- 即刻
- 知识星球（AI编程相关）
- V2EX
- 少数派

中文内容要有。要真实，不要软文味。

### 第四优先级：独立博客（可选，后期做）

如果第一波反馈好，可以写更长的技术博客：
- 为什么你需要项目记忆层而不是更长的上下文
- 这个架构怎么设计出来的
- 真实迁移案例

---

## 5. 传播节奏建议

### 第一波：GitHub + X 同发
- 同步发布 GitHub repo
- 发布当天发 X thread
- 发一条中文到微信朋友圈

### 第二波：一周内
- 根据反馈调整 README
- 如果有社区转发，进社区感谢 + 回答问题
- 如果 star 增长，开始筹备技术博客

### 第三波：一个月内
- 如果 star 超过 500，考虑做 migration guide 博客
- 如果 star 超过 1000，考虑做视频演示

---

## 6. README 优化清单

当前 README 已经不错，但有几处可以更强：

### 需要强化的地方

**1. Hero 部分再加一句 "why now"**
现在缺一个"为什么是现在"。加一句：
> AI coding tools are proliferating. Switching between them shouldn't mean losing your project's memory.

**2. Quickstart 要更短**
现在 quickstart 是 4 步，可以再砍：
- Step 1: `cp -r templates/shared-project/* your-project/`
- Step 2: `Edit STATUS.md and WORKBENCH.md`
- Step 3: `Point your agent to project-memory/`
- That's it.

**3. 加一张 Before/After 对比**
这个图传播力很强：
```
BEFORE:
New agent → "what are we building?" [silence]
Switch tools → lose 3 months of context
Multiple agents → 4 versions of "the truth"

AFTER:
New agent → reads WORKBENCH.md
Switch tools → nothing changes
Multiple agents → one shared project brain
```

**4. README 要有一个"share this"句子**
在底部加：
> Know someone who switches between Claude Code and OpenClaw? Share this.

---

## 7. 命名再思考

当前的 repo 名 `shared-project-memory` 够用，但不够狠。

有两个方向可以想：

**方向A：保持 repo 名，让对外标题更狠**
Repo 名：`shared-project-memory`
对外标题：`Make Claude Code and OpenClaw share the same project memory`

**方向B：改 repo 名为更直接的工具名**
候选：
- `share-memory` — 直接
- `project-brain` — 有画面感
- `agent-memory-share` — 更直白
- `claude-openclaw-memory` — 太长

我建议用**方向A**。Repo 名保持描述性，传播句用那个 15 字狠句。

---

## 8. 最关键的一句话

如果只允许有一句传播语，就是这句：

**Make Claude Code and OpenClaw share the same project memory.**

这句话：
- 主体清晰（Claude Code + OpenClaw）
- 收益清晰（share same memory）
- 有张力（隐含"之前不能"的痛点）
- 任何目标用户一眼就懂

所有推广内容都要回到这句话。不要发明新的主句。

---

## 9. 现在立刻要做的事

### 这周内

1. **优化 GitHub README**（按第6节的清单）
2. **做一张架构图**（第3节内容5的那种）
3. **写 GitHub 发布文案**（第3节内容2）
4. **写 X thread 草稿**（第3节内容3，准备好5条）
5. **准备中文推广内容**（第3节内容4，准备好2-3条）

### 发版当天

1. GitHub 发布 + README 上线
2. X thread 同步发出
3. 朋友圈/即刻发一条中文
4. 进相关社区简单说一句

---

## 10. 成功标准

不是 star 数量。是：

> 看到的人 10 秒内知道这是什么。
> 
> 有需求的人看完 README 后说："这就是我现在缺的东西。"
> 
> 有人转发给同事或朋友。
