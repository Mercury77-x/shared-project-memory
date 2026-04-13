# WORKBENCH

updated: 2026-04-13 01:00 +08:00
by: OpenClaw Architect

## 当前在做
- shared-project-memory 项目正式落地，从规划进入可执行阶段
- 主叙事：Claude Code + OpenClaw 共享项目记忆，不是 claude-mem 竞品

## 已完成
- `docs/001-positioning-distribution-plan.md` — 定位与分发规划
- `docs/002-claude-mem-analysis.md` — 竞品分析 + 传播借鉴
- `docs/003-project-plan-v1.md` — 项目规划 v1
- `docs/004-delivery-form-and-doc-architecture.md` — 产品形态与文档层级
- `docs/architecture.md` — 六层模型完整文档
- `docs/storage-contract.md` — 存储边界完整定义
- `docs/claude-code-openclaw-migration.md` — 三种场景全覆盖
- `docs/adapters/claude-code.md` + `docs/adapters/openclaw.md` — 双平台接入
- `docs/quickstart.md` — 10分钟上手指南
- `docs/005-promotion-and-distribution.md` — 完整推广方案
- `README.md` — 首屏+Before/After+Quickstart三合一优化版
- `templates/shared-project/` — 完整模板（STATUS/WORKBENCH/decisions/rules/handoff/codebase/archive）
- `examples/minimal-web-app/` — 虚构最小项目完整样例
- `examples/cryptosniper-like/` — 虚构复杂项目完整样例
- `docs/github-release-draft.md` — GitHub发布文案（可直接用）
- `docs/x-thread-draft.md` — X线程5条（可直接发）
- `docs/chinese-promotion-draft.md` — 中文推广三版本（朋友圈/即刻/微信群）

## 下一步
- 考虑 Phase 2：`tools/` 下做 `pam init` 或 bootstrap wizard
- 可选：写 `docs/use-cases.md`
- 可选：做一枚 repo 封面图（架构图可视化）

## 关键判断
- 不要包装成"记忆优化技巧"
- 要包装成"AI coding 项目的可迁移记忆架构"
- 主叙事是 continuity + migration + multi-agent truth

## 注意
- 这个项目独立于 CryptoSniper,不要串目录
- 如果涉及 Claude Code / OpenClaw 协作,只共享必要的项目级信息,不共享人格记忆
