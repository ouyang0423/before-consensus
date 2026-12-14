# Before Consensus

**An AI research skill that finds gaps between what people believe and what the evidence shows.**

Search helps you find relevant sources. Before Consensus checks whether those sources are independent, whose beliefs they challenge, and what you should test before making a decision.

[Try it now](#try-it-now) · [Install](#install)

## Developers felt 20% faster while taking 19% longer

In [a randomized controlled trial published by METR in July 2025](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/), 16 experienced open-source developers completed 246 issues in repositories they knew well. The researchers randomly assigned whether AI assistance was allowed.

| Same group of developers | What they believed vs. what happened |
| --- | --- |
| Before starting | Expected AI to make them 24% faster |
| After finishing | Still believed AI had made them 20% faster |
| Observed task time | Tasks with AI took 19% longer on average |

**Even after finishing, they still thought they were faster.**

If you are responsible for buying tools for your team, asking whether people felt more productive may point you in the wrong direction. On the next trial, ask the team to estimate their time savings, then compare those estimates with hours logged on comparable tasks.

The trial shows a gap between perception and results for these developers at that time. METR notes that the result no longer reflects current AI tools. It does not show that the industry as a whole is mistaken.

## Three questions it asks beyond ordinary search

| Ordinary search | Before Consensus asks next |
| --- | --- |
| Which reports support this view? | **Are the sources independent?** Three articles citing the same trial still count as one piece of evidence. |
| How many people are using this? | **Who has yet to recognize it?** Low adoption may mean nobody has heard of it, or that it costs too much. These are different problems. |
| What did the study conclude? | **Would it change my decision?** Does the finding hold for a different group, tool or time period? |

When it cannot find evidence that a specific audience has missed something, it says so: **no confirmed awareness gap.**

## Try it now

No installation required. Paste the text of [SKILL.md](SKILL.md) into a chat, attach your reports or interview notes, and send:

```text
We are deciding whether to [action]. Our team believes [current assumption].
Find the evidence most likely to change this decision and cite its original source.
Where does it conflict with our view? What is the strongest counterevidence?
If awareness is unknown, say so. What should we test next?
```

## Install

If your agent supports `SKILL.md`, run this in your skills directory:

```bash
git clone https://github.com/ouyang0423/before-consensus.git
```

Reload and invoke `before-consensus` by name. No dedicated API is required. Web access depends on your agent.
