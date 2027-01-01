---
name: poteto_help
description: poteto/pstack 技能总索引与路由。用户问"有哪些 poteto 技能 / 用哪个技能 / 帮我选技能"时使用。
---

# poteto_help — 技能总索引

全部技能装在 /var/minis/skills/，按需读对应目录的 SKILL.md。

## 入口
- **poteto_mode_router** — 任何非平凡任务的总入口：读请求 → 匹配 playbook（15 种：investigation/bug fix/perf/feature/refactoring/prototype/autonomous run/session pickup 等）→ 按步骤路由到下面其他技能。

## 探索与证据
- **how_why_recall** — 想知道某东西怎么运作（HOW.md）或为什么这么建（SKILL.md，含多源证据检索：git/issue/文档/聊天/监控）。
- **figure_it_out** — 别上来问人，先自己搞清楚。
- **attack_the_premise** — 动手前先质疑需求/前提本身对不对。
- **architect_options** — 跨函数边界写代码前，先出方案选项（调用方用法/类型/模块形状）让人选。
- **reframe** — 长任务落地后复盘，把可复用配方沉淀为技能/规则。

## 写代码纪律
- **tdd_repro_first** — 先写复现测试再修。
- **verification_evidence** — 结论必须带验证证据（测试/命令输出），"证明它能跑"。
- **sharpen** — 有 diff 要收紧时：多视角严格审查、找反例、砍掉多余分支/辅助层（reframe 让条件消失）。

## PR 与交付
- **babysit_pr** — 开 PR → 盯 CI → 处理评论 → review-and-ship 全流程照看到合并。
- **orchestrate_handoffs** — 大任务拆给多个并行 agent，planner/worker/verifier + 结构化交接。
- **thermos_branch_review** — 分支合入前的核弹级审查：安全/正确性深审 + 苛刻质量 rubric。
- **show_me_your_work** — 过程留痕：决策日志模板，结论可追溯。
- **continual_learning_agents** — 从会话记录提炼高信号要点，增量更新 AGENTS.md 记忆。

## 竞技与调优
- **arena_panel** — N 个候选并行做同一件事，评委面板取各家之长（pstack/arena）。
- **hillclimb_metric** — 先立基线，一轮一改动一重测，指标裁决去留。
- **wishful_programming** — 反许愿式编程：先读接口/先看数据/先跑再交。

## 文风
- **unslop** — 去 AI 腔（必须常开）。in_your_own_words / bro_plain 是它的两个具体场景。

## 环境适配
- **cli_for_agent** — 设计对 agent 友好的 CLI（flags/help 示例/幂等/dry-run）。
- **agent_compatibility_audit** — 扫描仓库对 coding agent 的兼容性（启动/校验/文档 vs 现实）。
