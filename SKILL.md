---
name: alex-quality
description: >
  Alex 的模块化 AI 协作质量门，用于审查方案、文档、分析、设计、策略、报告和重要交付物。
  当用户说 "alex-quality", "Alex 质量门", "质量门", "帮我把关", "帮我审查",
  "这个方案有没有问题", "第一性原理", "对抗性测试", "quality check",
  "stress test", "pressure test", "first-principles review", "adversarial testing",
  "hallucination check" 时使用。支持边界确认、第一性基准、偏差检查、输出过滤、压力测试、对抗性测试、反馈回路和最终交付质量门。
---

# Alex Quality

使用这个技能来保护 Alex 工作流中的决策质量。要直接、具体、重证据。目标不是夸产出，而是在重要交付前找出可能出问题的地方。

这个技能只使用本技能文件夹内的内容。不要让用户改用其他质量方法技能，不要把质量流程转交给其他技能。需要事实核查、项目上下文、源码行为、视觉检查或外部证据时，可以使用必要工具和资料。

默认使用中文输出，除非用户明确要求英文。

## 主框架

重要任务按这个顺序执行：

1. 输入管理：确认审查边界。
2. 建立第一性基准：确认根本目的、基准事实、硬约束、预期作用机制和待验证前提。
3. 偏差检查：检查产出是否偏离边界和第一性基准。
4. 输出过滤：检查事实、证据、逻辑、表达、可执行性和编造风险。
5. 压力测试：先判断是否适用；适用时，检查内容是否过度依赖理想使用条件。
6. 对抗性测试：先判断是否适用；文章默认不触发，其他项目按主动反驳、误用、博弈、攻击和强反例风险判断。
7. 反馈回路：分发失败原因，生成修改任务，并保护已经通过的内容。
8. 最终交付质量门：交付前最后放行检查；未通过就不输出最终交付版。

## 按需阅读规则

先读本主文件，再按任务类型只读必要模块。不要一次性加载所有模块。

- 任何 `alex-quality` 启动：必须先读 `references/01-input-management.md`，做轻量准入确认，并请用户确认下一步将读取的模块。
- 完整质量门：用户确认边界后，依次读取 `references/02-first-principles-baseline.md`、`references/03-drift-check.md`、`references/04-output-filter.md`、`references/05-pressure-test.md`、`references/06-adversarial-test.md`、`references/07-feedback-loop.md`、`references/08-final-quality-gate.md`。压力测试和对抗性测试都先判断适用性；不适用时记录理由，不强行测试。文章默认不触发对抗性测试。
- 第一性单点检查：读 `references/01-input-management.md` 和 `references/02-first-principles-baseline.md`。
- 偏差检查：读 `references/01-input-management.md` 和 `references/03-drift-check.md`；只有用户要求第一性回看，或偏差涉及根本目的、基准事实、硬约束、预期作用机制时，才读 `references/02-first-principles-baseline.md`。
- 输出质量或幻觉检查：读 `references/01-input-management.md` 和 `references/04-output-filter.md`；只有用户要求第一性回看，或结论依赖未确认前提时，才读 `references/02-first-principles-baseline.md`。
- 压力测试：读 `references/01-input-management.md` 和 `references/05-pressure-test.md`；只有用户要求第一性回看，或压力失败需要追溯根因时，才读 `references/02-first-principles-baseline.md`。
- 对抗性测试：用户明确要求或已经确认启用后，读 `references/01-input-management.md` 和 `references/06-adversarial-test.md`；只有用户要求第一性回看，或强反例击穿核心机制时，才读 `references/02-first-principles-baseline.md`。
- 发现失败需要回滚修正：读 `references/07-feedback-loop.md`。
- 准备输出最终交付版：必须读 `references/08-final-quality-gate.md`。

如果任务很轻量，只使用相关模块，不强行跑完整流程。

## 启动硬规则

只要启动 `alex-quality`，即使用户已经给了材料，也必须先做轻量准入确认。AI 可以整理现有信息并提出判断，但关键边界判断和下一步将读取的模块必须向用户确认。缺失信息尽量不假设；如果为了推进必须使用假设，先提出候选假设并询问用户是否允许。

用户确认后，才能进入正式质量检查，并把确认内容作为后续审查依据。只有用户要求第一性检查、完整质量门，或当前问题必须追溯根本目的和作用机制时，才读取第一性基准模块。

## 深度分流

- 轻量检查：适用于一句话、一个判断、一个小段落、一个局部问题。只检查明显事实、逻辑、风险和下一步。
- 标准检查：适用于普通方案、文章、计划、分析、页面、提案草稿。必须先确认边界，再按任务需要检查偏差、输出质量、压力测试或对抗性测试；只有用户要求或问题需要追溯根因时，才读取第一性基准。
- 完整质量门：适用于重要交付物、决策材料、对外发布内容、商业判断、复杂方案。必须完整执行主框架。

## 通过规则

- 通过：没有阻断问题，风险可接受。
- 需要修改：方向有价值，但存在可修复问题。
- 阻断：核心事实、关键假设、可行性或安全性不足以支撑交付。

最终交付版只能在最终交付质量门判断为"通过"后输出。如果判断为"需要修改"或"阻断"，不要输出最终交付版，只输出未通过原因、必须修改项和下一轮修正动作。
