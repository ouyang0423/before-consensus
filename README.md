# Before Consensus

**发现有证据支持、却尚未被特定人群广泛认识的洞见。**

A research skill for testing two different claims. Is a finding well supported? Who has yet to recognize it?

## 试一下 · Try it

> 一次随机对照试验发现，新流程让试点团队返工率下降。只有 8% 的团队采用。能说这是行业还没发现的机会吗？

**不能。** 试验支持试点中的效果。8% 衡量采用率，无法说明多少人知道这套流程。先问未采用的团队是否了解它，再区分认知不足和实施成本。以上为虚构示例。

> A randomized pilot reduced rework. Only 8% of teams adopted the workflow. Is this an overlooked opportunity?

The pilot supports an effect in that setting. Adoption cannot establish awareness. Ask non-adopters what they know and what prevents adoption. This example is fictional.

## 使用 · Use

把含有 [SKILL.md](SKILL.md) 的 before-consensus 文件夹放入 Agent 支持的技能目录，重新加载后按名称调用。也可直接将文件正文作为指令，并附上研究问题与资料。无需专用 API。能否联网取决于宿主提供的工具。

Place the before-consensus folder in your agent’s skill directory and reload. Invoke it by name, or provide the instructions directly with your question and sources. No dedicated API is required. Web access depends on the host.

## 验收样例 · Acceptance checks

- 同一报告被三家媒体转载，仍然只有一个原始来源。Three reposts of one report count as one source.
- 有效果证据、没有认知调查时，标明普及程度未知。Report unknown awareness when only effects are measured.
- 访谈只覆盖一个团队时，结论限定在该样本。Limit interview findings to the sampled group.
