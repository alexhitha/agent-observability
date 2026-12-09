---
title: AgentDebug
parent: Papers
nav_order: 15
---

# Where LLM Agents Fail and How They Can Learn from Failures (AgentDebug)
{: .no_toc }

- **Authors:** Kunlun Zhu, Zijia Liu, Bingxuan Li, Muxin Tian, Yingxuan Yang, Jiaxun Zhang, et al. (UIUC, Stanford University, AMD, OpenManus)
- **Venue / Year:** arXiv, 2025 (*preprint*)
- **Link:** [arXiv 2509.25370](https://arxiv.org/abs/2509.25370)
- **Status:** Read
- **Themes:** [Defining the problem](../themes.html#defining-the-problem-and-naming-failures) · [Change it and re-run](../themes.html#finding-which-step-caused-a-failure)

> **One-line takeaway:** One early error cascades; find it, give the agent targeted feedback, and re-run from there.

1. TOC
{:toc}

---

## The paper

### Problem
A single root-cause error in one agent spreads through later steps. How do we find it and help the agent recover?

### Key idea
AgentErrorTaxonomy (memory, reflection, planning, action, system) and AgentErrorBench (200 annotated failures from ALFWorld, WebShop and GAIA). The method tries a corrected action at each step and re-runs; the earliest fix that succeeds is the root cause. The agent then gets feedback and retries from there.

### Key numbers
- Step accuracy 45% vs. 28% for the best baseline; all-correct 24.3% vs. 0.3%.
- Household task success after up to 5 tries: 21→55, 48→74, 60→84. Small models gain the most.
- Brute force (fix every step) found only 12%: an LLM's "fix" is often not a real fix.
- **Profile:** Known failure: yes · Re-runs: yes · Full trace: yes · Production: no

---

## My reflection

### What problem does it solve?
It connects finding a fault to repairing it.

### What I liked
- Figure 1 shows fault → error → failure clearly: a missing button leads to an empty flight and hotel, then a failed booking. The hotel error is only a symptom.
- Feedback helps small models most.

### What I didn't like
- Annotator agreement is low (κ 0.55). Memory vs. planning errors are hard to tell apart from logs.
- Some numbers don't match: the text says failures cluster at steps 6–15, but Figure 3 shows 108 of 199 in steps 1–5. Table 1 and the findings section give different numbers.
- Results depend heavily on GPT-4.1; other models score 4–16%.

### Where it could improve
- Production: a 30-step run could need about 30 re-runs plus 5 feedback re-runs. It needs an answer key to know a fix worked, and re-running is unsafe when actions have side effects.
- Only 3 benchmarks; no safety-critical domains.

### How they approached it
A recipe several papers share: run your own agents on benchmarks, collect 500+ failures, build a taxonomy with humans, label 200 as the answer key, then test an LLM method against it.

### My thoughts from practice
Too costly and unsafe for production as is. The cascade idea is right, though: the loud error is usually downstream of the real one.

### Connections
- [MAST](mast.html): team-design failures, not one agent's thinking.
- [AgenTracer](agentracer.html): trains a model instead, which this paper says is too costly.
- [DoVer](dover.html): the other "change it and re-run" method.
