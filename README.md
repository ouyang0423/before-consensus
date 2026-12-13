# Before Consensus

**Before Consensus 是一个专门寻找认知差的 AI 调研技能。**

普通搜索帮你找到相关资料。Before Consensus 再把两件事放在一起看：**证据说明了什么？做决定的人又是怎么想的？**

[立即试用](#立即试用) · [安装](#安装) · [English](#english)

## 开发者觉得快了 20%，实际却多花了 19% 的时间

[METR 在 2025 年 7 月公布的随机对照试验](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)里，16 位资深开源开发者在自己熟悉的项目中完成了 246 项任务。研究人员随机指定哪些任务可以用 AI。

| 同一批开发者 | 他们的判断与实际结果 |
| --- | --- |
| 动手前 | 预计用 AI 能快 24% |
| 完成任务后 | 仍然觉得用 AI 快了 20% |
| 对比两组任务的耗时 | 允许用 AI 的任务平均多花了 19% 的时间 |

**值得注意的是，做完了，他们仍然觉得自己更快。**

如果你负责给团队采购工具，光问「大家觉得省时间吗」，可能会把方向都判断反。下次试用，先请团队估一下省了多少时间，再拿同类任务的实际工时对照。

这项试验能说明当时这批开发者的感受和结果有偏差。METR 已注明，结果不再代表今天的工具表现。它也不能证明整个行业都看错了。

## 和普通搜索相比，它多问哪三句？

| 普通搜索 | Before Consensus 接着问 |
| --- | --- |
| 哪些报告支持这个观点？ | **证据独立吗？** 三篇报道如果都引用同一项试验，就只有一份证据。 |
| 这个做法有多少人在用？ | **谁还不知道？** 很少人用，也可能是因为成本高。有没有访谈或调查能分清原因？ |
| 研究得出了什么结论？ | **这会改变我的决定吗？** 换了人群、工具或时间，原来的结论还适用吗？ |

找不到证据说明谁忽略了这件事，它就会告诉你：**目前还不能确认有认知差。**

## 立即试用

不用安装。把 [SKILL.md](SKILL.md) 的正文粘贴到 AI 对话里，附上报告、论文或访谈记录，再发这段话：

```text
我们正在决定是否【要做的事】。团队现在认为【当前判断】。
请找出最可能改变这个决定的一条证据，标明原始出处。
它和团队的判断差在哪里？有没有相反的证据？
如果证据不足，请直说。最后告诉我，下一步怎么验证。
```

## 安装

如果你的 Agent 支持 `SKILL.md`，在它的技能目录里运行：

```bash
git clone https://github.com/ouyang0423/before-consensus.git
```

重新加载后，直接说「用 before-consensus 调研……」。无需专用 API。能否联网取决于你使用的工具。

## English

**Before Consensus is an AI research skill that finds gaps between what people believe and what the evidence shows.**

Search helps you find relevant sources. Before Consensus checks whether those sources are independent, whose beliefs they challenge, and what you should test before making a decision.

**Example:** In [METR’s early-2025 trial](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/), 16 experienced developers completed 246 tasks in familiar repositories. Even after finishing, they thought AI had made them 20% faster. Tasks where AI was allowed actually took 19% longer on average.

The takeaway for a team buying tools: compare perceived time savings with time spent on comparable tasks. METR cautions that the historical result no longer reflects current tools. It tells us about those developers, not the whole industry.

**Try it:** Paste [SKILL.md](SKILL.md) into a chat, attach your sources and ask:

```text
We’re deciding whether to [action]. Our team believes [assumption].
What evidence is most likely to change our decision? Cite the original source.
Where does it conflict with our view? What is the strongest counterevidence?
If the gap is uncertain, say so. What should we test next?
```

**Install:** Clone this repository into your agent’s skills directory using the [command above](#安装), reload and invoke `before-consensus`. No dedicated API is required. Web access depends on your agent.
